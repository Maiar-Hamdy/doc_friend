# Verification, Acceptance and Delivery Gates

## 1. Evidence states

Use `PLANNED`, `IN_PROGRESS`, `BLOCKED`, `IMPLEMENTED_NOT_VERIFIED`, `VERIFIED` and `ACCEPTED` in delivery tracking. `DECISION_PENDING` describes a scope/policy dependency, not an implementation success. This specification package starts as planned; no backend/app/network tests are claimed to have run from this document.

Each `AT-<requirement ID>` scenario in the scope registry must have evidence. Record commit/build, environment/tool versions, real commands, dataset, exact result, reviewer, limitations and related decision. Use redacted recordings/log traces for manual site acceptance; do not disclose production credentials or business datasets in evidence.

## 2. Mandatory risk-based matrix

| Test ID | Scenario and expected outcome | Owners / evidence |
| --- | --- | --- |
| T-01 | Domain contains no external NuGet/EF/HTTP references; API/Widgets have no business or persistence logic | Emad/Ayman; architecture checks and reviewed dependency graph |
| T-02 | Fresh and upgrade migrations build all FKs/checks/indexes; app identity cannot alter posted history | domain owners + Emad; real PostgreSQL and privilege tests |
| T-03 | login/MFA/lockout/recovery reject invalid, expired/replayed and disabled subjects | Emad/Shahanda/Yousef; API and actual-client proof |
| T-04 | refresh reuse revokes family; password/scope/device changes invalidate HTTP, caches and live subscriptions | Emad/Ayman/Yousef; existing connection evidence |
| T-05 | BusinessUser/TechnicalSupport cannot self-grant finance permissions; empty scope means no resources | Emad/Yousef; per-action/target denial cases |
| T-06 | only selected three people on approved devices can connect externally; LAN-only identity rejected remotely | Yousef/Emad/Ayman; real VPN/devices |
| T-07 | item code/alias/retired code and six-warehouse/three-factory/run catalog match preserved source | Yara/Shahanda; catalog fixtures and comparison |
| T-08 | 2.500 t -> 2500.000 KG; 0.750 L remains 0.750; COUNT/L/KG never merged | Yara/Ayman/Shahanda; serialization and posting tests |
| T-09 | two or more concurrent requests for last available stock produce only eligible successes | Yara/Emad; barrier-started real DB transactions and final ledger sum |
| T-10 | 100 same-item input/80 output with only 20 available fails before output receipt | Yara; permanent regression test of observed prototype defect |
| T-11 | duplicate post/approval/confirmation/retry with lost response creates one owning effect | Yara/Mayar/Emad; idempotency + unique-posting proof |
| T-12 | injected financial/DB failure during stock/trade confirmation leaves no partial ledger/status/payment/audit/outbox | Yara/Mayar; rollback assertions on every participating table |
| T-13 | requested/approved/actual values remain distinct for partial/zero/excess confirmation | Yara/Mayar/Shahanda; accepted D-03 paths or blocked-policy result |
| T-14 | posted edits/deletes and independent child/generated-journal reversal fail | Yara/Mayar; API and DB safeguards |
| T-15 | manufacturing inputs/output routing/waste/loss/external ownership and completion retry are correct | Yara/Shahanda; representative run per family/factory |
| T-16 | agricultural stage correction preserves evidence; pending labor rate and advance/closure/transport payout reconcile | Yara/Mayar/Shahanda; no double expense or payment |
| T-17 | journal balance/one-side lines/accounts/closed periods/FX; concurrent allocations cannot over-settle | Mayar/Yara; real PostgreSQL tests |
| T-18 | valuation/profit/share/tax/return policies not accepted cannot create fabricated financial results | Mayar; capability and POLICY_PENDING cases |
| T-19 | screen/KPI/drill-down/PDF/XLSX agree under same date/scope/unit/currency | Mayar/Shahanda; approved sample dataset and Arabic output |
| T-20 | report download rechecks revoked scopes; formula injection and file path tampering fail | Mayar/Yousef; protected export and adversarial text |
| T-21 | all fourteen AI tools enforce scopes; prompt/tool injection cannot write or query arbitrary SQL/URL | Mohamed/Mayar/Yousef; denied tools and trusted source-link tests |
| T-22 | model timeout/unavailable state uses grounded fallback and leaves core API responsive | Mohamed/Mayar/Emad/Yousef; resource-budget and failure evidence |
| T-23 | outbox lease recovery/duplicate publication/reconnect converge without repeating business mutations | Emad/Ayman; crashed worker and repeated event test |
| T-24 | offline client logs retry once per sequence, redact injected secrets, enforce quota and show overflow/gaps | Ayman/Emad/Yousef; spool/ingest/bundle assertions |
| T-25 | device off/background/offline appears as last seen; no false current log/online guarantee | Ayman/Yousef; Windows and selected physical phones |
| T-26 | support broker rejects unauthorized caller, unknown operation, script/path injection, bad signature, stale nonce/plan | Emad/Yousef; IPC and operation failure tests |
| T-27 | network change loses API/VPN path: independent durable rollback restores prior supported config | Yousef/Emad/Ayman; lab NIC/DNS/gateway tests |
| T-28 | API/broker crash and Windows reboot while AwaitingConfirmation preserve recovery state and prevent replay | Yousef/Emad; independent local-state verification |
| T-29 | unsupported router/mobile capability is explicit; app never claims desired config is observed applied | Yousef/Ayman; capability UI/provider failure evidence |
| T-30 | fresh installed LAN client logs in and operates with internet disconnected; remote access correctly fails | Yousef/Ayman/Shahanda; real site/lab network isolation |
| T-31 | VPN/API/DB/broker restart unattended; app users cannot access RDP/DB/Ollama management paths | Yousef/Emad; restart and network ACL proof |
| T-32 | signed installer/update accepts compatible package; tampered/unsupported build fails before activation | Ayman/Yousef/Emad; real Windows/mobile install/upgrade |
| T-33 | isolated backup restore recovers DB/files/config/required keys and reconciles stock/finance | Yousef/Yara/Mayar; measured RPO/RTO and reconciliation artifact |
| T-34 | import duplicate archive/source rows, wrong encoding/currency/date/precision are caught before cutover | Emad/Yara/Mayar; staging provenance and error report |
| T-35 | fifteen LAN sessions plus agreed external devices complete representative workflows under stated data size | entire team; measured hardware/dataset/p95 timings/errors |
| T-36 | UI source inventory is mapped to delivered, pending, removed or explicitly excluded outcomes | Shahanda/Ayman; per-view/form checklist and role UAT |

