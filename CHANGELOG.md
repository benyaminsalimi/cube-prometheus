# Changelog

The version of this package mirrors the Cube release it is verified against:
`cube-prometheus@X.Y.Z` is tested against `cubejs/cube:vX.Y.Z`. There are no
independent minor or patch releases — a fix that must ship between Cube releases still
needs a Cube version to track, so patch releases use the Cube version plus a build
metadata suffix at most.

## [1.8.52] — 2027-01-02

- Tracks Cube v1.8.52.

## [1.8.50] — 2026-12-30

- Tracks Cube v1.8.50.

## [1.8.49] — 2026-12-29

- Tracks Cube v1.8.49.

## [1.8.48] — 2026-12-27

- Tracks Cube v1.8.48.

## [1.8.47] — 2026-12-24

- Tracks Cube v1.8.47.

## [1.8.46] — 2026-12-22

- Tracks Cube v1.8.46.

## [1.8.45] — 2026-12-19

- Tracks Cube v1.8.45.

## [1.8.44] — 2026-12-17

- Tracks Cube v1.8.44.

## [1.8.42] — 2026-12-15

- Tracks Cube v1.8.42.

## [1.8.40] — 2026-12-13

- Tracks Cube v1.8.40.

## [1.8.39] — 2026-12-11

- Tracks Cube v1.8.39.

## [1.8.38] — 2026-12-09

- Tracks Cube v1.8.38.

## [1.8.37] — 2026-12-03

- Tracks Cube v1.8.37.

## [1.8.36] — 2026-12-02

- Tracks Cube v1.8.36.

## [1.8.35] — 2026-11-28

- Tracks Cube v1.8.35.

## [1.8.34] — 2026-11-24

- Tracks Cube v1.8.34.

## [1.8.32] — 2026-11-22

- Tracks Cube v1.8.32.

## [1.8.31] — 2026-11-21

- Tracks Cube v1.8.31.

## [1.8.30] — 2026-11-20

- Tracks Cube v1.8.30.

## [1.8.28] — 2026-11-19

- Tracks Cube v1.8.28.

## [1.8.27] — 2026-11-17

- Tracks Cube v1.8.27.

## [1.8.26] — 2026-11-15

First published release. Tracks upstream Cube `v1.8.26`
(<https://github.com/cube-js/cube>).

- Prometheus metrics via Cube's public `logger` hook: request rate, latency percentiles,
  errors, in-flight requests, cache outcomes, queue wait, pre-aggregation coverage and
  build time, data source query time, SQL generation time, build info.
- NDJSON log records (pino/bunyan fields) carrying `trace_id` — the same id Cube puts in
  the SQL comment sent to the warehouse.
- Drift detection: `cube_telemetry_unmapped_events_total` plus `tools/contract-check.mjs`,
  which verifies every Cube assumption against the exact release this version claims.
- Contract verified against `cubejs/cube:v1.8.26`; no event changes between 1.8.25 and
  1.8.26.

## [1.8.25] — 2026-11-15

Tagged, never published; superseded by 1.8.26.

- Prometheus metrics from Cube's `CreateOptions.logger` hook: request rate, latency
  percentiles, errors, in-flight requests, cache outcomes, queue wait, pre-aggregation
  coverage and build time, data source query time, SQL generation time, build info.
- NDJSON log records in the pino/bunyan field convention with `trace_id`, matching the id
  Cube puts in the SQL comment sent to the warehouse.
- Drift detection: `cube_telemetry_unmapped_events_total` for event names outside the
  contract, and `tools/contract-check.mjs` to verify every assumption against a Cube
  checkout.
- Verified against `cubejs/cube:v1.8.25` end to end: metrics, logs and warehouse SQL all
  carry the same request id, and every alert/dashboard query runs through Grafana.
