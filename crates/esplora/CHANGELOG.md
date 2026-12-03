# Changelog

All notable changes to this project can be found here and in each release's git tag and can be viewed with `git tag -ln100 "v*"`. See also [DEVELOPMENT_CYCLE.md](../../DEVELOPMENT_CYCLE.md) for more details.

This file is updated automatically by [release-plz](https://release-plz.dev) from [Conventional Commits](https://www.conventionalcommits.org/). Do not edit it manually.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.23.0](https://github.com/notmandatory/bdk/compare/esplora-0.22.1...esplora-0.23.0) - 2026-12-03

### Added

- *(core)* split SyncRequest consuming and read-only iterators
- *(chain)* [**breaking**] Introduce `CanonicalView` and migrate API

### Fixed

- *(esplora)* treat parallel_requests of 0 as 1
- *(esplora)* stop paging when the server does not advance the cursor
- full_scan covers revealed range before applying stop_gap
- *(esplora)* deduplicate missing txids in fetch_txs_with_outpoints
- *(esplora)* Bump `esplora-client` to `0.12.3`
- remove panic from stop gap scan loop

### Other

- update release process for release-plz
- Merge bitcoindevkit/bdk#2350: docs(esplora): explain prevout trust assumptions
- *(esplora)* explain prevout trust assumptions
- *(workspace)* use new `LocalChain::canonical_view` API
- Remove example_cli
- *(deps)* [**breaking**] bump `electrsd` to v0.38.0
- *(esplora)* allow(dead_code) at file level in common
- *(bdk_esplora,bdk_electrum)* update to new `bdk_testenv` APIs
- *(example_cli,esplora)* Fix no-std compilation
- *(msrv)* bump MSRV to `1.85.0`
- [**breaking**] make `CheckPoint`, `LocalChain`, and `SpkClient` take a generic

## [esplora-0.22.1]

### Added
- Introduce usage of `cfg_attr(coverage_nightly)` in order to not consider tests under coverage. #1986

### Changed
- deps: bump `esplora-client` to 0.12.1
- deps: bump `bdk_core` to 0.6.1

### Fixed
- Esplora `chain_update` returns early with `esplora_client::Error::HeaderHashNotFound` if no point of agreement is found in the local checkpoint #1971

## [esplora-0.22.0]

### Changed

- bump bdk_core to 0.6.0

## [esplora-0.21.0]

### Changed

- Make full-scan/sync flow easier to reason about. #1838
- Change `bdk_esplora` to understand `SpkWithExpectedTxids`. #1839
- deps: bump `esplora-client` to 0.12.0
- deps: bump `bdk_core` to 0.5.0
- deps: remove optional dependency on `miniscript`

## [esplora-0.20.1]

### Changed

- Minor updates to fix new rustc 1.83.0 clippy warnings #1776

[esplora-0.20.1]: https://github.com/bitcoindevkit/bdk/releases/tag/esplora-0.20.1
[esplora-0.21.0]: https://github.com/bitcoindevkit/bdk/releases/tag/esplora-0.21.0
[esplora-0.22.0]: https://github.com/bitcoindevkit/bdk/releases/tag/esplora-0.22.0
[esplora-0.22.1]: https://github.com/bitcoindevkit/bdk/releases/tag/esplora-0.22.1
