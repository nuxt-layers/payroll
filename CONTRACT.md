# Payroll public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/payroll` |
| Capability | `Payroll`, domain service capability; owns payroll information |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

Payroll works out what each worker is owed, gets it approved, tells the worker, and tracks that they and everyone else owed money from the run are paid and that the required returns are made. It ships **no statutory rule content**: calculation needs a qualified rule pack or calculator, and electronic filing needs a filing adapter.

The [conceptual design](RESOURCES.md#architecture) says what Payroll does, for whom and why. This contract says how to call it. Where they disagree, the design governs behaviour and ownership, and the difference is a contract defect.

| Contents |
|---|
| [1 Install](#1-install) · [2 Settings](#2-settings) · [3 Host passes](#3-host-passes) · [4 Client and server functions](#4-client-and-server-functions) · [5 Permissions](#5-permissions) |
| [6 Screens](#6-screens) · [7 Headless surface](#7-headless-surface) · [8 Data formats](#8-data-formats) · [9 Test substitutes](#9-test-substitutes) · [10 You will hit this](#10-you-will-hit-this) |

## 1. Install

```json
"@nuxt-layers/payroll": "github:nuxt-layers/payroll#master"
```

| Import | Gives |
|---|---|
| `@nuxt-layers/payroll` | Nuxt layer for the server API; all types, `composePayroll` and the declarations of §4.10. The named exports run without Nuxt |
| `@nuxt-layers/payroll/ui` | Optional second Nuxt layer: routes, components and messages. Needs `@nuxt-layers/ui` and Theme Manager (§6) |
| `@nuxt-layers/payroll/server` | Nitro helpers `registerPayroll`, `usePayroll` |
| `@nuxt-layers/payroll/bindings` | Factories that turn published provider services into the ports of §3 |
| `@nuxt-layers/payroll/client` | `usePayrollClient` |
| `@nuxt-layers/payroll/testing` | In-memory substitute, port substitutes and synthetic rule pack |
| `@nuxt-layers/payroll/help/*` | Help content |

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/payroll', '@nuxt-layers/payroll/ui']   // omit /ui for headless
})
```

```ts
// server/plugins/payroll.ts
import { composePayroll } from '@nuxt-layers/payroll'
import { bindAudit, bindAuthentication, bindAuthorisation, bindClock, bindConfiguration,
  bindCryptography, bindIdentity, bindParty } from '@nuxt-layers/payroll/bindings'
import { registerPayroll } from '@nuxt-layers/payroll/server'

export default defineNitroPlugin(async () => {
  const s = hostServices()                        // the host's own composed provider services
  const payroll = await composePayroll({
    installationId: s.installationId,
    ports: {
      database: s.pool, migrationDatabase: s.migrationPool,
      authentication: bindAuthentication(s.authentication), identity: bindIdentity(s.identity),
      authorisation: bindAuthorisation(s.authorisation, { producer: s.producer }), party: bindParty(s.party),
      clock: bindClock(s.clock), cryptography: bindCryptography(s.cryptographyOptions),
      configuration: bindConfiguration(s.configuration), audit: bindAudit(s.audit)
    }
  })
  await payroll.migrate()
  registerPayroll(payroll)
})
```

That is all the wiring the three authority modes need, within the [ADR-0012](RESOURCES.md#architecture) ceiling of 50 lines. Each optional port in §3 adds one line.

| Authority mode | Also needs | Example |
|---|---|---|
| `recorded` (default) | Nothing | `recordResults` with externally prepared results and evidence (§4.6) |
| `native` (default) | A qualified, published rule pack or a calculator | `importRulePack` → `validateRulePack` → `qualifyRulePack` → `publishRulePack`, then `calculateRun` |
| `external` | `payrollProviders`; `modes-allowed` includes `external` | `changeAuthority({ mode: 'external', providerConnectionRef })`, then `calculateRun` |

A minimal headless monthly run:

```ts
const run = await payroll.service.createRun(caller, { employerPayrollId, type: 'regular', periodId, idempotencyKey })
if (!run.ok) return run.error
await payroll.service.calculateRun(caller, { employerPayrollId, runId: run.value.record.id, idempotencyKey: k2 })
// poll getRun until state is 'calculated'; resolve exceptions; acknowledge warnings
await payroll.service.submitRun(caller, { employerPayrollId, runId, digest, expectedRevision, idempotencyKey: k3 })
await payroll.service.approveRun(approver, { employerPayrollId, runId, digest, expectedRevision, idempotencyKey: k4 })
```

## 2. Settings

No environment variables. `PAYROLL_SETTINGS` holds Configuration declarations (owner `payroll`, version 1, visibility `server`, sensitivity `organisational`, risk `high` for † keys and otherwise `low`, scopes `platform` and `tenant` as below). The host passes it to Configuration's composition; `composePayroll` registers the employer payroll resource context. Payroll keeps no settings store and holds no secrets in settings.

Precedence is employer payroll, tenant, installation (Configuration `platform` scope), default. An employer payroll is a Configuration resource context `{ owner: 'payroll', type: 'employer-payroll', id }` with `fallback: 'tenant'`; a personal group without a tenant uses platform values and defaults. For a key marked †, a lower scope may only make the inherited value stricter, and a looser value is refused.

| Key | Type and default | Scopes | Stricter |
|---|---|---|---|
| `payroll.personal-employers-enabled` † | boolean, `false` | platform, tenant | `false` |
| `payroll.modes-allowed` † | non-empty array of `native` `recorded` `external`; `['native','recorded']` | platform, tenant | subset |
| `payroll.tenant-rule-pack-import` † | boolean, `false` | platform, tenant | `false` |
| `payroll.independent-approval` † | boolean, `true`* | platform, tenant, employer | `true` |
| `payroll.independent-release` † | boolean, `true`* | platform, tenant, employer | `true` |
| `payroll.independent-destination-verification` † | boolean, `true`* | platform, tenant, employer | `true` |
| `payroll.destination-cooling-off-hours` † | integer 0–168, `24` | platform, tenant, employer | higher |
| `payroll.review-variance-percent` † | integer 1–100, `20` | tenant, employer | lower |
| `payroll.statement-issue-days-before-pay-date` | integer 0–7, `0` | tenant, employer | |
| `payroll.statement-show-employer-contributions` | boolean, `true` | tenant, employer | |
| `payroll.self-service-destination-proposals` † | boolean, `true` | platform, tenant, employer | `false` |
| `payroll.self-service-former-payee-months` | integer 0–120, `72` | tenant, employer | |
| `payroll.retention-minimum-years` † | integer 1–100, `7` | platform, tenant | higher |

\* For a personal-group employer the effective value is `false` when no scope sets it.

A setting change applies prospectively and never rewrites pay. A value that Configuration cannot confirm refuses the dependent operation with `DEPENDENCY_UNAVAILABLE`.

`composePayroll` options:

```ts
interface PayrollComposition {
  installationId: Id
  ports: PayrollPorts                       // §3
  adapters?: PayrollAdapters                // §3.3
  sources?: PayrollSourceBinding[]          // which service identities supply which facts
  limits?: { calculationJobsPerTenant?: number; importJobsPerTenant?: number
             requestsPerMinutePerUser?: number; serviceRequestsPerMinute?: number }
  presentation?: false | { paths?: Partial<Record<PayrollRouteName, string>> }
}
```

```ts
type PayrollSourceBinding = { kind: 'employment' | 'time' | 'artefact' | 'provider'; owner: string
  principalId: Id; employerPayrollIds?: Id[] }      // omitted: every employer payroll of the installation
```

A service caller may submit inputs or source changes only under a binding, and reads only what it submitted. An `employment` or `time` binding makes that source the only one for those facts in the listed employer payrolls, and needs the matching port. A binding grants no other access: Authorisation still decides.

Defaults are those of §7.6. A limit may be lowered, not raised. Invalid options throw `PayrollCompositionError(reason)` at startup.

## 3. Host passes

Required ports are needed for any operation. A missing required port is a composition error; an unavailable one refuses affected operations. A missing optional port disables only its feature.

| `ports` key | Type | Required | Provider contract bound |
|---|---|---|---|
| `database`, `migrationDatabase` | `pg.Pool` | Yes | PostgreSQL 18; runtime and migration authority are separate |
| `authentication` | `AuthenticationPort` | Yes | Authentication `authentication-assertion` |
| `serviceAuthentication` | `ServiceAuthenticationPort` | No | Authentication `service-authentication` |
| `identity` | `IdentityPort` | Yes | Identity `standing-query` |
| `authorisation` | `AccessPort` | Yes | Authorisation `access-decision`, `access-scope-query` |
| `party` | `PartyPort` | Yes | Party `party-reference` |
| `partyLinking` | `PartyLinkingPort` | No | Party `party-linking` |
| `clock` | `ClockPort` (Clock's `{ now(): string }`) | Yes | Clock `current-time`, `temporal-validation`; Payroll imports Clock for zone and civil-date operations |
| `cryptography` | `CryptographyPort` | Yes | Cryptographic `authenticated-encryption`, `content-digests`, host keys |
| `configuration` | `ConfigurationPort` | Yes | Configuration `setting-declaration`, `effective-settings` |
| `audit` | `AuditPort` | Yes | Audit `evidence-intake` |
| `employment` | `EmploymentSourcePort` | No | Employment `employment-terms`, `leave-entitlement` |
| `time` | `TimeSourcePort` | No | Time & Attendance `approved-time-statement` |
| `legal` | `ConstraintPort` | No | Legal Compliance `qualified-constraint`, `hold-instruction` |
| `privacy` | `ConstraintPort` | No | Privacy `disclosure-constraint`, `retention-coordination` |
| `accounting` | `AccountingPort` | No | Accounting `accounting-source` |
| `documents` | `DocumentPort` | No | Export `render-document` |
| `notifications` | `NoticePort` | No | Notifications `notice-intake` |
| `workflow` | `ProcedurePort` | No | Workflow `approval-case`, `approval-outcome` |
| `messageQueue` | `EventPort` | No | Message Queue `message-handoff` |
| `logging` | `DiagnosticPort` | No | Logging `diagnostic-intake` |

UUID Generator and Error Normalisation are libraries that Payroll imports; the host passes nothing. Scheduler runs the returned `tasks` (§7.4) and needs no port. Integrations is reached through the adapters of §3.3.

The ports are Payroll's receiving shapes. `@nuxt-layers/payroll/bindings` ships one factory per provider; the host passes the provider's published service and the options below, and writes no mapping.

| Factory | Maps to | Host options and duties |
|---|---|---|
| `bindAuthentication` | `getAuthenticatedPrincipal`; service tokens | Tenant selection stays with the trusted request context |
| `bindIdentity` | `standing`, directory `group` | |
| `bindAuthorisation` | `registerPermissions`, `authorise`, `listAuthorisationVisibleGroups` | `producer`: Payroll's service authority |
| `bindParty` | `getSnapshot`, `resolveParties`; linking: `listMyRecords` | |
| `bindClock` | `ClockPort` | |
| `bindCryptography` | `encrypt`, `decrypt`, `generateDigest` | `access`, request policy and authority, wrapping key references |
| `bindConfiguration` | Resource registration and effective reads | Include `PAYROLL_SETTINGS` in Configuration's composition |
| `bindAudit` | `submit` | Register `PAYROLL_AUDIT_TYPES` with Audit |
| `bindEmployment` | `getPayBasis`, `reconcileHandoff` | Grant Payroll's service identity Employment's `pay.read` and `handoff.manage` |
| `bindTime` | `getApprovedTimeStatement`, `acknowledgeHandoff` | Grant the service identity read of approved statements |
| `bindLegal`, `bindPrivacy` | Qualified constraints and holds; retention and disclosure decisions | |
| `bindAccounting` | `handleSourceFact`, `getSourceStatus` | List Payroll and its service identity in `accounting.source-registrations` |
| `bindDocuments` | `renderDocument` | |
| `bindNotifications` | `submitNotice` | Register `PAYROLL_NOTICES` definitions |
| `bindWorkflow` | `requestApproval`, `getOutcome` | `route` per action; `workloadId`; register `procedureSource` as Workflow's source binding |
| `bindMessageQueue` | `handoff` | Register subscriptions |
| `bindLogging` | `submit` | Policy references Logging requires; register `PAYROLL_DIAGNOSTICS` |

**Publication position.** Party, Employment and Time & Attendance have not published these operations in their `CONTRACT.md`: each factory above names the operation in that owner's conceptual design, and `bindParty`, `bindEmployment` and `bindTime` ship only when the owner publishes it. Until then a host implements the port over the owner's interface or omits an optional one. Every other mapping targets a published target contract and is verified only when both sides are implemented.

### 3.1 Common types

```ts
type Id = string                 // canonical lower-case UUID
type Instant = string            // ISO 8601 UTC
type CalendarDate = string       // YYYY-MM-DD
type Decimal = string            // ^-?\d{1,15}(\.\d{1,10})?$ ; never a float
type CurrencyCode = string       // ISO 4217
type Money = { amount: Decimal; currency: CurrencyCode }
type Effective = { from: CalendarDate; to?: CalendarDate }        // [from, to)
type Ref = { owner: string; type: string; id: string; revision?: string }
type PartyRef = { installationId: Id; partyId: Id }
type Assurance = { level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number }

interface PayrollCaller {        // server-derived only; never from a request body or query
  installationId: Id
  tenantId: Id | null
  principalId: Id
  kind: 'person' | 'service' | 'break-glass'
  sessionId: Id
  authenticatedAt: Instant
  primaryAuthenticatedAt: Instant
  phishingResistantAt: Instant | null
  assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean }
  standing: 'allowed' | 'resume-only' | 'cancel-closure-only' | 'verification-only'   // only 'allowed' acts
  revision: string; validUntil: Instant             // of the authentication evidence
  service?: { owningGroupId: Id; credentialId: Id; audience: string }
  correlationId: Id
}

