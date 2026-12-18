# Mayar — Individual Work Package

**Role:** Backend Finance, Trade, Reporting and AI Integration Engineer  
**Reviewers:** Yara primary; Emad for identity/shared infrastructure; Yousef Hesham for finance/privacy; Mohamed Nabil for AI protocol  
**Department specification:** [Read first](../../02_TEAM_SPECIFICATIONS/BACKEND/SPECIFICATION.md)

## 1. Mission

Own monetary truth and commercial finalization: accounting policies/data, trade/settlements, source-based reports/exports and the application API/data-tool side of Friend AI. Mohamed Nabil owns local Ollama/model engineering; integrate his port rather than duplicating runtime work.

> **Engineering notice:** follow the [charter](../../01_SHARED/ENGINEERING_CHARTER.md), [architecture](../../01_SHARED/ARCHITECTURE_AND_DATA_STRUCTURES.md), [contracts](../../01_SHARED/API_AND_EVENT_CONTRACTS.md) and [data model](../../01_SHARED/DATA_MODEL_AND_INTEGRITY.md). No invented policy/capability/test results. Paths below are planned implementation paths. Sprints have dependencies and acceptance gates, not deadlines.

## 2. Planned owned paths

- `src/backend/FriendPeanut.Domain/Finance/, Trade/`
- `src/backend/FriendPeanut.Application/Features/Finance/, Trade/, Reports/, FriendAi/ReadTools/ and conversation orchestration`
- `src/backend/FriendPeanut.Infrastructure/Persistence/Configurations/ finance/trade/report/conversation mappings`
- `src/backend/FriendPeanut.Infrastructure/Reports/, Ai/ToolExecution/ (Mohamed owns Ai/Ollama/)`
- `tools/migration/finance/ source/currency/party/capital mappings`
- `tests/backend/ finance/trade/export/AI authorization and cross-module integration`

## 3. Required implementation output

1. Parties/centers/currencies, accounts/periods and reviewed opening-balance workflows.
2. Receipts/payments/transfers/expenses/journals/reversals/open-item allocation and concurrency protection.
3. Approved accounting templates and partner/register views; pending valuation/profit/rate rules stay explicit.
4. Sale/purchase/return/actual-quantity review and coherent stock-finance finalization with Yara.
5. Six-group report/query/export definitions with scope/date/unit/currency reconciliation and protected files.
6. User-owned AI API/conversations, fourteen current authorized read tools, tool dispatch and integration of Mohamed's bounded inference/fallback contract.

## 4. Sprint work and dependencies

| Sprint | Your concrete delivery | Integration/exit evidence |
| --- | --- | --- |
| S0 | finance/trade/report definitions; accountant decision worksheet and cross-module posting participant contract | Contribute your evidence to S0 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S1 | party/cost-center/currency DTOs and pending-policy representation; review Emad's auth/session changes | Contribute your evidence to S1 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S2 | parties/centers/FX-reference versions and read projections; frontend fixtures and AI model-port integration contract with Mohamed | Contribute your evidence to S2 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S3 | approved/no-policy financial participant boundary, test journal-failure rollback with Yara | Contribute your evidence to S3 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S4 | external production approved service revenue participant and financial reconciliation | Contribute your evidence to S4 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S5 | funding and cash/payout integration with one financial account and no duplicate expense | Contribute your evidence to S5 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S6 | accounts/periods/openings, journals/reversals, settlement locks, approved accounting templates and partner movements | Contribute your evidence to S6 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S7 | trade lifecycle, quantities/snapshots, finalization/settlements/returns and statements | Contribute your evidence to S7 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S8 | report definitions/projections/files, all fourteen authorized read tools, user conversations and integration of Mohamed's model/fallback port | Contribute your evidence to S8 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S9 | finance/report upgrade reconciliation, protected export and policy-state regression | Contribute your evidence to S9 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S10 | finance/party/currency/capital mappings and accepted monetary reconciliation | Contribute your evidence to S10 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |

Start only when the shared inputs stated in the sprint plan are available. Independent tasks may proceed in parallel. A missing business/site decision blocks only the affected behavior; do not replace it with a default.

