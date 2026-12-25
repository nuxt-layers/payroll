# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

## Architecture

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method, acceptance gates and the AI-driven development notice | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Payroll conceptual design | What Payroll does, for whom and why | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/payroll/capability-record.md) |
| Payroll artefact descriptor | Conceptual interfaces and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/payroll/artefact.json) |
| Artefact definition | Design and contract split, implementation profiles | [artefact-definition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/artefact-definition.md) |
| Standards | Capability, composition, identity and access, security, privacy, presentation and engineering | [standards](https://github.com/nuxt-layers/architecture/blob/master/docs/standards) |
| Installation architecture | Installation, tenant and group isolation | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| Declaration schemas | Capability, infrastructure and toolchain shapes | [schemas](https://github.com/nuxt-layers/architecture/tree/master/schemas) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Composition-Supplied Persistence and Capability-Owned Schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0003 | Group Model Invariants | [ADR-0003-group-model-and-identity-first.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0003-group-model-and-identity-first.md) |
| ADR-0004 | Contract and design placement | [ADR-0004-documentation-placement.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0005 | Identity and Access Management Suite | [ADR-0005-iam-suite.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0005-iam-suite.md) |
| ADR-0006 | Polyglot Persistence and Data-Store Security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0007 | Break-glass access | [ADR-0007-break-glass-emergency-access.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0007-break-glass-emergency-access.md) |
| ADR-0008 | Compatibility and evolution | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capability layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant Hierarchy and Accountable Digital Control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Governed procedures | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent core | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0020 | Encryption and keys | [ADR-0020-cryptographic-agility-and-long-term-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) |
| ADR-0021 | Machine-assisted delivery | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Consumed contracts

Normative where published. A link is not proof of an implemented or compatible provider.

| Provider | Payroll consumes | Reference |
|---|---|---|
| Identity | standing-query | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authentication | authentication-assertion, service-authentication | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Authorisation | access-decision, access-scope-query | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Clock | current-time, temporal-validation | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator | generate-uuid, validate-uuid | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic | authenticated-encryption, content-digests | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Configuration | setting-declaration, effective-settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Audit | evidence-intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Error Normalisation | normalise-error | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Legal Compliance | qualified-constraint, hold-instruction | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Privacy | disclosure-constraint, retention-coordination | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Integrations | connection-management, provider-operation | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Accounting | accounting-source | [CONTRACT.md](https://github.com/nuxt-layers/accounting/blob/master/CONTRACT.md) |
| Export | render-document | [CONTRACT.md](https://github.com/nuxt-layers/export/blob/master/CONTRACT.md) |
| Notifications | notice-intake | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Workflow | approval-case, approval-outcome | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Scheduler | schedule-registration, occurrence-dispatch | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Message Queue | message-handoff | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Logging | diagnostic-intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Help | help contribution | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Reporting | report source | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| UI | component-library (optional `/ui`) | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Theme Manager | effective-theme (optional `/ui`) | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Party | party-reference, party-linking; only a subscription facet and UUID binding are published | [CONTRACT.md](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md) |
| Employment | employment-terms, leave-entitlement; no operation contract published | [Conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/employment/capability-record.md) |
| Time & Attendance | approved-time-statement; no contract published | [Conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/time-attendance/capability-record.md) |
| Party design | Operations Payroll needs ahead of publication | [Conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/party/capability-record.md) |

## Infrastructure

Normative.

| Entry | Governs | Reference |
|---|---|---|
| Infrastructure contract | Environment connection and resource catalogue | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration, security policy and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## External standards

| Standard | Applicability | Reference |
|---|---|---|
| ISO 20022 pain.001.001.09 | Normative: payment file export | [iso20022.org](https://www.iso20022.org/) |
| RFC 9457 | Normative: problem details | [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9457) |
| RFC 4180 | Normative: CSV | [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc4180) |
| BCP 47 | Normative: language tags | [rfc-editor.org](https://www.rfc-editor.org/info/bcp47) |
| IANA time zone database | Normative: zone identifiers | [iana.org](https://www.iana.org/time-zones) |
| ISO 4217 | Normative: currency codes, including the XTS test code | [iso.org](https://www.iso.org/iso-4217-currency-codes.html) |
| WCAG 2.2 | Normative: AA interface accessibility | [w3.org](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0.0 | Normative: Level 2, with Level 3 controls for high-consequence operations | [owasp.org](https://owasp.org/www-project-application-security-verification-standard/) |
| UK GDPR and Data Protection Act 2018 | Informative: qualified by the deploying organisation; Payroll claims no legal compliance | [legislation.gov.uk](https://www.legislation.gov.uk/ukpga/2018/12/contents) |