type PayrollSettingKey = `payroll.${string}`                  // the keys of §2
type ClockPort = { now(): Instant }                              // Clock's published shape
type PortResult<T> = { ok: true; value: T }
  | { ok: false; reason: 'unavailable' | 'rejected' | 'unknown'; code?: string }
type ProviderOutcome = { status: 'accepted' | 'completed' | 'rejected' | 'unknown'
  providerRef?: string; reasonCode?: string }
type Operation<T> = { operationId: Id; correlationId: Id; deadline: Instant; input: T }
```

`unavailable` means nothing happened; `unknown` means it may have. Payroll reconciles `unknown` by the same `operationId` and never issues a second identity. Guests and anonymous callers are refused.

### 3.2 Ports

`ReportSource` is Reporting's published type and `SourceBindingRegistration` is Workflow's.

```ts
interface AuthenticationPort {
  resolveCaller(event: unknown): Promise<PortResult<PayrollCaller | null>>   // h3 event
}
interface ServiceAuthenticationPort {
  resolveService(event: unknown): Promise<PortResult<PayrollCaller | null>>
  workerCaller(purpose: string): Promise<PortResult<PayrollCaller>>          // unattended work
}
interface IdentityPort {
  group(groupId: Id): Promise<PortResult<{ tenantId: Id | null; personalOf: Id | null
    state: 'active' | 'orphaned' | 'archived'; ownerIds: readonly Id[] } | null>>
  standing(principalId: Id, tenantId: Id | null): Promise<PortResult<{ allowed: boolean } | null>>
}

interface AccessInput {
  caller: PayrollCaller
  permission: PayrollPermission                                  // §5
  resource: { type: 'installation' | 'employer-payroll' | 'payee' | 'rule-pack'; id: Id
              tenantId: Id | null; ownerGroupId: Id | null; revision: number; restricted: boolean }
  purpose: string
}
type AccessDecision = { outcome: 'allow'; validUntil: Instant; obligations: string[] }   // unknown obligation: refuse
  | { outcome: 'deny' } | { outcome: 'step-up'; requirement: Assurance } | { outcome: 'unavailable' }
interface AccessPort {
  registerPermissions(definitions: readonly PayrollPermissionDefinition[]): Promise<PortResult<void>>
  authorise(input: AccessInput): Promise<AccessDecision>
  visibleScopes(input: { caller: PayrollCaller; permission: PayrollPermission; cursor?: string }):
    Promise<PortResult<{ groupIds: Id[]; resources: { type: 'employer-payroll' | 'payee'; id: Id }[]
                         exclusions: Id[]; nextCursor?: string }>>    // exclusions are never returned
}

type PartySnapshot = { party: PartyRef; revision: string; asOf: Instant; knownAt: Instant; digest: string
  kind: 'person' | 'organisation'; status: string; successor?: PartyRef
  legalName?: string; displayName: string
  addresses: { purpose: string; lines: string[]; postcode?: string; country: string }[]
  contacts: { kind: 'email' | 'phone'; value: string }[]
  identifiers: { scheme: string; value: string }[]              // only those permitted for the purpose
  withheld: { field: string; reason: 'absent' | 'not-permitted' | 'unqualified' | 'stale' | 'disputed' | 'erased' }[] }
interface PartyPort {
  getSnapshot(input: { caller: PayrollCaller; party: PartyRef; purpose: 'employment'; asOf?: CalendarDate }):
    Promise<PortResult<PartySnapshot | null>>
  resolve(input: { caller: PayrollCaller; parties: PartyRef[] }):   // at most 200
    Promise<PortResult<{ party: PartyRef; displayName: string; current: PartyRef }[]>>   // unavailable ones omitted
}
interface PartyLinkingPort {      // the caller's own linked records only
  linkedParties(input: { caller: PayrollCaller }): Promise<PortResult<PartyRef[]>>
}

type EmploymentTerms = { engagement: Ref; revision: string; effective: Effective
  payBasis: { kind: 'salaried' | 'hourly' | 'daily' | 'piece'; rate: Money
              per: 'year' | 'month' | 'week' | 'day' | 'hour' | 'unit' }
  workingPattern?: { daysPerWeek: Decimal; hoursPerWeek: Decimal }
  startDate: CalendarDate; endDate?: CalendarDate }
type LeavePayFact = { period: Effective; leaveType: string; quantity: Decimal; unit: 'day' | 'hour'; paid: boolean }
type PayBasis = { engagement: Ref; revision: string; terms: EmploymentTerms[]; leave: LeavePayFact[]
  limitations: string[] }                       // a limitation affecting pay holds the payee
interface EmploymentSourcePort {
  getPayBasis(input: { engagement: Ref; period: Effective }): Promise<PortResult<PayBasis | null>>
  acknowledge(input: Operation<{ source: Ref; outcome: 'accepted' | 'held' | 'rejected' }>): Promise<ProviderOutcome>
}

type ApprovedTime = { statement: Ref; supersedes?: Ref; engagement: Ref; period: Effective
  units: { code: string; quantity: Decimal; unit: 'hour' | 'day' }[]; approvedAt: Instant }
interface TimeSourcePort {       // Payroll learns of statements from source-change notifications
  getApprovedTime(input: { statement: Ref } | { engagement: Ref; period: Effective }):
    Promise<PortResult<ApprovedTime | null>>    // null: missing time, never zero
  acknowledge(input: Operation<{ statement: Ref; outcome: 'accepted' | 'held' | 'rejected' }>): Promise<ProviderOutcome>
}

type Constraint = { reference: Ref; result: 'permitted' | 'restricted' | 'not-applicable' | 'unknown'
  restrictions: Ref[]; holds: Ref[]; retention: Ref[]; procedures: Ref[]; effective?: Effective }
interface ConstraintPort {       // any restriction, hold, unresolved retention or procedure holds the action
  constraints(input: { subject: Ref; action: 'calculate' | 'disclose' | 'export' | 'dispose' | 'qualify'
    at: Instant; purpose: string; evidence: Ref[]; correlationId: Id }): Promise<PortResult<Constraint>>
}

interface CryptographyPort {
  encrypt(input: { plaintext: Uint8Array; context: ProtectionContext }): Promise<PortResult<Protected>>
  decrypt(input: { value: Protected; context: ProtectionContext }): Promise<PortResult<Uint8Array>>
  digest(bytes: Uint8Array): Promise<PortResult<{ algorithm: string; bytes: Uint8Array }>>
}
type ProtectionContext = { installationId: Id; tenantId: Id | null; recordId: Id; field: string }
type Protected = { envelope: Uint8Array; keyRef: string }

interface ConfigurationPort {
  registerResource(registration: { owner: 'payroll'; type: 'employer-payroll'; keys: PayrollSettingKey[]
    fallback: 'tenant'; contractVersion: '1'
    qualify(context: ResourceContext): Promise<{ active: boolean; revision: string; validUntil: Instant } | null>
    validate(context: ResourceContext, candidate: Record<string, unknown>): Promise<{ valid: boolean; reason?: string }>
  }): Promise<PortResult<void>>                       // Payroll supplies both callbacks; validate enforces †
  effective(context: { tenantId: Id | null; ownerGroupId: Id; employerPayrollId?: Id },
    keys: readonly PayrollSettingKey[]):
    Promise<PortResult<{ revision: string; values: Partial<Record<PayrollSettingKey, unknown>>
                         sources: Partial<Record<PayrollSettingKey, 'employer' | 'tenant' | 'platform' | 'default'>> }>>
}
type ResourceContext = { tenantId: Id; ownerGroupId: Id; owner: 'payroll'; type: 'employer-payroll'; id: Id }

interface AuditPort {                    // custody is Audit's accepted receipt
  submit(assertion: PayrollAuditAssertion): Promise<{ status: 'custody' | 'rejected' | 'unknown'; ref?: string }>
}
type PayrollAuditAssertion = { sourceEventId: Id; type: `payroll.${string}`; version: 1
  actor: { principalId: Id; kind: PayrollCaller['kind'] }; installationId: Id; tenantId: Id | null
  employerPayrollId?: Id; target: { type: string; id: Id; revision?: number }
  action: string; outcome: 'applied' | 'accepted' | 'held' | 'rejected' | 'cancelled' | 'uncertain'
  reasonCode?: string; correlationId: Id; changed: string[]
  occurrenceTime: Instant; observationTime: Instant }               // never pay values

type PostingFact = { bookRef: string; source: { type: 'pay-run' | 'correction'; id: Id; revision: number }
  predecessorRevision?: number; accountingKey: string   // Accounting's component
  effectiveDate: CalendarDate; amounts: Money[]; evidence: Ref[] }                     // no payee detail
interface AccountingPort {       // factKind is 'liability'
  record(input: Operation<PostingFact>): Promise<ProviderOutcome>
  status(input: { bookRef: string; source: PostingFact['source'] }):
    Promise<PortResult<'not-recorded' | 'held' | 'proposed' | 'posted' | 'corrected'>>
}
interface DocumentPort {
  render(input: { format: 'pdf'; content: StatementContent; locale: string }):
    Promise<PortResult<{ bytes: Uint8Array; mediaType: string }>>
}
interface NoticePort {
  notice(input: Operation<{ purpose: PayrollNoticePurpose; definitionVersion: 1
    source: { resource: Ref; revision: string }
    recipients: { principals: Id[] } | { references: Ref[] } }>): Promise<ProviderOutcome>   // no amounts
}
type PayrollNoticePurpose = `payroll.${'statement-available' | 'query-answered' | 'destination-changed'
  | 'approval-needed' | 'obligation-due'}`
type ProcedureSubject = { action: 'run-approval' | 'run-revocation' | 'payment-release' | 'filing-release'
    | 'authority-change'
  resource: Ref; digest: string; participants: { requester: Id; affected: Id[] } }
interface ProcedurePort {       // the host's policy decides whether a route applies to an action
  request(input: Operation<ProcedureSubject>): Promise<PortResult<{ case: Ref } | 'not-required'>>
  outcome(input: { case: Ref; subject: ProcedureSubject }):
    Promise<PortResult<'completed' | 'pending' | 'refused'>>
}
interface EventSource {         // Payroll's outbox, for transports that verify and checkpoint
  verifyCommitted(eventId: Id): Promise<boolean>
  checkpoint(eventId: Id, custodyRef: string): Promise<'confirmed' | 'unknown'>
}
interface EventPort { publish(event: PayrollEvent, source: EventSource): Promise<ProviderOutcome> }   // §4.9
interface DiagnosticPort { submit(entry: PayrollDiagnostic): Promise<PortResult<void>> }   // §7.8
```

### 3.3 Adapters

Adapters are host-selected code. Payroll validates each identity, version and coverage at startup.

```ts
interface PayrollAdapters {
  calculators?: PayrollCalculator[]
  filing?: FilingAdapter[]
  payments?: PaymentProvider[]
  bankFiles?: BankFileAdapter[]
  payrollProviders?: PayrollProvider[]
}

interface PayrollCalculator {        // pure: no I/O, clock or randomness; 5 s per payee
  id: string; version: string
  coverage: RulePackDocument['coverage']
  calculate(input: CalculationInput, signal: AbortSignal): CalculationOutput | Promise<CalculationOutput>
}
type CalculationInput = {
  period: { start: CalendarDate; end: CalendarDate; payDate: CalendarDate; taxYear: string; number: number
            frequency: Frequency; days: number; workingDays: number
            eligibleDays: number; eligibleWorkingDays: number }   // segments for joiners, leavers, changes
  currency: CurrencyCode; workerCategory: string
  parameters: Record<string, string | number | boolean>
  lines: { elementCode: string; classification: string; quantity?: Decimal; rate?: Decimal; amount?: Money
           sourceRefs: Ref[] }[]
  balances: Record<string, Decimal>
}
type CalculationOutput =
  | { outcome: 'result'; lines: ResultLine[]; balancesAfter: Record<string, Decimal> }
  | { outcome: 'unsupported'; reason: string }
  | { outcome: 'blocked'; exceptions: { code: ExceptionCode; field?: string }[] }

interface FilingAdapter {
  id: string; version: string; filingTypes: string[]
  build(input: { type: string; scope: FilingScope; records: FilingRecords }):
    Promise<PortResult<{ bytes: Uint8Array; mediaType: string }>>
  validate(payload: Uint8Array): Promise<{ valid: boolean; problems: { code: string; field?: string }[] }>
  submit?(input: Operation<{ connectionRef: Ref; type: string; payload: Uint8Array }>): Promise<ProviderOutcome>
  status?(input: { operationId: Id }): Promise<ProviderOutcome>
}
type FilingRecords = { employer: PartySnapshot; subjects: { party: PartySnapshot; results: PayResult[] }[] }

