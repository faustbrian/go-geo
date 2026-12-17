# Changelog

All notable changes are documented here. The project follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and uses semantic
versioning.

## Unreleased

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard
  tools pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy,
  govulncheck, gosec, gitleaks and apidiff. The repository no longer
  depends on go-library-tools; `.golib.yaml`, `modules.json`,
  `packages.json`, the Makefiles, the cspell setup, the API text
  baselines, the selected-assurance workflow, `scripts/check-api.sh` and
  the `.verification` evidence are removed.
- Clarify source ownership, planar topology, bearing detection, codec resource
  limits and SQL CRS checks without changing runtime behavior. Reconcile current
  GEO-GEOJSON-DEC-002, GEO-OGC-DEC-002 and GEO-EPSG-DEC-001 descriptions with
  their implemented allocation and CRS boundaries; preserve prior history.

## 1.1.7 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## 1.1.6 - 2026-10-14

### Fixed

- Restore exact geographic coincidence at poles and the dateline for both inverse
  models without changing stored-coordinate equality or collapsing nearby paths.
- Require one complete string or number Feature ID and propagate geometry encode
  failures instead of publishing null; genuinely absent geometry remains null.
- Restore exact WGS84 SRID/name admission for geography SQL fragments under
  GEO-EPSG-DEC-001. Metadata does not authenticate a physical datum or transform
  coordinates; callers using SRID 4326 with other labels must attach truthful
  WGS84 metadata before calling GeographyDWithin.
- GEO-EPSG-DEC-001 sha256:295ccedff298d882a03e0e6aed3048695e74ff842688a3c2131507b1d460c0fe

### Source accountability

Prepared from the eight non-merge commits after public v1.1.5 source
`3795753bd795452aa24e3315f8d8536986dac1c4` through
`add56d02528f4e2ee0934effc4118e922db990a4`. The restoration is delivered
separately after that frozen range. Existing Unreleased notes are preserved.

- `110176b552e4d74310da6837206de94f2334a40c` — ci: adopt bounded published verification
- `cbe08ba55717d77c91c59836776a045e0183a627` — ci: add bounded selected assurance
- `f3a9fa82ea12f4e38523a185a7dee39887efa1ea` — docs: standardize repository development policy
- `2eae7d3bd59b41f6dcf0257681cebf96e02d1fb4` — chore: cover non-Go dependency updates
- `5bb065b1082ac76496db6ab8adc0abdf4c4cabae` — chore: adopt supply-chain tooling v2.3.0
- `9475075df5dbdf594415e391c579f3934deb91d6` — docs: document geometry and codec contracts
- `7a35065dd438f4ec64dbc5514d558193d3da5a37` — chore: enforce source documentation contracts
- `add56d02528f4e2ee0934effc4118e922db990a4` — docs: improve package adoption navigation

## 1.1.5 - 2026-10-08

### Changed

- Refresh the immutable shared CI workflow reference while retaining its
  existing workflow content, verifier selection, and gate policy.

## 1.1.4 - 2026-10-07

### Security

- Upgrade the indirect `golang.org/x/text` dependency to v0.41.0,
  fixing GO-2026-6629 in the pgx dependency graph.
- Reject go-geom SRIDs outside the signed 32-bit CRS domain before
  upstream encoding can change their identity. Both canonical and legacy
  adapters preserve valid positive SRIDs and existing validation order.
- Reject negative WKB resource limits before count-driven parsing and
  unrepresentable WKB/EWKB counts before narrowing to their wire fields.

## 1.1.3 - 2026-10-05

### Changed

- Update the go-geom adapter dependency to v1.7.0 and the PostGIS PGX
  dependency to v5.11.0 without changing owned geometry, wire, or scan contracts.

## 1.1.2 - 2026-09-30

### Changed

- Raise the minimum supported and tested Go toolchain to 1.27.0.

### Fixed

- Reject oversized binary and hexadecimal PostGIS values before copying or
  decoding them, so scanner and pgx codec paths honor `MaxEncodedBytes`.
- Reject oversized GeoJSON and root geometry collections before processing
  their children or allocating the owned collection.
- Keep GeoJSON property names and unsupported GeoJSON/WKT type names out of
  rendered error messages while retaining stable error categories.

### Security

- Fix resource-limit ordering and caller-controlled diagnostic text in spatial
  paths present in v1.0.0 through v1.1.1. Upgrade to v1.1.2 or later and
  set limits and database deadlines appropriate to each request path.

## 1.1.0 - 2026-09-09

### Added

- Add `adapters/geom` (package `geogeom`) as the canonical two-function
  go-geom conversion boundary while retaining `adapter/gogeom` as a deprecated
  compatibility facade.

### Fixed

- Convert bounded XY `GeometryCollection` values without the v1.0.0
  `FlatCoords` panic. Nil children, cycles, depth above 32, and cumulative
  geometry limit violations now return typed errors before recursive upstream
  work. Cumulative point limits are checked after bounded layout and SRID
  validation but before marshal. Structural failures precede layout and SRID
  errors on multi-fault collections.

- Reject excessive polygon rings, multi-geometry members, and malformed flat
  coordinate offsets before upstream marshaling can allocate or panic.

### Migration

