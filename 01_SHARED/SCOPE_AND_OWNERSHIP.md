# Complete Scope and Ownership Registry

**Leadership:** CTO and Flutter Team Lead Ayman Mossad; Backend Team Lead Mayar. Contributor columns below remain implementation ownership. Yousef is Network/Security Owner and Mohamed is AI Solution Owner; their boundaries are unchanged.

This is the planning source for requirement IDs, implementation owners and sprint acceptance. Requirements are implementation work packages, not a claim that the old 128-feature catalog and the 166 UI views map one-to-one. All ownership is explicit; reviewers and handoffs are defined in the personal packages and sprint plan.

## Product boundary

Installed Flutter Windows and selected mobile targets; Arabic RTL; central on-premises Windows Server (i7 generation 11, 32 GB); fifteen LAN PCs; three named externally authorized people; scoped business actions; read-only Friend AI; in-app Network/Security/TechnicalSupport operations and fleet application logs. Public web deployment, industrial device integration and independent offline financial databases are excluded. Figma is not a dependency: the supplied HTML and extracted form/view inventory are the visual baseline.

The TechnicalSupport profile is the third operational access profile. It grants complete supported operational tools through named accounts, not hidden financial permissions or a shared password. The three-person external access constraint stays intact unless the owner changes it.

## Source traceability

Business modules CAT/INV/MFG/AGR/FIN/TRD/REP/AI trace to latest HTML/full-details sections 1–12. PLT/AUTH/OPS derive from the owner's installed-client/LAN/private-remote constraints. SUP is an explicit addition from the latest request. Source headings and run/item catalogs are retained under references for precise UI mapping; every implementation PR records the specific source screen/form and acceptance ID.

Incomplete accountant/site decisions block only affected actions. Network mutation capabilities depend on real OS/hardware/provider adapters and safe rollback. No source prototype behavior is adopted when it violates the engineering charter.

## PLT — Platform and installed client

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| PLT-01 | Architecture and compatible toolchain | Emad | Ayman Mossad | S0 | PLANNED |
| PLT-02 | Typed API client and errors | Emad | Ayman Mossad | S1 | PLANNED |
| PLT-03 | Session bootstrap and secure storage | Emad | Ayman Mossad | S1 | PLANNED |
| PLT-04 | Live updates and resynchronization | Emad | Ayman Mossad | S2 | PLANNED |
| PLT-05 | Client connectivity state | Emad | Ayman Mossad | S2 | PLANNED |
| PLT-06 | Cross-device application telemetry | Emad | Ayman Mossad | S1 | PLANNED |
| PLT-07 | Client compatibility and update lifecycle | Emad | Ayman Mossad | S9 | PLANNED |
| PLT-08 | Local resources and Arabic platform behavior | Emad | Ayman Mossad | S1 | PLANNED |

### PLT-01 — Architecture and compatible toolchain

**Rule:** Establish four backend layers, feature-based Flutter boundaries and pinned compatible SDK/provider versions.

**Acceptance AT-PLT-01:** Architecture checks and clean builds run against actual locked versions.

### PLT-02 — Typed API client and errors

**Rule:** Implement authenticated HTTPS, string-decimal DTOs, Problem Details and request correlation.

**Acceptance AT-PLT-02:** A real API denial maps to an Arabic user message and searchable trace without fake success.

### PLT-03 — Session bootstrap and secure storage

**Rule:** Load effective scopes/capabilities and protect rotating credentials in platform storage.

**Acceptance AT-PLT-03:** Revoked session fails and its cached sensitive data is cleared.

### PLT-04 — Live updates and resynchronization

**Rule:** Use authorized SignalR refresh hints, deduplication and authoritative resync.

**Acceptance AT-PLT-04:** Two devices converge after reconnect and duplicate events do not double-apply operations.

### PLT-05 — Client connectivity state

**Rule:** Separate LAN/API/VPN failure from stale data and mobile background state.

**Acceptance AT-PLT-05:** Disconnected clients show last sync and cannot post central transactions.

### PLT-06 — Cross-device application telemetry

**Rule:** Provide structured redacted logs, stream sequencing and bounded local spool.

**Acceptance AT-PLT-06:** Offline records upload once per stream sequence with no secrets.