interface PaymentProvider {
  id: string; version: string
  submit(input: Operation<{ connectionRef: Ref; batch: PaymentInstruction }>): Promise<ProviderOutcome>
  cancel(input: Operation<{ providerRef: string }>): Promise<ProviderOutcome>
  status(input: { operationId: Id }): Promise<PortResult<{ outcome: ProviderOutcome
    items: { itemId: Id; state: PaymentItemState }[] }>>
}
type PaymentInstruction = { batchId: Id; messageId: string; currency: CurrencyCode
  requestedExecutionDate: CalendarDate
  debtor: { name: string; account: AccountDetails }
  items: { itemId: Id; endToEndId: string; creditorName: string; account: AccountDetails; amount: Money
           reference?: string }[] }
type AccountDetails = { scheme: 'iban' | 'local' | 'token'; identifier?: string; agentId?: string
  providerToken?: string }

interface BankFileAdapter { format: string; version: string
  render(batch: PaymentInstruction): Promise<PortResult<{ bytes: Uint8Array; mediaType: string; fileName: string }>> }

interface PayrollProvider {
  id: string; version: string
  submitInputs(input: Operation<{ connectionRef: Ref; employerPayrollId: Id; periodId: Id
    payees: { payeeId: Id; externalId?: string; inputs: PayInput[]; parameters: Record<string, unknown> }[] }>):
    Promise<ProviderOutcome>
  getResults(input: { connectionRef: Ref; periodId: Id; cursor?: string }):
    Promise<PortResult<{ providerRevision: string; results: RecordedResult[]
      totals: { gross: Money; net: Money; payees: number }; nextCursor?: string }>>
  status(input: { operationId: Id }): Promise<ProviderOutcome>
}
```

Every adapter call carries an operation identity; repeating one has no further effect.

```ts
type PayrollPorts = {
  database: Pool; migrationDatabase: Pool                       // pg
  authentication: AuthenticationPort; serviceAuthentication?: ServiceAuthenticationPort
  identity: IdentityPort; authorisation: AccessPort; party: PartyPort; partyLinking?: PartyLinkingPort
  clock: ClockPort; cryptography: CryptographyPort; configuration: ConfigurationPort; audit: AuditPort
  employment?: EmploymentSourcePort; time?: TimeSourcePort; legal?: ConstraintPort; privacy?: ConstraintPort
  accounting?: AccountingPort; documents?: DocumentPort; notifications?: NoticePort; workflow?: ProcedurePort
  messageQueue?: EventPort; logging?: DiagnosticPort
}
```

`ClockPort` is Clock's published type.

### 3.4 UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers in the approved operating scope. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding.

Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

Payroll uses version 7. A failed allocation returns `DEPENDENCY_UNAVAILABLE`.

## 4. Client and server functions

### 4.1 Composition result

```ts
function composePayroll(options: PayrollComposition): Promise<PayrollInstance>

interface PayrollInstance {
  service: PayrollService
  resolveCaller(event: unknown): Promise<PayrollCaller | null>
  permissions: readonly PayrollPermissionDefinition[]
  reportSource: ReportSource                   // Reporting's published provider interface (§4.10)
  procedureSource: SourceBindingRegistration['verifyRequirement']   // Workflow's published type
  tasks: { name: PayrollTaskName; every: string; run(caller: PayrollCaller): Promise<TaskResult> }[]
  relay(): Promise<{ delivered: number; pending: number }>
  readiness(): Promise<Readiness>
  migrate(): Promise<void>
  close(): Promise<void>       // stops admission; settles or releases leases; durable work resumes
}
type ReadinessFunction = 'reads' | 'calculation' | 'approval' | 'payments' | 'filings' | 'self-service' | 'relay'
// composePayroll checks resources, migrations, keys, contract and adapter versions and pack integrity
// before reporting readiness. Maintenance permits safe reads.
type Readiness = { checkedAt: Instant; functions: Record<ReadinessFunction,
  { status: 'ready' | 'degraded' | 'unavailable' | 'disabled'; reasons: string[] }> }
```

`@nuxt-layers/payroll/server`: `registerPayroll(instance: PayrollInstance): void` and `usePayroll(): PayrollInstance` (throws `PayrollCompositionError` if none is registered).

### 4.2 Results, commands and pages

```ts
type PayrollErrorCode = 'INVALID_INPUT' | 'AUTHENTICATION_REQUIRED' | 'ACCESS_DENIED' | 'NOT_FOUND' | 'REVISION_CONFLICT'
  | 'IDEMPOTENCY_CONFLICT' | 'STATE_CONFLICT' | 'DUPLICATE_PAY' | 'RUN_STALE' | 'RUN_BLOCKED'
  | 'RULES_UNSUPPORTED' | 'RULE_PACK_INVALID' | 'APPROVAL_REQUIRED' | 'DESTINATION_NOT_USABLE' | 'RECORD_RESTRICTED'
  | 'LIMIT_EXCEEDED' | 'PROVIDER_REJECTED' | 'DEPENDENCY_UNAVAILABLE' | 'OUTCOME_UNKNOWN' | 'INTEGRITY_FAILURE'
type ErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled'
  | 'unavailable' | 'internal'
type Scoped = { employerPayrollId: Id }
type Result<T> = { ok: true; value: T } | { ok: false; error: PayrollError }
type R<T> = Promise<Result<T>>
type PayrollError = { code: PayrollErrorCode; category: ErrorCategory; retry: 'no' | 'conditional'
  severity: 'warning' | 'critical'; messageKey: `payroll.error.${PayrollErrorCode}`
  field?: string; correlationId: Id; operationId?: Id; requirement?: Assurance }

type Command = { idempotencyKey: string; correlationId?: Id }        // key 1–128 safe ASCII
type Change = Command & { expectedRevision: number }
type Committed<T> = { receipt: Receipt; record: T }
type Receipt = { operationId: Id; command: string; status: 'accepted' | 'completed' | 'rejected' | 'failed' | 'unknown'
  resultRef?: Ref; errorCode?: PayrollErrorCode; evidence: 'pending' | 'confirmed' }
type JobRef = { jobId: Id; receipt: Receipt }

type ListQuery = { cursor?: string; limit?: number; sort?: 'date' | 'name'; from?: CalendarDate; to?: CalendarDate }
type Page<T> = { items: T[]; nextCursor?: string; asOf: Instant }     // limit 1–200, default 50

type Base = { id: Id; installationId: Id; tenantId: Id | null; ownerGroupId: Id; employerPayrollId: Id
  revision: number; createdAt: Instant; recordedAt: Instant; actorRef: Ref; provenance: Ref[]; correlationId: Id }
type Masked = { masked: string }                                      // unmasked needs restricted-details:view
```

### 4.3 Records

```ts
type AuthorityMode = 'native' | 'recorded' | 'external'
type Frequency = 'weekly' | 'fortnightly' | 'four-weekly' | 'monthly' | 'quarterly' | 'annual' | 'ad-hoc'

type EmployerPayroll = Base & { employer: PartyRef; regimeCode: string; currency: CurrencyCode; timeZone: string
  name: string; status: 'setup' | 'active' | 'suspended' | 'closed'; payingAccount?: Masked
  accountingBookRef?: string; readOnlyReason?: 'group-restricted'; authority: AuthorityPeriod[]
  readiness: { item: SetupItem; state: 'done' | 'to-do' | 'blocked'; reason?: string }[] }
type SetupItem = 'employer' | 'calendar' | 'authority' | 'elements' | 'paying-account' | 'payees' | 'opening-balances'
type AuthorityPeriod = { mode: AuthorityMode; fromPeriodStart: CalendarDate; to?: CalendarDate
  providerConnectionRef?: Ref; packRef?: { packId: Id; packVersion: string } }

type PayCalendar = Base & { name: string; frequency: Frequency; anchorDate: CalendarDate
  payDateRule: { kind: 'day-of-month'; day: number } | { kind: 'last-day' } | { kind: 'offset-from-period-end'; days: number }
    | { kind: 'weekday'; weekday: 1 | 2 | 3 | 4 | 5 | 6 | 7 }
  adjustment: 'previous' | 'next' | 'none'; holidayList?: { name: string; dates: CalendarDate[] }; cutOffDays: number }
type PayPeriod = Base & { calendarId: Id; start: CalendarDate; end: CalendarDate; payDate: CalendarDate
  taxYear: string; number: number; cutOff: CalendarDate; runId?: Id }

type PayElement = Base & { code: string; name: string
  kind: 'earning' | 'deduction' | 'employer-contribution' | 'benefit-in-kind' | 'reimbursement' | 'information'
  basis: { kind: 'amount' } | { kind: 'quantity-rate'; unit: string } | { kind: 'percentage'; baseName: string }
  classification: string; priority: number; accountingKey?: string; retired: boolean }

type PayeeRecord = Base & { party: PartyRef; engagement?: Ref; calendarId: Id; workerCategory: string
  payrollNumber: string; startDate: CalendarDate; leaveDate?: CalendarDate
  status: 'pending' | 'active' | 'leaving' | 'left' | 'closed'; missing: string[] }
type ParameterVersion = Base & { payeeId: Id; code: string; value: string | number | boolean | Masked
  effective: Effective; evidenceRef?: Ref }
type Destination = Base & { owner: { payeeId: Id } | { recipientId: Id }; method: 'bank' | 'token' | 'manual'
  accountName?: Masked; account?: Masked; split: { kind: 'fixed'; amount: Money } | { kind: 'remainder' }
  state: 'proposed' | 'verified' | 'active' | 'superseded' | 'rejected'; proposedBy: Id; verifiedBy?: Id
  usableFrom?: Instant }
type Recipient = Base & { party: PartyRef; kind: 'tax' | 'pension' | 'order' | 'other'; paymentReference?: string }
type RecurringElement = Base & { payeeId: Id; elementId: Id; amount?: Money; quantity?: Decimal; rate?: Decimal
  percentage?: Decimal; effective: Effective }
type DeductionOrder = Base & { payeeId: Id; elementId: Id; priority: number; amount?: Money; percentage?: Decimal
  protectedEarnings?: Money; total?: Money; balance?: Money; recipientId: Id; effective: Effective; authorityRef: Ref }
type OpeningBalance = Base & { payeeId: Id; taxYear: string; code: string; amount: Decimal; evidenceRef: Ref }

type PayInput = Base & { payeeId: Id; elementId: Id; quantity?: Decimal; unit?: string; rate?: Decimal; amount?: Money
  period: Effective | { effectiveDate: CalendarDate }
  source: { kind: 'employment' | 'time' | 'artefact' | 'provider' | 'manual' | 'import'; owner: string; type: string
            id: string; revision: string; predecessor?: string }
  note?: string; state: 'held' | 'accepted' | 'consumed' | 'rejected' | 'superseded'; reason?: string; runIds: Id[] }
type AdjustmentItem = Base & { payeeId: Id; cause: 'late-input' | 'backdated-change' | 'cancelled-leave' | 'entry-error'
    | 'superseded-source' | 'overpayment'
  inputRefs: Ref[]; periodIds: Id[]; difference?: Money; state: 'open' | 'scheduled' | 'applied' | 'dismissed'
  reason?: string }

type PayRun = Base & { type: 'regular' | 'off-cycle' | 'correction'; periodId?: Id; payDate: CalendarDate
  state: 'draft' | 'calculated' | 'submitted' | 'approved' | 'cancelled'; correctsRunId?: Id
  population: { payeeId: Id; held?: { reason: string } }[]
  rules?: { packId: Id; packVersion: string } | { calculatorId: string; version: string } | { providerRevision: string }
  totals?: Totals; previous?: { runId: Id; totals: Totals }; digest?: string; jobId?: Id
  approval?: { principalId: Id; at: Instant; digest: string; approverIsPaid: boolean }
  revocations: { principalId: Id; at: Instant; reason: string }[] }
type Totals = { gross: Money; deductions: Money; net: Money; employerCost: Money; payees: number }

type PayResult = Base & { runId: Id; payeeId: Id; gross: Money; totalDeductions: Money; net: Money; employerCost: Money
  lines: ResultLine[]; balancesAfter: Record<string, Decimal>; inputDigest: string; stale: boolean; held?: string }
type ResultLine = { elementCode: string; kind: PayElement['kind']; quantity?: Decimal; rate?: Decimal; amount: Money
  sourceRefs: Ref[]; trace: { stepId: string; operation: string; values: Record<string, Decimal> }[]
  shortfall?: Money; segments?: { from: CalendarDate; to: CalendarDate; factor: Decimal }[] }
type RunException = Base & { runId: Id; payeeId?: Id; code: ExceptionCode; severity: 'blocking' | 'warning'
  acknowledgedBy?: Id; reason?: string }
type ExceptionCode =
  | 'missing-input' | 'held-input' | 'missing-parameter' | 'unsupported-case' | 'negative-pay'
  | 'rules-unavailable' | 'employer-evidence-unavailable' | 'no-usable-destination'            // blocking
  | 'below-minimum' | 'protected-earnings-shortfall' | 'variance' | 'destination-changed'
  | 'destination-shared' | 'pay-date-passed' | 'statement-late'                                // warning

type Statement = Base & { payeeId?: Id; resultId?: Id; type: 'payslip' | 'annual-summary' | 'leaver-summary' | string
  taxYear: string; content: StatementContent; contentDigest: string; issuedAt: Instant; supersedesId?: Id
  previous?: { statementId: Id; net: Money } }
