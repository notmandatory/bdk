# Changelog

All notable changes to this project can be found here and in each release's git tag and can be viewed with `git tag -ln100 "v*"`. See also [DEVELOPMENT_CYCLE.md](../../DEVELOPMENT_CYCLE.md) for more details.

This file is updated automatically by [release-plz](https://release-plz.dev) from [Conventional Commits](https://www.conventionalcommits.org/). Do not edit it manually.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.24.0](https://github.com/notmandatory/bdk/compare/electrum-0.23.2...electrum-0.24.0) - 2026-12-03

### Added

- *(core)* split SyncRequest consuming and read-only iterators
- *(chain)* [**breaking**] classify timelocked outputs as `Immature`
- *(chain)* [**breaking**] derive balance trust from output ancestry
- *(chain,electrum)* Make clippy happy
- *(chain)* Add min_confirmations parameter to CanonicalView::balance
- *(chain)* [**breaking**] Introduce `CanonicalView` and migrate API

### Fixed

- *(electrum)* treat batch_size of 0 as 1
- *(electrum)* return error when tip height overflows u32
- *(electrum)* check batch response lengths before pairing
- *(electrum)* propagate transport errors when syncing outpoints
- *(electrum)* refresh header cache with headers fetched for the chain update
- *(electrum)* do not pick unindexed outputs for history lookup
- full_scan covers revealed range before applying stop_gap
- *(electrum)* verify txid of server-returned transactions
- *(clippy)* use `is_none_or` instead of `map_or`
- *(ci,test)* update `chained_mempool_txs` to use 6 secs timeout
- *(electrum)* clippy warnings

### Other

- update release process for release-plz
- Merge bitcoindevkit/bdk#2321: feat(chain)!: classify timelocked outputs as `Immature`
- Merge bitcoindevkit/bdk#2349: fix(electrum): return error when tip height overflows u32
- Merge bitcoindevkit/bdk#2325: fix(electrum): propagate transport errors when syncing outpoints
- *(testenv)* [**breaking**] make `wait_until_electrum_sees_block` concrete
- Merge bitcoindevkit/bdk#2320: fix(electrum): refresh header cache with headers fetched for the chain update
- *(electrum)* drop stale MSRV section from README
- *(electrum)* cover transport errors when syncing outpoints
- *(electrum)* cover tx re-mined at the same height after a reorg
- Update cont_integration.yml
- *(workspace)* use new `LocalChain::canonical_view` API
- Remove example_cli
- Merge bitcoindevkit/bdk#2195: fix(electrum): do not pick unindexed outputs for history lookup
- *(deps)* [**breaking**] bump `electrsd` to v0.38.0
- Merge bitcoindevkit/bdk#2182: fix: full_scan covers revealed range before applying stop_gap
- *(bdk_esplora,bdk_electrum)* update to new `bdk_testenv` APIs
- *(deps)* bump `criterion` to `0.7`
- *(msrv)* bump MSRV to `1.85.0`
- Merge bitcoindevkit/bdk#2029: `CanonicalView`
- [**breaking**] make `CheckPoint`, `LocalChain`, and `SpkClient` take a generic

## [electrum-0.23.2]

### Added

- Add a new `populate_anchor_cache` method. #2005

### Changed

- Update the `populate_tx_cache` method documentation. #2005

### Fixed

- Update the `batch_fetch_anchors` to no longer uses a potentially stale hash as the anchor. #2011

## [electrum-0.23.1]

### Added
- Introduce usage of `cfg_attr(coverage_nightly)` in order to not consider tests under coverage. #1986

### Changed

- Add transaction anchor cache to prevent redundant network calls. #1957
- Batch Merkle Proof, script history, and header requests. #1957
- Fix `clippy` warnings on electrum-client batch call #1990
- deps: bump bdk_core to 0.6.1
- deps: bump electrum-client to 0.24.0

### Fixed
- Removed all `unwrap()`s and `expect()`s from `bdk_electrum_client.rs` #1981

## [electrum-0.23.0]

### Changed

- bump bdk_core to 0.6.0

## [electrum-0.22.0]

### Fixed

- Fix `bdk_electrum` handling of negative spk-history height. #1837

### Changed

- Make full-scan/sync flow easier to reason about. #1838
- Change `bdk_electrum` to understand `SpkWithExpectedTxids`. #1839
- deps: bump `electrum-client` to 0.23.1
- deps: bump `bdk_core` to 0.5.0

## [electrum-0.21.0]

### Changed

- Bump crate MSRV to 1.75.0 #1803
- deps: bump `electrum-client` to 0.23.0
- add test for checking that fee calculation is correct #1685

## [electrum-0.20.1]

### Changed

- Minor updates to fix new rustc 1.83.0 clippy warnings #1776

[electrum-0.20.1]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.20.1
[electrum-0.21.0]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.21.0
[electrum-0.22.0]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.22.0
[electrum-0.23.0]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.23.0
[electrum-0.23.1]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.23.1
[electrum-0.23.2]: https://github.com/bitcoindevkit/bdk/releases/tag/electrum-0.23.2
