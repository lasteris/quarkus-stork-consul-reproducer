# Quarkus Stork automatic Consul registration reproducer

Minimal reproducer for automatic Stork service registration in Quarkus 3.39.1.
It uses SmallRye Stork 2.7.10 from the Quarkus BOM and Consul 1.21.

The project is intentionally configured through `quarkus.stork.*`, as described
by the Quarkus Stork guide. The application health endpoint is available at
`http://localhost:8152/q/health/live` when the management interface is disabled.

## Prerequisites

- JDK 17 or newer
- Podman with `podman compose`

## Start Consul

```shell
podman compose up -d
```

Consul UI and API are exposed at <http://localhost:8500>.

## Bug 1: an explicit health-check URL is overwritten

Run the application with the `explicit` profile:

```shell
./gradlew -Dquarkus.profile=explicit quarkusDev
```

The profile defines this complete and reachable URL:

```properties
quarkus.stork.stork-registration-reproducer.service-registrar.health-check-url=http://host.containers.internal:8152/q/health/live
```

Expected: the URL is passed unchanged to the Consul registrar.

Actual: `StorkRegistrarConfigRecorder` calls
`StorkConfigUtil.addRegistrarTypeIfAbsent(...)`, which unconditionally replaces
the configured `health-check-url` with the path derived by
`SmallRyeStorkProcessor.getDefaultHealthCheckPath(...)`. The effective value is
`/q/health/live`, not the configured absolute URL.

Consul accepts the service and schedules the check, but the check immediately
becomes critical:

```text
Get "/q/health/live": unsupported protocol scheme ""
```

The application access log contains no request from Consul because the check
does not contain a usable URL.

## Bug 2: the automatically derived URL is only a relative path

Run without a profile, so no `health-check-url` is configured:

```shell
./gradlew quarkusDev
```

Expected: Quarkus derives a complete URL such as
`http://host.containers.internal:8152/q/health/live`.

Actual: the existing registrar configuration receives only
`/q/health/live`. SmallRye Stork passes that value to Consul as-is. It is not a
valid HTTP check URL because it has no scheme or authority.

This is also why adding or removing the property does not repair automatic
registration: both branches end with the same relative path.

## Bug 3: management health is paired with the application port

Run the management-interface profile:

```shell
./gradlew -Dquarkus.profile=management quarkusDev
```

The health endpoint is now served by the management interface on port 9000:

```shell
curl http://localhost:9000/q/health/live
```

Expected: an automatically generated check targets the management host, port,
and root path.

Actual: the default path is derived from `quarkus.management.root-path`, but
automatic registration still takes the address and port from the service
registration / `quarkus.http.*` configuration. In this profile,
`http://localhost:8152/q/health/live` returns 404 while
`http://localhost:9000/q/health/live` returns 200. Even after making the relative
path absolute, the generated check would therefore target the wrong port.

## Inspect the result

While the application is running:

```shell
curl http://localhost:8500/v1/agent/services
curl http://localhost:8500/v1/agent/checks
podman compose logs consul
```

For bugs 1 and 2, `/v1/agent/checks` shows the critical check and its exact
`unsupported protocol scheme` output. The application still starts because
Consul accepts the registration request; check execution fails asynchronously.

## Relevant code

- [Quarkus Stork guide](https://quarkus.io/guides/stork/)
- `io.quarkus.stork.deployment.SmallRyeStorkProcessor`
- `io.quarkus.stork.StorkRegistrarConfigRecorder`
- `io.quarkus.stork.StorkConfigUtil`
- `io.quarkus.stork.SmallRyeStorkRegistrationRecorder`