type StatementContent = { employerName: string; payeeName: string; periodStart: CalendarDate; periodEnd: CalendarDate
  payDate: CalendarDate; earnings: StatementLine[]; deductions: StatementLine[]; employerContributions?: StatementLine[]
  net: Money; yearToDate: { label: string; amount: Money }[]; paymentMethod: Masked
  packContent: { label: string; value: string }[] }
type StatementLine = { label: string; quantity?: Decimal; unit?: string; rate?: Decimal; amount: Money }
type PayQuery = Base & { statementId: Id; raisedBy: Id; state: 'open' | 'answered' | 'closed'
  messages: { by: Id; at: Instant; text: string }[] }                  // ≤20 messages of ≤1,000 characters

type Liability = Base & { runId: Id; component: 'net-pay' | string
  recipient: { kind: 'payee' | 'recipient'; id: Id }; amount: Money; dueDate: CalendarDate; outstanding: Money
  state: 'open' | 'part-paid' | 'paid' | 'disputed' | 'offset' | 'cancelled'; overdue: boolean }
type PaymentItemState = 'pending' | 'accepted' | 'rejected' | 'settled' | 'returned' | 'cancelled' | 'unknown'
type PaymentBatch = Base & { method: 'file' | 'provider' | 'manual'; format?: 'pain.001.001.09' | 'csv' | string
  currency: CurrencyCode; state: 'prepared' | 'released' | 'sent' | 'completed' | 'cancelled'
  messageId: string; digest: string; preparedBy: Id; releasedBy?: Id
  items: { id: Id; liabilityIds: Id[]; destination: Masked; amount: Money; state: PaymentItemState
           outcomeSource?: 'provider' | 'accounting' | 'attestation'; providerRef?: string; reason?: string }[] }

type FilingScope = { kind: 'period'; periodId: Id } | { kind: 'run'; runId: Id }
  | { kind: 'year'; taxYear: string } | { kind: 'payee'; payeeId: Id }
type Filing = Base & { type: string; scope: FilingScope; payloadDigest?: string
  state: 'due' | 'prepared' | 'released' | 'submitted' | 'accepted' | 'rejected' | 'unknown'
  dueDate: CalendarDate; supersedesId?: Id; authorityReference?: string }

type ImportBatch = Base & { digest: string; type: 'csv' | 'json'
  state: 'validated' | 'committing' | 'completed' | 'cancelled' | 'expired'
  outcomes: { row: number; outcome: 'created' | 'updated' | 'unchanged' | 'rejected' | 'unknown'
              errorCode?: PayrollErrorCode; field?: string }[]
  totals: Record<string, Decimal>; expiresAt: Instant }
type Disposition = Base & { subject: Ref[]; action: 'restrict' | 'lift-restriction' | 'hold' | 'release-hold' | 'dispose'
  authorityRef: Ref; state: 'completed' | 'partly-completed' | 'blocked' | 'unknown'
  parts: Record<'live' | 'derived' | 'backup', 'completed' | 'partly-completed' | 'blocked' | 'unknown'>
  retained: { reason: string; until?: CalendarDate }[] }
type Job = { id: Id; kind: 'calculation' | 'import' | 'export'; employerPayrollId: Id
  state: 'queued' | 'running' | 'succeeded' | 'failed' | 'cancelled' | 'unknown'
  progress: { done: number; total: number }; attempts: number }
```

An installation rule pack has no tenant, group or employer payroll:

```ts
type RulePack = Omit<Base, 'tenantId' | 'ownerGroupId' | 'employerPayrollId'> & { tenantId: Id | null
  ownerGroupId: Id | null; document: RulePackDocument; digest: string
  state: 'imported' | 'validated' | 'qualified' | 'published' | 'retired' | 'withdrawn'
  visibility: 'installation' | 'tenant'; qualifications: Qualification[] }
type Qualification = { qualifierId: Id; authorityRef: Ref; coverage: RulePackDocument['coverage']
  valid: Effective; outcome: 'qualified' | 'refused' }
```

### 4.4 Operations

`c` is a `PayrollCaller` as the first argument of every method. Method names, grouped by public interface:

```ts
interface PayrollService {
  // payroll-setup
  listEmployerPayrolls(c, q: ListQuery & { status?: EmployerPayroll['status'] }): R<Page<EmployerPayroll>>
  getEmployerPayroll(c, q: Scoped): R<EmployerPayroll>
  createEmployerPayroll(c, i: Command & { ownerGroupId: Id; employer: PartyRef; regimeCode: string
    currency: CurrencyCode; timeZone: string; name: string; accountingBookRef?: string }): R<Committed<EmployerPayroll>>
  changeEmployerPayroll(c, i: Scoped & Change & { name?: string; accountingBookRef?: string
    status?: 'active' | 'suspended' | 'closed' }): R<Committed<EmployerPayroll>>
  setPayingAccount(c, i: Scoped & Change & { accountName: string; account: AccountDetails }): R<Committed<Masked>>
  transferEmployerPayroll(c, i: Scoped & Change & { targetGroupId: Id; reason: string }): R<Committed<EmployerPayroll>>
  previewAuthorityChange(c, i: Scoped & Omit<AuthorityPeriod, 'to'> & { evidenceRefs: Ref[] }):
    R<{ digest: string; effects: { code: string; detail: string }[]; blockers: string[]; validUntil: Instant }>
  changeAuthority(c, i: Scoped & Change & { previewDigest: string }): R<Committed<AuthorityPeriod>>
  listCalendars(c, q: Scoped & ListQuery): R<Page<PayCalendar>>
  saveCalendar(c, i: Scoped & Command & { id?: Id; expectedRevision?: number
    calendar: Omit<PayCalendar, keyof Base> }): R<Committed<PayCalendar>>
  listPeriods(c, q: Scoped & ListQuery & { calendarId: Id }): R<Page<PayPeriod>>
  movePayDate(c, i: Scoped & Change & { periodId: Id; payDate: CalendarDate; reason: string }): R<Committed<PayPeriod>>
  listElements(c, q: Scoped & ListQuery & { retired?: boolean }): R<Page<PayElement>>
  saveElement(c, i: Scoped & Command & { id?: Id; expectedRevision?: number
    element: Omit<PayElement, keyof Base | 'retired'> }): R<Committed<PayElement>>
  retireElement(c, i: Scoped & Change & { elementId: Id }): R<Committed<PayElement>>

  // payee-pay-profile
  listPayees(c, q: Scoped & ListQuery & { text?: string; status?: PayeeRecord['status']; calendarId?: Id
    attention?: boolean }): R<Page<PayeeRecord>>
  getPayee(c, q: Scoped & { payeeId: Id; unmask?: boolean }): R<PayeeProfile>
  enrolPayee(c, i: Scoped & Command & { party: PartyRef; engagement?: Ref; calendarId: Id; workerCategory: string
    payrollNumber: string; startDate: CalendarDate }): R<Committed<PayeeRecord>>
  changePayee(c, i: Scoped & Change & { payeeId: Id; calendarId?: Id; calendarFrom?: CalendarDate
    workerCategory?: string; payrollNumber?: string; status?: 'active' | 'closed' }): R<Committed<PayeeRecord>>
  endPayee(c, i: Scoped & Change & { payeeId: Id; leaveDate: CalendarDate }): R<Committed<PayeeRecord>>
  setParameters(c, i: Scoped & Change & { payeeId: Id; effective: Effective; evidenceRef?: Ref
    values: Record<string, string | number | boolean> }): R<Committed<ParameterVersion[]>>
  setRecurringElement(c, i: Scoped & Change & { payeeId: Id; element: Omit<RecurringElement, keyof Base | 'payeeId'> }):
    R<Committed<RecurringElement>>
  saveDeductionOrder(c, i: Scoped & Change & { payeeId: Id; id?: Id        // revision of `id`, else of the payee
    order: Omit<DeductionOrder, keyof Base | 'payeeId' | 'balance'> }): R<Committed<DeductionOrder>>
  setOpeningBalances(c, i: Scoped & Change & { payeeId: Id; taxYear: string; evidenceRef: Ref
    balances: Record<string, Decimal> }): R<Committed<OpeningBalance[]>>
  proposeDestination(c, i: Scoped & Command & DestinationProposal): R<Committed<Destination>>
  verifyDestination(c, i: Scoped & Change & { destinationId: Id; decision: 'verify' | 'reject'; evidenceRef?: Ref
    reason?: string }): R<Committed<Destination>>
  listRecipients(c, q: Scoped & ListQuery): R<Page<Recipient & { destinations: Destination[] }>>
  saveRecipient(c, i: Scoped & Command & { id?: Id; expectedRevision?: number; party: PartyRef
    kind: Recipient['kind']; paymentReference?: string }): R<Committed<Recipient>>

  // rule-pack
  listRulePacks(c, q: ListQuery & { jurisdiction?: string; regime?: string; state?: RulePack['state'] }): R<Page<RulePack>>
  getRulePack(c, q: { packId: Id }): R<RulePack>
  importRulePack(c, i: Command & { visibility: 'installation' | 'tenant'; document: RulePackDocument }):
    R<Committed<RulePack>>
  validateRulePack(c, i: Change & { packId: Id }): R<Committed<{ pack: RulePack
    tests: { name: string; passed: boolean; differences?: string[] }[]; unexercisedSteps: string[] }>>
  qualifyRulePack(c, i: Change & { packId: Id; coverage: RulePackDocument['coverage']; authorityRef: Ref
    valid: Effective; outcome: 'qualified' | 'refused' }): R<Committed<RulePack>>
  publishRulePack(c, i: Change & { packId: Id; reason: string }): R<Committed<RulePack>>
  retireRulePack(c, i: Change & { packId: Id; reason: string }): R<Committed<RulePack>>
  withdrawRulePack(c, i: Change & { packId: Id; reason: string }): R<Committed<RulePack>>

  // pay-input
  submitPayInput(c, i: Scoped & Command & PayInputSubmission): R<InputReceipt>
  listPayInputs(c, q: Scoped & ListQuery & { payeeId?: Id; state?: PayInput['state'] }): R<Page<PayInput>>
  getInputReceipt(c, q: Scoped & { inputId: Id }): R<InputReceipt>
  changePayInput(c, i: Scoped & Change & { inputId: Id } & Partial<PayInputSubmission>): R<InputReceipt>
  withdrawPayInput(c, i: Scoped & Change & { inputId: Id; reason: string }): R<InputReceipt>
  listAdjustments(c, q: Scoped & ListQuery & { state?: AdjustmentItem['state'] }): R<Page<AdjustmentItem>>
  decideAdjustment(c, i: Scoped & Change & { adjustmentId: Id } & (
    { decision: 'schedule'; runId?: Id; recovery?: { amountPerPeriod: Money; authorityRef: Ref } }
    | { decision: 'dismiss'; reason: string })): R<Committed<AdjustmentItem>>

  // pay-calculation and pay-run
  createRun(c, i: Scoped & Command & ({ type: 'regular'; periodId: Id }
    | { type: 'off-cycle'; payeeIds: Id[]; payDate: CalendarDate }
    | { type: 'correction'; correctsRunId: Id; payDate: CalendarDate })): R<Committed<PayRun>>
  changeRunPopulation(c, i: Scoped & Change & { runId: Id; add?: Id[]; hold?: { payeeId: Id; reason: string }[]
    release?: Id[] }): R<Committed<PayRun>>
  calculateRun(c, i: Scoped & Command & { runId: Id }): R<JobRef>
  recordResults(c, i: Scoped & Change & { runId: Id; results: RecordedResult[]; evidenceRef: Ref }):
    R<Committed<PayRun>>
  previewPay(c, i: Scoped & { payeeId: Id; periodId: Id; inputs: PayInputSubmission[] }):
    R<{ result?: PayResult; exceptions: RunException[]; unsaved: true }>
  listRuns(c, q: Scoped & ListQuery & { state?: PayRun['state'] }): R<Page<PayRun>>
  getRun(c, q: Scoped & { runId: Id }): R<PayRun>
  getResult(c, q: Scoped & ListQuery & { runId: Id; payeeId?: Id }): R<Page<PayResult>>
  listExceptions(c, q: Scoped & ListQuery & { runId: Id }): R<Page<RunException>>
  acknowledgeWarning(c, i: Scoped & Change & { runId: Id; exceptionId: Id; reason: string }): R<Committed<RunException>>
  submitRun(c, i: Scoped & Change & { runId: Id; digest: string }): R<Committed<PayRun>>
  returnRun(c, i: Scoped & Change & { runId: Id; reason: string }): R<Committed<PayRun>>
  cancelRun(c, i: Scoped & Change & { runId: Id; reason: string }): R<Committed<PayRun>>
  approveRun(c, i: Scoped & Change & { runId: Id; digest: string }): R<Committed<PayRun>>
  revokeApproval(c, i: Scoped & Change & { runId: Id; reason: string }): R<Committed<PayRun>>

