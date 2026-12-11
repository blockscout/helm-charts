# ChangeLog

## 4.5.4

### Fix

- Close a case bypass of the frontend metrics whitelist: Next.js rewrites `/node-api/*` case-insensitively, so `/NODE-API/metrics` skipped the whitelisted metrics ingress and served the full Prometheus exposition publicly. The frontend ingress now returns 403 for `/(node-)?api/metrics` with a case-insensitive match.
- Block anonymous writes to `/node-api/monitoring/*` (`invalid-api-schema`) on the frontend ingress. They added caller-chosen `url` label values that stayed in memory for the life of the process.
- Both are controlled by `frontend.ingress.denyInternalPaths` (`enabled`, `metrics`, `monitoring`, all `true` by default). They use the `nginx.ingress.kubernetes.io/configuration-snippet` annotation, appended to any snippet already set in `frontend.ingress.annotations`. The ingress-nginx controller must allow snippet annotations; if it does not, set `frontend.ingress.denyInternalPaths.enabled: false`.

## 4.5.3

### Feature

- Add `BlockscoutNoNewDeposits` and `BlockscoutNoNewWithdrawals` Prometheus alerts, mirroring `BlockscoutNoNewBatches` but for the `latest_deposit_timestamp`/`average_deposit_time` and `latest_withdrawal_timestamp`/`average_withdrawal_time` metrics. Thresholds are configurable via `config.prometheus.rules.depositTimeMultiplier` and `config.prometheus.rules.withdrawalTimeMultiplier`, both defaulting to `100`.
- Switch `BlockscoutMissingBlocksIncreasing` and `BlockscoutMissingInternalTransactionsIncreasing` from absolute-count thresholds to a percentage of blocks expected in a configurable lookback window (expected block count derived from `average_block_time`, which is in ms). `BlockscoutMissingBlocksIncreasingDaily` is removed, folded into `BlockscoutMissingBlocksIncreasing`. New config: `config.prometheus.rules.missingBlockWindow` (hours, default `2`) and `missingBlockPercentThreshold` (default `1`); `missingInternalTransactionsWindow` (hours, default `12`) and `missingInternalTransactionsPercentThreshold` (default `5`).
- Add `BlockscoutBlockIndexingDelayHigh` Prometheus alert, firing when `blocks_realtime_indexing_delay_seconds{percentile="p90"}` exceeds `config.prometheus.rules.blockIndexingDelayThreshold` (seconds, default `60`) for more than 15m.

## 4.5.2

### Feature

- Make indexer deployment strategy configurable via `blockscout.separateApi.deploymentStrategy` with `Recreate` as default. This ensures the indexer pod is fully terminated before a new one starts, preventing two indexers from processing blocks simultaneously during updates.

## 4.5.1

### Fix

-Fix for initial migration job secret on first run

## 4.5.0

### Feature

- Allow dropping default env vars in `blockscout.env`, `frontend.env`, `stats.env` and `userOpsIndexer.env` by setting their value to empty/null in values.yaml. Note: non-string `false`/`0` will also be dropped, so boolean and numeric env values must be quoted as strings (e.g. `"false"`, `"0"`).

## 4.4.4

### Fix

- Fixing basic-auth secret change

## 4.4.3

### Fix

- Fixing user-ops and stats secrets creation

## 4.4.2

### Fix

- Fixing batch prometheus alert

## 4.4.1

### Fix

- Fixing env and envFromSecret default type

## 4.4.0

### Feature

- Add Basic Authentication support for frontend ingress. Supports two modes: referencing an existing Secret (`existingSecret`) or generating one from username/password in values

## 4.3.0

### Feature

- Removing DISABLE_INDEXER=true from api pod. Since 9.3.0 APPLICATION_MODE=api disables indexer and DISABLE_INDEXER no longer needed

### Improvement

- Removing unused DISABLE_WEBAPP env variable

## 4.2.0

### Feature

- Add missing blocks/transactions alerting on explorer

## 4.1.0

### Feature

- Custom labels for blackbox exporter service monitor

## 4.0.3

### Fix

- Using blockscout service name instead of ingress for stats services

## 4.0.2

### Fix

- Making alertname static for prometheus rules

## 4.0.1

### Feature

- Add custom configuration for blackbox exporter service monitor

## 4.0.0

### Breaking Change

- This version introduces breaking change for nftStorage feature and it requires blockscout backend version 9.2.0 and above to be used with. If you are using any previous version and NFT storage, do not update helm chart to 4.x

### Feature

- Add distributed elixir runtime support

## 3.5.0

### Feature

- Add support for commonLabels to apply custom labels to all resources

## 3.4.2

### Fix

- Making NEXT_PUBLIC_NETWORK_SHORT_NAME optional

## 3.4.1

### Fix

- Set APPLICATION_MODE to indexer for migration job

## 3.4.0

### Feature

- Adding user-ops-indexer url to frontend env(feature works with frontend 2.3.0 and above)

### Fix

- Set STATS__BLOCKSCOUT_API_URL only if ingress exists

## 3.3.0

### Feature

- Redirect ingress now supports multiple domains (this is breaking change, if config.redirect is used)

## 3.2.3

### Feature

- Add ability to set deployment annotations

## 3.2.2

### Fix

- Adding missing stats pod annotations

## 3.2.1

### Fix

- Fixing nft resizer worker concurrency value in deployment

## 3.2.0

### Feature

- Adding parameter for nft resizer worker concurrency

