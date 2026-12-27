# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [1.0.6] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [1.0.5] - 2026-12-22

- Maintenance release, no functional change.

## [1.0.4] - 2026-11-24

### Changed

- Declared `transports: ["cloud"]` (the iNoé portal of AIGA): the Cloud filter of
  the Gladys catalog now finds the integration.

## [1.0.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.0.1] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.0] - 2026-10-26

### Added

- First version of the iNoé Espace Famille calendar integration (AIGA family portal), read-only
  and cloud: each child's bookings in the Gladys calendar.
- Per user: every Gladys user enables it under "My calendars" with their own portal account.
- One calendar per child, one full-day event per booked day with every slot of the day ("Léa –
  Accueil de loisirs : Matin, Repas, Après-midi"); a booking cancelled on the portal leaves the
  calendar, past days stay.
- Settings: sync interval, days published ahead (7 to 92), time zone; "Sync now" button.
- English, French, German and Spanish texts and documentation.

[Unreleased]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.6...HEAD
[1.0.6]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-calendar-inoeespacefamille/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/prohand/gladys-calendar-inoeespacefamille/releases/tag/v1.0.0