  // pay-statement
  listStatements(c, q: Scoped & ListQuery & { payeeId?: Id; taxYear?: string }): R<Page<Statement>>
  getStatement(c, q: Scoped & { statementId: Id }): R<Statement>
  renderStatement(c, q: { employerPayrollId?: Id; statementId: Id; format: 'pdf'; locale?: string }):
    R<{ bytes: Uint8Array; mediaType: string; fileName: string }>    // no employerPayrollId: own statement
  listQueries(c, q: Scoped & ListQuery & { state?: PayQuery['state'] }): R<Page<PayQuery>>
  answerQuery(c, i: Scoped & Change & { queryId: Id; message?: string; close?: boolean }): R<Committed<PayQuery>>
  listMyPay(c, q: ListQuery): R<Page<{ employerPayrollId: Id; employerName: string; payeeId: Id
    statements: Statement[] }>>
  getMyStatement(c, q: { statementId: Id }): R<Statement>
  proposeMyDestination(c, i: Command & { payeeId: Id } & Omit<DestinationProposal, 'owner'>): R<Committed<Destination>>
  proposeMyParameters(c, i: Command & { payeeId: Id; effective: Effective
    values: Record<string, string | number | boolean> }): R<Committed<ParameterVersion[]>>
  raiseQuery(c, i: Command & { statementId: Id; message: string }): R<Committed<PayQuery>>
  replyQuery(c, i: Change & { queryId: Id; message: string }): R<Committed<PayQuery>>

  // payroll-liability, filing-disbursement-evidence
  listLiabilities(c, q: Scoped & ListQuery & { state?: Liability['state']; overdue?: boolean }): R<Page<Liability>>
  disputeLiability(c, i: Scoped & Change & { liabilityId: Id } & ({ action: 'dispute'; reason: string }
    | { action: 'resolve'; resolution: 'open' | 'offset' | 'cancelled'; reason: string })): R<Committed<Liability>>
  preparePayments(c, i: Scoped & Command & { liabilityIds: Id[]; method: PaymentBatch['method']; format?: string
    executionDate: CalendarDate; providerId?: string; connectionRef?: Ref }): R<Committed<PaymentBatch>>
  releasePayments(c, i: Scoped & Change & { batchId: Id; digest: string }): R<Committed<PaymentBatch>>
  cancelPayments(c, i: Scoped & Change & { batchId: Id; reason: string }): R<Committed<PaymentBatch>>
  sendPayments(c, i: Scoped & Change & { batchId: Id }): R<Committed<PaymentBatch>>
  exportPaymentFile(c, q: Scoped & { batchId: Id }): R<{ bytes: Uint8Array; mediaType: string; fileName: string
    messageId: string; digest: string }>
  recordPaymentOutcome(c, i: Scoped & Change & { batchId: Id; evidenceRef: Ref
    outcomes: { itemId: Id; state: 'accepted' | 'rejected' | 'settled' | 'returned' | 'cancelled'; reason?: string }[] }):
    R<Committed<PaymentBatch>>
  listPayments(c, q: Scoped & ListQuery & { state?: PaymentBatch['state'] }): R<Page<PaymentBatch>>
  getPayment(c, q: Scoped & { batchId: Id }): R<PaymentBatch>
  listFilings(c, q: Scoped & ListQuery & { state?: Filing['state'] }): R<Page<Filing>>
  getFiling(c, q: Scoped & { filingId: Id }): R<Filing>
  prepareFiling(c, i: Scoped & Command & { type: string; scope: FilingScope; supersedesId?: Id }):
    R<Committed<{ filing: Filing; problems: { code: string; field?: string }[] }>>
  releaseFiling(c, i: Scoped & Change & { filingId: Id; digest: string }): R<Committed<Filing>>
  submitFiling(c, i: Scoped & Change & { filingId: Id; connectionRef?: Ref }): R<Committed<Filing>>
  recordFilingOutcome(c, i: Scoped & Change & { filingId: Id; outcome: 'submitted' | 'accepted' | 'rejected'
    authorityReference?: string; evidenceRef: Ref }): R<Committed<Filing>>

  // payroll-exchange, payroll-disposition
  validateImport(c, i: Scoped & Command & { file: Uint8Array; type: 'csv' | 'json'; mapping?: CsvMapping }): R<ImportBatch>
  commitImport(c, i: Scoped & Command & { importId: Id; digest: string }): R<JobRef>
  getImport(c, q: Scoped & { importId: Id }): R<ImportBatch>
  cancelImport(c, i: Scoped & Command & { importId: Id }): R<Committed<ImportBatch>>
  exportPayroll(c, i: Scoped & Command & { select?: { payeeIds?: Id[]; from?: CalendarDate; to?: CalendarDate
    parts?: (keyof PayrollExchangeDocument)[] } }): R<JobRef>
  getExport(c, q: Scoped & { exportId: Id }): R<{ state: Job['state']; bytes?: Uint8Array; expiresAt?: Instant }>
  exportSubjectData(c, i: Scoped & Command & { payeeId: Id }): R<{ document: PayrollExchangeDocument; asOf: Instant }>
  applyDisposition(c, i: Scoped & Command & { subject: Ref[]; action: Disposition['action']; authorityRef: Ref }):
    R<Committed<Disposition>>
  getDisposition(c, q: Scoped & { dispositionId: Id }): R<Disposition>

  // payroll-report-source, payroll-operations
  getReportSource(c, i: ReportRequest): R<ReportAnswer>
  listChanges(c, q: Scoped & { checkpoint?: string; limit?: number }):
    R<{ changes: PayrollEvent[]; checkpoint: string }>
  getOperation(c, q: { operationId: Id }): R<Receipt>
  listJobs(c, q: ListQuery & { employerPayrollId?: Id; state?: Job['state'] }): R<Page<Job>>
  retryJob(c, i: Command & { jobId: Id }): R<Job>
  cancelJob(c, i: Command & { jobId: Id }): R<Job>
  acceptSourceChange(c, i: Command & SourceChange): R<Receipt>          // server only
  runDueWork(c, i: Command & { task: PayrollTaskName; employerPayrollId?: Id }): R<TaskResult>   // server only
  getReadiness(c): R<Readiness>
}
```

`expectedRevision` on a payee sub-record operation (`setParameters`, `setRecurringElement`, `setOpeningBalances`, a new deduction order) is the payee record's.

Supporting types:

```ts
type PayeeProfile = { payee: PayeeRecord; parameters: ParameterVersion[]; destinations: Destination[]
  recurring: RecurringElement[]; orders: DeductionOrder[]; balances: Record<string, Decimal>; history: Ref[] }
type DestinationProposal = { owner: Destination['owner']; method: Destination['method']; accountName?: string
  account?: AccountDetails; split: Destination['split'] }
type PayInputSubmission = { payeeId: Id; elementCode: string; quantity?: Decimal; unit?: string; rate?: Decimal
  amount?: Money; period: PayInput['period']; source: PayInput['source']; note?: string; evidenceRef?: Ref }
type InputReceipt = { inputId: Id; status: 'accepted' | 'held' | 'rejected'; reason?: string; duplicate: boolean
  adjustmentId?: Id; receipt: Receipt }
type RecordedResult = { payeeId: Id; lines: Omit<ResultLine, 'trace'>[]; gross: Money; totalDeductions: Money
  net: Money; employerCost: Money; balancesAfter?: Record<string, Decimal> }
type SourceChange = { source: 'employment' | 'time' | 'party' | 'identity' | 'rules' | 'provider'
  eventId: string; subject: Ref }                  // a notification: Payroll re-reads the exact revision
type ReportRequest = { employerPayrollIds?: Id[]; asOf?: Instant; from?: CalendarDate; to?: CalendarDate
  measures: ReportMeasure[]; dimensions: ('employer' | 'period' | 'tax-year' | 'element' | 'accounting-key')[] }
type ReportMeasure = 'headcount-paid' | 'gross' | 'deductions' | 'net' | 'employer-cost' | 'liabilities-outstanding'
  | 'adjustments' | 'exceptions' | 'filing-status' | 'payment-status'
type ReportAnswer = { asOf: Instant; rows: { dimensions: Record<string, string>
  values: Partial<Record<ReportMeasure, Decimal | null>>; suppressed: boolean }[] }
type TaskResult = { processed: number; failed: number; deferred: number }
type PayrollTaskName = `payroll.${'jobs' | 'calendar-maintenance' | 'statement-issue' | 'reconciliation'
  | 'obligation-watch' | 'retention-review' | 'outbox-relay'}`
```

`listChanges` needs `runs:view`; report cells covering fewer than five payees are `null` with `suppressed: true` for a caller without it, and only approved results are reported.

### 4.5 HTTP API

Base `/api/payroll/v1`. JSON (`application/json; charset=utf-8`), request limit 256 KiB, 2 MiB for imports and packs (imports to 10 MiB as `multipart/form-data` or `text/csv`). Unknown fields are `INVALID_INPUT`.

- Caller: from the session cookie, or a bearer service token where `serviceAuthentication` is composed. No caller field is read from the request.
- Commands: `Idempotency-Key` header (required). Changes: `If-Match: "<revision>"` (required). `X-Correlation-Id` optional.
- State-changing browser requests need a same-origin `Origin`.
- Success: `200` read or command, `201` creation, `202` job. Bodies are the `value` of the result; `Cache-Control: no-store` on any pay or personal data; files are `Content-Disposition: attachment`.
- Failure: `application/problem+json` (RFC 9457) with `type`, `title`, `status`, `code`, `correlationId`, and `field`, `operationId`, `requirement` where present. No values, identifiers, names, destinations or provider text.
- Path identifiers must agree with the body; a duplicate identifier in the body is `INVALID_INPUT`.

`E` is `/employers/:employerPayrollId`.

| Operation | Method and path |
|---|---|
| listEmployerPayrolls, createEmployerPayroll | GET, POST /employers |
| getEmployerPayroll, changeEmployerPayroll | GET, PATCH E |
| setPayingAccount | PUT E/paying-account |
| transferEmployerPayroll | POST E/transfer |
| previewAuthorityChange, changeAuthority | POST E/authority/preview; POST E/authority |
| listCalendars, saveCalendar | GET, POST E/calendars |
| listPeriods, movePayDate | GET E/periods; POST E/periods/:periodId/pay-date |
| listElements, saveElement, retireElement | GET, POST E/elements; POST E/elements/:elementId/retire |
| listPayees, getPayee | GET E/payees; GET E/payees/:payeeId |
| enrolPayee, changePayee, endPayee | POST E/payees; PATCH E/payees/:payeeId; POST E/payees/:payeeId/end |
| setParameters | POST E/payees/:payeeId/parameters |
| setRecurringElement, saveDeductionOrder | POST E/payees/:payeeId/elements; POST E/payees/:payeeId/orders |
| setOpeningBalances | POST E/payees/:payeeId/opening-balances |
| proposeDestination, verifyDestination | POST E/destinations; POST E/destinations/:destinationId/decision |
| listRecipients, saveRecipient | GET, POST E/recipients |
| listRulePacks, getRulePack, importRulePack | GET /rule-packs; GET /rule-packs/:packId; POST /rule-packs |
| validateRulePack, qualifyRulePack | POST /rule-packs/:packId/validate, /qualification |
| publishRulePack, retireRulePack, withdrawRulePack | POST /rule-packs/:packId/publish, /retire, /withdraw |
| submitPayInput, listPayInputs, getInputReceipt | POST, GET E/inputs; GET E/inputs/:inputId |
| changePayInput, withdrawPayInput | PATCH E/inputs/:inputId; POST E/inputs/:inputId/withdraw |
| listAdjustments, decideAdjustment | GET E/adjustments; POST E/adjustments/:adjustmentId |
| createRun, listRuns, getRun | POST, GET E/runs; GET E/runs/:runId |
| changeRunPopulation, calculateRun, recordResults | POST E/runs/:runId/population, /calculate, /results |
| previewPay | POST E/payees/:payeeId/preview |
| getResult, listExceptions | GET E/runs/:runId/results[/:payeeId]; GET E/runs/:runId/exceptions |
| acknowledgeWarning | POST E/runs/:runId/exceptions/:exceptionId |
| submitRun, returnRun, cancelRun, approveRun, revokeApproval | POST E/runs/:runId/submit, /return, /cancel, /approve, /revoke |
| listStatements, getStatement | GET E/statements; GET E/statements/:statementId |
| renderStatement | GET E/statements/:statementId/document; GET /me/statements/:statementId/document |
| listQueries, answerQuery | GET E/queries; POST E/queries/:queryId |
| listLiabilities, disputeLiability | GET E/liabilities; POST E/liabilities/:liabilityId/dispute |
| preparePayments, listPayments, getPayment | POST, GET E/payments; GET E/payments/:batchId |
| releasePayments, cancelPayments, sendPayments | POST E/payments/:batchId/release, /cancel, /send |
| exportPaymentFile, recordPaymentOutcome | GET E/payments/:batchId/file; POST E/payments/:batchId/outcomes |
| listFilings, getFiling, prepareFiling | GET E/filings; GET E/filings/:filingId; POST E/filings |
| releaseFiling, submitFiling, recordFilingOutcome | POST E/filings/:filingId/release, /submit, /outcome |
| listMyPay, getMyStatement | GET /me/pay; GET /me/statements/:statementId |
| proposeMyDestination, proposeMyParameters | POST /me/payees/:payeeId/destinations, /parameters |
| raiseQuery, replyQuery | POST /me/statements/:statementId/queries; POST /me/queries/:queryId |
| validateImport, commitImport, getImport, cancelImport | POST E/imports; POST E/imports/:importId/commit; GET E/imports/:importId; POST E/imports/:importId/cancel |
| exportPayroll, getExport | POST E/exports; GET E/exports/:exportId |
| exportSubjectData | POST E/payees/:payeeId/subject-export |
| applyDisposition, getDisposition | POST E/dispositions; GET E/dispositions/:dispositionId |
| getReportSource | POST /reports/source |
| listChanges | GET E/changes |
| getOperation | GET /operations/:operationId |
| listJobs, retryJob, cancelJob | GET /jobs; POST /jobs/:jobId/retry, /cancel |
| getReadiness | GET /health |

`acceptSourceChange` and `runDueWork` are server only and have no route. No other route exists.

### 4.6 Client

```ts
function usePayrollClient(options?: { baseURL?: string }): PayrollClient
```

`PayrollClient` has every `PayrollService` method with a route in §4.5, taking the same input without the caller and returning `R<…>`. It sets the headers from `idempotencyKey`, `expectedRevision` and `correlationId`. It never retries a command; reusing the same key after a lost response is safe.

Recorded results, for the default mode:

```ts
const client = usePayrollClient()
const done = await client.recordResults({ employerPayrollId, runId, expectedRevision: 2, idempotencyKey,
  evidenceRef: { owner: 'host', type: 'file', id: 'bureau-2026-03' },
  results: [{ payeeId, gross: gbp('2000.00'), totalDeductions: gbp('300.00'), net: gbp('1700.00'),
    employerCost: gbp('2060.00'), lines }] })     // gbp = (amount) => ({ amount, currency: 'GBP' })