- Replace `github.com/faustbrian/go-geo/adapter/gogeom` with
  `github.com/faustbrian/go-geo/adapters/geom`. Existing qualifiers can remain
  `gogeom` through an import alias; new code should use `geogeom`. The legacy
  facade will not be removed before v2.0.0.

### Changed

- Adopt the checksum-verified `go-library-tools` v1.6.2 CLI and immutable
  reusable workflow, including reliable zero-mutant and specification gates,
  without changing the geospatial API or runtime behavior.

- Refresh the EPSG:4326 and release-history authority-body pins after reviewing
  mutable page presentation changes and confirming the v13.102 WKT definition
  and release status are unchanged.

- Replace the dynamically rendered OGC SFA catalogue monitor with its stable
  official API representation after confirming SFA 1.2.1 / OGC 06-103r4
  remains the current normative source.

- Adopt the checksum-verified `go-library-tools` v1.2.0 CLI and immutable
  shared workflow so local and hosted gates enforce specification governance
  while retaining package-owned source and evidence.
- Adopt the checksum-verified `go-library-tools` v1.3.0 CLI, schema-v2 cohesion
  metadata, and repository-local cohesion gate while retaining package-owned
  source and evidence.

### Documentation

- Link ecosystem and Domain utilities family guidance to the immutable v1.4.0
  documentation release.

- Replace archived monorepo and dated hardening terminology with package-owned
  documentation and numerical verification guidance.
- Publish the standards decision register, pinned authority monitoring,
  conformance bindings, maintained-peer evidence, and specification-aware
  change control. The current decision digests are recorded below.
- Link the module to the immutable v1.3.0 Golib ecosystem guidance and correct
  the documented minimum Go version to 1.26.6.

### Specification Decisions

<!-- Canonical digests are maintained with specification/decision-history.json. -->

- GEO-GEOJSON-DEC-001 sha256:5a7226c4cc2b27171488e0679ce794a0a7f755db4c21867f9be83ecd9404e0cf
- GEO-GEOJSON-DEC-002 sha256:cef5811efc3ebad7e9ca79ecfed36ca10073e002196c8c42c61687985bb61267
- GEO-OGC-DEC-001 sha256:04b721e5e1b367f53c5ca93b28b0c4e853943d435996acb027af1dc32825eee0
- GEO-OGC-DEC-002 sha256:6964003803fd82e62b195afed7beae6bf0b73a89fb3720f7c1b8f223f57406ea
- GEO-POSTGIS-DEC-001 sha256:b9f01928227d261d98696daf88dcd8f1b8a869134a4bed1163b9289cf6e40f18
- GEO-POSTGIS-DEC-002 sha256:5170a4305ec67948e5faeebf7690e98d935544ed97afa910fea8ef4f231ba3eb
- GEO-EPSG-DEC-001 sha256:3e420bc9960d2f42169f0bfda8ec50fd3bb752ae0be8d52c7760cd260b32b373
- GEO-GEOHASH-DEC-001 sha256:0e13343cad9cf9d001adc08f486dfb94bbdc311b2bdfad8936b97a68f27d67cc

[Decision register](docs/specification-decisions.md)

## 1.0.0 - 2026-08-25

### Changed

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Correct stale package, standalone, and authoritative-source links in public
  documentation.

### Documentation

- Link the package README to package-owned documentation.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-geo` identity while preserving its documented API and behavior.
- Execute API compatibility tooling against the isolated module graph so owned
  dependency source changes cannot conflict with release checksums.
- Require Go 1.25.12 or newer so consumers receive the standard library
  security fixes covered by the vulnerability gate.
- Use the repository-pinned current `apidiff` revision for the canonical API
  compatibility gate.

### Added

- Validated immutable scalar values, explicit CRS metadata, antimeridian-safe
  bounds, complete 2D geometry, and typed errors.
- Named mean-earth spherical and WGS84 ellipsoidal geodesy, bearings,
  destinations, envelopes, measurements, and in-memory nearest ranking.
- Bounded GeoJSON/Feature, WKT/EWKT, and WKB/EWKB codecs.
- Geohash indexing helpers, geom conversion, pgx/PostGIS codecs, and safe
  spatial SQL fragments.
- Authoritative, property, differential, hostile-input, fuzz, race, allocation,
  benchmark, and live PostGIS verification with exact statement coverage.
- Adoption, mathematical, interoperability, security, performance, migration,
  troubleshooting, contribution, compatibility, and release documentation.
- MIT licensing for open-source use, modification, and distribution.
- CI execution of every runnable example, not only package compilation.
- Reproducible API compatibility checks with a pinned `apidiff` release.
- A checked-in codec/PostGIS interoperability corpus, durable fuzz corpora,
  expanded GeographicLib edge vectors, allocation regression budgets, and a
  published numerical/dependency hardening matrix.
- A checked-in pre-release API baseline so compatibility checks remain
  substantive before the first release.

### Fixed

- Enforce exact geometry, codec, identifier, depth, size, and placeholder
  boundaries, including bounded WKT/WKB iteration for hostile input.
- Exact ellipsoidal antipodes and opposite poles now report undefined bearings
  instead of presenting one non-unique azimuth as meaningful.
- Bound and check pgx example connection shutdown, and keep equivalent GeoJSON
  and PostGIS validation paths clean under strict static analysis.
- Upgrade `golang.org/x/text` to the latest fixed release to remove
  `GO-2026-5970` from the pgx dependency path.
