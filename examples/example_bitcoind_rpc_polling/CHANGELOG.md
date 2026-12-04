# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0](https://github.com/notmandatory/bdk/releases/tag/example_bitcoind_rpc_polling-0.1.0) - 2026-12-03

### Added

- *(chain)* introduce new `list_ordered_canonical_txs`
- *(bitcoind_rpc)* [**breaking**] Reduce friction of `Emitter` API.
- *(graph)* add convenience function for inserting relevant `evicted_at`s
- *(chain)* [**breaking**] Add ability to modify canonicalization algorithm

### Fixed

- *(bitcoind_rpc)* [**breaking**] Simplify emitter

### Other

- *(rpc)* [**breaking**] update `mempool` interface and test code
- rename example-crates directory to examples