if (!done.ok) showError(done.error.messageKey, done.error.field)
```

### 4.7 Errors

`PAYROLL_ERRORS` is an Error Normalisation schema 1 catalogue: `source: 'payroll'`, `revision: '1'`; `inputCode` equals `code`; message key `payroll.error.<code>`. Unknown failures use the unclassified fallback. Severity is `warning` except `INTEGRITY_FAILURE`.

| Code | Category, retry | HTTP | Meaning and recovery |
|---|---|---|---|
| `INVALID_INPUT` | invalid, no | 400, 422 | Shape, field or limit breach |
| `AUTHENTICATION_REQUIRED` | unauthenticated, conditional | 401 | Sign in, or meet `requirement` |
| `ACCESS_DENIED` | forbidden, no | 403 | Known target, action not permitted |
| `NOT_FOUND` | not_found, no | 404 | Missing or concealed |
| `REVISION_CONFLICT` | conflict, conditional | 409 | Re-read and reapply |
| `IDEMPOTENCY_CONFLICT` | conflict, no | 409 | Key or source identity reused with different content |
| `STATE_CONFLICT` | conflict, no | 409 | Not allowed in the current state |
| `DUPLICATE_PAY` | conflict, no | 409 | Period, source or liability already covered |
| `RUN_STALE` | conflict, conditional | 409 | Recalculate |
| `RUN_BLOCKED` | conflict, conditional | 409 | Blocking exception or unacknowledged warning |
| `RULES_UNSUPPORTED` | invalid, conditional | 422 | No qualified rule covers the case |
| `RULE_PACK_INVALID` | invalid, no | 422 | Schema, limit or test failure |
| `APPROVAL_REQUIRED` | forbidden, conditional | 403 | A different authorised person or a completed procedure is needed |
| `DESTINATION_NOT_USABLE` | conflict, conditional | 409 | Unverified, cooling off or superseded |
| `RECORD_RESTRICTED` | forbidden, no | 403 | Restriction or hold prevents the action |
| `LIMIT_EXCEEDED` | throttled, conditional | 413, 429 | Reduce, or retry later |
| `PROVIDER_REJECTED` | invalid, conditional | 422 | Provider or authority rejected it |
| `DEPENDENCY_UNAVAILABLE` | unavailable, conditional | 503 | A required source, access, time, audit, key or storage cannot be confirmed |
| `OUTCOME_UNKNOWN` | unavailable, conditional | 503 | Reconcile with `getOperation` before acting again |
| `INTEGRITY_FAILURE` | internal, no, critical | 503 | Totals, digest or stored state inconsistent; the action is held |

### 4.8 Idempotency, revisions and failure certainty

- A key is scoped to installation, tenant, caller and command. The same key and input returns the recorded receipt; a different input is `IDEMPOTENCY_CONFLICT`. Receipts last at least 90 days.
- Source identity is `(owner, type, id, revision)`. Resubmitting returns the original receipt with `duplicate: true`; different content is `IDEMPOTENCY_CONFLICT`; a later revision supersedes an unconsumed input and opens an adjustment if the earlier one was paid.
- Each command commits records, receipt and events in one transaction. A failure before commit leaves no change. A lost response or uncertain commit is `OUTCOME_UNKNOWN` with an `operationId`; read `getOperation`.
- An input receipt says whether Payroll accepted the input, never that it was paid.

### 4.9 Events

`payroll-events` version 1:

```ts
type PayrollEventType = 'PayrollAuthorityChanged' | 'PayrollInputStatusChanged' | 'PayrollRunCalculated'
  | 'PayrollRunApproved' | 'PayrollApprovalRevoked' | 'PayrollAdjustmentApproved' | 'PayrollStatementIssued'
  | 'PayrollLiabilityChanged' | 'PayrollSubmissionStatusChanged' | 'PayrollRecordDisposed'
type PayrollEvent = { eventId: Id; type: PayrollEventType; version: 1; installationId: Id; tenantId: Id | null
  employerPayrollId: Id; subject: { type: string; id: Id; revision: number }; sequence: number
  effectiveAt: Instant; recordedAt: Instant; correlationId: Id; causationId?: Id; state: string }
```

No amounts, names, destinations or payslip content. Delivery is at least once through `messageQueue`; without it events stay in the outbox and `listChanges` replays them. Deduplicate by `eventId`, order by `sequence` per `subject`, detect gaps and re-read through authorised queries. An expired checkpoint answers `STATE_CONFLICT`; resynchronise from the queries. `PayrollAdjustmentApproved` marks approval of a run that contains adjustments.

### 4.10 Declarations for providers

Named exports of the root entry point. Each uses the provider's published declaration shape; the host hands it to that provider.

| Export | Content | Given to |
|---|---|---|
| `PAYROLL_PERMISSIONS` | §5 | Authorisation (registered by composition) |
| `PAYROLL_SETTINGS` | §2 | Configuration composition |
| `PAYROLL_ERRORS` | §4.7 | Error Normalisation |
| `PAYROLL_AUDIT_TYPES` | One definition per `PayrollAuditAssertion.type`: source `payroll`, version 1, `payroll.<noun>.<action>` for each change operation and refused decision | Audit registration |
| `PAYROLL_NOTICES` | The five purposes of §3.2, version 1, no amounts | Notifications registration |
| `PAYROLL_DIAGNOSTICS` | The codes of §7.8, version 1 | Logging registration |

**Report source** (`instance.reportSource`, Reporting's `ReportSource`): `sourceId` `payroll`, `projectionId` `payroll-cost`, `contractVersion` `1`, `schemaRevision` 1, `retrieval` `aggregates`, no `detailFields`, corrections and withdrawals supported, scope kinds `tenant` and `group`. Groupable fields are the dimensions of `ReportRequest`; measure ids are `ReportMeasure` values. `readSnapshot`, `readBatch` and `verifyCurrent` apply the caller's access and the suppression rule of §4.4; suppressed is `null`, never zero.

**Procedure source** (`instance.procedureSource`): Workflow's `verifyRequirement` for Payroll's cases. It re-reads the subject and confirms its digest and revision, changes nothing and answers `unavailable` when it cannot.

## 5. Permissions

```ts
type PayrollPermission = `payroll.${string}`
type PayrollPermissionDefinition = { owner: 'payroll'; name: PayrollPermission; description: string
  risk: 'low' | 'medium' | 'high' | 'critical'; effect: 'view' | 'change'; scopes: ('installation' | 'tenant')[]
  publicEligible: false; guestEligible: false; delegable: boolean; ownerDelegable: boolean; facts: Record<string, never>
  assurance?: Assurance; revision: 1; status: 'active' }
```

Grants target an employer payroll or a single payee record; `payroll.rule-packs:publish` is installation scope; all others are tenant scope. Hosts assign roles; Payroll hard-codes none. Suggested bundles: officer, approver, releaser, rule custodian, rights officer, operator.

| Permission (`payroll.`) | Allows | Risk; owner-delegable |
|---|---|---|
| `employers:view`, `employers:manage` | Setup, calendars, elements, authority | medium, high; yes |
| `paying-accounts:change` | The account wages are paid from | critical; yes |
| `payees:view`, `payees:manage` | Pay profiles and recipients | high; yes |
| `restricted-details:view` | Unmasked identifiers, particulars and destinations | high; yes |
| `destinations:change`, `destinations:verify` | Propose and verify where money goes | high; yes |
| `inputs:manage` | Supply and correct pay inputs | high; yes |
| `runs:view`, `runs:prepare` | Read and prepare pay | high; yes |
| `runs:approve`, `runs:revoke` | Approve or revoke | critical; yes |
| `statements:view` | Others' statements and queries | high; yes |
| `payments:view`, `payments:prepare`, `payments:reconcile` | Liabilities, batches, outcomes | high; yes |
| `payments:release` | Release, send and export instructions | critical; yes |
| `filings:view`, `filings:prepare` | Returns | medium, high; yes |
| `filings:release` | Release and submit returns | critical; yes |
| `rule-packs:view`, `rule-packs:manage` | Read and import rules | low, high; yes |
| `rule-packs:qualify` | Qualify rules | critical; no |
| `rule-packs:publish` | Publish installation rules | critical; no |
| `exchange:import`, `exchange:export` | Bulk movement | high; yes |
| `rights:manage` | Subject export, restriction, hold, disposal | critical; no |
| `reports:view` | Aggregates | medium; yes |
| `operations:view`, `operations:manage` | Health, receipts, jobs | medium, high; no |
| `own:view`, `own:change` | Own pay, proposals, queries; linked subject only | medium; self only |

Permission required per operation:

| Permission | Operations |
|---|---|
| `employers:view` | listEmployerPayrolls, getEmployerPayroll, listCalendars, listPeriods, listElements |
| `employers:manage` | createEmployerPayroll, changeEmployerPayroll, transferEmployerPayroll (both groups), previewAuthorityChange, changeAuthority, saveCalendar, movePayDate, saveElement, retireElement |
| `paying-accounts:change` | setPayingAccount |
| `payees:view` | listPayees, getPayee, listRecipients |
| `payees:manage` | enrolPayee, changePayee, endPayee, setParameters, setRecurringElement, saveDeductionOrder, setOpeningBalances, saveRecipient |
| `destinations:change` / `destinations:verify` | proposeDestination / verifyDestination |
| `rule-packs:view` | listRulePacks, getRulePack |
| `rule-packs:manage` | importRulePack, validateRulePack; publishRulePack, retireRulePack, withdrawRulePack of a tenant pack |
| `rule-packs:qualify` / `rule-packs:publish` | qualifyRulePack / publishRulePack, retireRulePack, withdrawRulePack of an installation pack |
| `inputs:manage`, or the bound source identity | submitPayInput, changePayInput, withdrawPayInput |
| `runs:view`, or the originating source | listPayInputs, getInputReceipt |
| `runs:view` | listAdjustments, listRuns, getRun, getResult, listExceptions, listChanges |
| `runs:prepare` | decideAdjustment, createRun, changeRunPopulation, calculateRun, recordResults, previewPay, acknowledgeWarning, submitRun, cancelRun, answerQuery |
| `runs:approve` / `runs:revoke` | returnRun, approveRun / revokeApproval |
| `statements:view` | listStatements, getStatement, renderStatement (another's), listQueries |
| `own:view` | listMyPay, getMyStatement, renderStatement (own) |
| `own:change` | proposeMyDestination, proposeMyParameters, raiseQuery, replyQuery |
| `payments:view` | listLiabilities, listPayments, getPayment |
| `payments:prepare` | preparePayments, cancelPayments |
| `payments:release` | releasePayments, sendPayments, exportPaymentFile |
| `payments:reconcile` | disputeLiability, recordPaymentOutcome |
| `filings:view` / `filings:prepare` / `filings:release` | listFilings, getFiling / prepareFiling, recordFilingOutcome / releaseFiling, submitFiling |
| `exchange:import` / `exchange:export` | validateImport, commitImport, getImport, cancelImport / exportPayroll, getExport |
| `rights:manage`, or a trusted privacy or legal source | exportSubjectData, applyDisposition, getDisposition |
| `reports:view` | getReportSource |
| `operations:view` | getOperation (also the original caller), listJobs (also the initiator, for own calculation, import or export), getReadiness |
| `operations:manage` | retryJob, cancelJob (also the initiator, for own jobs), runDueWork (also the bound service identity) |

`acceptSourceChange` accepts only a bound source identity. `getPayee` with `unmask` and unmasked exports also need `restricted-details:view`.

Enforcement:

- High risk needs AAL2; critical needs phishing-resistant AAL2 authenticated within 900 seconds. A payee's destination proposal, subject exports and bulk exports also need authentication within 900 seconds. Short assurance answers `AUTHENTICATION_REQUIRED` with `requirement`.
- Payroll asks Authorisation for every operation on current resource facts, takes lists only from the permitted scope, and rechecks on every page and job effect. Supplied tenant, group or party identifiers are never authority.
- Hierarchy, membership and creation grant nothing. Revocation applies on the next request and stops pending jobs. Unknown identity, standing, access, link, restriction or time fails closed.
- Nobody may use operator permissions to change their own parameters, inputs, destinations or orders.
- `independent-approval`: the approver did not prepare the run or, since each included payee's last approved run, change its inputs or payee data. `independent-release`: the releaser did not prepare the batch. `independent-destination-verification`: the verifier did not propose.
- Break-glass callers cannot approve or release. There is no cross-tenant operation.
- Hidden targets answer `NOT_FOUND`; known targets without permission answer `ACCESS_DENIED`.

## 6. Screens

Optional (`/ui`, or `presentation: false`). Screens call only §4.6; controls reflect permissions and the server decides. The design's §6 fixes structure, wording and behaviour.

`/ui` uses the shared workspace and components of `@nuxt-layers/ui` and takes theming from Theme Manager's published layer and contract. The host composes them first and Payroll ships no theme of its own: `extends: ['@nuxt-layers/theme-manager', '@nuxt-layers/ui', '@nuxt-layers/payroll', '@nuxt-layers/payroll/ui']`. Without them `/ui` is not composed; the headless layer is unaffected.

```ts
type PayrollRouteName = 'home' | 'setup' | 'payees' | 'payee' | 'inputs' | 'runs' | 'run' | 'payments'
  | 'filings' | 'statements' | 'rules' | 'exchange' | 'my-pay' | 'reports' | 'operations'
