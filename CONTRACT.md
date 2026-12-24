# Asset public contract

| Item | Definition |
|---|---|
| Artefact | Asset — Domain capability, service subtype; stateful framework-independent TypeScript core with optional Nuxt presentation and HTTP contribution |
| Package | `@nuxt-layers/asset` |
| Contract | **1.0.0-target** (compatibility identifier `1.0.0`) |
| Status | Target contract only. No implementation, package release, runtime export or verification exists. It is not an accepted operational dependency. |

Asset manages identifiable tangible and intangible assets through their operational life: identity and type, stewardship claims, rights and capacity, allocation and custody, condition, obligations, restrictions, lifecycle, evidence associations, operational valuation references and change history. Its users are register users, stewards, qualified examiners, managers, administrators and operators; its programmatic consumers include Booking, Logistics, Facility, Quality, Office, Accounting, Reporting and Search compositions.

**Asset owns** the managed unit's identity and every record listed above. Legal title, control, custody, assignment, placement and financial recognition are separate dimensions. A recorded claim is not a legal determination. No label, scan, assignment or claim grants access.

**Asset does not own** product specifications (Product); stock quantities, movements, consumable parts or genealogy (Inventory); capitalisation, depreciation, journals or carrying amounts (Accounting); contracts, licences or commercial documents (their sources); party master data, identities, groups or access (Party and the IAM suite); places and site layouts (Location, Facility); reservations (Booking); shipment, warehouse or production execution (Logistics, Warehouse, Manufacturing); non-conformance decisions (Quality); work orders, approvals, scheduling or delivery (Task, Workflow, Scheduler, Notifications); legal applicability, verification or privacy instructions (Legal Compliance, Verification, Privacy); document or file bytes (Publisher, Media, Storage); or accountable evidence custody, diagnostics, cross-domain reports and discovery indexes (Audit, Logging, Observability, Reporting, Search). It executes no vendor licence, ingests no continuous telemetry or location, offers no anonymous register and determines no legal compliance.

