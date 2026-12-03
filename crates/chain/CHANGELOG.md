# Changelog

All notable changes to this project can be found here and in each release's git tag and can be viewed with `git tag -ln100 "v*"`. See also [DEVELOPMENT_CYCLE.md](../../DEVELOPMENT_CYCLE.md) for more details.

This file is updated automatically by [release-plz](https://release-plz.dev) from [Conventional Commits](https://www.conventionalcommits.org/). Do not edit it manually.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.24.0](https://github.com/notmandatory/bdk/compare/chain-0.23.2...chain-0.24.0) - 2026-12-03

### Added

- *(chain)* derive Copy and implement AddAssign, Sum for Balance
- *(chain)* [**breaking**] classify timelocked outputs as `Immature`
- *(chain)* [**breaking**] derive balance trust from output ancestry
- *(chain)* add ChainPosition::confirmations_lower_bound
- *(chain)* classify outpoints by chain-level spend eligibility
- *(chain)* add TxNode::is_evicted
- *(core,chain)* introduce `CanonicalizationTask` and `ChainQuery`
- *(chain,electrum)* Make clippy happy
- *(chain)* [**breaking**] Add `ApplyBlockError` for `prev_blockhash` validation
- *(chain)* [**breaking**] Relax the generic parameter for `LocalChain<D>`
- *(chain)* add spent_txouts and created_txouts methods to SPK and keychain indexes
- *(chain)* add input/output indices to sent_and_received_txouts
- *(chain)* add sent_and_received_txouts method to SPK and keychain indexes
- *(chain)* [**breaking**] Remove `CanonicalTx`
- *(chain)* Add min_confirmations parameter to CanonicalView::balance
- *(chain)* [**breaking**] Introduce `CanonicalView` and migrate API
- *(chain)* [**breaking**] Add `last_evicted` field to `TxNode`

### Fixed

- *(chain)* reject an occupied index in insert_spk
- *(chain)* [**breaking**] report `prev_blockhash` mismatches from `insert_block`
- *(chain)* [**breaking**] reject changesets that alter the genesis block
- *(chain)* don't panic on overlapping descriptors in release
- *(chain)* skip coinbase txs with a `last_seen` in canonicalization
- *(chain,core)* prevent serde from implicitly leaking std into no_std environments
- *(chain)* fix integer overflow in lookahead_to_target
- *(chain)* fix off-by-one in replenish_inner_index stop bound
- *(chain)* clamp derivation index before apply_changeset
- *(chain)* let the indexer decide how far to rescan
- *(chain)* skip evicted leftover transactions
- *(chain)* position resolution for assumed txs
- full_scan covers revealed range before applying stop_gap
- *(chain)* prevent integer overflow in `SpkIterator::new_with_range`
- *(chain)* [**breaking**] make genesis immutable in `merge_chains`
- *(chain)* `merge_chains` now takes account of `prev_blockhash`es
- *(docs)* in keychain_txout.rs and spk_client.rs
- *(chain)* forward `confirmation_height_upper_bound` in `Anchor` impl for `&A`
- *(chain)* [**breaking**] remove Debug usage and implement Display for CalculateFeeError
- *(chain)* [**breaking**] remove Debug usage and implement Display for InsertDescriptorError
- *(chain)* correct unconfirmed `ChainPosition` `last_seen` tiebreaker
- *(chain)* correct ChainPosition ordering for wallet transaction display
- *(clippy)* use `is_none_or` instead of `map_or`

### Other

- update release process for release-plz
- *(chain)* use confirmations_lower_bound
- Merge bitcoindevkit/bdk#2012: Add functions to test persistence
- Merge bitcoindevkit/bdk#2367: feat(chain): derive Copy and implement AddAssign, Sum for Balance
- Merge bitcoindevkit/bdk#2411: test(chain): simplify `test_classify_locked_descriptor_timelocks`
- Merge bitcoindevkit/bdk#2380: fix(chain)!: reject changesets that alter the genesis block
- *(chain)* simplify the locked descriptor timelocks test
- Merge bitcoindevkit/bdk#2321: feat(chain)!: classify timelocked outputs as `Immature`
- *(chain)* cover timelocked outputs classified as `Immature`
- *(chain)* test rusqlite persistence with `assert_persist_changesets`
- *(chain)* reuse indexer helper in apply_changeset clamp test
- Merge bitcoindevkit/bdk#2377: fix(chain): don't panic on overlapping descriptors in release
- *(chain)* cover `Display` for `ApplyChangeSetError` and `InsertBlockError`
- Merge bitcoindevkit/bdk#2376: docs(chain): document that `apply_block` trusts the given block
- Merge bitcoindevkit/bdk#2265: fix(chain): sanitize and bound-check derivation indices near BIP32_MAX_INDEX
- Merge bitcoindevkit/bdk#2372: fix(chain): skip coinbase txs with a `last_seen` in canonicalization
- *(chain)* [**breaking**] remove `Anchor::confirmation_height`
- *(chain)* document that `apply_block` trusts the given block
- *(chain)* note false-pending in CanonicalView::balance
- *(chain)* [**breaking**] rename Anchor::confirmation_height_upper_bound
- *(chain)* state that an anchor names the confirming block
- Merge bitcoindevkit/bdk#2246: feat(chain)!: taint-aware `CanonicalView::balance`
- *(chain)* benchmark classify_outpoints across canonical topologies
- *(chain)* cover taint propagation and eligibility classification
- Merge bitcoindevkit/bdk#2262: fix(chain): let the indexer decide how far to rescan
- *(chain,example)* [**breaking**] remove `ChainOracle`, update docs
- *(chain)* [**breaking**] split `canonical_view` into `canonical`,`canonical_view_task`
- *(chain)* [**breaking**] split canonicalization into two tasks with generic `Canonical<A, P>`
- *(chain)* [**breaking**] remove `CanonicalIter` APIs
- *(workspace)* use new `LocalChain::canonical_view` API
- *(deps)* [**breaking**] bump `electrsd` to v0.38.0
- Merge bitcoindevkit/bdk#2182: fix: full_scan covers revealed range before applying stop_gap
- address review feedback on `prev_blockhash` validation
- *(core)* Add module-level docs for `checkpoint_entry`
- *(chain)* Test `apply_update` with a single `CheckPoint<Header>`
- *(chain)* make `TestLocalChain` generic and add `prev_blockhash` test
- Merge bitcoindevkit/bdk#2135: docs: Document TxUpdate temporal context requirements (supports Wizardsardine audit recommendation)
- document TxUpdate temporal context requirements
- use `core::error::Error`
- Merge bitcoindevkit/bdk#2081: Add spent/created_txouts to SPK and Keychain TxOut indexes
- Merge bitcoindevkit/bdk#2083: fix: no `Debug` on `Display` implementations
- *(bdk_chain)* [**breaking**] bump `miniscript` to `13.0.0`
- *(bdk_chain)* update to new `bdk_testenv` APIs
- *(deps)* bump `criterion` to `0.7`
- *(msrv)* bump MSRV to `1.85.0`
- *(chain)* replace `ScriptBuf` with `AsRef<Script>` in SPK index methods
- *(chain)* [**breaking**] Change trust_predicate to accept FullTxOut
- *(chain)* Tighten `CanonicalView` documentation
- *(chain)* [**breaking**] Rename `CanonicalViewTx` to `CanonicalTx`
- *(chain)* Improve CanonicalView documentation
- *(chain)* Add comprehensive tests for min_confirmations parameter
- Merge bitcoindevkit/bdk#2028: Add `last_evicted` field to `TxNode`
- *(chain)* Add test for inserting `Header` into `LocalChain`
- [**breaking**] make `CheckPoint`, `LocalChain`, and `SpkClient` take a generic

## [chain-0.23.2]

### Added

- Added a doctest illustrating how to filter confirmed balance results by simulating a minimum confirmation threshold via `chain_tip` height. #2007

### Fixed

- Behavior of `IndexedTxGraph` methods (`apply_block_relevant`, `batch_insert_relevant` and `batch_insert_relevant_unconfirmed`) to also consider conflicts of spk-relevant transactions as relevant. #2008

## [chain-0.23.1]

### Added

- Add new tests covering excluded bounds and the `SpkTxOutIndex::outputs_in_range` #1897
- Add new `reindex_tx_graph` benchmark, and unit test to cover `spk_cache` behavior #1968
- Add new `TxGraph::get_last_evicted` method #1977

### Changed

- Improve API docs, fixed parameter names to match the function or struct definition, and correct some spelling mistakes. #1968
- `KeychainTxOutIndex::apply_changeset` restores spk_cache before last revealed #1993
- deps: bump bdk_core to 0.6.1

### Fixed
- During canonicalization, exclude coinbase transactions when considering txs that are anchored in stale blocks #1976

## [chain-0.23.0]

### Added

- feat!(chain): implement `first_seen` tracking #1950
- fix(chain): persist `first_seen` #1966
- Persist spks derived from KeychainTxOutIndex #1963

### Changed

- fix(docs): `merge_chains` outdated documentation #1806
- chore: create and apply rustfmt.toml #1946
- chore: Update rust-version to 1.86.0 #1955
- bump bdk_core to 0.6.0

## [chain-0.22.0]

### Added

- Introduce evicted-at/last-evicted timestamps #1839
- Add method for constructing TxGraph from a ChangeSet #1930
- docs: Architectural Decision Records #1592
- Introduce canonicalization parameters #1808
- Add conversion impls for CanonicalTx to Txid/Arc<Transaction>.
- Add ChainPosition::is_unconfirmed method.

### Changed

- Make full-scan/sync flow easier to reason about. #1838
- Change `TxGraph` to track `last_evicted` timestamps. This is when a transaction is last marked as missing from the mempool.
- The canonicalization algorithm now disregards transactions with a `last_evicted` timestamp greater than or equal to it's `last_seen` timestamp, except when a canonical descendant exists due to rules of transitivity. #1839
- deps: bump miniscript to 12.3.1 #1924

### Fixed

- Fix canonicalization mess-up when transactions that conflict with itself are inserted. #1917

### Removed

- Remove `apply_update_at` as we no longer need to apply with a timestamp after-the-fact.

## [chain-0.21.1]

### Changed

- Minor updates to fix new rustc 1.83.0 clippy warnings #1776

[chain-0.21.1]: https://github.com/bitcoindevkit/bdk/releases/tag/chain-0.21.1
[chain-0.22.0]: https://github.com/bitcoindevkit/bdk/releases/tag/chain-0.22.0
[chain-0.23.0]: https://github.com/bitcoindevkit/bdk/releases/tag/chain-0.23.0
[chain-0.23.1]: https://github.com/bitcoindevkit/bdk/releases/tag/chain-0.23.1
[chain-0.23.2]: https://github.com/bitcoindevkit/bdk/releases/tag/chain-0.23.2