## 5. Owned requirement checklist

For Network/Security this list identifies mandatory operational/security responsibility across the application integration owners. For AI it identifies Mohamed's solution ownership; Mayar retains the Backend API/data-tool responsibility. Frontend/Backend lists are the respective implementation assignments.

### FIN-01 — Parties and cost centers

**Gate:** S2; **state:** PLANNED.

Canonical customer/supplier and center records with historical snapshots.

**Acceptance AT-FIN-01:** A party may hold both kinds without duplicate identity.

### FIN-02 — Accounts and periods

**Gate:** S6; **state:** PLANNED.

Define chart/cash/bank/agricultural accounts and accounting period controls.

**Acceptance AT-FIN-02:** Inactive/nonposting accounts and closed periods reject mutations.

### FIN-03 — Opening balances

**Gate:** S6; **state:** PLANNED.

Stage, review, approve and post mapped financial openings.

**Acceptance AT-FIN-03:** Bank/cash/party/capital totals reconcile to accepted source evidence.

### FIN-04 — Receipts and payments

**Gate:** S6; **state:** PLANNED.

Create/approve/post attributed cash/bank documents with currency checks.

**Acceptance AT-FIN-04:** Duplicate/retried payments do not change balance twice.

### FIN-05 — Cash transfers and currencies

**Gate:** S6; **state:** PLANNED.

Preserve source/destination amounts and rate snapshot under approved FX policy.

**Acceptance AT-FIN-05:** Missing conversion policy fails truthfully; both sides commit atomically.

### FIN-06 — Paid and accrued expenses

**Gate:** S6; **state:** PLANNED.

Use expense and center references and a single payable/payment effect.

**Acceptance AT-FIN-06:** Paid expense is not recognized again through linked agricultural payout.

### FIN-07 — Manual journals

**Gate:** S6; **state:** PLANNED.

Enforce balanced entries, valid accounts and period/approval rules.

**Acceptance AT-FIN-07:** Unbalanced/negative/dual debit-credit lines cannot post.

### FIN-08 — Journal reversal and settlement

**Gate:** S6; **state:** PLANNED.

Reverse immutably; lock and allocate receipts/payments to open items.

**Acceptance AT-FIN-08:** Over-allocation, double settlement and independent source-journal reversal fail.

### FIN-09 — Approved automatic accounting

**Gate:** S6; **state:** PLANNED.

Version accountant-approved posting templates for specific source operations.

**Acceptance AT-FIN-09:** Unapproved templates return POLICY_PENDING instead of creating demo journals.

### FIN-10 — Assets, loans and deposits

**Gate:** S6; **state:** PLANNED.

Implement observed register/opening/current views and approved transactions.

**Acceptance AT-FIN-10:** No automatic depreciation/amortization engine is implied by a balance card.

### FIN-11 — Partner capital and withdrawals

**Gate:** S6; **state:** PLANNED.

Record capital movements and scoped partner withdrawals with evidence.

**Acceptance AT-FIN-11:** Unauthorized partner access fails and withdrawals reconcile to finance.

### FIN-12 — Profit, valuation and distributions

**Gate:** S6; **state:** PLANNED.

Enable calculations only under accepted valuation/cost/share/management policies.

**Acceptance AT-FIN-12:** No demo exchange rate/management percentage/fabricated profit reaches production.

### TRD-01 — Sales drafts and terms

**Gate:** S7; **state:** PLANNED.

Capture party, currency, warehouse, lines, unit price, due date and intended payment.

**Acceptance AT-TRD-01:** Invalid prices/credit dates/out-of-scope warehouse are rejected.

### TRD-02 — Purchase drafts and terms

**Gate:** S7; **state:** PLANNED.

Capture supplier and receiving lines without immediate stock mutation.

**Acceptance AT-TRD-02:** Draft creation does not change balances.

### TRD-03 — Approval and linked stock request

**Gate:** S7; **state:** PLANNED.

Create one storekeeper request per approved stock effect.

**Acceptance AT-TRD-03:** Repeated approval never duplicates linked documents.

