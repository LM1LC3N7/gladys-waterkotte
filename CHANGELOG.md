# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Cover: the official logo of Waterkotte (with its trademark notice)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-28

### Changed

- Hot water ceiling raised to 65 °C (default 65 °C), device limits still apply.

## [0.1.1] - 2026-10-27

### Added

- First version: Waterkotte heat pumps (EcoTouch, and EasyCon read only)
  through their local web interface: temperatures, compressor, hot water,
  alarm, electric power, heat output, COP.
- Heating and hot water "Off", always allowed, read back, kept and written
  again when not confirmed.
- Optional commands (off by default): heating and hot water Auto or Manual,
  hot water setpoint from 28 °C to a ceiling of 55 °C by default (60 °C at
  most).
- One session kept with the controller, "too many users" handled as a pause,
  refused credentials never retried by themselves.

[Unreleased]: https://github.com/LM1LC3N7/gladys-waterkotte/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-waterkotte/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-waterkotte/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-waterkotte/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-waterkotte/releases/tag/v0.1.1