## 3.1.0

### Feature

- Add ability to set base path for stats component

## 3.0.0

### Feature

- Change default docker registry for backend image from DockerHub to GH ContainerRegistry. Works only for 8.0.0 blockscout version, if you are using any previous version, do not update helm chart to 3.x
- API-only image removal, now configuration of API-only mode can be made in runtime with DISABLE_INDEXER=true
- Add prometheus rules for missing batch alerts

## 2.2.0

### Feature

- Shared certificate for frontend and backend if they run on same domain
- Adding possibility to redirect to frontend domain from any other domain (Helpfull when moving from one domain to another)

## 2.1.1

### Fix

- Adding imagePullSecret to backend migration job

## 2.1.0

### Feature

- Pointing sitemap.xml to frontend instance as it now served by frontend since 1.38.0

## 2.0.3

### Fix

- Fixing sitemap.xml ingress pathType to pass NGINX validation

## 2.0.2

### Fix

- IPFS Gateway configuration for NFT resizer

## 2.0.1

### Fix

- Fix Monitoring when separateApi is enabled

## 2.0.0

### Major Update

- Updated app version to 7.0.0
- Changed API healthcheck path (breaking change)
- Update supported Postgresql versions

## 1.11.1

### Feature

- Health path for blackbox exporter as parameter

## 1.11.0

### Feature

- Pinned stats version to 2.4 and made `STATS__BLOCKSCOUT_API_URL` env mandatory

## 1.10.0

### Feature

- ServiceMonitor for blackbox probing blockscout backend

## 1.9.2

### Fix

- Adding ONE missing variable (BLOCKSCOUT_HOST) to indexer pod when running separate from API.

## 1.9.1

### Fix

- Adding missing variables to indexer pod when running separate from API.

## 1.9.0

### Feature

- Adding support for NFT storage
- Adding security context for migration jobs

## 1.8.0

### Feature

- Custom volume mount for blockscout backend deployment

## 1.7.1

### Fix

- Service selector labels now support fullnameOverride variable instead of Release.Name

## 1.7.0

### Feature

- Whitelist for metrics paths to avoid public access in secure environment

## 1.6.11

### Fix

- Stats: Rewrite check for conditional env, allow 'main', and 'latest' tags.

## 1.6.10

### Feature

- Support new stats (2.2.0) with required env

## 1.6.9

### Fix

- Enable stats probes by default

## 1.6.8

### Fix

- Rollback to 1.6.6 as pre-install hook deletes secret because of bug in helm

## 1.6.7

### Fix

- Adding hook annotations for blockscout secret to be created with migration job on new installation

## 1.6.6

### Fix

- Replace MODE with APPLICATION_MODE variable.

## 1.6.5

### Fix

- Fixing setting MODE env variable for indexer application.

## 1.6.4

### Feature

- Adding MODE env variable for backend to distinguish API/indexer applications.

## 1.6.3

### Feature

- Adding extraEnv for user-ops indexer and stats services deployments

### Fixes

- Fixed a typo in stats and user-ops indexer, where ```replicaCount``` was named ```replicasCount``` and was thus marked as undefined.

## 1.6.2

### Features

- Adding services (name service, user-ops) configuration to .config section

## 1.6.1

### Features

- Expose new backend ingress path - public metrics

## 1.6.0

### Features

- Adding possibility to run separate api and indexer deployment. More information on this can be found [here](https://docs.blockscout.com/for-developers/information-and-settings/separate-indexer-web-app-and-api). The minimum required backend version is 6.6.0

## 1.5.1

### Fixes

- Do not refer to `envFromSecret` when not defined for backend/frontend

## 1.5.0

### Feature

- Add PodMonitor for frontend

## 1.4.4

### Feature

- Add `extraEnv` and `envFrom` for backend/frontend to refer to an existing Secret/ConfigMap
- Create Secrets for backend/frontend only when data is specified

## 1.4.3

### Fixes

- Making stats configmap name unique

## 1.4.2

### Fixes

- Fixing stats url condition in frontend deployment

## 1.4.1

### Fixes

- Fixing stats volume attachment

## 1.4.0

### Feature

- Adding user-ops-indexer service

## 1.3.4

### Fixes

- Fixed custom TLS secret name reference for frontend and stats ingresses

## 1.3.3

### Feature

- Custom secret name for ingress TLS

## 1.3.2

### Fixes

- Dual token condition for gnosis chain

## 1.3.1

### Feature

- Adding dualToken parameter for networks like Gnosis Chain

## 1.3.0

### Feature

- Update blockscout app to 5.3.0
- Decrease blockscout frontend initialDelaySeconds to 30

## 1.2.0

### Feature

- Stats currency symbol now is passed from ```config.network.currency.symbol``` (Stats version 1.4.1 and above required)

## 1.1.4

### Fixes

- Adjust default frontend resource
- Increase default servicemonitor timeout

## 1.1.3

### Fixes

- Fixing path for auth

## 1.1.2

### Fixes

- Fixing path to /sitemap.xml

## 1.1.1

### Fixes

- Fixing path to /socket

## 1.1.0

### Features

- Updating ingress paths for frontend and backend (this change requires at least v1.9.0 of frontend and 5.2.2 for backend)

## 1.0.4

### Features

- Added README, CHANGELOG

### Fixes

- Fixed fixing prometheus serviceMonitor always on [issue](https://github.com/blockscout/helm-charts/issues/1)
