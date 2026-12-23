# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/asset` is a Domain capability: the register of managed tangible and intangible assets and their stewardship, rights, allocation, custody, condition, obligations, restrictions, lifecycle, evidence associations and history. It is a framework-independent TypeScript core with optional Nuxt presentation and HTTP contribution (ADR-0019).

It does not own product specifications, stock quantities, financial recognition, contracts, party or identity data, places, reservations, work execution, approvals, scheduling, notifications, documents or accountable-evidence custody. [CONTRACT.md](CONTRACT.md) lists each owner.

### Contract obligations

- [CONTRACT.md](CONTRACT.md) is the single source of the public surface. Change it in the same pull request as any public change, with [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [README.md](README.md), [RESOURCES.md](RESOURCES.md) and [CHANGELOG.md](CHANGELOG.md) where affected.
- A change to ownership, permissions, lifecycle meaning or dependencies beyond the conceptual design is made in the design first.
- Do not describe target behaviour as implemented or released.

### Implementation rules

- The core imports no Nuxt, Vue, HTTP framework or database schema of another owner. Presentation calls only public operations and decides nothing.
- Every entry point (typed, HTTP, job, event, export) authorises with a current server-built context. Deny by default; absent, failing or uncertain providers never permit.
- Persistence is PostgreSQL in the `asset` schema with owner migrations, row-level security and distinct migration and runtime roles. Released migrations are never edited. No in-memory or file fallback.
- One command commits state, history, receipt and outbox together. No provider call inside a transaction.
- Time comes from Clock and qualified time evidence. Money and quantities are decimal strings.
- No names, serials, licence keys, locations, values or payloads in logs, events or errors.
- Test substitutes live only in test code and never widen the public types.

### Conventions and verification

Use British English. Follow ADR-0010 for documents. Toolchain versions come from [toolchain.json](toolchain.json); do not hand-edit them to pass a check. Once a package manifest exists, keep a checked-in lockfile and run toolchain synchronisation only with authorisation. Verification follows the acceptance section of [CONTRACT.md](CONTRACT.md); CI or the owner executes tests and builds.