### PLT-07 — Client compatibility and update lifecycle

**Rule:** Check signed release compatibility before applying updates or starting unsupported writes.

**Acceptance AT-PLT-07:** A stale client receives an actionable compatibility state without data corruption.

### PLT-08 — Local resources and Arabic platform behavior

**Rule:** Bundle fonts/assets and define RTL, decimal/date rendering and native capability adapters.

**Acceptance AT-PLT-08:** A new installed LAN client starts without internet and displays Arabic correctly.

## AUTH — Identity, profiles and authorization

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| AUTH-01 | Login and lockout | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-02 | MFA and recovery | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-03 | Rotating sessions and revocation | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-04 | Three access profiles | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-05 | Actions and resource scopes | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-06 | Approved device enrollment | Emad | Shahanda Ashraf | S1 | PLANNED |
| AUTH-07 | External-person eligibility | Emad | Shahanda Ashraf | S2 | PLANNED |
| AUTH-08 | User administration and audit | Emad | Shahanda Ashraf | S2 | PLANNED |

### AUTH-01 — Login and lockout

**Rule:** Server-owned login, rate limits, account lockout and generic recovery responses.

**Acceptance AT-AUTH-01:** Bad/disabled accounts and expired challenges never acquire a session.

### AUTH-02 — MFA and recovery

**Rule:** Implement TOTP enrollment, challenge replay protection and attributable recovery.

**Acceptance AT-AUTH-02:** Reused OTP/challenge and unauthenticated demo reset fail.

### AUTH-03 — Rotating sessions and revocation

**Rule:** Hash opaque refresh tokens, rotate once and detect family reuse.

**Acceptance AT-AUTH-03:** Replayed refresh revokes the family and affected live connections.

### AUTH-04 — Three access profiles

**Rule:** Provide BusinessAdmin, scoped BusinessUser and TechnicalSupport through named accounts.

**Acceptance AT-AUTH-04:** Support can perform authorized operations without implicit financial-posting power.

### AUTH-05 — Actions and resource scopes

**Rule:** Evaluate each command/read against current permissions and all affected resources.

**Acceptance AT-AUTH-05:** Empty scope grants nothing and changing URL IDs cannot expand access.

### AUTH-06 — Approved device enrollment

**Rule:** Bind sessions to enrolled device proof and server/VPN approvals as applicable.

**Acceptance AT-AUTH-06:** An unapproved/revoked device cannot perform protected app operations.

### AUTH-07 — External-person eligibility

**Rule:** Allow remote use only for the three individually designated people and approved devices.

**Acceptance AT-AUTH-07:** An internal-only account fails remotely even from another approved device.

### AUTH-08 — User administration and audit

**Rule:** Manage activation, role/scope grants and protected last-owner safeguards.

**Acceptance AT-AUTH-08:** Every privilege change is audited and invalidates affected caches/connections.

## CAT — Catalog and reference data

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| CAT-01 | Six warehouses and three factories | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-02 | Fixed catalog and retired codes | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-03 | Agricultural catalog additions | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-04 | Units and conversion snapshots | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-05 | Item-warehouse assignments and lots | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-06 | Versioned run catalog | Yara | Shahanda Ashraf | S2 | PLANNED |
| CAT-07 | Master data lifecycle | Yara | Shahanda Ashraf | S3 | PLANNED |
| CAT-08 | Search, aliases and pagination | Yara | Shahanda Ashraf | S3 | PLANNED |

### CAT-01 — Six warehouses and three factories

**Rule:** Seed RM/MZ/MK/DS/AW/PK and the approved factories as master data.

**Acceptance AT-CAT-01:** All business routes use IDs and scope filtering, not old four-warehouse assumptions.

### CAT-02 — Fixed catalog and retired codes

**Rule:** Preserve 54 fixed item codes and reject reuse of retired identifiers.

**Acceptance AT-CAT-02:** Current Arabic catalog matches source and retired-code insertion fails.

### CAT-03 — Agricultural catalog additions

**Rule:** Create canonical AW items within allowed groups and dimensions.

**Acceptance AT-CAT-03:** Duplicate names/aliases are handled consistently and no guessed bag weight is introduced.

### CAT-04 — Units and conversion snapshots

