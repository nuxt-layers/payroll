# Payroll

> Developed with AI assistance under the Nuxt Layers development protocol (entry *Development protocol* in [RESOURCES.md](RESOURCES.md)).

`@nuxt-layers/payroll` works out what each worker is owed, gets it approved, tells the worker, and tracks payment and required returns, keeping an exact and correctable history. It can calculate with a qualified rule pack, record results prepared elsewhere or use an external provider. It ships no statutory rule content.

**Status:** target contract only. Nothing is implemented, released or verified, and the package cannot yet be installed.

## Capabilities

- Employer payroll setup, pay calendars, payee profiles and pay elements
- Declarative rule packs and calculator adapters
- Pay inputs, runs, approval, statements, queries and corrections
- Liabilities, payment batches, filings, import, export and retention
- Optional Nuxt screens, with a complete headless core

## Integration

Once released, a host adds the Nuxt layer and composes it with one call, `composePayroll`, passing a PostgreSQL connection and providers for identity, authentication, authorisation, party, clock, cryptography, configuration and audit. Optional providers add employment and time sources, accounting, payments, documents and notices. Install steps, settings, interfaces and examples are in the [public contract](CONTRACT.md).

## Repository

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)
- [Licence](LICENSE)