### TRD-04 — Actual-quantity discrepancy review

**Gate:** S7; **state:** PLANNED.

Coordinate requested/approved/actual quantities with accepted financial rule.

**Acceptance AT-TRD-04:** No invoice value changes silently when the actual quantity differs.

### TRD-05 — Returns

**Gate:** S7; **state:** PLANNED.

Reference original invoice/line and enforce approved quantity/price policy.

**Acceptance AT-TRD-05:** Cumulative returned quantity cannot exceed eligible delivered quantity without explicit policy.

### TRD-06 — Collection and supplier settlement

**Gate:** S7; **state:** PLANNED.

Allocate posted financial records to invoices under remaining/currency checks.

**Acceptance AT-TRD-06:** Paid/partial/unpaid status derives from valid allocations, not editable flags.

### TRD-07 — End-to-end finalization

**Gate:** S7; **state:** PLANNED.

Commit stock/trade/finance/audit/outbox under one coherent operation.

**Acceptance AT-TRD-07:** Failure in journal/payment leaves no partial confirmation.

### TRD-08 — Statements and overdue rules

**Gate:** S7; **state:** PLANNED.

Derive debts and overdue dates from approved documents and server business date.

**Acceptance AT-TRD-08:** Canceled/reversed items and future-due invoices do not inflate overdue totals.

### REP-01 — Dashboard and drill-down

**Gate:** S8; **state:** PLANNED.

Use consistent filters and source-based KPI definitions.

**Acceptance AT-REP-01:** KPI totals reconcile to their detail report under the same scope.

### REP-02 — Agriculture and manufacturing reports

**Gate:** S8; **state:** PLANNED.

Cover stages/contractors/cash/trips and production/loss/running/external runs.

**Acceptance AT-REP-02:** Reports use current seasons and preserve factory difference semantics.

### REP-03 — Stock reports

**Gate:** S8; **state:** PLANNED.

Cover balances, ledger movements and automatic ledger reconciliation views.

**Acceptance AT-REP-03:** No mixed-unit total and no report bypasses warehouse scope.

### REP-04 — Trade and finance reports

**Gate:** S8; **state:** PLANNED.

Cover sales/purchases/returns/due/cash/expenses/trial balance and approved partner views.

**Acceptance AT-REP-04:** Totals reconcile to posted ledger/journal/open-item sources.

### REP-05 — Print/PDF/XLSX

**Gate:** S8; **state:** PLANNED.

Produce Arabic templates with filters, units, source references and protected downloads.

**Acceptance AT-REP-05:** Screen and export match; Arabic glyphs and spreadsheet-formula injection are tested.

### REP-06 — Notifications and thresholds

**Gate:** S8; **state:** PLANNED.

Implement current overdue/running/storekeeper rules with configurable approved thresholds.

**Acceptance AT-REP-06:** Recipients see only relevant resource-scoped facts; trigger dedup prevents floods.

### REP-07 — Async exports and query performance

**Gate:** S8; **state:** PLANNED.

Bound export jobs and authorize again at download; indexed paginated reads.

**Acceptance AT-REP-07:** Large seeded dataset evidence records hardware, filters and measured timings.

### AI-01 — Fourteen read tools

**Gate:** S8; **state:** PLANNED.

Implement the observed stock/party/debt/trade/production/harvest/contractor/cash tools.

**Acceptance AT-AI-01:** Tools enforce current user/scopes and never accept arbitrary SQL.

### AI-02 — Server-local model gateway

**Gate:** S2; **state:** PLANNED.

Mohamed Nabil installs and configures server-local Ollama and owns the model adapter; Mayar integrates its bounded Backend port with cancellation/timeouts.

**Acceptance AT-AI-02:** No client-to-Ollama access or arbitrary endpoint SSRF; verified local runtime and model failure preserve core app availability.

### AI-03 — Grounded answers and fallback

**Gate:** S8; **state:** PLANNED.

Return source-linked tool results and rules fallback without fabricated numbers.

**Acceptance AT-AI-03:** Denied/unavailable tools are explained and no write action can be executed.