**Rule:** Store entered unit plus dimension-safe base quantity/conversion snapshot.

**Acceptance AT-CAT-04:** 0.750 L remains 0.750 L and 2.500 t converts exactly to 2500.000 KG.

### CAT-05 — Item-warehouse assignments and lots

**Rule:** Keep one item identity across eligible warehouses with valid item/lot references.

**Acceptance AT-CAT-05:** Cross-item lot assignment and duplicate untracked balance keys fail.

### CAT-06 — Versioned run catalog

**Rule:** Import all 21 run definitions, allowed inputs/outputs and difference treatment.

**Acceptance AT-CAT-06:** Invalid factory/run/item combinations fail on the server.

### CAT-07 — Master data lifecycle

**Rule:** Snapshot issued names/units and deactivate historical references.

**Acceptance AT-CAT-07:** Renaming a party/item does not rewrite old documents.

### CAT-08 — Search, aliases and pagination

**Rule:** Provide normalized bounded Arabic/code search with indexed paths.

**Acceptance AT-CAT-08:** Search finds approved aliases and returns no out-of-scope resources.

## INV — Inventory and document integrity

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| INV-01 | Canonical document lifecycle | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-02 | Atomic posting kernel | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-03 | Availability and concurrent issues | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-04 | Storekeeper actual confirmation | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-05 | Receipt and issue workflows | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-06 | Immutable history and reversals | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-07 | Ledger, balances and reconciliation | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-08 | Numbering and snapshots | Yara | Shahanda Ashraf | S3 | PLANNED |
| INV-09 | Cancelled warehouse transfer disposition | Yara | Shahanda Ashraf | S0 | SUPERSEDED_SOURCE |
| INV-10 | Physical count disposition | Yara | Shahanda Ashraf | S0 | PROPOSED_SEPARATELY |

### INV-01 — Canonical document lifecycle

**Rule:** Create draft, submit, approve, reject/cancel before posting, and correct after posting.

**Acceptance AT-INV-01:** An illegal transition fails without ledger changes.

### INV-02 — Atomic posting kernel

**Rule:** One transaction handles locks, ledger, balances, audit and outbox with finance participant when applicable.

**Acceptance AT-INV-02:** Injected downstream failure leaves no partial stock/document/journal changes.

### INV-03 — Availability and concurrent issues

**Rule:** Lock canonical keys and validate required issues before same-item receipts.

**Acceptance AT-INV-03:** Two requests for last stock cannot overdraw; 100 input with 20 available is rejected even if 80 returns.

### INV-04 — Storekeeper actual confirmation

**Rule:** Capture requested/approved/actual quantities and route discrepancies using approved policy.

**Acceptance AT-INV-04:** Partial/zero/excess actual values follow defined policy without rounding or silent invoice rewrite.

### INV-05 — Receipt and issue workflows

**Rule:** Support opening, purchase/harvest/production/return/other receipts and manufacturing/agricultural/sales/return/other issues.

**Acceptance AT-INV-05:** Each source owns a single linked stock effect and cannot be posted twice.

### INV-06 — Immutable history and reversals

**Rule:** Create linked reversal batches with dependency and resulting-availability checks.

**Acceptance AT-INV-06:** Posted originals and auto-generated children cannot be directly edited/deleted/reversed independently.

### INV-07 — Ledger, balances and reconciliation

**Rule:** Read balances/movements by scope; compare derived cache with signed ledger.

**Acceptance AT-INV-07:** Rebuild reports differences and no direct balance edit exists.

### INV-08 — Numbering and snapshots

**Rule:** Use transaction-safe sequences and frozen unit/item/party references.

**Acceptance AT-INV-08:** Concurrent documents get unique numbers under the selected fiscal reset policy.

### INV-09 — Cancelled warehouse transfer disposition

**Rule:** The latest full-details states modification 22 cancelled transfers; residual code is excluded from the baseline and reintroduction is proposed as ADD-03.

**Acceptance AT-INV-09:** Transfer screens/code are explicitly mapped as superseded; no active baseline transfer endpoint is generated.

### INV-10 — Physical count disposition

**Rule:** The current automatic stock view is ledger-based; physical count and variance posting is proposed separately as ADD-02.

