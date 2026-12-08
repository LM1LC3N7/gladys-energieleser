# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-08

### Changed

- Cover: the official logo of energieleser (with its trademark notice)

## [0.1.5] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.4] - 2026-10-29

### Fixed

- The counter guard keeps the value you accepted as a floor: after an
  accepted drop, a reading lower still is held (never counted without
  a new click) and the real value that follows is taken instead of being
  held as a jump; a reading back under an accepted jump is now held too and
  needs a new click.

## [0.1.3] - 2026-10-27

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.2] - 2026-10-25

### Fixed

- Reads never started with a real clock on a fresh install

## [0.1.1] - 2026-10-23

### Added

- First version: an energieleser stromleser read through its local API
  (`/v1/data`) every 10 seconds, one device per reader keyed by its id.
- Net power as the energy-sensor power; the consumption index (1.8.0) as the
  only energy index, published once a minute and checked by a guard (never 0,
  a drop or a jump held until "Accept the held index", kept in `/data`).
- Tariff indexes, injection, import/export/absolute power, power per phase
  and Wi-Fi signal as plain sensors (the injection is never billed).
- Status notes: PIN-locked meter, frozen reading, another reader at the
  address, index held back; other energieleser readers refused by name.
- A reading frozen before a restart is never published as new: the last
  timestamp of the reader and the time it changed are kept in `/data`; a
  reading without timestamp and a 1.8.0 without known unit are told in the
  status.
- Test button that never reads faster than the 10-second pace; pace and
  429/5xx pauses kept across restarts.

[Unreleased]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-energieleser/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-energieleser/releases/tag/v0.1.1
