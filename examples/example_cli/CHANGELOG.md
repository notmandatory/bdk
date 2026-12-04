# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0](https://github.com/notmandatory/bdk/releases/tag/example_cli-0.2.0) - 2026-12-03

### Added

- *(chain)* [**breaking**] Clean up ergonomics of `IndexedTxGraph`
- *(chain)* `KeychainTxOutIndex`: Make spk cache optional
- *(chain)* [**breaking**] Persist spks derived from `KeychainTxOutIndex`
- *(chain)* [**breaking**] Add ability to modify canonicalization algorithm

### Fixed

- *(example_cli)* clippy warnings

### Other

- Make clippy happy
- apply fmt
- rename example-crates directory to examples