**Acceptance AT-INV-10:** Baseline reconciliation is delivered; physical count is not misrepresented as an existing UI capability.

## MFG — Manufacturing

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| MFG-01 | Running orders and completion timing | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-02 | Factory 1 sorting and re-sorting | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-03 | Factory 1 waste item | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-04 | Factory 2 peeling | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-05 | Factory 3 cracking | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-06 | Mass reconciliation and loss | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-07 | External-customer production | Yara | Shahanda Ashraf | S4 | PLANNED |
| MFG-08 | Generated stock documents and correction | Yara | Shahanda Ashraf | S4 | PLANNED |

### MFG-01 — Running orders and completion timing

**Rule:** Create/edit running orders; issue/completion timing follows the accepted policy.

**Acceptance AT-MFG-01:** Only allowed running changes succeed and the selected stock timing is consistent.

### MFG-02 — Factory 1 sorting and re-sorting

**Rule:** Use ten run definitions including same-item return and RM-005 output.

**Acceptance AT-MFG-02:** Inputs/outputs route to correct warehouses and use actual quantities.

### MFG-03 — Factory 1 waste item

**Rule:** Treat the approved positive difference as MZ-012 company stock for internal runs.

**Acceptance AT-MFG-03:** Waste is received once, distinguishable from unrecorded loss.

### MFG-04 — Factory 2 peeling

**Rule:** Use five current run definitions and permitted DS/MZ inputs and nine MK outputs.

**Acceptance AT-MFG-04:** No obsolete intermediate workflow is invented from older specifications.

### MFG-05 — Factory 3 cracking

**Rule:** Use six current run definitions and approved NC/Baladi/local output mappings.

**Acceptance AT-MFG-05:** Shell and red shell remain distinct item identities.

### MFG-06 — Mass reconciliation and loss

**Rule:** Enforce outputs <= inputs and record approved difference semantics per factory.

**Acceptance AT-MFG-06:** Negative difference fails and factory 2/3 loss does not become stock.

### MFG-07 — External-customer production

**Rule:** Record customer-owned material/output separately and approved service revenue.

**Acceptance AT-MFG-07:** No company stock change occurs for external material; revenue links to the correct customer.

### MFG-08 — Generated stock documents and correction

**Rule:** Link issue/receipt docs to the owning order and reverse coherently.

**Acceptance AT-MFG-08:** Order completion/retry creates one effect and reversal checks downstream consumption.

## AGR — Agriculture and transport

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| AGR-01 | Seasons and bayfts | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-02 | Eight stage types | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-03 | Material issue and harvest links | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-04 | Equipment contractors | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-05 | Labor and advances | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-06 | Labor season closure | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-07 | Vehicles and trips | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-08 | Contractor and transport payouts | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-09 | Agricultural cash and funding | Yara | Shahanda Ashraf | S5 | PLANNED |
| AGR-10 | Agricultural sales | Yara | Shahanda Ashraf | S5 | PLANNED |

### AGR-01 — Seasons and bayfts

**Rule:** Model seasons and named work units with area/date/status.

**Acceptance AT-AGR-01:** New seasons require no code change or fixed 2026 cutoff.

### AGR-02 — Eight stage types

**Rule:** Support harvest, fertilizer, seed, pesticide, fuel, labor, equipment and other.

**Acceptance AT-AGR-02:** Type-specific required fields and eligible items are validated server-side.

### AGR-03 — Material issue and harvest links

**Rule:** Post AW issues/RM harvest receipts once through the stock kernel.

**Acceptance AT-AGR-03:** Editing/correcting a posted stage preserves prior evidence and updates effects atomically.

### AGR-04 — Equipment contractors

**Rule:** Record equipment usage and contractual amounts with due projection.

**Acceptance AT-AGR-04:** No due or payment is duplicated across stage and finance records.

### AGR-05 — Labor and advances

**Rule:** Track actual days, approved advances and outstanding amounts.

**Acceptance AT-AGR-05:** Due remains pending until a valid rate/closure exists; no invented zero.

### AGR-06 — Labor season closure

**Rule:** Version daily rates and season closing/reopening policy.

**Acceptance AT-AGR-06:** Settled historic amounts cannot change silently when a rate is edited.

