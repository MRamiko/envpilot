# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-29

### Fixed

- `.env` keys named `__proto__` / `constructor` are now stored as data
  (null-prototype map) instead of being swallowed by the prototype setter,
  and missing-key lookups in usage/parity checks no longer read inherited
  `Object.prototype` members as present.
- Dual ESM/CJS types in the `exports` map, `sideEffects: false`, and richer
  npm keywords.

### Added

- CircleCI usage example in the repo docs (not shipped in the npm tarball).

## [1.0.0] - 2026-12-24

- Initial release.
