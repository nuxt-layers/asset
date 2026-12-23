# Asset

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Asset manages identifiable tangible and intangible assets through their operational life: equipment, vehicles, premises, reusable tools, software licences, intellectual property and other identifiable rights.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- A scoped register with versioned types, identifiers and duplicate resolution.
- Claims about title, control, custody, assignment and placement, kept separate.
- Rights, capacity and allocations that cannot be over-committed.
- Inspections, maintenance, calibration, obligations and restrictions.
- Lifecycle, handovers, stock conversion and corrections with full history.
- Evidence associations, operational valuations, import, export and reports.
- Optional screens and HTTP interface over the same server operations.

It does not hold stock quantities, financial ledgers, product specifications, reservations or documents.

## Requirements and integration

The host supplies PostgreSQL, the identity, authentication, authorisation, clock, identifier, digest, audit, logging and configuration providers, and further providers for the modes it selects. It composes Asset once through `composeAsset` and, for Nuxt, extends the optional layer. [CONTRACT.md](CONTRACT.md) gives the exports, bindings, settings, operations, permissions and screens, and says how to build against test substitutes. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