### AGR-07 — Vehicles and trips

**Rule:** Record vehicle/driver snapshot, origin/destination/load/cost.

**Acceptance AT-AGR-07:** Trip cost and approved payout reconcile by vehicle and period.

### AGR-08 — Contractor and transport payouts

**Rule:** Link authorized agricultural cash payments with contractor/trip references.

**Acceptance AT-AGR-08:** Overpayment and duplicate settlement are rejected under one transaction.

### AGR-09 — Agricultural cash and funding

**Rule:** Use the same financial account for agricultural and finance views.

**Acceptance AT-AGR-09:** Transfer from central cash creates no duplicate expense or artificial income.

### AGR-10 — Agricultural sales

**Rule:** Support AW sales using approved trade/stock/cash integration and scopes.

**Acceptance AT-AGR-10:** Agricultural access cannot bypass stock confirmation or finance policy.

## FIN — Finance and partners

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| FIN-01 | Parties and cost centers | Mayar | Shahanda Ashraf | S2 | PLANNED |
| FIN-02 | Accounts and periods | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-03 | Opening balances | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-04 | Receipts and payments | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-05 | Cash transfers and currencies | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-06 | Paid and accrued expenses | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-07 | Manual journals | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-08 | Journal reversal and settlement | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-09 | Approved automatic accounting | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-10 | Assets, loans and deposits | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-11 | Partner capital and withdrawals | Mayar | Shahanda Ashraf | S6 | PLANNED |
| FIN-12 | Profit, valuation and distributions | Mayar | Shahanda Ashraf | S6 | PLANNED |

### FIN-01 — Parties and cost centers

**Rule:** Canonical customer/supplier and center records with historical snapshots.

**Acceptance AT-FIN-01:** A party may hold both kinds without duplicate identity.

### FIN-02 — Accounts and periods

**Rule:** Define chart/cash/bank/agricultural accounts and accounting period controls.

**Acceptance AT-FIN-02:** Inactive/nonposting accounts and closed periods reject mutations.

### FIN-03 — Opening balances

**Rule:** Stage, review, approve and post mapped financial openings.

**Acceptance AT-FIN-03:** Bank/cash/party/capital totals reconcile to accepted source evidence.

### FIN-04 — Receipts and payments

**Rule:** Create/approve/post attributed cash/bank documents with currency checks.

**Acceptance AT-FIN-04:** Duplicate/retried payments do not change balance twice.

### FIN-05 — Cash transfers and currencies

**Rule:** Preserve source/destination amounts and rate snapshot under approved FX policy.

**Acceptance AT-FIN-05:** Missing conversion policy fails truthfully; both sides commit atomically.

### FIN-06 — Paid and accrued expenses

**Rule:** Use expense and center references and a single payable/payment effect.

**Acceptance AT-FIN-06:** Paid expense is not recognized again through linked agricultural payout.

### FIN-07 — Manual journals

**Rule:** Enforce balanced entries, valid accounts and period/approval rules.

**Acceptance AT-FIN-07:** Unbalanced/negative/dual debit-credit lines cannot post.

### FIN-08 — Journal reversal and settlement

**Rule:** Reverse immutably; lock and allocate receipts/payments to open items.

**Acceptance AT-FIN-08:** Over-allocation, double settlement and independent source-journal reversal fail.

### FIN-09 — Approved automatic accounting

**Rule:** Version accountant-approved posting templates for specific source operations.

**Acceptance AT-FIN-09:** Unapproved templates return POLICY_PENDING instead of creating demo journals.

### FIN-10 — Assets, loans and deposits

**Rule:** Implement observed register/opening/current views and approved transactions.

**Acceptance AT-FIN-10:** No automatic depreciation/amortization engine is implied by a balance card.

### FIN-11 — Partner capital and withdrawals

**Rule:** Record capital movements and scoped partner withdrawals with evidence.

**Acceptance AT-FIN-11:** Unauthorized partner access fails and withdrawals reconcile to finance.

### FIN-12 — Profit, valuation and distributions

**Rule:** Enable calculations only under accepted valuation/cost/share/management policies.

**Acceptance AT-FIN-12:** No demo exchange rate/management percentage/fabricated profit reaches production.

