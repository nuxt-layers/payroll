# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

**Purpose.** Payroll is a domain capability that owns employer payroll setups, calendars, payee pay profiles, pay elements, rule packs, inputs, runs and results, statements and queries, liabilities, payment batches, filings, receipts, jobs and outbox.

**Boundaries.** It does not own engagement, pay basis or leave (Employment), observed or approved hours (Time & Attendance), identity of employers or payees (Party), principals, sign-in or access decisions (Identity, Authentication, Authorisation), legal interpretation (Legal Compliance), ledger or reconciliation (Accounting), movement of money or bank credentials (banks and providers) or statutory acceptance of returns (the authority). It ships no statutory rule content. Expense claims, benefit administration, rostering and recruitment belong to their owners.

**Governing requirements.** Entries *Payroll conceptual design*, *Standards* and the decision rows in [RESOURCES.md](RESOURCES.md). The design governs behaviour and ownership; [CONTRACT.md](CONTRACT.md) governs how it is called. Fix a gap in the design before building it.

**Contract obligations.** Implement every operation, route, permission, setting, event, error, task and format in CONTRACT.md, and no other. Keep CONTRACT.md, `capability.json` and `infrastructure-requirements.json` consistent. Change a published shape additively or raise a new major version. Do not invent a provider's interface: the unreconciled ports are listed in CONTRACT.md §10.

**Conventions.** British English; ADR-0010 documentation; framework-independent TypeScript core with an optional Nuxt layer (ADR-0019); exact decimal money, never floating point; versions only from `toolchain.json`. No amounts or personal data in events, notices, logs, URLs or errors.

**Verification.** Verify against design §7 and CONTRACT.md §9, with synthetic data only. Implementation also owes a `STORAGE-REGISTER.md` listing every store, `examples/minimal-host`, the synthetic rule pack and help content. Tests and builds run only with authorisation; substitute evidence is not operational acceptance.