```

| Route name | Default path | Screen |
|---|---|---|
| `home` | `/payroll` | Next pay day, work needing the caller |
| `setup` | `/payroll/setup` | Employer, calendar, rules, elements, paying account, authority |
| `payees`, `payee` | `/payroll/payees`, `/payroll/payees/:id` | People and pay profiles |
| `inputs` | `/payroll/inputs` | Pay changes and adjustments |
| `runs`, `run` | `/payroll/runs`, `/payroll/runs/:id` | Pay runs and the run stepper |
| `payments` | `/payroll/payments` | Liabilities, batches, outcomes |
| `filings` | `/payroll/filings` | Returns |
| `statements` | `/payroll/statements` | Others' payslips and queries |
| `rules` | `/payroll/rules` | Rule packs |
| `exchange` | `/payroll/exchange` | Import and export |
| `my-pay` | `/account/pay` | The caller's own pay |
| `reports` | `/payroll/reports` | Cost, headcount, obligations |
| `operations` | `/admin/payroll` | Readiness, jobs, receipts |

Embeddable components:

| Component | Props | Events | Slots |
|---|---|---|---|
| `PayStatementView` | `statementId: Id` (required), `employerPayrollId?: Id` (omit for own statement) | `loaded(statement: Statement)`, `query-raised(queryId: Id)`, `error(error: PayrollError)` | `header`, `actions` |
| `MyPaySummary` | `limit?: number` (default 1) | `select(statementId: Id)`, `error(error: PayrollError)` | `empty` |

```vue
<PayStatementView :statement-id="id" @query-raised="refresh" />
```

A component needs the server's `usePayrollClient` routes and renders loading, empty, unavailable, denied and failure states itself. It keeps no pay data in client persistence.

Every screen shows the employer bar with the authority mode and a permanent "Not for real pay" warning for a synthetic or unqualified pack.

**Messages:** namespace `payroll`, complete `en-GB` source, key families `payroll.error.<code>`, `payroll.exception.<code>`, `payroll.status.<state>`, `payroll.<route>.*`, `payroll.statement.*`, `payroll.confirm.*`. Hosts override keys, never rename them. Rule packs supply labels for their elements, parameters and statement fields. **Accessibility:** WCAG 2.2 AA.

**Help:** `help/manifest.json` with source `payroll`, one topic each for `payroll.setup`, `.authority`, `.payees`, `.destinations`, `.rules`, `.inputs`, `.runs`, `.exceptions`, `.corrections`, `.leavers`, `.payments`, `.filings`, `.statements`, `.my-pay`, `.queries`, `.exchange`, `.rights`, `.operations`.

## 7. Headless surface

Everything in §4 works without Nuxt or screens. A framework-independent consumer imports `composePayroll` from the root export and calls `service`.

### 7.1 Lifecycles

| Record | Transitions |
|---|---|
| Employer payroll | `setup` → `active` ↔ `suspended` → `closed`. Activation needs a confirmed employer, a calendar and an authority mode with its prerequisites. Closing needs no open run, payment or filing and no unpaid liability |
| Payee | `pending` → `active` → `leaving` → `left` → `closed`; closing needs nothing outstanding |
| Destination | `proposed` → `verified` → `active` → `superseded` or `rejected`; usable only after cooling off |
| Rule pack | `imported` → `validated` → `qualified` → `published` → `retired` or `withdrawn`. The importer cannot qualify it |
| Run | `draft` → `calculated` → `submitted` → `approved`; `submitted` returns to `draft`; `draft`, `calculated`, `submitted` → `cancelled`. Revocation returns `approved` to `draft` only while no statement is issued, no batch or filing released and no posting fact delivered |
| Payment batch | `prepared` → `released` → `sent` → `completed`; `cancelled` before sending |
| Filing | `due` → `prepared` → `released` → `submitted` → `accepted`, `rejected` or `unknown` |
| Query | `open` → `answered` → `closed`; reopenable for 30 days |
| Job | `queued` → `running` → `succeeded`, `failed`, `cancelled` or `unknown` |

Any other transition is `STATE_CONFLICT`. Authority mode changes only at a period boundary with no open run, after opening balances are reconciled and the preview digest is approved; a failed provider never causes native calculation. Approval always happens in Payroll.

### 7.2 Calculation and payment rules a consumer observes

- Exact decimal arithmetic, at least ten places internally, one currency per run, no conversion, pack rounding. Identical inputs and versions give identical results.
- Order: earnings including proration; pre-tax or pre-contribution reductions; assessable bases; statutory deductions; court-ordered deductions; voluntary deductions by priority; net pay; employer contributions.
- Net pay is never negative. A deduction that would breach protected earnings or zero is reduced by priority and the shortfall recorded and carried forward where the order or pack says. An amount that cannot be so treated blocks the payee.
- A tenant cannot hold two unclosed employer payrolls for one employer and regime (`STATE_CONFLICT`). Periods neither overlap nor leave gaps (except ad hoc); a period with a run cannot be changed, only its pay date before approval. A calendar change takes effect at a boundary of both calendars without missing or paying a day twice.
- A used pay element is retired, never deleted or reclassified. A one-off source fact counts once across all runs and payee records; a standing basis once per period. Where an employment or time source is bound, it alone supplies those facts.
- A destination change never alters a released batch, and the payee is notified of each change.
- A regular run includes every payee due; holding one needs a reason. Approval is refused while any included result is stale or blocked, any warning is unacknowledged, or an earlier unfinished run holds a payee's cumulative balances.
- Approval atomically locks results, consumes inputs, updates balances and orders, creates liabilities and writes events. Statements issue at approval or `statement-issue-days-before-pay-date` before pay day, whichever is later, and are immutable.
- A payment item that is `pending`, `accepted` or `unknown` cannot be instructed again. Only confirmed rejection, return or cancellation reopens it. Acceptance is not settlement.
- Exporting a released batch again produces the same message identity and bytes.
- A filing is never reported as filed because it was generated or sent.
- Approved results are never edited: corrections create adjustments, then a later run or a correction run.

### 7.3 Concurrency and consistency

Changes need the current revision. The store enforces one regular run per calendar period, one consumption per source revision, one live payment per amount and balance ordering. Reads are strongly consistent with committed state; accounting status and event delivery are eventually consistent and shown as such.

### 7.4 Jobs, tasks and retry

Run calculation, import commit and export are durable jobs run by Payroll; a calculation commits per payee, can be cancelled between payees and resumes without duplicates. Two calculation and two import jobs run per tenant at once; more are queued visibly.

| Task | `every` | Behaviour |
|---|---|---|
| `payroll.jobs` | `10s` | Runs queued jobs; bounded, tenant-fair |
| `payroll.calendar-maintenance` | `1d` | Keeps periods generated 13 months ahead |
| `payroll.statement-issue` | `15m` | Issues due statements |
| `payroll.reconciliation` | `5m` | Polls outstanding provider operations; never resends an unknown one |
| `payroll.obligation-watch` | `1d` | Raises cut-offs, overdue liabilities and filings, stale runs |
| `payroll.retention-review` | `1d` | Lists eligible records; removes expired transient data |
| `payroll.outbox-relay` | `60s` | Delivers events and posting facts |

The host's Scheduler runs them, or an operator calls `runDueWork`. One run per task and employer payroll is active; missed occurrences coalesce; repeats are harmless. Confirmed transient failures retry with jittered exponential backoff from 1 second to 15 minutes, at most eight times in 24 hours, then raise an operational exception. Unattended work uses a service identity limited to its purpose, rechecks authority, settings, holds and revisions before each effect, and never approves or releases.

Synchronous operations have a five-second deadline; anything longer is a job. A provider call that times out after possible effect is `unknown`.

### 7.5 Degraded operation

| Unavailable | Effect |
|---|---|
| Identity, Authentication, Authorisation, database | All protected operations refuse |
| Clock | Calculation, approval, release, issue and verification refuse; historical reads continue |
| Party | Setup, enrolment, calculation and filing for affected records refuse |
| Cryptography | Writes and unmasked reads of protected fields refuse; nothing is stored unprotected |
| Configuration | Operations that depend on an unconfirmed value refuse |
| Audit | Operations needing custody before effect refuse (§7.7); others commit and show `evidence: 'pending'` |
| Employment or time source (once bound) | Affected payees are held with an exception; never zero, never inferred |
| Legal or privacy constraint where required | The action, disclosure or disposal is held |
| Integrations or a provider | No external mode or electronic submission; export and manual recording remain |
| Accounting, Export, Notifications, Message Queue, Scheduler, Logging | Only that feature is absent or pending; no outcome changes |

One failing payroll, tenant or provider does not stop others. `getReadiness` names affected functions without internal detail.

### 7.6 Limits

Page 50, maximum 200. Request 256 KiB (2 MiB imports and packs). Import 20,000 rows or 10 MiB. 500 lines per result. 600 requests per minute per user and a configured quota per source. Rule pack 500 steps, 200 parameters, 10,000 table rows. Design capacity: 200 tenants, 5,000 employer payrolls, 1,000,000 payee records, 20,000 payees in a run. Work beyond a limit is refused or queued visibly, never truncated.

### 7.7 Security, privacy, retention and audit

- TLS, encryption at rest and application encryption of restricted-**S** fields (bank and token details, account names, sensitive parameters, identifiers, statement snapshots and filing payloads) with rotatable host keys; tenant row isolation. Payroll meets OWASP ASVS 5.0.0 Level 2, with Level 3 controls for destinations, approval, release, filing and restricted data.
- No amounts or personal values in events, notices, URLs, logs or errors. Deductions revealing union membership or health carry a neutral operator label.
- Hostile imports, packs and provider data are bounded and schema-checked; no code or external references; CSV formulas neutralised.
- Retention is the longer of the pack's minimum, `retention-minimum-years` from the end of the tax year and any qualified obligation or hold. Drafts and rejected proposals expire after 90 days, staged imports after 24 hours. Disposal removes or anonymises personal values, keeping non-identifying totals, identifiers and a tombstone; nothing personal is destroyed without an authorised decision. Restore never resurrects erased data, revoked approvals or superseded destinations, and never resends.
- Audit types are `payroll.<area>.<action>` for employer (created, changed, transferred, authority-changed), paying-account (changed), payee (enrolled, changed, ended), destination (proposed, verified, rejected), rule-pack (imported, qualified, published, retired, withdrawn), input (accepted, changed, withdrawn), run (created, calculated, warning-acknowledged, submitted, returned, approved, revoked, cancelled), statement (issued), payment (prepared, released, sent, exported, outcome-recorded, cancelled), filing (prepared, released, submitted, outcome-recorded), data (imported, exported, subject-exported), disposition (applied), job (controlled), plus `payroll.pay.viewed` and `payroll.access.denied`.
- Approval, revocation, release, send, submission, payment file export, destination verification, paying-account change, subject or bulk export and disposal require Audit custody of intent before the effect. Audit failure never invents success or repeats an effect.

### 7.8 Diagnostics, storage and recovery

```ts
type PayrollDiagnostic = { eventId: Id; occurrenceTime: Instant; definitionVersion: 1
  code: `payroll.log.${'outcome_reconciled' | 'source_rejected' | 'outcome_unknown'
    | 'outbox_delayed' | 'limit_reached' | 'dependency_failed' | 'job_failed' | 'calculation_failed'
    | 'provider_failed' | 'configuration_invalid' | 'integrity_failed'}`
  severity: 'info' | 'warning' | 'error' | 'critical'; operation: string; durationMs?: number
  correlationId: Id; counts?: Record<string, number> }