## TRD — Sales and purchases

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| TRD-01 | Sales drafts and terms | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-02 | Purchase drafts and terms | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-03 | Approval and linked stock request | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-04 | Actual-quantity discrepancy review | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-05 | Returns | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-06 | Collection and supplier settlement | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-07 | End-to-end finalization | Mayar | Shahanda Ashraf | S7 | PLANNED |
| TRD-08 | Statements and overdue rules | Mayar | Shahanda Ashraf | S7 | PLANNED |

### TRD-01 — Sales drafts and terms

**Rule:** Capture party, currency, warehouse, lines, unit price, due date and intended payment.

**Acceptance AT-TRD-01:** Invalid prices/credit dates/out-of-scope warehouse are rejected.

### TRD-02 — Purchase drafts and terms

**Rule:** Capture supplier and receiving lines without immediate stock mutation.

**Acceptance AT-TRD-02:** Draft creation does not change balances.

### TRD-03 — Approval and linked stock request

**Rule:** Create one storekeeper request per approved stock effect.

**Acceptance AT-TRD-03:** Repeated approval never duplicates linked documents.

### TRD-04 — Actual-quantity discrepancy review

**Rule:** Coordinate requested/approved/actual quantities with accepted financial rule.

**Acceptance AT-TRD-04:** No invoice value changes silently when the actual quantity differs.

### TRD-05 — Returns

**Rule:** Reference original invoice/line and enforce approved quantity/price policy.

**Acceptance AT-TRD-05:** Cumulative returned quantity cannot exceed eligible delivered quantity without explicit policy.

### TRD-06 — Collection and supplier settlement

**Rule:** Allocate posted financial records to invoices under remaining/currency checks.

**Acceptance AT-TRD-06:** Paid/partial/unpaid status derives from valid allocations, not editable flags.

### TRD-07 — End-to-end finalization

**Rule:** Commit stock/trade/finance/audit/outbox under one coherent operation.

**Acceptance AT-TRD-07:** Failure in journal/payment leaves no partial confirmation.

### TRD-08 — Statements and overdue rules

**Rule:** Derive debts and overdue dates from approved documents and server business date.

**Acceptance AT-TRD-08:** Canceled/reversed items and future-due invoices do not inflate overdue totals.

## REP — Reports, printing and notifications

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| REP-01 | Dashboard and drill-down | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-02 | Agriculture and manufacturing reports | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-03 | Stock reports | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-04 | Trade and finance reports | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-05 | Print/PDF/XLSX | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-06 | Notifications and thresholds | Mayar | Shahanda Ashraf | S8 | PLANNED |
| REP-07 | Async exports and query performance | Mayar | Shahanda Ashraf | S8 | PLANNED |

### REP-01 — Dashboard and drill-down

**Rule:** Use consistent filters and source-based KPI definitions.

**Acceptance AT-REP-01:** KPI totals reconcile to their detail report under the same scope.

### REP-02 — Agriculture and manufacturing reports

**Rule:** Cover stages/contractors/cash/trips and production/loss/running/external runs.

**Acceptance AT-REP-02:** Reports use current seasons and preserve factory difference semantics.

### REP-03 — Stock reports

**Rule:** Cover balances, ledger movements and automatic ledger reconciliation views.

**Acceptance AT-REP-03:** No mixed-unit total and no report bypasses warehouse scope.

### REP-04 — Trade and finance reports

**Rule:** Cover sales/purchases/returns/due/cash/expenses/trial balance and approved partner views.

**Acceptance AT-REP-04:** Totals reconcile to posted ledger/journal/open-item sources.

### REP-05 — Print/PDF/XLSX

**Rule:** Produce Arabic templates with filters, units, source references and protected downloads.

**Acceptance AT-REP-05:** Screen and export match; Arabic glyphs and spreadsheet-formula injection are tested.

### REP-06 — Notifications and thresholds

**Rule:** Implement current overdue/running/storekeeper rules with configurable approved thresholds.

**Acceptance AT-REP-06:** Recipients see only relevant resource-scoped facts; trigger dedup prevents floods.

### REP-07 — Async exports and query performance

**Rule:** Bound export jobs and authorize again at download; indexed paginated reads.