### AI-04 — User conversations and privacy

**Gate:** S8; **state:** PLANNED.

Scope conversations by owner and restrict logging/retention.

**Acceptance AT-AI-04:** Cross-user conversation reads fail and financial data does not enter routine logs.

## 6. Required handoffs

- Yara owns stock kernel and operational source facts; your financial participant shares her transaction and correction model.
- Emad supplies Identity/current resource scope, outbox/job infrastructure and coordinated schema.
- Mohamed Nabil supplies server-local runtime/model adapter, prompts/protocol/quality fixtures; you provide permission-scoped facts, API and tool validation.
- Shahanda needs decimal-string DTOs, statuses/review/pending-policy errors and report/source/AI card contracts.
- Yousef reviews partner/finance log privacy, protected exports and runtime isolation; no secrets or full business bodies in telemetry.

## 7. Verification and limits

**Your meaningful verification:** FIN/TRD/REP and AI API acceptance; T-12–T-22 with Mohamed for model quality; T-33–T-34 finance reconciliation; concurrent settlements, field denial and approved-policy-only results.

**Boundary:** Do not invent exchange rates, valuation, management share, taxes or final profit. Do not rewrite approved quantities silently, post stock separately from finance, or consider balanced journals sufficient policy approval. Do not install/own Ollama in place of Mohamed.

Use [acceptance matrix](../../06_PLANNING/ACCEPTANCE_AND_DELIVERY.md) and record commands actually run, dataset/device/versions, outcomes and limitations. Source references are evidence, not authorization for unattended deployment.

## 8. Conditional proposed-addition assignments

These are activated only if selected in [proposed additions](../../06_PLANNING/PROPOSED_ADDITIONS.md). They do not silently expand your baseline.

| Addition | Your conditional responsibility |
| --- | --- |
| ADD-02 — Physical stock counts and approved variance posting | Backend: Yara; Mayar approved financial effect |
| ADD-03 — Reintroduce controlled warehouse transfers | Backend: Yara; Mayar accounting if required |
| ADD-04 — Stock reservations and explicit available-to-promise | Backend: Yara; Mayar trade integration |
| ADD-05 — Production stage/WIP tracking | Backend: Yara; Mayar WIP accounting |
| ADD-06 — User-visible batch traceability and recall analysis | Backend: Yara; Mayar trade lineage |
| ADD-07 — Quality inspection and quarantine/release | Backend: Yara; Mayar stock value effects if approved |
| ADD-08 — Preventive equipment maintenance | Backend: Yara; Mayar cost linkage |
| ADD-09 — Reorder recommendations and procurement requests | Feature lead: Mayar; Backend: Mayar; Yara stock facts |
| ADD-10 — Production/material planning board | Backend: Yara; Mayar commercial priorities |
| ADD-12 — Configurable multi-level approval routing | Backend: Emad engine; Yara/Mayar policies |
| ADD-13 — Document photos and supporting attachments | Feature lead: Mayar; Backend: Mayar storage; Emad scan/job infrastructure |
| ADD-15 — Warm standby and rehearsed site failover | Backend: Emad; Yara/Mayar reconciliation |
| ADD-16 — Read-only anomaly signals and explanations | Backend: Mayar query/integration; Yara operational facts |
| ADD-17 — Approved-procedure document assistant | Backend: Mayar secure retrieval API; Emad indexing jobs |

## 9. Agent task brief template

```text
Read this personal package and referenced shared specifications.
Implement requirement: <existing ID>; gate: <S number>.
Inspect existing code and contracts before editing.
Deliver the smallest complete use case in the owned paths and required handoffs.
Do not invent policy, provider capability, financial data or completed tests.
Record API/schema/dependency changes and actual verification outcomes.
Leave unverified/blocked behavior explicit and request the named peer review.
```

## 10. Completion record

```text
Requirement IDs and accepted decision versions:
Observed behavior delivered:
Owned paths changed and cross-owner handoffs:
Contracts/migrations/configuration changed:
Verification commands and actual outcomes:
Unresolved limits/blocked cases:
Reviewer and evidence location:
```