Do not claim full scale from 50 demo records. Use representative and larger seeded movement/log/report datasets, document query plans and resource use, and agree latency/load thresholds before acceptance. A suggested near-instant LAN refresh is an engineering target until measured, not a contractual guarantee.

## 3. Per-feature Definition of Done

- Source requirement and accepted decisions identified; scope and owner match registry.
- Real frontend/API/domain/persistence/infrastructure behavior delivered where applicable, with all relevant states and authorization.
- Database constraints/migration reviewed; idempotency/locking/corrections tested for writes.
- API/events/operations schemas and consumer behavior agree; decimals/versions are encoded correctly.
- Relevant happy/invalid/missing/boundary/denied/concurrent/failure scenarios pass; nonapplicable dimensions are explained.
- Logs are useful, correlated, bounded and redacted; protected business audit is present.
- Build/analyzers/tests actually executed; not-run or unavailable checks remain visible.
- Reviewer accepts the diff and evidence; operation/config/recovery documentation updated.

## 4. Release deliverables

| Deliverable | Responsible acceptance |
| --- | --- |
| Source code, dependency lockfiles, architecture/ownership docs and configuration templates | Emad + Ayman, reviewed by team |
| OpenAPI, event/broker schemas, examples and client compatibility manifest | Emad + domain owners + Ayman |
| EF migrations/reviewed SQL, data dictionary and accepted seed catalogs | Emad + Yara + Mayar |
| Windows/mobile installers, signed manifests and offline prerequisite strategy | Ayman + Yousef |
| Network topology, trust/profile/enrollment, VPN/app/RDP separation and recovery runbooks | Yousef + Emad |
| Central support workspace, telemetry fleet coverage and redacted incident bundle | Ayman + Emad + Yousef |
| Rehearsed backup/restore, signed update failure/rollback and measured capacity | Yousef + domain owners |
| Legacy mapping/provenance, dry-run reports and accepted financial/quantity reconciliation | Yara + Mayar + Emad; business/accountant acceptance |
| Role-based training, source-view coverage and UAT evidence | Shahanda + Ayman; owner/users acceptance |

Hardware/license purchase, support-service response periods, project duration and deployment calendar require a separate agreement; none is implied here.

## 5. Review and change control

PR body: problem/result, requirement IDs, implementation and boundaries, contract/schema changes, verification actually run, remaining policy/site limits and named reviewer. Do not paste agent transcripts or abandoned plans as the specification.

Changes to warehouse/run catalogs, financial strategy, remote-person eligibility, privileged operations, source migration or supported platforms update the shared registry/decision record first. Do not mutate personal files into contradictory private specifications. A technical decision within existing scope may proceed with normal peer review; only unresolved business/site choices block their affected behavior.