```

No names, amounts, identifiers, destinations, file content or tokens. A logging failure changes no outcome. Metrics cover operation rate, latency and errors, job progress and age, outbox age, unknown outcomes, overdue obligations and refusals, without tenant or person labels outside authorised operator views.

Payroll owns the PostgreSQL schema `payroll`, its migrations, operation receipts, jobs and outbox, and needs no other store. No pay record, result, access decision or destination is cached. Migrations are resumable and preserve identifiers, history, balances, receipts and outbox order; an incompatible schema blocks writes. Recovery point 15 minutes, recovery time four hours, no loss of a committed release. Upgrades never change a stored result and must reproduce pack test cases.

### 7.9 Compatibility and consumer obligations

Additive fields are compatible; a changed meaning needs a new major contract, migration guidance and a deprecation period. Consumers ignore unknown response fields and event types. Consuming artefacts must submit corrections as later revisions, hold input authority for the employer payroll, treat acceptance as not payment, and read results only through permitted operations with their revision, authority mode, completeness and certainty.

## 8. Data formats

### 8.1 Rule pack `nuxt-layers.payroll-rules` version 1

UTF-8 JSON; declarative and immutable: no code, loops or external access.

```ts
type RulePackDocument = {
  format: 'nuxt-layers.payroll-rules'; version: 1
  code: string; packVersion: string; synthetic: boolean
  jurisdiction: string; regime: string; effective: Effective
  taxYear: { startMonth: number; startDay: number }
  coverage: { workerCategories: string[]; excludedCategories?: string[]; frequencies: Frequency[]
    currencies: CurrencyCode[] }
  languages: { default: string; labels: Record<string, Record<string, string>> }
  classifications: { code: string; kind: PayElement['kind']; preTax?: boolean; assessableFor: string[] }[]
  parameters: { code: string; type: 'string' | 'decimal' | 'integer' | 'boolean' | 'date'; values?: string[]
    required: boolean; sensitive: boolean; payeeDeclarable: boolean }[]
  tables: Record<string, Record<string, Decimal | string>[]>
  balances: { code: string; add: Operand; reset: 'tax-year' | 'never' }[]   // accumulated per approved result
  steps: Step[]                                         // run in declared order
  rounding: { mode: 'half-up' | 'half-even' | 'down' | 'up'; scale: number; point: 'line' | 'total' }
  proration: { code: string; method: 'calendar-days' | 'working-days' | 'fixed-divisor'; divisor?: Decimal }[]
  retrospective: 'current-period' | 'restate'
  validations: { code: ExceptionCode; severity: 'blocking' | 'warning'; when: Condition }[]
  limits: { code: string; protectedEarnings?: Operand; maximumDeductionPercent?: Decimal }[]
  statement: { fields: { labelKey: string; value: Operand }[]; types: string[] }
  recipients: { code: string; kind: Recipient['kind']; dueDays: number; dueFrom: 'pay-date' | 'period-end' }[]
  filings: { type: string; per: 'run' | 'period' | 'year' | 'payee'; dueDays: number }[]
  retention: { minimumYears: number }
  tests: { name: string; input: CalculationInput; expected: Record<string, Decimal> }[]
}
type Operand = { literal: Decimal | string | boolean } | { input: string } | { parameter: string } | { step: string }
type Condition = { left: Operand; operator: '=' | '!=' | '<' | '<=' | '>' | '>='; right: Operand }
type Step = { id: string; line?: { elementCode: string; classification: string; recipient?: string } } & (
  | { op: 'sum'; classifications: string[] }
  | { op: 'arithmetic'; operator: '+' | '-' | '*' | '/'; left: Operand; right: Operand }
  | { op: 'percentage'; base: Operand; percent: Operand }
  | { op: 'fixed'; amount: Operand }
  | { op: 'bands'; base: Operand; table: string; mode: 'per-period' }
  | { op: 'bands'; base: Operand; table: string; mode: 'cumulative'; baseBalance: string; chargeBalance: string }
  | { op: 'bracket'; base: Operand; table: string }
  | { op: 'lookup'; key: Operand; table: string; column: string }
  | { op: 'minimum' | 'maximum'; of: Operand[] }
  | { op: 'prorate'; amount: Operand; proration: string }
  | { op: 'select'; when: Condition; then: Operand; otherwise: Operand }
  | { op: 'round'; value: Operand; mode: 'half-up' | 'half-even' | 'down' | 'up'; scale: number })
```

Keys of `tests[].expected` are step ids, `gross` or `net`. A `bands` table has rows `{ from, rate }` in ascending `from`; each slice of the base is charged at its row's percentage rate. A `bracket` table has the same rows and applies one row's rate to the whole base. A `cumulative` step charges `baseBalance` plus the current base, less `chargeBalance`; thresholds are annual and pro-rated by `period.number` over the periods in the tax year. A `prorate` step multiplies by `eligibleDays/days` (calendar-days), `eligibleWorkingDays/workingDays` (working-days) or `eligibleDays/divisor` (fixed-divisor, applied to an annual amount).

Input names are `gross`, `quantity.<elementCode>`, `amount.<elementCode>`, `balance.<code>` and `period.<field>` for the numeric fields of `CalculationInput.period`. A step refers only to inputs, parameters and earlier steps. Ordering operators apply to decimals only. Division by zero, a missing table row or an unknown operand blocks the payee as `unsupported-case`.

Minimal synthetic example (`XTS` is the ISO 4217 test currency):

```json
{ "format": "nuxt-layers.payroll-rules", "version": 1, "code": "zz-synthetic", "packVersion": "1.0.0",
  "synthetic": true, "jurisdiction": "ZZ", "regime": "example", "effective": { "from": "2026-01-01" },
  "taxYear": { "startMonth": 1, "startDay": 1 },
  "coverage": { "workerCategories": ["employee"], "frequencies": ["monthly"], "currencies": ["XTS"] },
  "languages": { "default": "en-GB", "labels": { "en-GB": { "tax": "Tax", "pension": "Pension" } } },
  "classifications": [{ "code": "pay", "kind": "earning", "assessableFor": ["tax", "pension"] },
    { "code": "statutory", "kind": "deduction", "assessableFor": [] }],
  "parameters": [], "tables": { "tax": [{ "from": "0", "rate": "0" }, { "from": "1000", "rate": "20" }] },
  "balances": [],
  "steps": [
    { "id": "gross", "op": "sum", "classifications": ["pay"] },
    { "id": "tax", "op": "bands", "base": { "step": "gross" }, "table": "tax", "mode": "per-period",
      "line": { "elementCode": "tax", "classification": "statutory", "recipient": "tax" } },
    { "id": "pension", "op": "percentage", "base": { "step": "gross" }, "percent": { "literal": "5" },
      "line": { "elementCode": "pension", "classification": "statutory", "recipient": "pension" } } ],
  "rounding": { "mode": "half-up", "scale": 2, "point": "line" }, "proration": [], "retrospective": "current-period",
  "validations": [], "limits": [], "statement": { "fields": [], "types": ["payslip"] },
  "recipients": [{ "code": "tax", "kind": "tax", "dueDays": 14, "dueFrom": "pay-date" },
    { "code": "pension", "kind": "pension", "dueDays": 19, "dueFrom": "pay-date" }],
  "filings": [], "retention": { "minimumYears": 1 },
  "tests": [{ "name": "monthly 2000", "input": { "period": { "start": "2026-01-01", "end": "2026-01-31",
      "payDate": "2026-01-28", "taxYear": "2026", "number": 1, "frequency": "monthly",
      "days": 31, "workingDays": 22, "eligibleDays": 31, "eligibleWorkingDays": 22 }, "currency": "XTS",
      "workerCategory": "employee", "parameters": {}, "balances": {},
      "lines": [{ "elementCode": "salary", "classification": "pay",
        "amount": { "amount": "2000.00", "currency": "XTS" }, "sourceRefs": [] }] },
    "expected": { "tax": "200.00", "pension": "100.00", "net": "1700.00" } }] }
```

The shipped synthetic pack also exercises every operation, carries an employer contribution and is permanently marked not for real pay.

### 8.2 Exchange `nuxt-layers.payroll` version 1

```ts
type PayrollExchangeDocument = {
  format: 'nuxt-layers.payroll'; version: 1; exportedAt: Instant; employer: Partial<EmployerPayroll>
  calendars?: PayCalendar[]; periods?: PayPeriod[]; elements?: PayElement[]; recipients?: Recipient[]
  payees?: PayeeRecord[]; parameters?: ParameterVersion[]; destinations?: Destination[]
  recurring?: RecurringElement[]; orders?: DeductionOrder[]; openingBalances?: OpeningBalance[]
  inputs?: PayInput[]; runs?: PayRun[]; results?: PayResult[]; statements?: Statement[]
  liabilities?: Liability[]; payments?: PaymentBatch[]; filings?: Filing[]
  recordedResults?: (RecordedResult & { periodStart: CalendarDate })[]      // import only
  rules?: { code: string; packVersion: string; digest: string }[]
  totals: Record<string, Decimal>; provenance: Ref[]
}
type CsvMapping = { entity: 'payees' | 'parameters' | 'inputs' | 'opening-balances' | 'recorded-results'
  columns: Record<string, string> /* target field → CSV header */; delimiter?: ',' | ';' | '\t' }
```

- Import accepts `payees`, `parameters`, `inputs`, `openingBalances` and `recordedResults`; other parts are export only.
- A row is matched by natural key, not by another system's identifier: payee by `payrollNumber`; parameter by payee, `code` and `effective.from`; input by source `owner`, `type`, `id`, `revision`; opening balance by payee, `taxYear`, `code`; recorded result by payee and `periodStart`.
- CSV mapping targets are property names of the entity's type, dotted for nested values (`amount.amount`); `payrollNumber` identifies the payee. Destinations in a file are proposals: import cannot verify, approve or claim payment.
- Validation is a dry run with per-row outcomes, control totals and a digest. Only that digest may be committed, within 24 hours; rows commit per payee.
- Recorded results must reconcile: earnings less deductions, adjusted by stated reimbursements, equals net.
- Moving between tenants is export then import, creating unrelated records. Masked values are exported masked unless the caller may unmask.

### 8.3 Payment files

`pain.001.001.09`, validated against its schema: `MsgId` is the batch `messageId`, one payment information block per batch, `EndToEndId` is the item `endToEndId`, amounts in the batch currency. CSV columns in order: `message_id, end_to_end_id, creditor_name, scheme, account_identifier, agent_id, amount, currency, execution_date, reference`; UTF-8 with CRLF; a cell starting `=`, `+`, `-`, `@`, tab or carriage return is prefixed with `'`. Other formats use a `BankFileAdapter`.

## 9. Test substitutes

`@nuxt-layers/payroll/testing` is part of the target. Until it is released, build a substitute from this contract.

```ts
type SubstituteOptions = { now?: Instant; callers?: PayrollCaller[]
  grants?: { principalId: Id; permission: PayrollPermission; resourceId: Id }[]
  faults?: Partial<Record<keyof PayrollPorts, 'unavailable' | 'unknown' | 'rejected'>> }
function createPayrollSubstitute(options?: SubstituteOptions):
  { service: PayrollService; events: PayrollEvent[]; advance(to: Instant): void }
function createPayrollPortSubstitutes(options?: SubstituteOptions): PayrollPorts   // in-memory, fault-injectable
const syntheticRulePack: RulePackDocument
```

A substitute of either kind must reproduce: success and each error code of §4.7; permission, assurance, separation and self-change refusals; concealment as `NOT_FOUND`; isolation across two tenants, sibling and parent groups, two employer payrolls and two payees; every state transition of §7.1 and refused transitions; idempotent replay, conflicting replay and revision conflict; duplicate and superseded inputs; unknown outcomes and their reconciliation; and each degraded case of §7.5. It never skips authorisation, separation or concealment. Substitutes are not for production: `composePayroll` rejects substitute ports unless `NODE_ENV` is `test`.

Acceptance conditions are the design's §7. An independent consumer proves this contract by composing with only it and, with optional ports absent, setting up an employer, enrolling a payee, calculating, approving, issuing a statement, releasing and exporting payment and recording its outcome.

## 10. You will hit this

| Surprise | What to do |
|---|---|
| Nothing calculates for a real jurisdiction | Payroll ships no statutory rules. Qualify a pack or calculator, or use `recorded` or `external` mode |
| A run cannot be approved by the person who prepared it | Grant a second approver, or for a personal employer keep the default `false` |
| New bank details are not usable at once | Verification by another person, then the cooling-off period |
| `approveRun` answers `AUTHENTICATION_REQUIRED` | Step up to phishing-resistant AAL2 within 900 seconds and retry with the same key |
| Payment is `accepted` but the liability is still open | Acceptance is not settlement; record or receive settlement |
| A missing timesheet blocks a payee | Missing is never zero: submit the units or hold the payee |
| You cannot cancel a run after statements issue | Correct it |
| Party, Employment or time bindings are missing | Implement the port over their public interface, or omit an optional one; see below |

### Outstanding reconciliation

These cannot be closed from this repository. Each is a publication or verification owed by another owner or by implementation.

| Subject | Position | Needed from |
|---|---|---|
| Party operations | `bindParty` and linking map to `getSnapshot`, `resolveParties` and `listMyRecords` in the Party design; they ship when Party publishes them | Party |
| Employment operations | `bindEmployment` maps to `getPayBasis` and `reconcileHandoff`; the receipt status for a held item is confirmed at publication | Employment |
| Approved time | `bindTime` maps to `getApprovedTimeStatement` and `acknowledgeHandoff`; neither shape is published | Time & Attendance |
| Other provider mappings | Target contracts are published but not all implemented; verify each factory in §3, and change Payroll's receiving shape rather than assume a provider operation | Each provider |
| Rule pack, exchange and payment formats | Defined here for the first time; verify against the synthetic pack, known answers and schemas before release | Payroll |