**Acceptance AT-REP-07:** Large seeded dataset evidence records hardware, filters and measured timings.

## AI — Friend AI

**AI solution owner: Mohamed Nabil.** The Backend column identifies Mayar as the application/API/read-tool integration owner, not the owner of Ollama installation or model engineering. Mohamed owns runtime/model adapter, prompts, grounding evaluation and model selection. The Flutter integration consumes Backend only; Yousef reviews runtime isolation.

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| AI-01 | Fourteen read tools | Mayar | Shahanda Ashraf | S8 | PLANNED |
| AI-02 | Server-local model gateway | Mayar | Shahanda Ashraf | S2 | PLANNED |
| AI-03 | Grounded answers and fallback | Mayar | Shahanda Ashraf | S8 | PLANNED |
| AI-04 | User conversations and privacy | Mayar | Shahanda Ashraf | S8 | PLANNED |

### AI-01 — Fourteen read tools

**Rule:** Implement the observed stock/party/debt/trade/production/harvest/contractor/cash tools.

**Acceptance AT-AI-01:** Tools enforce current user/scopes and never accept arbitrary SQL.

### AI-02 — Server-local model gateway

**Rule:** Mohamed Nabil installs and configures server-local Ollama and owns the model adapter; Mayar integrates its bounded Backend port with cancellation/timeouts.

**Acceptance AT-AI-02:** No client-to-Ollama access or arbitrary endpoint SSRF; verified local runtime and model failure preserve core app availability.

### AI-03 — Grounded answers and fallback

**Rule:** Return source-linked tool results and rules fallback without fabricated numbers.

**Acceptance AT-AI-03:** Denied/unavailable tools are explained and no write action can be executed.

### AI-04 — User conversations and privacy

**Rule:** Scope conversations by owner and restrict logging/retention.

**Acceptance AT-AI-04:** Cross-user conversation reads fail and financial data does not enter routine logs.

## SUP — In-app Technical Support workspace

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| SUP-01 | Support dashboard and fleet | Emad | Ayman Mossad | S2 | PLANNED |
| SUP-02 | Central logs and correlation | Emad | Ayman Mossad | S2 | PLANNED |
| SUP-03 | Offline telemetry and diagnostics | Emad | Ayman Mossad | S2 | PLANNED |
| SUP-04 | Network configuration from app | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-05 | Privileged Operations Broker | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-06 | Safe apply and rollback | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-07 | VPN/device/policy management | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-08 | Service health and controlled restart | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-09 | Backup and restore workspace | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-10 | Release and client update workspace | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-11 | Support audit and step-up | Emad | Ayman Mossad | S9 | PLANNED |
| SUP-12 | Recovery and capability boundaries | Emad | Ayman Mossad | S9 | PLANNED |

### SUP-01 — Support dashboard and fleet

**Rule:** Show server health, fifteen PCs/approved mobiles, last seen and versions.

**Acceptance AT-SUP-01:** Offline means last observed state, not a claim of current reachability.

### SUP-02 — Central logs and correlation

**Rule:** Search redacted client/API/worker/broker logs by device/session/trace.

**Acceptance AT-SUP-02:** Support can follow one operation across layers without receiving passwords/tokens.

### SUP-03 — Offline telemetry and diagnostics

**Rule:** Receive bounded batches and create redacted diagnostic bundles.

**Acceptance AT-SUP-03:** Retry dedup, quotas, missing sequence/overflow and offline backlog are visible.

### SUP-04 — Network configuration from app

**Rule:** Expose typed app/server/managed-endpoint settings with capability discovery.

**Acceptance AT-SUP-04:** Desired/observed versions and unsupported provider operations are explicit.

### SUP-05 — Privileged Operations Broker

**Rule:** Verify authenticated local requests with signature/nonce/expiry/allowlist.

**Acceptance AT-SUP-05:** Arbitrary shell/path/operation, replay and unauthorized callers fail.

### SUP-06 — Safe apply and rollback

**Rule:** Preview, validate, snapshot, apply, verify and confirm network changes.

**Acceptance AT-SUP-06:** Lost app/API connectivity triggers autonomous rollback including crash/reboot recovery.

### SUP-07 — VPN/device/policy management

