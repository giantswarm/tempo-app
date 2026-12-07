# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.19.0] - 2026-12-07

### Added

- Add `crossplane.azure.subnetId` to create the Azure storage private endpoint in a custom subnet.

### Changed

- Update architect to v10.18.0 (giantswarm/tempo-app#297)

## [0.18.0] - 2026-07-28

### Changed

- Fix ABS config to not override AppVersion in Chart.yaml
- Upgrade Tempo Vulture chart from 0.12.10 to 0.13.0
  - Bumps the tempo-vulture image from 2.10.5 to 3.0.2, which is the only change in the chart
  - Pins `-tempo-metrics-backoff-duration=0s`: the TraceQL metrics check went from disabled to enabled (every 10s) upstream, and it cannot pass here because we do not enable the metrics-generator `local-blocks` processor
  - Drops support for the `-rhythm-rf1-after` flag (unused here) and starts honouring `-tempo-push-tls`, which was previously ignored (we leave it disabled)
- Upgrade Tempo chart from 2.23.0 to 2.26.2
  - Upgrades Tempo from 2.10.5 to 2.10.7
  - Bumps the memcached image from 1.6.42-alpine to 1.6.43-alpine
  - Bumps the `rollout-operator` sub-dependency from 0.49.0 to 0.50.0 (not enabled here)
  - The metrics-generator now gets a `livenessProbe` (`/ready`, 60s initial delay), which it did not have when running as a StatefulSet (chart 2.25.4)
  - Ingester and metrics-generator moved onto the shared pod template; container ports are reordered and the ingester grpc port is now declared via `ingester.extraPorts`. Rendered output is otherwise unchanged, so this is a rolling restart only
  - Adds (disabled by default) `ingest`/Kafka write path with the experimental `block-builder` and `live-store` components, plus `ingester.enabled` to turn the ingester off (chart 2.24.0)
  - Adds a `dnsConfig` value on every component with `defaults`/`tempo` fallback, deprecating `dnsConfigOverides` (chart 2.26.1)
  - Adds `distributor.shutdownDelay` for graceful load-balancer draining, disabled by default (chart 2.26.0)

## [0.17.0] - 2026-05-26

### Changed

- Upgrade Tempo Vulture chart from 0.12.9 to 0.12.10 (only bumps the tempo-vulture image from 2.10.4 to 2.10.5)
- Upgrade Tempo chart from 2.14.3 to 2.23.0
  - Upgrades Tempo from 2.10.4 to 2.10.5
  - Bumps the `rollout-operator` sub-dependency from 0.47.0 to 0.49.0
  - Adds (disabled by default) experimental `backend-scheduler` / `backend-worker` components (chart 2.17.0)
  - Several components migrated to a shared pod template / defaults layer (chart 2.16.x – 2.17.x)
  - Adds `unhealthyPodEvictionPolicy` support on every PodDisruptionBudget (chart 2.23.0)
- [BREAKING] Tempo chart 2.17.10 converts the memcached Service to headless (`clusterIP: None`) and changes the StatefulSet `serviceName`. Both fields are immutable, so `helm upgrade` will fail on existing installations with:
  `Service "tempo-memcached" is invalid: spec.clusterIPs[0]: Invalid value: ["None"]: may not change once set && StatefulSet.apps "tempo-memcached" is invalid: spec: Forbidden: updates to statefulset spec for fields other than 'replicas', ...`
  Before upgrading, delete the affected Services and orphan-delete the StatefulSets so the new chart can recreate them:
  ```
  kubectl -n <namespace> delete service --selector 'app.kubernetes.io/instance=<release>,app.kubernetes.io/component in (memcached,memcached-bloom,memcached-parquet-footer,memcached-frontend-search)'
  kubectl -n <namespace> delete statefulset --selector 'app.kubernetes.io/instance=<release>,app.kubernetes.io/component in (memcached,memcached-bloom,memcached-parquet-footer,memcached-frontend-search)' --cascade=orphan
  ```

## [0.16.0] - 2026-04-22

### Changed

- Upgrade Tempo Vulture chart from 0.12.7 to 0.12.9
- Upgrade Tempo chart from to 2.6.2 to 2.14.3
  - Upgrades Tempo from 2.10.2 to 2.10.4

### Fixed

- Make sure crossplane cannot delete Crossplane azure storage accounts/containers and s3 buckets.

## [0.15.1] - 2026-03-16

### Changed

- Upgrade Tempo chart from to 2.4.2 to 2.6.2
    - Upgrades Tempo from 2.10.1 to 2.10.2

### Added

- requests and limits for distributor - fixes its HPA

### Fixed

- vulture search window reduced to 24h to avoid querying traces out of retention period

## [0.15.0] - 2026-03-12

### Added

- Add `httpRouteFilter` support to Gateway API routes, enabling `HTTPRouteFilter` resources for tenant header enforcement (X-Scope-OrgID).
- Add `backendTrafficPolicy` support to Gateway API routes. Uses a free-form `spec` object to allow any Envoy Gateway BackendTrafficPolicy fields (timeout, requestBuffer, circuitBreaker, etc.) rather than hardcoding a single field.

## [0.14.0] - 2026-03-09

### Added

- Add support for extracting tags from VsphereCluster and VCDCluster CRs in Crossplane
- Add `clusterProvider` field to support scenarios where cluster provider differs from storage provider (e.g., vsphere cluster with azure storage)
- Make Azure subscription ID overridable via `crossplane.azure.subscriptionId` value (falls back to AzureCluster CR lookup if not provided)

## [0.13.0] - 2026-03-05

### Changed

- Upgrade Tempo chart from to 1.61.3 to 2.4.2
    - Upgrades Tempo from 2.9.0 to 2.10.1
- Upgrade Tempo Vulture chart from 0.12.5 to 0.12.6

## [0.12.1] - 2026-02-24

### Fixed

- Install Gateway API resources only if tempo is enabled.

## [0.12.0] - 2026-02-24

### Added

- Add Crossplane support for automated storage provisioning on CAPZ (Azure) clusters
  - Azure: Storage Account and Blob Container creation with storage account key authentication
  - Azure: Private cluster support with Private Endpoint

## [0.11.1] - 2026-02-23

### Changed

- Upgrade Tempo chart from 1.58.0 to 1.61.3
- Upgrade Tempo Vulture chart from 0.10.0 to 0.12.5
    - Upgrades Vulture from 2.9.0 to 2.10.1

## [0.11.0] - 2026-02-17

### Changed

- Fix HTTPRoute template.

## [0.10.1] - 2026-02-12

### Changed

- Change team annotation in `Chart.yaml` to OpenContainers format (`io.giantswarm.application.team`).

## [0.10.0] - 2026-02-03

### Added

- Add Crossplane AWS support for automated S3 bucket provisioning.

## [0.9.0] - 2026-01-28

### Changed

- Add Gateway API and Envoy Gateway resources

## [0.8.1] - 2025-12-12

### Changed

- Upgrade Tempo chart from 1.53.2 to 1.58.0

## [0.8.0] - 2025-11-07

### Changed

- Upgrade Tempo chart from 1.51.1 1.53.2

## [0.7.0] - 2025-10-27

### Changed

- Upgrade Tempo chart from 1.48.1 to 1.51.1
  - Upgrade Tempo from 2.8.2 to 2.9.0 
- Upgrade Tempo Vulture from 0.9.1 to 0.10.0

## [0.6.1] - 2025-10-15

### Fixed

- Fix `metrics-generator` kind to `StatefulSet` instead of `Statefulset`

## [0.6.0] - 2025-10-09

### Changed

- Enable Persistence for Tempo

## [0.5.0] - 2025-10-06

### Added

- Add ingress template for HTTP and gRPC traffic with configurable backends and auto-generated TLS configuration.

## [0.4.0] - 2025-09-29

### Added

- Add Tempo Vulture as a dependency.

### Changed

- Update upstream chart to 1.48.0
- Update app to 2.8.2

## [0.3.0] - 2025-09-17

### Changed

- Push app to collections.

### Fixed

- Fix streaming support.

## [0.2.0] - 2025-09-15

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.
- Upgrade tempo-distributed chart from 1.21.0 to 1.38.2
- Enable memcached and configure its image.
- Support streaming of queries.
- Configure `tempo.traces` field in the chart.

## [0.1.2] - 2023-12-19

### Changed

- Upgrade app dependency to 1.7.3

## [0.1.1] - 2023-11-09

### Fixed

- Fix `_helpers` to pass ci.

## [0.1.0] - 2023-11-09

### Changed

- Initialize tempo app

[Unreleased]: https://github.com/giantswarm/tempo-app/compare/v0.19.0...HEAD
[0.19.0]: https://github.com/giantswarm/tempo-app/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/giantswarm/tempo-app/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/giantswarm/tempo-app/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/giantswarm/tempo-app/compare/v0.15.1...v0.16.0
[0.15.1]: https://github.com/giantswarm/tempo-app/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/giantswarm/tempo-app/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/giantswarm/tempo-app/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/giantswarm/tempo-app/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/giantswarm/tempo-app/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/giantswarm/tempo-app/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/giantswarm/tempo-app/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/giantswarm/tempo-app/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/giantswarm/tempo-app/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/giantswarm/tempo-app/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/giantswarm/tempo-app/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/giantswarm/tempo-app/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/giantswarm/tempo-app/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/tempo-app/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/giantswarm/tempo-app/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/giantswarm/tempo-app/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/tempo-app/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/tempo-app/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/tempo-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/tempo-app/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/giantswarm/tempo-app/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/tempo-app/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/tempo-app/releases/tag/v0.1.0