Terms: **must**, **refuses** and **returns** are mandatory. *Optional* providers change behaviour only as stated in [Providers](#providers-and-behaviour-when-absent). *Selected* means the host enabled the mode that needs the provider; a selected provider is mandatory for that mode.

## Install

After implementation acceptance, declare `"@nuxt-layers/asset": "github:nuxt-layers/asset#master"` and record the resolved commit in the host lockfile. Node.js 26.14.0 or later. Target output is compiled ESM with TypeScript declarations. No install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/asset` | `composeAsset`, `AssetRuntime`, contributions, every type below | Server |
| `@nuxt-layers/asset/contracts` | Types, JSON Schemas, constants, permission, setting, error and event declarations, pure helpers | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/asset/adapters` | Structural adapters from published provider contracts to Asset's ports | Server |
| `@nuxt-layers/asset/migrations` | `migrateAsset` | Server, operator credential |
| `@nuxt-layers/asset/testing` | Conformance suite for hosts, providers and substitutes | Test only |
| `@nuxt-layers/asset/nuxt` | Optional Nuxt layer: routes, pages, components, `useAsset` | Nuxt |
| `@nuxt-layers/asset/presentation` | Optional Vue components and prop and event types | Browser |
| `@nuxt-layers/asset/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `asset` database schema.

Direct package dependencies are the framework-independent libraries `@nuxt-layers/clock` (`/core`, for temporal validation and arithmetic) and `@nuxt-layers/error-normalisation`. Nuxt 4, Vue 3, `@nuxt-layers/ui` and Theme Manager are optional peers for presentation only.

### Compose once

```ts
import { composeAsset, type AssetBindings } from '@nuxt-layers/asset'

export async function startAsset(bindings: AssetBindings) {
  const asset = await composeAsset(bindings, { http: false, presentation: false })
  const ready = await asset.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return asset
}
```

`composeAsset(bindings: AssetBindings, options?: AssetOptions): Promise<AssetRuntime>`. Call it once per installation at start-up and retain the runtime. It rejects with `AssetCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a mandatory binding is absent or malformed, or when `presentation` is requested without `http`, UI and theme contributions. There is no fallback store or provider.

```ts
interface AssetOptions { http?: boolean; presentation?: boolean; schema?: string }  // defaults false, false, 'asset'
interface AssetRuntime {
  service: AssetService
  contributions: AssetContributions
  initialise(): Promise<Readiness>                  // checks migrations, providers, settings, time; recovers pending work
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]   // ADR-0012 task shape; `every` is five-field cron
  relay(options?: { limit?: number }): Promise<{ delivered: number; failed: number }>  // outbox to events, audit and accounting ports
  deliver(event: IncomingEvent): Promise<Result<{ accepted: boolean; duplicate: boolean }>>  // declared subscriptions only
  shutdown(deadlineMs?: number): Promise<void>      // stop claims, finish bounded commits, release leases; default 10000
}
interface Readiness { state: 'ready'|'degraded'|'unavailable'; reasons: string[]; features: Record<string, 'ready'|'disabled'|'unavailable'> }
```

With Nuxt, add `extends: ['@nuxt-layers/asset/nuxt']`, compose with `{ http: true, presentation: true }` (or `presentation: false`), then call `provideAssetRuntime(runtime)` once. Registering the same runtime again is idempotent; a different one is refused. The import, composition call, bindings and registration together must stay within the ADR-0012 ceiling of 50 lines.

Before starting, an operator runs `migrateAsset({ pool: migrationPool, schema: 'asset', runtimeRole })`. It applies owner migrations, grants and row-level security transactionally and is safe to repeat. The runtime pool must not use the migration role.

## Settings

Declared through Configuration with owner `asset`, version 1, visibility `server`, sensitivity `organisational`. Export: `assetSettingDeclarations`. Configuration owns storage, scope resolution and change provenance; Asset owns validation and meaning.

| Key | Type and default | Bounds and scope | Effect |
|---|---|---|---|
| `asset.type-rules` | `TypeRuleOverlay[]`, `[]` | platform, tenant, group; may only add requirements | Adds required evidence, checks or exclusivity to types. Existing active assets are re-evaluated; types are not rewritten |
| `asset.hold-minutes` | integer, 15 | 1–60; tenant, group | Lifetime of new allocation holds |
| `asset.warning-days` | integer, 30 | 0–365; an explicit obligation value wins | Due-soon window |
| `asset.source-max-age-minutes` | integer, 60 | 1–1440 | Older external qualification is `stale` and counts as unknown |
| `asset.approval-rules` | `ApprovalRule[]`, the floor in [Assurance and procedures](#assurance-and-procedures) | tenant, group; stronger only | Operations requiring a verified procedure outcome |
| `asset.capture-policy` | `CapturePolicy`, `{ controlledDeadlineMinutes: 15, raise: [] }` | platform, tenant; 1–15 minutes; tiers may only rise | Accountable-evidence capture |
| `asset.retention-years` | integer, 6 | 0–30, subject to law and holds | History retention after retirement |
| `asset.personal-review-months` | integer, 12 | 1–120 | Review of ended personal assignment and placement detail |
| `asset.export-hours` | integer, 24 | 1–168 | Job output expiry |
| `asset.maintenance-mode` | `'manual'\|'unattended'`, `manual` | platform | `unattended` requires a Scheduler binding |
| `asset.job-quota` | integer, 10 | 1–10 per tenant | Concurrent jobs; also at most 2 per caller |
| `asset.import-rows` | integer, 10000 | 1–10000 | Rows per import |
| `asset.export-rows` | integer, 100000 | 1–100000 | Rows per export |

```ts
interface TypeRuleOverlay { family?: AssetFamily; typeId?: Id; requiredEvidence?: EvidenceKind[]; requiredChecks?: ObservationKind[]; exclusive?: true }
interface ApprovalRule { operation: OperationName; risk: 'high'|'critical'; procedureId: string; evidence: EvidenceKind[]; independentApprover: boolean }
interface CapturePolicy { controlledDeadlineMinutes: number; raise: { type: AuditType; tier: 'controlled'|'critical' }[] }
```

Precedence is installation floor, then tenant, then owning group; the most restrictive compatible security, safety, entitlement and retention value applies, and a conflict fails closed with `asset.policy-conflict`. Settings are validated before use and their revision is recorded with each decision. Stale or unreadable settings never authorise a change; reads continue with a `settings-stale` qualification. There is no per-user policy override. Settings hold no secrets. Authority bindings are not settings: they are Asset records changed only by `changeAuthority`, default `native`.

## Host passes

`AssetBindings` is one object. Asset owns these port shapes; they are what Asset consumes, not claims about another artefact's exports. `@nuxt-layers/asset/adapters` supplies the mapping to each published provider, so the host writes no domain adapter, store or relay.

| Binding | Required | Provider |
|---|---|---|
| `database` | Yes | Application PostgreSQL 18: `{ pool, runtimeRole }`, a `pg`-compatible pool scoped to the `asset` schema |
| `resolveCaller` | Yes for HTTP and screens | Authentication and Identity |
| `decide` | Yes | Authorisation |
| `identity` | Yes | Identity |
| `clock` | Yes | Clock, with qualified time evidence |
| `uuid` | Yes | UUID Generator |
| `digest` | Yes | Cryptographic `sha256-v1` |
| `audit` | Yes | Audit |
| `diagnostics` | Yes | Logging |
| `configuration` | Yes | Configuration |
| `procedures`, `constraints`, `scheduler`, `events`, `references`, `ownerEvidence`, `accounting`, `integrations`, `search`, `cache`, `storage`, `notices`, `signals` | When selected | See [Providers](#providers-and-behaviour-when-absent) |

```ts
interface CallContext { correlationId: string; deadline: Instant; signal?: AbortSignal }
type PortResult<T> = { state: 'ok'; value: T } | { state: 'denied'|'unavailable'|'unknown'; retryable: boolean; reference?: string }
type Call<T> = Promise<PortResult<T>>

interface AssetBindings {
  installationId: Id
  platformGroupId: OpaqueId                        // group that owns installation-scope records
  database: { pool: PgPool; runtimeRole: string }
  resolveCaller?: (event: unknown) => Promise<TrustedContext | null>
  decide: (caller: TrustedContext, permission: AssetPermission, resource: AccessResource) => Promise<{ allowed: boolean; reason?: string; stepUp?: boolean }>
  identity: { standing(principalId: OpaqueId, scope: Scope, c: CallContext): Call<{ active: boolean; validUntil: Instant }> }
  clock: {
    now(): Instant
    assurance(c: CallContext): Call<{ instant: Instant; quality: 'qualified'|'degraded'|'unknown'; validUntil: Instant; reference?: string }>
  }
  uuid: { generate(c: CallContext): Call<Id> }
  digest: { sha256(bytes: Uint8Array, c: CallContext): Call<string> }   // 64 lower-case hex characters
  audit: {
    declare(definitions: readonly AuditDefinition[], c: CallContext): Call<{ supported: boolean }>
    submit(fact: AuditFact, c: CallContext): Call<{ receiptId: string; acceptedAt: Instant }>
  }
  diagnostics: { emit(fact: DiagnosticFact): void }   // never throws, never awaited by business work
  configuration: { effective(scope: Scope, c: CallContext): Call<{ values: Record<string, unknown>; revision: string; validUntil: Instant }> }

  procedures?: { verify(req: ProcedureCheck, c: CallContext): Call<ProcedureOutcome> }
  constraints?: {
    disclosure(req: ConstraintCheck, c: CallContext): Call<Constraint>
    retention(req: ConstraintCheck, c: CallContext): Call<Constraint>
  }
  scheduler?: { register(tasks: AssetRuntime['tasks'], c: CallContext): Call<{ registrationId: string }> }
  events?: { publish(event: AssetEvent, c: CallContext): Call<{ custodyId: string }> }
  references?: { resolve(ref: QualifiedRef, purpose: string, c: CallContext): Call<QualifiedRef> }
  ownerEvidence?: { verify(evidence: OwnerConfirmation, c: CallContext): Call<{ verified: boolean; sourceRevision: string }> }
  accounting?: { record(fact: AccountingFact, c: CallContext): Call<{ receiptId: string }> }
  integrations?: {
    authenticate(input: SourceEvidenceInput, c: CallContext): Call<{ providerId: string; population: Selector }>
    request(input: { providerId: string; operationId: Id; kind: string; subjects: Id[] }, c: CallContext): Call<{ state: 'accepted'|'completed'; reference: string }>
  }
  search?: { query(input: { scope: Scope; text: string; limit: number; cursor?: string }, c: CallContext): Call<{ ids: Id[]; nextCursor?: string; coverage: Coverage }> }
  cache?: { get(key: string, c: CallContext): Call<unknown>; set(key: string, value: unknown, seconds: number, c: CallContext): Call<void>; invalidate(prefix: string, c: CallContext): Call<void> }
  storage?: {
    put(input: { scope: Scope; key: string; contentType: string; sha256: string; body: Uint8Array | ReadableStream<Uint8Array>; size: number; expiresAt: Instant }, c: CallContext): Call<{ reference: string }>
    get(scope: Scope, reference: string, c: CallContext): Call<ReadableStream<Uint8Array>>
    remove(scope: Scope, reference: string, c: CallContext): Call<void>
  }
  notices?: { submit(input: { scope: Scope; recipient: QualifiedRef; messageKey: string; assetId: Id; dedupeKey: string }, c: CallContext): Call<{ receiptId: string }> }
  signals?: { record(name: string, value: number, attributes: Record<string, string>): void }
}
interface PgPool { query(text: string, values?: unknown[]): Promise<{ rows: any[]; rowCount: number | null }>; connect(): Promise<PgClient> }
interface PgClient { query: PgPool['query']; release(error?: Error | boolean): void }

interface AccessResource { type: string; id: string; owningGroupId: OpaqueId; tenantId: string | null; creatorPrincipalId?: OpaqueId; attributes?: Record<string, string|number|boolean|null> }
interface ProcedureCheck { reference: string; operation: OperationName; scope: Scope; target: Id | null; intentDigest: string; actor: OpaqueId; sourceRevision: number | null; procedureId: string }
interface ProcedureOutcome { outcome: 'approved'|'rejected'|'pending'; intentDigest: string; approvers: OpaqueId[]; policyRevision: string; expiresAt: Instant; replayId: string }
interface ConstraintCheck { operation: OperationName; scope: Scope; assetIds: Id[]; purpose: string; fields?: string[] }
interface Constraint { effect: 'not-applicable'|'allow'|'deny'; deniedFields?: string[]; hold: boolean; retainUntil?: Instant; evidenceRef: string; validUntil: Instant }
interface AccountingFact { eventId: Id; assetId: Id; scope: Scope; kind: 'acquisition'|'improvement'|'impairment-indicator'|'disposal'|'right'|'expiry'; effectiveDate: LocalDate; amount?: Money; evidenceRefs: string[]; sourceRevision: number }
interface SourceEvidenceInput { providerId: string; eventId: string; eventVersion: string; externalKey: string; payloadDigest: string; signature?: string }
```

Port rules: each call carries the effective deadline and cancellation signal. A throw, timeout, malformed answer or absent mandatory port means refusal or an unknown effect, never permission or success. `decide` fails closed; `reason` is never returned to a client. A provider whose published interface cannot satisfy a port is not eligible for that mode.

### Providers and behaviour when absent

| Binding | Provider and published interface | Mode | When absent, failing or uncertain |
|---|---|---|---|
| `decide` | Authorisation `authorise` (contract 4) | All | Refuse (`asset.forbidden` or `asset.dependency-unavailable`) |
| `resolveCaller` | Authentication principal (version 2) with Identity scope | HTTP, screens | `asset.unauthenticated`; typed callers must still pass a server-built context |
| `identity` | Identity directory `resolveActor`, `describeGroup` (contract 1), strong consistency for high and critical operations | All | Refuse |
| `clock` | Clock `ClockPort` plus host time-quality evidence | All | `now()` failure refuses; `degraded` or `unknown` quality refuses time-sensitive commitments with `asset.time-unavailable` and marks calculated status `unknown` |
| `uuid` | UUID Generator (published target contract 1) | All | Refuse creation |
| `digest` | Cryptographic `generateDigest`, profile `sha256-v1` | All commands | Refuse commands |
| `audit` | Audit `submit` | All | As [Accountable evidence](#accountable-evidence) |
| `diagnostics` | Logging (unpublished) | All | Degrade diagnostics; bounded retry; never roll back or recurse |
| `configuration` | Configuration (contract 1) | All | Refuse protected changes; reads qualified `settings-stale` |
| `procedures` | Workflow (unpublished) | When a rule requires it | Refuse or keep `pending`; never bypass |
| `constraints` | Privacy, Legal Compliance (unpublished) | Protected personal or legally constrained data | Refuse affected disclosure, disposition or regulated decision; retain |
| `scheduler` | Scheduler (unpublished) | Unattended maintenance | Due views and `runMaintenance` work; no private timer |
| `events` | Message Queue `handoff` | Distributed delivery | Outbox retains events; backlog visible |
| `references` | The reference's owner | Qualified place, party, product or evidence | Keep the recorded reference with its qualification; refuse use that needs current proof |
| `ownerEvidence` | Inventory, Booking, Logistics, Warehouse, Manufacturing (unpublished) | Handovers, Booking-managed allocation | No conversion, handover completion or dependent firm use |
| `accounting` | Accounting `recordFact` | Financial evidence hand-off | Facts stay in the outbox; Asset behaviour is unaffected |
| `integrations` | Integrations (unpublished) | External authority or evidence | External changes `pending` or refused; native mode unaffected |
| `search` | Search (unpublished) | `AssetFilter.text` | `text` returns `asset.dependency-unavailable`; structured and exact queries work |
| `cache` | Caching (unpublished) | Derived type and reference views, at most 60 s, keyed by installation, scope, revision and authorisation | Bypass; eligibility, rights, decisions and custody are never cached |
| `storage` | Storage (published development contract) | Retained export bytes | Export generated at download |
| `notices` | Notifications (unpublished) | Due notices | Due list remains authoritative; no delivery claim |
| `signals` | Observability (unpublished) | Telemetry | Report degraded telemetry |

Unpublished providers have no contract to bind, so their modes are not operationally available until their owners publish one and it satisfies the port. A missing selected provider makes its feature `unavailable` in `Readiness` without disabling unrelated features.

## Client and server functions

### Common types

```ts
type Id = string            // lower-case UUID owned by Asset
type OpaqueId = string      // ^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$ (identities, groups, tenants, external keys)
type Instant = string       // RFC 3339 UTC, 'Z', at most millisecond precision
type LocalDate = string     // YYYY-MM-DD
type Decimal = string       // ^-?(0|[1-9][0-9]{0,17})(\.[0-9]{1,6})?$ ; never a binary float
interface Interval { start: Instant; end?: Instant }          // half-open [start,end); end > start
interface Money { amount: Decimal; currency: string }         // ISO 4217; amount >= 0
type Scope =
  | { kind: 'group'; tenantId: OpaqueId; groupId: OpaqueId }  // personal assets use the personal ownership group
  | { kind: 'installation'; groupId: OpaqueId }               // installation-owned only; groupId = platformGroupId
interface TrustedContext {            // built by the server only; never accepted from a request body
  principalId: OpaqueId; principalKind: 'person'|'service'
  scope: Scope
  assurance: { level: 'aal1'|'aal2'; phishingResistant: boolean; authenticatedAt: Instant; phishingResistantAt: Instant | null }
  correlationId: string; deadline?: Instant; signal?: AbortSignal
}
type Verification = 'pending'|'verified'|'disputed'|'revoked'
interface QualifiedRef {
  owner: string; type: string; externalId: OpaqueId; scope?: Scope
  sourceRevision: string | 'unknown'; observedAt: Instant; verification: Verification
  label?: string; issuer?: string     // external legal parties carry both; never an invented identity
}
interface Command<T> { input: T; idempotencyKey: string; expectedRevision?: number; procedureRefs?: string[] }
type Outcome = 'committed'|'pending'|'uncertain'|'rejected'|'not_committed'|'cancelled'|'unknown'
interface Receipt<T> {
  operationId: Id; outcome: 'committed'|'pending'|'uncertain'; recordedAt: Instant; correlationId: string
  revision?: number; value?: T; jobId?: Id; handoverId?: Id
  qualification?: Qualification[]; error?: AssetError
}
type Qualification = 'audit-pending'|'settings-stale'|'time-degraded'|'provider-pending'|'reconciliation-required'|'partial-disclosure'
type Coverage = 'complete'|'partial'|'unknown'
interface Query<F> { filter?: F; fields?: string[]; sort?: { by: SortKey; direction: 'asc'|'desc' }; limit?: number; cursor?: string; asOf?: Instant; knownAt?: Instant }
interface Page<T> { items: T[]; nextCursor?: string; asOf: Instant; sourceRevision: string; coverage: Coverage }
type SortKey = 'label'|'type'|'stage'|'recordedAt'|'nextDue'|'availability'|'effectiveAt'
interface AssetError { code: AssetErrorCode; messageKey: AssetErrorCode; category: ErrorCategory; outcome: Outcome; retry: 'no'|'conditional'; correlationId: string; field?: string; reason?: SafeReason; reference?: string; retryAfterSeconds?: number }
type Result<T> = { ok: true; value: T } | { ok: false; error: AssetError }
```

Closed unions used below (`OperationName` is each name in [Operations](#operations)):

```ts
type OperationName =
  | 'listAssets' | 'getAsset' | 'listHistory' | 'listTypes' | 'saveType' | 'registerAsset' | 'updateAsset'
  | 'resolveDuplicate' | 'verifyAsset' | 'listRelationships' | 'recordRelationship' | 'endRelationship'
  | 'linkComponent' | 'listRights' | 'recordRight' | 'checkAvailability' | 'listAllocations'
  | 'holdAllocation' | 'confirmAllocation' | 'releaseAllocation' | 'assignAsset' | 'listHandovers'
  | 'startHandover' | 'progressHandover' | 'listObservations' | 'recordObservation' | 'listObligations'
  | 'saveObligation' | 'resolveObligation' | 'listRestrictions' | 'imposeRestriction' | 'releaseRestriction'
  | 'transitionAsset' | 'correctFact' | 'listEvidence' | 'associateEvidence' | 'listValuations'
  | 'recordValuation' | 'previewImport' | 'commitImport' | 'requestExport' | 'getJob' | 'downloadExport'
  | 'cancelJob' | 'getOperation' | 'listAuthority' | 'changeAuthority' | 'acceptSourceEvidence'
  | 'listConflicts' | 'resolveConflict' | 'getSettings' | 'changeSettings' | 'getReport'
  | 'requestDisposition' | 'runMaintenance' | 'getHealth'
type AssetPermission =
  | 'asset:read' | 'asset.history:read' | 'asset.report:read' | 'asset.job:read' | 'asset.evidence:read'
  | 'asset.rights:read' | 'asset.value:read' | 'asset.transfer:read' | 'asset.settings:read'
  | 'asset:register' | 'asset:manage' | 'asset:allocate' | 'asset:observe' | 'asset:maintain' | 'asset:verify'
  | 'asset.relationship:manage' | 'asset.rights:manage' | 'asset.evidence:manage' | 'asset.value:manage'
  | 'asset:restrict' | 'asset.lifecycle:manage' | 'asset:import' | 'asset.job:manage' | 'asset:reconcile'
  | 'asset.integration:ingest' | 'asset:operate' | 'asset.restriction:release' | 'asset.transfer:manage'
  | 'asset.integration:manage' | 'asset:export' | 'asset:correct' | 'asset.settings:manage'
  | 'asset.privacy:manage'
type AssetErrorCode =
  | 'asset.invalid-input' | 'asset.unauthenticated' | 'asset.forbidden' | 'asset.not-found'
  | 'asset.duplicate' | 'asset.stale-revision' | 'asset.idempotency-conflict' | 'asset.invalid-transition'
  | 'asset.capacity-conflict' | 'asset.restricted' | 'asset.evidence-required' | 'asset.handover-conflict'
  | 'asset.authority-conflict' | 'asset.policy-conflict' | 'asset.retention-hold' | 'asset.cancelled'
  | 'asset.limit' | 'asset.dependency-unavailable' | 'asset.time-unavailable' | 'asset.audit-pending'
  | 'asset.operation-uncertain' | 'asset.internal'
type SafeReason =
  | 'not-active' | 'restricted' | 'condition' | 'right-invalid' | 'right-scope' | 'obligation-overdue'
  | 'evidence-missing' | 'evidence-stale' | 'time-unqualified' | 'capacity' | 'step-up' | 'state'
  | 'obligation' | 'procedure-required' | 'procedure-invalid' | 'source-conflict' | 'provider-pending'
  | 'quarantined'
type ErrorCategory = 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'throttled'|'unavailable'|'internal'|'unclassified'
```

`Catalogue` is the type exported by `@nuxt-layers/error-normalisation`. `SourceContribution` is the API Gateway contract's shape, matched structurally.

Every operation is `(context: TrustedContext, input) => Promise<Result<...>>`, resolves (never rejects) for foreseeable failures, and is bounded by `context.deadline` (default 10 seconds, maximum 30). Unknown properties are refused. `limit` defaults to 25, maximum 100. There is no unbounded list and there are no unscoped totals.

### Records

Every record has `id: Id; scope: Scope; revision: number; recordedAt: Instant; recordedBy: OpaqueId; correlationId: string; policyRevision: string`. Histories are append-only except governed restriction or erasure. Views are projections: an omitted property is withheld or not applicable, never evidence of absence; `withheld?: string[]` names withheld fields only when naming them discloses nothing.

```ts
type AssetFamily = 'equipment'|'vehicle'|'premises'|'tool-component'|'software-licence'|'registered-ip'|'other-right'
type Stage = 'draft'|'registered'|'active'|'suspended'|'retired'|'archived'
type DispositionReason = 'decommissioned'|'disposed'|'surrendered'|'expired'|'lost'|'transferred'
type Condition = 'unknown'|'serviceable'|'degraded'|'unserviceable'      // tangible
type Validity = 'unknown'|'valid'|'invalid'|'expired'                    // rights
type Availability = 'available'|'limited'|'unavailable'|'unknown'
type FieldKind = 'text'|'boolean'|'integer'|'decimal'|'date'|'instant'|'enum'|'reference'|'money'
interface FieldDefinition { key: string; kind: FieldKind; required: boolean; unit?: string; values?: string[]; minimum?: Decimal; maximum?: Decimal; maxLength?: number; protected?: boolean }
type AttributeValue = string | boolean | number | QualifiedRef | Money
interface Identifier { scheme: string; issuer: string; value: string; unique: boolean }

interface AssetType {
  name: string; family: AssetFamily; tangible: boolean; fields: FieldDefinition[]   // at most 64; key ^[a-z][a-zA-Z0-9]{0,39}$
  capacity: 'exclusive'|'shared'; identifierSchemes: string[]
  requiredEvidence: { stage: 'registered'|'active'; kind: EvidenceKind }[]
  requiredChecks: ObservationKind[]; published: boolean
}
interface AssetRecord {
  label: string                       // 1-100, unique per scope
  name: string                        // 1-200
  typeId: Id; typeRevision: number; description?: string   // <= 4000
  attributes: Record<string, AttributeValue>; identifiers: Identifier[]   // <= 64 and <= 16
  productRef?: QualifiedRef; parentId?: Id
  stage: Stage; dispositionReason?: DispositionReason
  verification: 'unverified'|'verified'|'disputed'
  condition?: Condition; validity?: Validity
  aliasOf?: Id
}
type AssetSummary = Pick<AssetRecord, 'label'|'name'|'typeId'|'stage'|'verification'|'condition'|'validity'> & { id: Id; revision: number; availability: Availability; nextDue?: Instant }
type AssetView = AssetSummary & Partial<AssetRecord> & { restrictions: RestrictionSummary[]; withheld?: string[]; asOf: Instant }

type RelationshipKind = 'title'|'beneficial-claim'|'manager'|'control'|'lien'|'custodian'|'assignee'|'placement'
interface Relationship { assetId: Id; kind: RelationshipKind; party: QualifiedRef; interval: Interval; evidenceIds: Id[]; status: 'asserted'|'verified'|'disputed'|'ended'; sharePercent?: Decimal }  // share: title only, 0-100
interface Membership { parentId: Id; childId: Id; interval: Interval; role: 'component'|'member'; dependentFunctions?: string[] }
type RightKind = 'use'|'lease'|'hire'|'loan'|'licence'|'ip'|'warranty'|'other'
interface Right {
  assetId: Id; kind: RightKind; beneficiary: QualifiedRef; source: QualifiedRef; interval: Interval
  capacity: number | 'unlimited'; unit: string
  territory?: string[]; purposes?: string[]; eligibleSubjects?: QualifiedRef[]; transferable: boolean; sublicensable: boolean
  status: 'pending'|'verified'|'disputed'|'revoked'|'expired'; priorRightId?: Id
}
type AllocationState = 'held'|'accepted'|'released'|'expired'|'cancelled'
interface Allocation { assetId: Id; rightId?: Id; target: QualifiedRef; interval: Interval; quantity: number; purpose: string; territory?: string; state: AllocationState; holdExpiresAt?: Instant; bookingRef?: QualifiedRef }
type HandoverKind = 'custody'|'scope-transfer'|'stock-conversion'|'component-replacement'|'return'
type HandoverState = 'proposed'|'reserved'|'released'|'accepted'|'completed'|'cancelled'|'reconciliation-required'
interface Handover { kind: HandoverKind; assetIds: Id[]; source: QualifiedRef; destination: QualifiedRef; interval: Interval; state: HandoverState; confirmations: OwnerConfirmation[]; deadline: Instant; permanent: boolean }
interface OwnerConfirmation { owner: string; correlationId: string; action: 'reserve'|'release'|'accept'|'complete'|'cancel'|'compensate'; subject: QualifiedRef; confirmedAt: Instant; conditionAt?: Condition; receipt: string }
type ObservationKind = 'inspection'|'calibration'|'service'|'repair'|'fault'|'damage'|'loss'|'theft'|'meter'|'usage'|'recall'|'entitlement'
interface Observation { assetId: Id; kind: ObservationKind; result: 'pass'|'fail'|'unknown'|'not-applicable'; measuredAt: Instant; qualifiedBy: QualifiedRef; value?: { amount: Decimal; unit: string; reset?: boolean }; evidenceIds: Id[]; obligationId?: Id }
type ObligationKind = 'inspection'|'service'|'calibration'|'renewal'|'return'|'warranty'|'disposal'|'legal'
type DueRule =
  | { type: 'instant'; dueAt: Instant; recurrence?: Recurrence }
  | { type: 'local-date'; date: LocalDate; timeZone: string; recurrence?: Recurrence }   // due at end of that civil day
  | { type: 'meter'; threshold: Decimal; unit: string; everyIncrement?: Decimal }
interface Recurrence { every: number; unit: 'days'|'weeks'|'months'|'years'; basis: 'fixed'|'completion'; timeZone: string }
interface Obligation { assetId: Id; kind: ObligationKind; source: QualifiedRef; due: DueRule; responsible: QualifiedRef; warningDays?: number; blocking: boolean; state: 'open'|'satisfied'|'cancelled'; completionObservationId?: Id }
type ObligationView = Obligation & { id: Id; revision: number; dueStatus: 'not-due'|'due-soon'|'overdue'|'unknown'; nextDueAt?: Instant }
type RestrictionKind = 'safety'|'legal'|'entitlement'|'missing-evidence'|'lost'|'maintenance'|'financial-control'|'reconciliation'
interface Restriction { assetId: Id; kind: RestrictionKind; interval: Interval; reason: string; evidenceIds: Id[]; releaseCriteria: string[]; state: 'active'|'released' }
type RestrictionSummary = Pick<Restriction, 'kind'|'state'> & { id: Id; since: Instant }
type EvidenceKind = 'lease'|'deed'|'appraisal'|'certificate'|'warranty'|'photo'|'claim'|'disposal'|'commercial'|'financial'|'inspection-report'|'other'
interface Evidence { assetId: Id; kind: EvidenceKind; source: QualifiedRef; observedAt: Instant; verification: Verification; subject: { type: 'asset'|'relationship'|'right'|'observation'|'obligation'|'restriction'|'valuation'|'handover'; id: Id }; note?: string }
type ValuationKind = 'acquisition'|'disposal-consideration'|'appraisal'|'replacement'|'insured-value'|'improvement'
interface Valuation { assetId: Id; kind: ValuationKind; value: Money; asOf: LocalDate; evidenceId: Id; uncertainty?: string }
type Slice = 'registry'|'relationships'|'observations'|'rights'
type Selector = { scope: Scope; typeIds?: Id[]; assetIds?: Id[] }
interface Authority { population: Selector; slice: Slice; providerId?: string; mode: 'native'|'evidence'|'projection'|'external-authoritative'; mapping: Record<string, Id>; status: 'active'|'pending'|'frozen'|'conflict' }
type JobState = 'queued'|'running'|'awaiting-evidence'|'completed'|'partial'|'failed'|'cancelled'|'uncertain'
interface JobView { id: Id; kind: 'import-preview'|'import'|'export'|'due-scan'|'reconciliation'|'retention'|'authority-change'|'disposition'; state: JobState; counts: { accepted: number; rejected: number; uncertain: number; remaining: number }; rows?: Page<RowReceipt>; reason?: SafeReason; expiresAt?: Instant; attempts: number }
interface RowReceipt { row: number; key: string; outcome: 'valid'|'invalid'|'duplicate'|'committed'|'failed'|'cancelled'|'unknown'; assetId?: Id; error?: AssetError }
interface Conflict { id: Id; assetId?: Id; source: QualifiedRef; expectedRevision: string; observedRevision?: string; reason: SafeReason; status: 'open'|'resolved'|'quarantined'; operationId: Id }
```

Text is plain and never executed or rendered as markup. No field accepts licence keys, credentials, raw contracts or file bytes. A relationship, claim or membership never creates an IAM membership, role or grant.

### Operations

`AssetService` has one method per row, named exactly as shown. HTTP paths are relative to `/api/asset/v1`. **Rev** states which aggregate's `expectedRevision` is mandatory: `A` asset, `H` handover, `L` allocation, `T` type, `J` job, `C` conflict; `—` none (creation, read, or a revision carried in the input). Asset is the consistency boundary for its child records: a command marked `A` increments the asset revision, including commands addressed to a child record by its own path. A missing or stale revision returns `asset.stale-revision`. Where `saveType` creates a type (no `typeId`), no revision is supplied; revising one requires it. Commands take `Command<Input>` and return `Receipt<Value>`; queries take the input and return the value.

| Operation | HTTP | Permission | Rev | Input → Value |
|---|---|---|---|---|
| `listAssets` | `GET /assets` | `asset:read` | — | `Query<AssetFilter>` → `Page<AssetSummary>` |
| `getAsset` | `GET /assets/:id` | `asset:read` | — | `ReadInput` → `AssetView` |
| `listHistory` | `GET /assets/:id/history` | `asset.history:read` | — | `Query<HistoryFilter> & { id }` → `Page<HistoryFact>` |
| `listTypes` | `GET /types` | `asset:read` | — | `Query<{ family?, published? }>` → `Page<AssetType & TypeKey>` |
| `saveType` | `POST /types` | `asset.settings:manage` | T | `AssetType & { typeId?, migration?: TypeMigration }` → `TypeKey` |
| `registerAsset` | `POST /assets` | `asset:register` | — | `RegisterInput` → `AssetView` (stage `draft`) |
| `updateAsset` | `PATCH /assets/:id` | `asset:manage` | A | `UpdateInput` → `AssetView` |
| `resolveDuplicate` | `POST /assets/:id/duplicates` | `asset:correct` | A | `{ id, canonicalId, canonicalRevision, evidenceIds, reason }` → `{ aliasId, canonicalId }` |
| `verifyAsset` | `POST /assets/:id/verify` | `asset:verify` | A | `{ id, verification: 'verified'\|'disputed', evidenceIds, reason }` → `AssetView` |
| `listRelationships` | `GET /assets/:id/relationships` | `asset:read` | — | `Query<{ kind?, party?, during? }> & { id }` → `Page<Relationship>` |
| `recordRelationship` | `POST /assets/:id/relationships` | `asset.relationship:manage` | A | `Omit<Relationship,'status'> & { status: 'asserted'\|'verified'\|'disputed' }` → `Relationship` |
| `endRelationship` | `POST /relationships/:id/end` | `asset.relationship:manage` | A | `{ id, effectiveEnd, evidenceIds, reason }` → `Relationship` |
| `linkComponent` | `POST /assets/:id/components` | `asset.relationship:manage` | A (parent) | `Membership & { childRevision, replacedChildId?, evidenceIds }` → `Membership` |
| `listRights` | `GET /assets/:id/rights` | `asset.rights:read` | — | `Query<{ status?, during? }> & { id }` → `Page<Right>` |
| `recordRight` | `POST /assets/:id/rights` | `asset.rights:manage` | A | `Right & { evidenceIds }` → `Right` |
| `checkAvailability` | `GET /assets/:id/availability` | `asset:read` | — | `AvailabilityQuery` → `AvailabilityAnswer` |
| `listAllocations` | `GET /assets/:id/allocations` | `asset:read` | — | `Query<{ state?, during? }> & { id }` → `Page<Allocation>` |
| `holdAllocation` | `POST /assets/:id/allocations` | `asset:allocate` | A | `AllocationInput` → `Allocation` (`held`) |
| `confirmAllocation` | `POST /allocations/:id/confirm` | `asset:allocate` | L | `{ id, confirmation: string, evidenceIds, bookingRef? }` → `Allocation` (`accepted`) |
| `releaseAllocation` | `POST /allocations/:id/release` | `asset:allocate` | L | `{ id, action: 'release'\|'cancel'\|'return', evidenceIds, effectiveAt, condition? }` → `Allocation` |
| `assignAsset` | `POST /assets/:id/assign` | `asset:allocate` | A | `AllocationInput` → `Allocation` (`accepted`) |
| `listHandovers` | `GET /handovers` | `asset.transfer:read` | — | `Query<{ kind?, state?, assetId? }>` → `Page<Handover>` |
| `startHandover` | `POST /handovers` | `asset.transfer:manage` | — | `Omit<Handover,'state'\|'confirmations'> & { assetRevisions: Record<Id, number> }` → `Handover` |
| `progressHandover` | `POST /handovers/:id/actions` | `asset.transfer:manage` | H | `{ id, confirmation: OwnerConfirmation, evidenceIds }` → `Handover` |
| `listObservations` | `GET /assets/:id/observations` | `asset:read` | — | `Query<{ kind?, during?, result? }> & { id }` → `Page<Observation>` |
| `recordObservation` | `POST /assets/:id/observations` | `asset:observe` | A | `Observation` → `{ observation: Observation; condition?: Condition; validity?: Validity; restrictionId?: Id; nextDueAt?: Instant }` |
| `listObligations` | `GET /obligations` | `asset:read` | — | `Query<{ assetId?, kind?, dueBefore?, dueStatus?, responsible?, state? }>` → `Page<ObligationView>` |
| `saveObligation` | `POST /assets/:id/obligations` | `asset:maintain` | A | `Omit<Obligation,'state'> & { obligationId? }` → `ObligationView` |
| `resolveObligation` | `POST /obligations/:id/actions` | `asset:maintain` | A | `{ id, action: 'complete'\|'cancel', observationId?, evidenceIds, reason }` → `ObligationView` |
| `listRestrictions` | `GET /assets/:id/restrictions` | `asset:read` | — | `Query<{ kind?, state?, during? }> & { id }` → `Page<Restriction>` |
| `imposeRestriction` | `POST /assets/:id/restrictions` | `asset:restrict` | A | `Omit<Restriction,'state'>` → `Restriction` |
| `releaseRestriction` | `POST /restrictions/:id/release` | `asset.restriction:release` | A | `{ id, remediationEvidenceIds, reason, exceptional: boolean }` → `Restriction` |
| `transitionAsset` | `POST /assets/:id/transitions` | `asset.lifecycle:manage` | A | `TransitionInput` → `AssetView` |
| `correctFact` | `POST /assets/:id/corrections` | `asset:correct` | A | `{ id, factId, supersedesRevision, replacement: object, reason, effectiveAt, evidenceIds }` → `HistoryFact` |
| `listEvidence` | `GET /assets/:id/evidence` | `asset.evidence:read` | — | `Query<{ kind?, verification?, subjectId? }> & { id }` → `Page<Evidence>` |
| `associateEvidence` | `POST /assets/:id/evidence` | `asset.evidence:manage` | A | `Evidence` → `Evidence` |
| `listValuations` | `GET /assets/:id/valuations` | `asset.value:read` | — | `Query<{ kind?, from?, to?, currency? }> & { id }` → `Page<Valuation>` |
| `recordValuation` | `POST /assets/:id/valuations` | `asset.value:manage` | A | `Valuation` → `Valuation` |
| `previewImport` | `POST /imports` | `asset:import` | — | `{ format: 'json'\|'csv', content, mapping: ColumnMapping }` → `JobView` |
| `commitImport` | `POST /imports/:id/commit` | `asset:import` | J (preview) | `{ id, rows: number[] \| 'all-valid' }` → `JobView` |
| `requestExport` | `POST /exports` | `asset:export` | — | `{ query: Query<AssetFilter>, format: 'json'\|'csv', projection: string[], purpose }` → `JobView` |
| `getJob` | `GET /jobs/:id` | `asset.job:read` | — | `{ id, cursor?, limit? }` → `JobView` |
| `downloadExport` | `GET /exports/:id/content` | `asset:export` | — | `{ id }` → `{ manifest: ExportManifest; body: ReadableStream<Uint8Array> }` |
| `cancelJob` | `POST /jobs/:id/cancel` | `asset.job:manage` | J | `{ id, reason }` → `JobView` |
| `getOperation` | `GET /operations/:id` | `asset.job:read` | — | `{ id }` → `Receipt<unknown>` |
| `listAuthority` | `GET /authority` | `asset.integration:manage` | — | `Query<{ slice?, status? }>` → `Page<Authority>` |
| `changeAuthority` | `POST /authority` | `asset.integration:manage` | — | `{ population, slice, providerId?, mode, mapping, proof: CutoverProof }` → `JobView` |
| `acceptSourceEvidence` | `POST /integrations/observations` | `asset.integration:ingest` | — | `SourceEvidenceInput & { observation?: Observation; confirmation?: OwnerConfirmation }` → `{ factId?: Id; conflictId?: Id }` |
| `listConflicts` | `GET /conflicts` | `asset:reconcile` | — | `Query<{ assetId?, status?, owner? }>` → `Page<Conflict>` |
| `resolveConflict` | `POST /conflicts/:id/actions` | `asset:reconcile` | C | `{ id, action: 'confirm'\|'correct'\|'compensate', proofRef, reason }` → `Conflict` |
| `getSettings` | `GET /settings` | `asset.settings:read` | — | `{}` → `{ values, revision, provenance }` |
| `changeSettings` | `POST /settings` | `asset.settings:manage` | — | `{ patch: Record<string, unknown>, settingsRevision: string, approvalRef? }` → `{ state: 'effective'\|'pending', revision }` |
| `getReport` | `GET /reports/:report` | `asset.report:read` | — | `ReportQuery` → `ReportPage` |
| `requestDisposition` | `POST /dispositions` | `asset.privacy:manage` | — | `{ action: 'hold'\|'restrict'\|'release'\|'erase', instructionRef, assetIds: Id[] }` → `JobView` |
| `runMaintenance` | `POST /maintenance` | `asset:operate` | — | `{ kind: 'due-scan'\|'reconcile'\|'retention', limit? }` → `JobView` |
| `getHealth` | `GET /health` | `asset:operate` | — | `{}` → `Health` |

`assignAsset` is `holdAllocation` and `confirmAllocation` in one atomic commit, for populations not managed by Booking. `changeSettings` carries Configuration's opaque revision as `settingsRevision`; a stale value returns `asset.stale-revision`.

```ts
interface ReadInput { id: Id; fields?: string[]; asOf?: Instant; knownAt?: Instant }
interface AssetFilter { label?: string; identifier?: { scheme: string; issuer: string; value: string }; typeIds?: Id[]; stage?: Stage[]; condition?: Condition[]; validity?: Validity[]; managerRef?: OpaqueId; custodianRef?: OpaqueId; assigneeRef?: OpaqueId; placementRef?: OpaqueId; dueFrom?: Instant; dueTo?: Instant; availability?: Availability[]; externalStatus?: Authority['status'][]; text?: string }  // arrays <= 20; text requires search
interface TypeKey { typeId: Id; revision: number }
interface TypeMigration { fromRevision: number; map: Record<string, string | null>; defaults: Record<string, AttributeValue> }
type RegisterInput = Pick<AssetRecord, 'label'|'name'|'typeId'|'description'|'attributes'|'identifiers'|'productRef'> & { evidence?: Omit<Evidence, 'assetId'|'subject'>[]; duplicateAcknowledgement?: Id[] }
interface UpdateInput { id: Id; label?: string; name?: string; description?: string; attributes?: Record<string, AttributeValue | null>; identifiers?: Identifier[]; productRef?: QualifiedRef | null; typeMigration?: TypeKey }
type TransitionInput = { id: Id; effectiveAt: Instant; evidenceIds: Id[]; reason: string } & (
  | { action: 'register'|'activate'|'suspend'|'reinstate'|'archive' }
  | { action: 'retire'; disposition: DispositionReason }
  | { action: 'restore'; to: 'retired'|'registered' })
interface AllocationInput { id: Id; rightId?: Id; target: QualifiedRef; interval: Interval; quantity: number; purpose: string; territory?: string; bookingRef?: QualifiedRef }
interface AvailabilityQuery { id: Id; interval: Interval; purpose: string; quantity: number; target?: QualifiedRef; territory?: string; suitability?: ObservationKind[] }
interface AvailabilityAnswer { availability: Availability; remaining?: number | 'unlimited'; reasons: SafeReason[]; asOf: Instant; assetRevision: number; validUntil: Instant; coverage: Coverage }
interface HistoryFilter { basis: 'effective'|'recorded'; from?: Instant; to?: Instant; factKinds?: string[] }
interface HistoryFact { factId: Id; factKind: string; effectiveAt: Instant; recordedAt: Instant; actor?: OpaqueId; source?: QualifiedRef; revision: number; supersedes?: number; before?: object; after?: object; reason?: string }
interface CutoverProof { sourceRevision: string; counts: number; mappingDigest: string; sampleRefs: string[]; sourceConfirmation: OwnerConfirmation }
interface Health { readiness: Readiness; backlog: { outbox: number; auditPending: number; jobs: number; conflicts: number }; oldestPendingSeconds: number; coverage: Coverage; asOf: Instant }
```

### Behaviour and invariants

**Registration and types.** Seven built-in types, one per `AssetFamily`, exist in every installation. A published type revision is immutable; changing it creates the next revision and never reinterprets existing records. Migration is explicit, validated against the existing population, previewed and applied only with `typeMigration`. `registerAsset` creates `draft`. A duplicate label, or a duplicate identifier whose scheme is `unique`, returns `asset.duplicate`; possible duplicates on non-unique identifiers also return `asset.duplicate` until their ids are listed in `duplicateAcknowledgement`, which only the caller's own scope can supply. Nothing is merged automatically. `resolveDuplicate` keeps both identities, marks one `aliasOf` the canonical asset and reconciles relationships, allocations and evidence in one commit, refusing while that would exceed capacity or leave two live physical units.

**Lifecycle.**

| From | Action | To | Preconditions |
|---|---|---|---|
| `draft` | `register` | `registered` | Required fields and `registered` evidence; duplicates resolved |
| `registered` | `activate` | `active` | Verified management relationship, `active` evidence, required checks passed, no blocking restriction |
| `active` | `suspend` | `suspended` | Reason |
| `suspended` | `reinstate` | `active` | Every activation precondition again |
| `registered`, `active`, `suspended` | `retire` | `retired` | Disposition evidence; no `held` or `accepted` allocation; no handover in `released`, `accepted` or `reconciliation-required` |
| `retired` | `archive` | `archived` | No open operational job or handover; open obligations are listed and survive |
| `archived` | `restore` (`to: 'retired'`) | `retired` | Reason; for review |
| `retired` | `restore` (`to: 'registered'`) | `registered` | Verified recovery or reacquisition evidence and reason; genuine disposition history remains |

Any other transition returns `asset.invalid-transition`. Retirement never deletes history. `active` does not mean available.

**Eligibility and availability.** Derived at each commitment, never stored as authority, in this order:

1. Prohibition gives `unavailable`: stage is not `active`; an active restriction overlaps the interval; condition `unserviceable`; validity `invalid` or `expired`; a referenced right is revoked, expired or disputed, or its purpose, territory or eligible subjects exclude the request; a blocking obligation is overdue.
2. Otherwise missing essential evidence gives `unknown`: no verified control or right covering the whole interval; a required check without a passing result valid through the interval end; external qualification older than `asset.source-max-age-minutes`; unqualified time.
3. Otherwise capacity decides: `available` if the requested quantity fits at every instant; `limited` if only part fits; `unavailable` if none does.

`unknown`, `limited` and `unavailable` never support a commitment for the requested quantity. A missing observation is unknown, never pass. Non-blocking overdue items stay visible without prohibiting use unless applicable policy says otherwise. Reasons: `not-active`, `restricted`, `condition`, `right-invalid`, `right-scope`, `obligation-overdue`, `evidence-missing`, `evidence-stale`, `time-unqualified`, `capacity`.

**Allocation.** Effective capacity is 1 for an `exclusive` type, otherwise the right's `capacity`, and never more than either. At every instant of the interval, the sum of overlapping `accepted` and unexpired `held` quantities plus the request must not exceed it; concurrent requests and multiple processes cannot break this.

| State | Next | By |
|---|---|---|
| `held` | `accepted` | `confirmAllocation` before `holdExpiresAt`, with every check repeated |
| `held` | `cancelled` | `releaseAllocation` (`cancel`) |
| `held` | `expired` | Time; evaluated live, whether or not a task has run |
| `accepted` | `released` | `releaseAllocation` (`release`, or `return` with custody and `condition`) |
| `accepted` | `cancelled` | `releaseAllocation` (`cancel`) before the interval starts |

`holdExpiresAt` is the commit time plus `asset.hold-minutes`, independent of the use interval. An expired hold cannot be confirmed. Release, cancel and expiry are idempotent. Shortening or revoking a right, or imposing a restriction, blocks dependent use at once, leaves existing allocations recorded and flags them `reconciliation-required` through `asset.reconciliation-changed`; Asset does not silently release an active use. In a Booking-managed population, confirmation and assignment require a verified `bookingRef` unless the interval is explicitly excluded.

**Relationships and composition.** Claims of different kinds may overlap. Two verified exclusive managers or custodians for overlapping intervals, or verified title shares above 100 within one title basis, are refused (`asset.policy-conflict`) or recorded `disputed`, as requested; they are never silently reconciled. A component has one physical parent at an instant; cycles are refused; membership conveys no ownership, access or financial treatment. Replacing a component ends the old link and creates the new one atomically. A blocking condition propagates only to declared `dependentFunctions`.

**Observations.** `measuredAt` must not be in the future. A lower cumulative meter value requires `reset: true` or a correction. A failed safety check (a `requiredChecks` kind) or a verified recall creates a `safety` restriction in the same commit. `unknown` never clears a restriction.

**Obligations.** `dueStatus` is derived from qualified time or the latest accepted meter reading; with neither it is `unknown`. Completion requires a matching passing observation or evidence. Recurrence computes the next occurrence from the stated anchor (`fixed`) or completion (`completion`), with month-end clamping and Clock's civil-time rules. Completing renewal records the verified new interval; it creates no legal renewal and removes no unrelated restriction.

**Restrictions.** Effective at commit. `active` becomes `suspended` when a `safety`, `legal`, `lost` or `reconciliation` restriction is imposed. Release requires evidence meeting `releaseCriteria`, any required procedure, and affects only the named restriction. No operation releases a restriction as a side effect. Safety and statutory holds cannot be overridden by generic approval. Release never reinstates; call `transitionAsset`.

**Time and history.** Effective and recorded time are separate. `asOf` selects effective time, `knownAt` recorded time. `correctFact` appends a superseding fact with a reason; the original remains visible as known at its recorded time. Correct wrong data; do not undo a real event. Times without an offset are refused; local dates keep their zone; ambiguous or nonexistent local times are refused.

**Handovers.**

| State | Action | Next |
|---|---|---|
| `proposed` | `reserve` (source) | `reserved` |
| `reserved` | `release` (source) | `released` |
| `released` | `accept` (destination) | `accepted` |
| `accepted` | `complete` (destination, with condition and effective time) | `completed` |
| `proposed`, `reserved` | `cancel` | `cancelled` |
| `released`, `accepted` | `compensate` (both parties) | `cancelled` |
| `released`, `accepted` | deadline passed, contradiction or unknown owner outcome | `reconciliation-required` |

Each action requires the responsible owner's confirmation bound to the handover's correlation; retries are queried, not repeated blindly. While in transit, custody shows `in-transit` with the last confirmed custodian and intended recipient. A custody handover changes neither title nor ownership scope. Nothing re-enables use on timeout.

*Stock conversion (Inventory).* Inbound: Inventory reserves the serialised unit and confirms removal (`release`); Asset may hold a non-active candidate and activates only after that confirmation and its own checks. Outbound: Asset first suspends use and closes allocations, then Inventory confirms receipt. After `release`, the unit stays unavailable on both sides until completion or an authorised compensating return.

*Cross-scope transfer.* Never a change to a row's tenant. The source authorises a minimal offer; the destination creates its own id and provenance link after its own approval. `permanent: false` keeps source authority and grants a scoped recipient view only. `permanent: true` closes source operational authority before destination activation; uncertain release keeps the destination inactive. Each party sees only its own records and explicitly disclosed evidence, and either may refuse. The initiator cannot confirm for the other party.

**External authority.** One active mode per population and slice; overlapping selectors are refused. Cut-over freezes affected writes, inventories mappings and source revisions, reconciles in-flight requests, verifies counts, identifiers and samples, records source confirmation and switches atomically; failure keeps the previous authority or freezes affected writes, and rollback requires verified reconciliation. Inputs with unknown keys, conflicting revisions, malformed values or an unauthorised population are quarantined. Older source versions never regress current facts. External evidence never releases a restriction by itself. While an authoritative provider is unavailable, affected changes are `pending` or refused; native operations continue.

### Atomicity, idempotency and concurrency

One command commits its aggregate revision, related capacity and relationship invariants, history, operation receipt and outbox entry in one local transaction, or nothing. No provider call or foreign write occurs inside it, and no distributed transaction is claimed. Authority and evidence are revalidated immediately before commit.

`idempotencyKey` is 16–128 characters of `[A-Za-z0-9._:-]`. The fingerprint is SHA-256 over the RFC 8785 canonical JSON of `{ operation, scope, principalId, input, expectedRevision, procedureRefs }`. The same scope, principal, operation, key and fingerprint returns the original receipt after a fresh disclosure check; a different fingerprint returns `asset.idempotency-conflict`. Receipts last at least 30 days, longer while unresolved; a key known only as expired returns `asset.idempotency-conflict`, not a new effect.

A timeout or lost response is not a rollback: call `getOperation`, or repeat the identical command. Cancellation before commit gives `not_committed`; after commit it has no effect on the commit. `rejected`, `not_committed`, `committed`, `cancelled`, `pending` and `uncertain` are never conflated.

### Jobs, import, export and reports

| Item | Guarantee |
|---|---|
| Jobs | Leased for at most 5 minutes, renewed only with progress; 30-minute execution slices; 100 records per batch; at most 5 attempts with exponential 1–60 minute back-off, then `failed`; uncertain external effects are queried before retry |
| Cancel | Stops further effects; committed rows stay, with per-row outcomes |
| Import | JSON array or CSV (UTF-8, header row), at most 20 MiB streamed and `asset.import-rows`. Preview changes no business data. Commit writes each selected valid row separately with its own receipt; there is no batch atomicity and no silent truncation. Import verifies no claim, changes no stage beyond `draft` and grants nothing. Ordinary import assigns local ids and keeps source ids as provenance |
| Export | JSON or CSV of an authorised projection, at most `asset.export-rows`; a larger result is refused with `asset.limit`. CSV cells beginning `=`, `+`, `-`, `@`, tab or carriage return are prefixed with `'`. Without `storage`, content is produced at download time and the manifest's `asOf` is that time; with it, the job retains bytes until expiry. No public links; access is rechecked at download |

```ts
type ColumnMapping = Record<string /* source column */, string /* RegisterInput path, e.g. 'attributes.colour' */>
interface ExportManifest { format: 'json'|'csv'; schemaVersion: 1; scope: Scope; asOf: Instant; filter: AssetFilter; projection: string[]; rows: number; completeness: Coverage; omissions: string[]; sourceRevision: string; sha256?: string }
type ReportName = 'register'|'availability'|'utilisation'|'due'|'inspection-failures'|'custody'|'entitlement-capacity'|'maintenance-downtime'|'disposition'|'reconciliation'
interface ReportQuery { report: ReportName; from: Instant; to: Instant; groupBy?: ('type'|'period'|'group'|'placement'|'condition'|'status'|'currency'|'valuation-kind')[]; filter?: AssetFilter; cursor?: string; limit?: number }
interface ReportPage { items: { dimensions: Record<string, string>; measures: Record<string, number | Decimal | 'unknown' | 'suppressed'> }[]; nextCursor?: string; asOf: Instant; coverage: Coverage; sourceRevision: string; missing: string[] }
```

Assets are counted once. Utilisation is confirmed allocation duration divided by eligible duration, `unknown` when the denominator is unknown. Currencies and valuation kinds are never aggregated together. Groups of fewer than five assets are `suppressed` where their measures would disclose a protected value the caller cannot read directly.

### Paging and queries

Sort by the chosen key then `id`; history by effective or recorded instant then `id`; jobs and handovers by recorded time then `id`. A cursor is opaque, unguessable, bound to scope, filters and watermark, expires after 15 minutes and never exposes protected values. A changed scope or query invalidates it (`asset.stale-revision`). Over HTTP, filters are typed query parameters (repeated for arrays, dotted for nested values); no expressions.

### Limits and performance

| Limit | Value |
|---|---|
| Command body | 1 MiB (import preview 20 MiB) |
| Page | default 25, maximum 100; 20 filter values per facet |
| Jobs | 10 per tenant, 2 per caller |
| Reference workload | 100,000 assets per tenant, 1,000,000 history rows, 50 concurrent users, 20 reads and 5 writes per second |
| Target latency | p95 ≤ 500 ms for indexed scoped detail, list and eligibility; ≤ 1 s for a native mutation excluding external evidence; on PostgreSQL with 4 vCPU, 8 GiB and ≤ 10 ms round trip |
| Recovery | At most 24 hours of data loss and 4 hours to restore, unless deployment policy is stricter |
| Scheduled work | Due scan every 15 minutes; reconciliation and retention daily |

Excess returns `asset.limit` with `retryAfterSeconds` where known, before persistence. Safety restrictions are never delayed by export or job load. These are acceptance targets, not measured results.

### Errors

Source `asset`, Error Normalisation schema 1; export `ASSET_ERROR_CATALOGUE`. The code is also the message key.

| Code | Category | Outcome; retry | HTTP |
|---|---|---|---|
| `asset.invalid-input` | invalid | rejected; correct (`field`) | 400 |
| `asset.unauthenticated` | unauthenticated | rejected; authenticate | 401 |
| `asset.forbidden` | forbidden | rejected; conditional (step-up, `reason: 'step-up'`) | 403 |
| `asset.not-found` | not_found | rejected; no — absent and concealed are identical | 404 |
| `asset.duplicate` | conflict | rejected; conditional | 409 |
| `asset.stale-revision` | conflict | rejected; re-read | 409 |
| `asset.idempotency-conflict` | conflict | rejected; conditional | 409 |
| `asset.invalid-transition` | conflict | rejected; no until state changes | 409 |
| `asset.capacity-conflict` | conflict | rejected; conditional — no other assignee disclosed | 409 |
| `asset.restricted` | conflict | rejected; conditional | 409 |
| `asset.evidence-required` | conflict | rejected or pending; conditional | 409 |
| `asset.handover-conflict` | conflict | pending or uncertain; conditional | 409 |
| `asset.authority-conflict` | conflict | pending or rejected; conditional | 409 |
| `asset.policy-conflict` | conflict | rejected; conditional | 409 |
| `asset.retention-hold` | conflict | rejected; no | 409 |
| `asset.cancelled` | conflict | cancelled; no | 409 |
| `asset.limit` | throttled | rejected; conditional | 429 |
| `asset.dependency-unavailable` | unavailable | not_committed or pending; conditional | 503 |
| `asset.time-unavailable` | unavailable | rejected; conditional | 503 |
| `asset.audit-pending` | unavailable | pending; conditional | 503, or 202 with a pending receipt |
| `asset.operation-uncertain` | unavailable | uncertain; look up `reference` | 503 |
| `asset.internal` | internal | unknown; look up | 500 |

`SafeReason` is a closed string union: the availability reasons above plus `step-up`, `state`, `obligation`, `procedure-required`, `procedure-invalid`, `source-conflict`, `provider-pending`, `quarantined`. Errors never carry other scopes' existence, provider messages, stacks, queries or secrets.

### HTTP

JSON over `/api/asset/v1`, registered only by authorised host composition. Command body `{ input, expectedRevision?, procedureRefs? }` (path id overrides must match `input.id`), key in `Idempotency-Key`, optional `x-correlation-id` (UUID). Success bodies are the `Receipt` or query value: 200 reads and changes, 201 creation, 202 accepted but incomplete (receipt `pending`). Failures are RFC 9457 `application/problem+json`: `{ type: 'about:blank', title, status, code, messageKey, correlationId, outcome, retry, field?, reason?, reference?, retryAfterSeconds? }`. State-changing browser requests require a trusted server session and a matching `Origin`. Responses are `Cache-Control: no-store`. Missing authentication is 401; `getAsset` on an unreadable or absent asset is 404.

`runtime.contributions.api` is an API Gateway `SourceContribution` (`source: 'asset'`, `apiVersion: 'v1'`, `access.mode: 'human'` or `'workload'` with the permission above, `procedure: 'source-managed'`, idempotency retention 2592000 seconds). `errorStatuses` omits 500, which the gateway supplies. Gateway checks never replace Asset's own.

### Events

Committed changes are written to Asset's outbox in the same transaction and published by `relay` at least once, in aggregate-revision order where possible.

```ts
type AssetEventType =
  | 'asset.registered' | 'asset.identity-corrected' | 'asset.type-changed' | 'asset.relationship-changed'
  | 'asset.right-changed' | 'asset.allocation-changed' | 'asset.handover-changed' | 'asset.component-changed'
  | 'asset.observation-recorded' | 'asset.obligation-changed' | 'asset.obligation-due' | 'asset.restriction-changed'
  | 'asset.lifecycle-changed' | 'asset.evidence-changed' | 'asset.valuation-recorded' | 'asset.authority-changed'
  | 'asset.reconciliation-changed' | 'asset.disposition-changed'
interface AssetEvent {
  eventId: Id; source: 'asset'; type: AssetEventType; version: 1
  installationId: Id; tenantId: OpaqueId | null; owningGroupId: OpaqueId
  assetId: Id | null; factId: Id | null; aggregateRevision: number
  correlationId: string; causationId: Id | null
  effectiveAt: Instant; recordedAt: Instant; outcome: 'committed'
  change: 'created'|'updated'|'ended'|'released'|'imposed'|'due'|'conflicted'|'disposed'
}
```

Events carry no names, serials, values, parties or other business payload; consumers query authorised detail. Consumers deduplicate by `eventId`; a revision gap prompts reconciliation and is never replayed as a command. `asset.obligation-due` occurs once per obligation occurrence and threshold. Delivery is not proof of consumption.

```ts
interface IncomingEvent { eventId: string; source: string; type: string; version: number; scope: Scope; subject: QualifiedRef; payload: unknown }
```

Only host-declared subscriptions for a selected owner, population and schema are accepted; they qualify evidence and never execute an arbitrary command.

### Accountable evidence

`runtime.contributions.auditDefinitions` declares these `AuditType` values, each version 1 with source `asset`, for host registration with Audit. Audit fixes one capture tier per definition, so critical cases have their own type.

| Tier | Types (prefix `asset.audit.`) |
|---|---|
| standard | `registration`, `observation`, `obligation`, `allocation`, `lifecycle` |
| controlled | `identity`, `relationship`, `right`, `custody`, `restriction`, `valuation`, `evidence`, `transfer`, `authority`, `policy`, `bulk`, `disposition`, `protected-read`, `denied`, `reconciliation` |
| critical | `transfer-critical` (permanent transfer), `lifecycle-critical` (disposal), `authority-critical` (cut-over), `disposition-critical` (destructive), `policy-critical` (weakening), `restriction-critical` (exceptional safety release) |

```ts
type AuditType = `asset.audit.${string}`
interface AuditDefinition { source: 'asset'; type: AuditType; version: 1; captureTier: 'standard'|'controlled'|'critical'; family: number; purpose: string; sensitivity: string; allowedOutcomes: string[]; allowedActors: ('human'|'service')[] }
interface AuditFact { sourceEventId: Id; type: AuditType; version: 1; scope: Scope; actorId: OpaqueId | 'unknown'; actorKind: 'human'|'service'; targetType: string; targetId: Id; outcome: 'attempted'|'denied'|'authorised'|'committed'|'failed'|'cancelled'|'unconfirmed'|'pending'; occurrenceTime: Instant; observationTime: Instant; correlationId: string; policyRevision: string; procedureRef?: string; sourceRevision?: number }
```

- *Standard and controlled:* the change commits with its evidence in the outbox. Controlled evidence must be accepted within the capture deadline (15 minutes by default); a breach is escalated and suspends further high-risk commitments on the asset until reconciled.
- *Critical:* Asset durably records the intent, obtains Audit acceptance of `authorised`, then commits and records `committed`. Without acceptance the receipt is `pending` with `asset.audit-pending` and nothing is applied.
- *Safety restriction:* always commits at once, even if Audit is unavailable; capture is retried and escalated. Nothing is released on that basis.
- Protected reads of title, rights, value, location or evidence detail are recorded as `protected-read`.

Evidence carries opaque identifiers only. Business result, hand-off and independent receipt are distinct.

### Diagnostics and telemetry

```ts
interface DiagnosticFact { code: `asset.log.${string}`; severity: 'info'|'warning'|'error'|'critical'; operationClass: string; stage?: string; correlationId: string; durationMs?: number; count?: number; errorCode?: AssetErrorCode; retryState?: string }
```

The names are `validation`, `conflict`, `access-denied`, `dependency`, `persistence`, `time`, `outbox`, `audit-deadline`, `job`, `source-conflict`, `recovery`, `readiness`, `limit`, `unexpected`. No query text, names, serials, keys, locations, values or payloads. Signals are latency, throughput, availability, failures, pending age, job depth, outbox and audit delay, reconciliation backlog and capacity, with low-cardinality labels and never asset ids.

### Contributions

```ts
interface AssetContributions {
  permissions: readonly { name: AssetPermission; description: string; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change' }[]
  settings: readonly SettingDeclaration[]
  auditDefinitions: readonly AuditDefinition[]
  events: readonly { type: AssetEventType; version: 1; schema: object }[]
  errors: Catalogue                       // @nuxt-layers/error-normalisation
  api: SourceContribution                 // API Gateway shape; only when http is true
  discovery: AssetDiscoverySource
  reporting: AssetReportSource
  help: readonly { key: string; audience: 'user'|'administrator'|'operator'|'developer'; locale: string; path: string }[]
  messages: Record<string /* locale */, Record<string, string>>
  navigation: readonly { key: string; path: string; labelKey: string; permission: AssetPermission; group: 'work'|'analysis'|'administration' }[]
}
interface SettingDeclaration { key: string; owner: 'asset'; version: 1; scopes: readonly ('platform'|'tenant'|'group')[]; visibility: 'server'; sensitivity: 'organisational'; risk: 'low'|'medium'|'high'|'critical'; default: unknown; schema: object; validate(input: { value: unknown }): Promise<boolean> }
interface DiscoveryItem { id: Id; scope: Scope; title: string; typeClass: AssetFamily; version: number; visibility: 'scoped'; freshAt: Instant }
interface AssetDiscoverySource {
  changes(context: TrustedContext, input: { after?: string; limit?: number }): Promise<Result<{ upserts: DiscoveryItem[]; withdrawals: Id[]; next?: string; coverage: Coverage }>>
  authorise(context: TrustedContext, ids: Id[]): Promise<Result<Id[]>>   // the ids the caller may see now; at most 100
}
interface AssetReportSource { report(context: TrustedContext, query: ReportQuery): Promise<Result<ReportPage>> }
```

`validate` is pure and calls no provider. Discovery holds only safe title and class; it must call `authorise` before showing any result. Neither source exposes database access or unscoped counts.

## Permissions

Declared to Authorisation. The resource `type` is the part before the colon; `owningGroupId` is the record's owning group (the platform group for installation records). Sensitive fields and actions additionally require their own permission.

| Permission | Risk | Effect | Guards |
|---|---|---|---|
| `asset:read` | low | view | Register, current facts, types |
| `asset.history:read` | low | view | Retained history |
| `asset.report:read` | low | view | Reports |
| `asset.job:read` | low | view | Jobs and operation receipts |
| `asset.evidence:read` | high | view | Evidence |
| `asset.rights:read` | high | view | Rights |
| `asset.value:read` | high | view | Valuations |
| `asset.transfer:read` | high | view | Handovers |
| `asset.settings:read` | high | view | Settings |
| `asset:register` | medium | change | Registration |
| `asset:manage` | medium | change | Description, classification |
| `asset:allocate` | medium | change | Allocation, assignment, return |
| `asset:observe` | medium | change | Observations |
| `asset:maintain` | medium | change | Obligations |
| `asset:verify` | high | change | Verification (qualified evidence) |
| `asset.relationship:manage` | high | change | Relationships, components |
| `asset.rights:manage` | high | change | Rights |
| `asset.evidence:manage` | high | change | Evidence associations |
| `asset.value:manage` | high | change | Valuations |
| `asset:restrict` | high | change | Impose restrictions |
| `asset.lifecycle:manage` | high | change | Transitions |
| `asset:import` | high | change | Import |
| `asset.job:manage` | high | change | Cancel jobs |
| `asset:reconcile` | high | change | Conflicts and recovery |
| `asset.integration:ingest` | high | change | Authenticated inbound evidence (service credential) |
| `asset:operate` | high | change | Health and maintenance; no register access |
| `asset.restriction:release` | critical | change | Release restrictions |
| `asset.transfer:manage` | critical | change | Handovers |
| `asset.integration:manage` | critical | change | Authority bindings and cut-over |
| `asset:export` | critical | change | Export |
| `asset:correct` | critical | change | Corrections, duplicate resolution |
| `asset.settings:manage` | critical | change | Types and settings; cannot relax platform floors |
| `asset.privacy:manage` | critical | change | Hold, restriction and erasure under an authoritative instruction |

Every protected operation, job, export, event intake and HTTP request uses a current trusted caller, an active authorised scope and a live decision. Nothing is inherited from a parent tenant, account, organisation, parent asset, legal title, employment, payment or platform operator. High and critical permissions need exact grants. There is no anonymous access.

### Assurance and procedures

Permanent disposal or transfer, bulk sensitive disclosure, external authority change, exceptional or safety release, destructive disposition and policy weakening require phishing-resistant authentication no older than 300 seconds (`assurance.phishingResistantAt`), in addition to the decision. If that instant is unavailable, refuse with `asset.forbidden`, `reason: 'step-up'`. Services never perform these operations on their own authority: a service acts on a bounded intent bound to a verified human decision.

Where `asset.approval-rules` requires a procedure, `procedures.verify` must return `approved` for the exact intent digest (the command fingerprint), actor, target, source revision and policy, unexpired and with an unused `replayId`, immediately before commit. A changed intent, revoked authority or expired decision needs new approval. The initiator may not be an approver for bilateral transfer, exceptional safety release, destructive disposition or authority cut-over where independent approval is required. Asset keeps only outcome and provenance.

### Privacy and security

Scope is applied before selection, including facets, counts and cursors. Personal placement and assignment detail is minimised; location tracking is not provided. Serials, licence terms, values and operational security details are protected fields. Licence keys, credentials, raw contracts and telemetry are refused. Inputs are validated, output encoded and CSV made formula-safe; arbitrary URLs and executable fields are refused; callbacks are authenticated and replay-checked. Data is encrypted in transit and at rest; secrets come from the host.

Ordinary history is kept `asset.retention-years` after retirement, subject to a lawful basis; ended personal assignment detail is reviewed after `asset.personal-review-months`. Active duties and holds are never deleted automatically. Privacy requests return precise protected, retained and erased results with reasons; erasure removes identifying fields while keeping lawful non-personal lineage, propagates withdrawal to derived owners and is reapplied to restored backups before disclosure. Immediate removal from protected backups or independently held evidence is not promised.

## Screens

Optional. Enabled with `{ presentation: true }`; `asset.presentation: false` in `nuxt.config.ts` or omitting the layer switches it off with the core unchanged. `asset.routePrefix` defaults to `/assets`; the host owns navigation, shell and placement. Screens use `@nuxt-layers/ui` components and Theme Manager semantic tokens only, call the public operations and decide nothing.

| Screen / path | Help key | Operations | Permissions |
|---|---|---|---|
| Register `/` | `asset.screen.register` | `listAssets`, `listTypes`, `registerAsset`, `requestExport` | read, register, export |
| Detail `/:id` | `asset.screen.detail` | `getAsset`, `updateAsset`, `verifyAsset`, the list and record operations for each permitted section | field permissions |
| Register and edit `/new`, `/:id/edit` | `asset.screen.edit` | `registerAsset`, `updateAsset`, `resolveDuplicate`, `verifyAsset`, `transitionAsset` | register, manage, correct, verify, lifecycle |
| Allocate `/:id/allocate` | `asset.screen.allocate` | `checkAvailability`, `holdAllocation`, `confirmAllocation`, `releaseAllocation`, `assignAsset`, `recordObservation` | read, allocate, observe |
| Stewardship `/:id/stewardship` | `asset.screen.stewardship` | relationships, `recordRight`, `linkComponent`, `startHandover`, `progressHandover`, `associateEvidence` | corresponding |
| Maintenance `/maintenance` | `asset.screen.maintenance` | obligations, `recordObservation`, restrictions, `recordRight` | maintain, observe, restrict, release, rights |
| Transfers `/transfers` | `asset.screen.transfers` | handovers, `resolveConflict` | transfer, reconcile |
| History `/:id/history` | `asset.screen.history` | `listHistory`, `correctFact`, `transitionAsset`, `requestDisposition` | history, correct, lifecycle, privacy |
| Reports `/reports` | `asset.screen.reports` | `getReport`, `requestExport` | report, export |
| Import and export `/exchange` | `asset.screen.exchange` | `previewImport`, `commitImport`, `requestExport`, `getJob`, `downloadExport`, `cancelJob` | import, export, job |
| Settings `/settings` | `asset.screen.settings` | `listTypes`, `saveType`, `getSettings`, `changeSettings` | settings |
| Integrations `/integrations` | `asset.screen.integrations` | authority and conflict operations, `getJob` | integration, reconcile, job |
| Operations `/operations` | `asset.screen.operations` | `getHealth`, `getOperation`, `getJob`, `runMaintenance`, `cancelJob` | operate, job |

### Embeddable components and client

| Component | Props | Events |
|---|---|---|
| `AssetWorkspace` | `section?: string` | `navigate(path: string)` |
| `AssetPicker` | `modelValue?: Id; filter?: AssetFilter; disabled?: boolean` | `update:modelValue(id: Id \| undefined)` |
| `AssetSummaryCard` | `assetId: Id` | `open(id: Id)` |
| `AssetAvailabilityBadge` | `answer: AvailabilityAnswer` | none |
| `AssetDueList` | `filter?: { assetId?: Id; kind?: ObligationKind; responsible?: OpaqueId }` | `open(id: Id)` |
| `AssetSuitabilityPanel` | `assetId: Id; interval: Interval; purpose: string; checks: ObservationKind[]` | `answer(value: AvailabilityAnswer)` |

Each has a default slot-free rendering plus an `actions` slot on `AssetSummaryCard` receiving `{ asset: AssetView }`. `useAsset()` returns every `AssetService` query and command without the context argument, typed identically and calling the HTTP API; it is not an authorisation boundary.

### Interaction and accessibility requirements

WCAG 2.2 AA; keyboard and touch operation; targets at least 44 × 44 CSS px; semantic tables, labelled fields, focus management, announced errors and progress; status never by colour alone; light, dark and high-contrast modes; layouts usable at 320 to 1920 CSS px without page-level horizontal scrolling. Loading, empty, no-match, forbidden, unavailable, stale or unknown, pending, partial, failed and successful states are distinct. Success appears only after a committed receipt; pending disables duplicate submission. A conflict shows the current revision and preserves safe input. Irreversible actions need an explicit review. A scope change clears data, selections, drafts, cursors and subscriptions. Holds expire by server time, never a client timer. Verified, claimed, disputed and stale facts remain distinguishable.

Message keys are `asset.screen.<screen>.<token>`, `asset.<error-suffix>` and `asset.event.<event-suffix>`; initial locale `en-GB`, which is also the interface fallback. Keys are stable and never built from user input. Help topics `asset.topic.<register|types|claims|rights|custody|allocation|inspection|calibration|renewal|restrictions|transfer|stock-conversion|correction|retirement|evidence|import-export|reporting|privacy|configuration|integration|recovery|errors|consumer>` and the screen keys are contributed for the host's help surface; Asset has no help engine. Legal terms and user-entered text are never machine-translated automatically.

## Headless surface

Every operation, event, task and contribution works with no Nuxt, Vue or UI package. A host drawing its own screens must:

- send state-changing requests from a trusted origin with a server session, and never cache protected responses;
- generate one `idempotencyKey` per user intent and reuse it on retry;
- send back the revision it displayed, and on `asset.stale-revision` re-read and let the person review;
- show `pending`, `uncertain`, `unknown` and qualifications truthfully, never as success or availability;
- take reasons and permissions from answers, never infer them, and never reveal more than the response;
- clear protected data when scope or access changes;
- meet the interaction and accessibility requirements above.

## You will hit this

| Situation | What happens | Do this |
|---|---|---|
| A built-in role grants `*:view` | Asset's reads use the action `read`, so the role does not cover them | Name the Asset permissions in your roles; grant high and critical ones exactly |
| `stage: 'active'` | The asset may still be unavailable or unknown | Call `checkAvailability` for the interval, purpose and quantity |
| A scan or label resolves an asset | It is a lookup only, never proof of possession or access | Authorise every request |
| A restriction is released | The asset stays `suspended` | Call `transitionAsset` with `reinstate` |
| A hold is older than `holdExpiresAt` | Confirmation is refused, even if no task has run | Hold again |
| `expectedRevision` for an allocation, obligation or relationship | Child records can use the asset revision (column **Rev**) | Read the revision named for that operation |
| A service caller tries a critical operation | Refused | Bind the intent to a verified human decision |
| `text` search without Search | `asset.dependency-unavailable` | Use structured filters and exact identifiers |
| Importing "verified" data | Rows arrive unverified, stage `draft` | Verify through `verifyAsset` |
| Phishing-resistant time is not available from Authentication | Critical operations needing it are refused | Do not substitute another time |
| A transport timeout | The command may have committed | Look up the operation or repeat the identical command |

## Inter-artefact relationships

Each owner acts only on its own records, through its published contract or a qualified receipt. No shared tables, no private imports, no consumer adapter. Every exchange carries owner, scope, subject id, source revision, effective and recorded time, correlation, outcome and qualification; an unverified receipt authorises nothing. Where an owner has published no contract, the row states Asset's required behaviour only; it does not define the other artefact's interface.

| Owner | Direction and interface | Asset consumes | Asset provides | Failure, ordering |
|---|---|---|---|---|
| Inventory | Both; `ownerEvidence`, `progressHandover`, events | Reservation, removal, receipt, compensation confirmations with movement revision | Candidate, acceptance, retirement and return facts for the unit | Source confirms release before Asset activates; no conversion without it; uncertain units stay unavailable |
| Booking | Booking calls `checkAvailability`, `holdAllocation`, `confirmAllocation`, `releaseAllocation`; Asset verifies `bookingRef` | Reservation correlation, interval, quantity, outcome | Eligibility, hold, allocation and restriction facts | Booking commits its provisional reservation before calling; `ownerEvidence` verification never calls back into the initiating request |
| Accounting | Asset pushes through `accounting`; Accounting reads `listValuations`, `listAssets` | Qualified references and financial-control holds (as evidence or restrictions) | Acquisition, improvement, impairment indicator, disposal, right and expiry facts | One-way; a failure stays in the outbox; Asset infers no book value |
| Product, Order, Invoice, Billing, Policy | Qualified references | Version, consideration and binding-term references | Unit reference, lifecycle evidence, operational qualification | Recorded assertions remain qualified |
| Party, Location, Facility | Qualified references; `references.resolve` | Party, place and restriction references | Identity, custody, placement, suitability | Refuse placement or use that needs current proof |
| Logistics, Warehouse, Manufacturing | `ownerEvidence`, queries | Movement, receipt, release, completion evidence | Identity, suitability, availability, custody | No simulated confirmations |
| Quality, Verification | Queries, `recordObservation`, `acceptSourceEvidence` | Findings with authority and validity | Instrument identity, calibration and condition status | Unknown calibration blocks only the affected qualified operation |
| Task, Workflow, Notifications | `procedures`, `notices`, queries | Work results, approval outcomes, delivery receipts | Due work and intent | Due list remains; mandatory procedures are never bypassed |
| Publisher, Media, Storage | `references`, `storage` | Byte or document references and availability | Scoped association and purpose | No claim about inaccessible content |
| Integrations | `integrations`, `acceptSourceEvidence` | Authenticated mapped observations and outcomes | Sync requests, source facts, conflicts | External-authoritative changes pend or are refused |
| Search | Search consumes `discovery` | Query results (`search`) | Safe identities, visibility, withdrawals | Source rechecks access before exposure |
| Reporting, Office | Consume `reporting` and public queries | Query scope and filters | Scoped summaries and measures | Native reports remain |
| Audit, Logging, Observability | Asset pushes evidence, diagnostics, signals | Receipts | Definitions and facts | One-way; never recurse |

Dependencies are acyclic: Asset depends on platform contracts; domain consumers depend on Asset; where information flows both ways, one side is a call and the other a receipt or event that never waits on the caller. Configuration's `validate` is pure and Audit, Logging and Observability never call Asset.

## Consumed contracts and reconciliation

Status of each contract Asset consumes. "Outstanding" means a G2–G4 requirement, not a change to this contract's behaviour; if a provider cannot satisfy a port, that mode is not eligible.

| Provider | Position | Outstanding |
|---|---|---|
| Identity | Published target, contract 1 | Verify `standing` mapping to `resolveActor` and `describeGroup` |
| Authentication | Version 2 approved target; implementation is version 1 | `phishingResistantAt` is planned; until delivered, operations needing it are refused |
| Authorisation | Published, contract 4 | Built as a Nuxt layer; Asset's headless core binds by adapter. Installation records need a platform group |
| IAM Integration | `resolveCaller` and `decide` not offered yet | Host binds Authentication, Identity and Authorisation directly until offered |
| Clock | Published | Host supplies time-quality evidence |
| Audit | Development contract without a declared version | Confirm version, families and capture tiers |
| Configuration | Contract 1, acceptance pending | Confirm declaration and scope model |
| Cryptographic | Target only (`sha256-v1`) | Delivery |
| Error Normalisation | 0.1.0 implemented | None identified |
| Message Queue | Development 0.0.0 | Confirm `handoff` |
| Storage | Development contract | Confirm scoped put, get and remove |
| Accounting | Target contract | Reconcile `AccountingFact` with Accounting's `recordFact`: book and fact-kind mapping, quantities versus amounts, digest and source effect key |
| Location | Target contract | Asset keeps placement and custody; consumes place references |
| API Gateway | Target contract | Host consumes `contributions.api`; no runtime dependency |
| Theme Manager, UI | Development increments; no single-call theme composition | Presentation activation blocked until resolved |
| Logging, Observability, Privacy, Legal Compliance, Workflow, Scheduler, Integrations, Search, Caching, Verification, Notifications, Help, Localisation, Inventory, Booking, Product, Party, Facility, Logistics, Warehouse, Manufacturing, Quality, Order, Invoice, Billing, Task, Office, Reporting | No published contract | Each owner publishes a contract that satisfies the port or exchange above; reconcile then |

## Lifecycle, shutdown and recovery

`initialise` validates migrations, mandatory providers, effective settings, time and scope, declares permissions and audit definitions, recovers pending operations and reconciles the outbox before reporting `ready`. Liveness is separate from capability readiness. `shutdown` stops new jobs and claims, finishes bounded commits or releases leases, preserves receipts and checkpoints and closes only connections Asset owns. Refuse writes while persistence is unavailable; there is no in-memory fallback. After a restore, verify integrity, scope isolation, revision order, idempotency and outstanding holds, and reconcile external effects before resuming. No recovery is atomic across stores.

## Compatibility, versioning and deprecation

The contract follows semantic versioning with compatibility identifier `1.0.0` (the pre-release `1.0.0-target` may change before acceptance, with a changelog entry). Within a major version, additions are optional; names, meanings, outcomes, error codes, event schemas, permission names and identifiers do not change. A removed or renamed item is deprecated for at least one minor version before a major release. Migrations preserve ids, history, evidence, receipts and outbox checkpoints; incompatible versions are refused at composition. Consumers must tolerate new optional fields, new `SafeReason` values and new event types.

## Contract-conformant substitutes

Consumers may build before the implementation exists by writing test doubles of `AssetService` or the HTTP API from this document. A substitute must:

- reproduce permissions, scope isolation (identical `asset.not-found` for absent and concealed), revisions, idempotency and fingerprint conflicts, paging and cursor expiry;
- reproduce the lifecycle, allocation and handover state tables, hold expiry from a controllable clock, the eligibility order and its reasons;
- produce every documented error, `pending` and `uncertain` receipts, unavailable providers and stale settings;
- be importable only by tests, never ship in a production composition, never offer a permissive authorisation or identity fallback and never widen these types.

`@nuxt-layers/asset/testing` will provide the conformance suite run against substitutes and the implementation alike; it does not yet exist. Required scenarios include: a leased forklift with distinct title, operator and custodian; a seat-limited, territory-limited licence with expiry and revocation; restricted disposal by a charity with contested title; concurrent claims on one unit and on the last seats; a failed inspection that blocks use at once; unknown calibration; cross-tenant and parent-organisation denial.

A provider substitute is bound only in tests and must satisfy its port's failure rules.

## Consumer obligations

Build contexts from server-verified identity and scope; never from request bodies. Pass current revisions and one idempotency key per intent. Treat `pending`, `uncertain`, `unknown`, qualifications and `partial` coverage as not success. Authorise your own disclosure of anything you derive from Asset, and withdraw derived copies on withdrawal events. Deduplicate events by `eventId`. Never read Asset's tables, infer permission from data, or treat a recorded claim as a legal determination.

## Acceptance and verification

Nothing below has been executed. Verification follows the four gates of the development protocol.

| Gate | Condition |
|---|---|
| G2 | Every operation, type, state transition, error, event, setting, permission and contribution here is implemented and exported, typed and HTTP paths enforce identical rules, and `capability.json` and `infrastructure-requirements.json` match |
| G3 | Against real scoped PostgreSQL: the journeys and scenarios above; concurrency never exceeds capacity; replay has one effect; safety holds apply immediately; direct API, headless, screens, jobs and exports deny cross-scope, inherited and stale authority; restart, restore and reapplied erasure preserve guarantees; reporting and exchange limits; performance targets; screens reviewed at the stated widths, modes, input methods and WCAG 2.2 AA with owner visual approval |
| G4 | Real cooperating owners for selected modes (stock conversion, booking race and cancellation, bilateral transfer, external authority cut-over, rollback); absent-provider and partial-failure behaviour; host composition within the 50-line ceiling; compatible upgrade without consumer change |

Sources for terms and standards are listed in [RESOURCES.md](RESOURCES.md). No statement here is legal advice or certification of compliance with any asset, safety or data-protection law.

### Booking-managed owner evidence — dependency reconciliation

A Booking-managed allocation requires the existing ownerEvidence binding and verified reservation evidence for that particular mode. This is an independent source read-back contribution, not a dependency on the Booking package or its bootstrap. The provisional Booking transaction commits before dispatch and the verification path never calls back into the initiating allocation request. A verified committed intent proves only that stage, not final confirmation; final Booking confirmation follows the qualified Asset allocation. Refuse dependent firm use on missing, stale, mismatched or uncertain evidence; retain obligations for reconciliation. The proposed catalogue correction is architecture PR #191. No change to allocation/custody authority, permission or native operation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