**Rule:** Integrate supported provider approvals/revocation/grants with app operations.

**Acceptance AT-SUP-07:** No provider token is exposed and a user cannot grant themselves remote management.

### SUP-08 — Service health and controlled restart

**Rule:** Expose allowlisted service diagnostics/restart and observed result.

**Acceptance AT-SUP-08:** Unknown services fail and restarts never masquerade as application transactions.

### SUP-09 — Backup and restore workspace

**Rule:** Show backup health, run controlled backup and rehearse isolated restore.

**Acceptance AT-SUP-09:** Failed backups alert; restore drill proves actual data recovery.

### SUP-10 — Release and client update workspace

**Rule:** Plan/apply signed compatible releases through durable jobs.

**Acceptance AT-SUP-10:** Tampered package is rejected and client incompatibility is shown before rollout.

### SUP-11 — Support audit and step-up

**Rule:** Require operational reasons, target authorization and recent MFA for privileged actions.

**Acceptance AT-SUP-11:** Named actor/target/plan/result are audited; business audit cannot be erased in console.

### SUP-12 — Recovery and capability boundaries

**Rule:** Provide local rescue profile and hardware/provider capability matrix.

**Acceptance AT-SUP-12:** No promise of mobile OS/router/hardware power control without an implemented supported adapter.

## OPS — Deployment, migration and operational handover

| ID | Requirement | Backend | Flutter | Sprint | State |
| --- | --- | --- | --- | --- | --- |
| OPS-01 | Windows installer and local resources | Emad | Ayman Mossad | S9 | PLANNED |
| OPS-02 | Mobile packaging and secure profiles | Emad | Ayman Mossad | S9 | PLANNED |
| OPS-03 | Windows Server deployment | Emad | Shahanda Ashraf | S9 | PLANNED |
| OPS-04 | Private remote-access verification | Emad | Shahanda Ashraf | S9 | PLANNED |
| OPS-05 | Legacy extraction and staging | Emad | Shahanda Ashraf | S10 | PLANNED |
| OPS-06 | Migration reconciliation and cutover | Emad | Shahanda Ashraf | S10 | PLANNED |
| OPS-07 | Recovery and capacity drill | Emad | Shahanda Ashraf | S10 | PLANNED |
| OPS-08 | Training and release handover | Emad | Shahanda Ashraf | S10 | PLANNED |

### OPS-01 — Windows installer and local resources

**Rule:** Package signed app, service prerequisites and approved server identity configuration.

**Acceptance AT-OPS-01:** Fresh Windows install opens over LAN without downloading runtime assets.

### OPS-02 — Mobile packaging and secure profiles

**Rule:** Package selected phone platforms with protected endpoint/device enrollment.

**Acceptance AT-OPS-02:** Approved physical phone completes real VPN+MFA+app workflow.

### OPS-03 — Windows Server deployment

**Rule:** Install service identities, IIS/TLS, local DB, broker and automatic startup.

**Acceptance AT-OPS-03:** Restart restores required services without interactive Windows login.

### OPS-04 — Private remote-access verification

**Rule:** Restrict three people, approved devices and application versus maintenance paths.

**Acceptance AT-OPS-04:** Public scanning/unauthorized VPN user cannot reach private services.

### OPS-05 — Legacy extraction and staging

**Rule:** Identify authoritative Access copies, inspect schema and map Arabic/currency/date precision.

**Acceptance AT-OPS-05:** Duplicate backup copies do not create duplicate imported years/rows.

### OPS-06 — Migration reconciliation and cutover

**Rule:** Dry-run stock/finance mappings, document discrepancies and accept source totals.

**Acceptance AT-OPS-06:** Controlled import matches accepted openings/history scope and rollback evidence.

### OPS-07 — Recovery and capacity drill

**Rule:** Test internet/LAN/provider/server failures, backup recovery and measured load.

**Acceptance AT-OPS-07:** Measured RPO/RTO/capacity recorded against accepted targets, not inferred from CPU/RAM.

### OPS-08 — Training and release handover

**Rule:** Deliver source, contracts, reviewed migrations/installers, operating guide and acceptance evidence.

**Acceptance AT-OPS-08:** Each role demonstrates its workflow and support can diagnose an actual test incident.
