# Changelog

## Unreleased

Nothing has been implemented or released. These entries describe the target and the repository preparation.

### Added

- Target public contract `1.0.0-target`: composition, settings, ports and adapters, typed operations and HTTP API, permissions, screens, events, errors, rule pack, exchange and payment formats, test substitutes and outstanding reconciliation.
- Capability, infrastructure and toolchain declarations.
- Shared repository files from Development Tools, and repository guidance.

### Changed

- The former UUID Generator dependency facet is now [CONTRACT.md §3.4](CONTRACT.md#34-uuid-generator-dependency-binding), with its wording and obligations unchanged.
- Setting keys follow Configuration's key form, as recorded in the conceptual design.
- Ports and binding factories follow the published provider contracts and the Party, Employment and Time & Attendance designs, with the declarations each provider needs (CONTRACT.md §3 and §4.10).
- Optional UI, Theme Manager and Workflow approval-case dependencies are declared.
