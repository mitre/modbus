# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.2] - 2026-12-13

### Changed

- Write Multiple Registers tagged as Modify Parameter (T0836)

## [1.6.1] - 2026-11-14

### Fixed

- Device scan parser, which never matched the scan output, so the scan collected no facts

## [1.6.0] - 2026-11-11

### Added

- Optional start address for the device scan command

### Changed

- Payloads rebuilt with the device scan change
- README links to the MITRE simulators

### Fixed

- macOS payload build, which was failing on a retired runner

## [1.5.0] - 2025-12-09

### Added

- "Modbus - Device Scan" ability
- Parser to collect facts from device scan

## [1.4.0] - 2025-12-02

### Added

- "Modbus - Read Device Information" ability
- Github Action to build payloads

## [1.3.0] - 2025-08-05

### Added

- Darwin (macOS) payload binary
- Darwin executors to all abilities

## [1.2.0] - 2025-06-19

### Added

- This CHANGELOG.
- Makefile providing targets to build payloads.

### Changed

- Updated fact names to be consistent with other Caldera for OT plugins (#1).
- Bumped `pymodbus` dependency to version 3.9.2.
- Changed Modbus read output for easier parsing.
- Changed ability ATT&CK mappings.
- Updated documentation to reflect all changes.
- Simplified `src/` directory layout.

## [1.1.0] - 2024-09-18

### Added

- Caldera v5 (Magma) GUI.

## [1.0.0] - 2023-07-17

### Added

- Initial stable version of the Modbus plugin, part of 
  [MITRE Caldera™ for OT](https://github.com/mitre/caldera-ot). Provides 10
  unique Caldera adversary emulation abilities specific to the Modbus protocol.

[unreleased]: https://github.com/mitre/modbus/compare/v1.6.2...HEAD
[1.6.2]: https://github.com/mitre/modbus/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/mitre/modbus/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/mitre/modbus/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/mitre/modbus/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/mitre/modbus/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/mitre/modbus/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/mitre/modbus/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/mitre/modbus/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/mitre/modbus/releases/tag/v1.0.0
