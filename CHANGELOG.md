# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

Releases of the form `0.1.n` do not adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
that is each release may contain incompatible API changes.

Once the API has stabilized this project will adopt semantic versioning, the first release to do so will be `0.2.0`.

## [0.1.19] - 2026-12-01

### Changed

- updated to `vqm` version `0.1.22`.
- moved `MaxSize` trait out of `serde` into `storage`.
- made `vqm` and `nalgebra` features to support vector filters using either `vqm` or `nalgebra`.

## [0.1.18] - 2026-11-21

### Changed

- updated to `vqm` version `0.1.21`.

## [0.1.17] - 2026-11-11

### Changed

- updated to `vqm` version `0.1.20`.
- improved documentation.

## [0.1.16] - 2026-10-28

### Added

- support for vector PtFilters.

### Changed

- updated to `vqm` version `0.1.19`.

## [0.1.15] - 2026-10-23

### Changed

- updated to `vqm` version `0.1.18`.
- improved `README.md`.

## [0.1.14] - 2026-10-01

### Changed

- improved `with` form of constructors.

## [0.1.13] - 2026-10-01

### Added

- support for continuous integration.

### Changed

- split `serde` feature into `serde` and `storage`.
- updated to Rust version 1.89.
- updated to `vqm` version `0.1.17`.

## [0.1.12] - 2026-09-05

### Changed

- updated to `vqm` version `0.1.16`.

## [0.1.11] - 2026-09-01

### Added

- support for `postcard` `MaxSize`.

### Changed

- updated to `vqm` version `0.1.15`.
- updated to `sequential-storage` `8.0.1`.

## [0.1.10] - 2026-08-04

### Changed

- Updated to `vqm` version `0.1.14`.
- Fixed biquad lowpass b0 calculation.

## [0.1.9] - 2026-07-04

### Changed

- Updated to `vqm` version `0.1.13`.
- Tidied test code.

## [0.1.8] - 2026-06-06

### Changed

- Updated to `vqm` version `0.1.11`.
- Improved serialization.

## [0.1.7] - 2026-05-29

### Added

- Examples to readme.

### Changed

- Updated to `vqm` version `0.1.10`.
- Renamed `set_loop_time` to `set_sample_interval`.
- Use sample_interval rather than sample_rate in constructors.

### Removed

- `katex-header.html`.

## [0.1.6] - 2026-05-23

- `set_notch_frequency_weighted_from_sin_cos_assuming_q` to `BiquadFilter`.
- `set_cutoff_frequency_and_reset` to `PtFilter`s.

### Changed

- Updated to `vqm` version `0.1.8`.

### Added

## [0.1.5] - 2026-05-18

### Added

- `.cargo/config.toml`.
- `reset_to_value` function to `SignalFilter`.
- `with_state_and_k` constructor to PtFilters.
- `set_k_safe` function to PtFilters.
- `set_cutoff_frequency_seamless` function for `Pt1Filter` and `Pt2Filter`.
- optional `serde` support for serializing `BiquadFilterCoefficients`.

### Changed

- Updated to `vqm` version `0.1.7`.
- Improved handling of features in `Cargo.toml`.
- Made `k` and `state` PtFilter accessor functions public.
- Used `mul_add` in PtFilter `update` functions for speed and accuracy.
- Changed `BiquadFilter` to use Direct Form II Transposed (DF2T) structure.
- Optimized `BiquadFilter` `update` function.
- Optimized `BiquadFilter` `update_notch` function.

## [0.1.4] - 2026-05-16

### Changed

- Use `vqm` version `0.1.5`
- `new` and other constructors to be `const`.
- Grouped `BiquadFilter` coefficients into a `struct`.
- Improved documentation.

## [0.1.3] - 2026-05-06

### Changed

- Use `vqm` version `0.1.3`

## [0.1.2] - 2026-05-02

### Changed

- Use `vqm` version `0.1.2`

## [0.1.1] - 2026-04-26

### Added

- This changelog.
- `MedianFilter5`.

### Changed

- Improved documentation.

## [0.1.0] - 2023-04-12

Initial release.
