# Friend Peanut — Senior .NET Backend Architecture and Implementation Specification

**Backend Team Lead:** Mayar. Emad remains platform/migration coordinator; Yara owns stock/production/agriculture; Mayar retains her own contributor scope. Leadership coordination does not replace independent review.

**Version:** 1.0 planning baseline  
**Target:** C# / .NET 10 LTS, ASP.NET Core, EF Core/Npgsql, PostgreSQL 17, Windows Server  
**Authors/owners:** Emad, Yara, Mayar  
**Security and infrastructure reviewer:** Yousef Hesham  
**AI solution owner:** Mohamed Nabil; Mayar owns Backend API/read-tool integration  
**Client:** installed Flutter Windows and selected mobile platforms, not a public web portal.

## 1. Executive engineering charter

Build the central business system for Friend Peanut: six warehouses, three manufacturing factories, agriculture/contractors/transport, purchasing/sales, finance/partners, reporting, grounded read-only AI, and an in-app TechnicalSupport workspace managing supported network/security/operations and fleet app logs.

The existing HTML is a functional review prototype, not a backend. Its localStorage, salted SHA-256 authentication, temporary scopes, client timestamps, fixed financial figures and JavaScript pseudo-transactions must not be promoted into production authority.

> **IMPLEMENTATION WARNING**  
> No endpoint, worker or agent-generated patch may bypass Clean Architecture, resource authorization, precise decimal arithmetic, database integrity or acceptance evidence. Never copy JobDrop recruitment logic, SQL Server types, provider names or unrelated feature rules. Mark pending policy explicitly; do not fill gaps with plausible numbers or fabricated success.

This file is the department entry point. The [architecture](../../01_SHARED/ARCHITECTURE_AND_DATA_STRUCTURES.md), [API contract](../../01_SHARED/API_AND_EVENT_CONTRACTS.md), [relational model](../../01_SHARED/DATA_MODEL_AND_INTEGRITY.md), [requirements](../../01_SHARED/SCOPE_AND_OWNERSHIP.md), [operations specification](../NETWORK_SECURITY/SPECIFICATION.md) and [acceptance plan](../../06_PLANNING/ACCEPTANCE_AND_DELIVERY.md) are normative companion sections of the complete backend specification.

## 2. Ownership and module boundaries

| Owner | Implemented responsibility | Required handoff |
| --- | --- | --- |
| Emad | PLT/AUTH/SUP/OPS server components; skeleton, Identity/session/device scopes, shared transaction/idempotency/outbox/SignalR, support API, telemetry ingestion, operations gateway, deployment integration | stable security/transaction ports to Yara/Mayar; typed support contracts to Ayman/Yousef |
| Yara | CAT/INV/MFG/AGR; catalog/units, document/stock kernel, factory run definitions and production, agricultural records and stock links | `IStockPostingService` and aggregate correction contract; finance hooks to Mayar |
| Mayar | FIN/TRD/REP/AI; parties/finance/settlements, purchase/sale/return workflows, report/export calculations, AI read tools | approved financial participant to Yara; report/AI contracts to Shahanda; privacy to Emad/Yousef |

One local DB transaction coordinates cross-module writes. A module cannot directly edit another module's balances or mark its documents posted. Domain owners author schema; Emad coordinates migration ordering. Ring peer reviews and Yousef's security review are defined in the charter.

## 3. Solution structure and implementation patterns

Use the four projects `FriendPeanut.Domain`, `.Application`, `.Infrastructure`, `.Api`, with feature folders shown in the architecture document. Organize use cases vertically: request/response, validator, handler, authorization, mapping and tests close to the feature. Application dispatch may use a reviewed mediator package or explicit handlers; do not introduce a dependency or licensing assumption without recording it in S0.

Application ports hide I/O, not business rules. Keep pure domain calculations independent. Endpoints accept explicit DTOs, never EF entities. Avoid a generic CRUD service for workflows with different invariants. Global error handling maps typed failures to Problem Details. Configuration is typed and validated at startup; secrets use protected server storage/credential handles.

Query pattern: authorize resource scope -> `AsNoTracking` -> indexed filter -> deterministic order/cursor -> `Select` DTO -> bounded page. Command pattern: request validation -> current session/resource authorization -> aggregate/domain check -> transactional persistence -> durable outbox -> response. Re-check mutable facts under transaction locks where racing writers matter.

## 4. Prototype audit and mandatory remediation

| Observation | Production replacement | Evidence |
| --- | --- | --- |
| each browser owns full state | server-only authoritative PostgreSQL | second installed device reads same committed operation |
| reset password without identity proof | verified admin/recovery challenge and session invalidation | unauthenticated reset rejected |
| empty warehouse scope means all; user edit resets scope | explicit scoped grants with deny-default | account edit does not silently expand access |
| confirmation rounds actuals with `Math.round` | dimension-aware decimal conversion | 0.750 L stays 0.750 |
| stock mutates before later trade/finance failure | one coherent DB transaction | injected journal failure rolls back all effects |
| availability checks net issue+receipt | validate gross input before output | same-item 100 issue/80 output with 20 available fails |
| auto journals execute despite proposed-policy label | versioned approved template or `POLICY_PENDING` | pending configuration cannot generate journal |
| fixed 2026 season and financial constants | explicit seasons, opening batches and effective policy versions | new season needs data configuration only |
| generated stock docs can be confused with manual docs | ownership links and command guards | child doc cannot duplicate/reverse owning aggregate alone |

## 5. Identity, profiles and remote eligibility — Emad

Use ASP.NET Core Identity PasswordHasher and lockout-capable sign-in. Separate account active status, MFA challenge, device approval, session state and remote eligibility. Account creation is administrative; no public registration requirement. Initial BusinessAdmin is created by a one-use local commissioning workflow, not a hardcoded shipped password. Native bearer clients do not rely on CORS for access control; disable unnecessary cross-origin browser access and never use a wildcard as a security shortcut.

Issue short-lived bearer access tokens and opaque refresh tokens stored as hashes with session family/device binding, one-time rotation and reuse detection. Validate current session/security/authorization versions, not only token signature, so deactivation, password reset and scope removal take effect. Enforce revocation on existing SignalR connections as well as HTTP requests.

Three access profiles organize the product: BusinessAdmin, BusinessUser with job-role grants, and TechnicalSupport. Profile is not a hierarchy that grants all business data to TechnicalSupport. Named support accounts receive all supported operational capabilities and selected operational resource scopes. The owner can separately grant business permissions; posted financial history still uses corrections.

Remote authorization requires the selected three individual identities, approved app device proof and approved VPN path/identity. Trust actual TLS/device/proxy/provider evidence; never `X-Is-VPN`, arbitrary `deviceId`, user-controlled source IP headers or a private IP address alone. A LAN-only user remains blocked externally on an otherwise approved device.

## 6. Master data and units — Yara

Implement the exact latest fixed [item/run catalog](../../07_REFERENCES/LATEST_CATALOG_AND_RUNS.md), with immutable codes, aliases, active flags and versioned definitions. Six warehouses RM/MZ/MK/DS/AW/PK and factories 1/2/3 are approved seed data, not scattering constants across validators/UI. Preserve retired codes and product distinctions, including shell versus red shell.

AW free additions create canonical items within fertilizer/pesticide/seed/fuel groups and allowed dimensions; raw jumbo is the existing PK identity assigned to AW, not a duplicate item. A bag-to-KG conversion needs actual approved item/unit data; COUNT and L entries do not become weights.

Use `numeric` precision described in the model. Preserve entered quantity, unit, conversion and base quantity on issued lines. Check precision/scale/overflow before persistence. Search aliases/code/name without unbounded table loads; preserve Arabic business values while code/DTO names remain English.

## 7. Inventory document state and posting — Yara

Common lifecycle: `Draft -> Submitted -> Approved -> Posted`; reject/cancel transitions only before posting. `WaitingForStorekeeper` and discrepancy review describe confirmation state rather than an unrestricted alternate route to posting. A posted original remains immutable after correction; expose effective reversal status from reversal links.

Stock workflows cover opening, purchase receipt, harvest receipt, production receipt, sales return, other receipt, manufacturing/agricultural/sales issue, purchase return and other issue. Each has an explicit owning source and allowed transition/permission. Residual transfer code is superseded by the explicit cancellation in D-01; optional reintroduction is ADD-03; automatic reconciliation is not a physical count workflow.

The posting kernel uses ordered locks over warehouse/item/lot keys, transaction-safe sequence allocation, unique posting guard, optimistic version, idempotency outcome, ledger/balance writes, approved financial participation, audit and outbox. See the eight-step algorithm in the architecture document. Do not perform HTTP/AI/VPN/file export operations while stock rows are locked.

Represent requested, approved and actual quantities separately. Differences create a review decision under D-03; excess, partial and zero actuals cannot silently alter approved trade prices or paid amounts. Prevent independent actions on stock documents owned by manufacturing/agriculture/trade commands. Use a scope-aware, context-bound system actor for generated effects; no generic `sys()` bypass.

## 8. Manufacturing engine — Yara

The latest baseline is **10 sorting/re-sorting runs**, **5 peeling runs** and **6 cracking runs**. `RunDefinition` freezes the allowed input/output catalog and routing at order creation. A changed catalog creates a new version, not retroactive mutation of completed orders.

- Factory 1 internal runs consume approved RM or re-sort MZ inputs; outputs route to MZ or RM-005 as defined. Positive difference becomes MZ-012 waste stock exactly once.
- Factory 2 consumes the selected DS grades and allowed MZ-011 input where defined, produces MK grades/by-products, and records loss on the order rather than inventing a stock item.
- Factory 3 consumes RM varieties/dash and produces corresponding DS outputs; difference is loss, separate from Factory 1 waste and from DS-017 shell.
- Every internal completion checks nonnegative actuals, permitted paths and `sum(outputs) <= sum(inputs)` using mass base units. Validate gross inputs even when the same item returns as output.
- External production records customer-owned inputs/outputs without changing company stock. Approved service-charge calculation uses actual input mass and price per tonne; finance records revenue through the accepted rule.
- Running orders are editable within version guards. Input issue/reservation timing is D-02; baseline prototype completion-time issue is observed, not silently expanded into a reservation feature. Do not claim WIP stock accuracy until that policy is accepted.
- Completing creates one posting batch and traceable warehouse documents. Reversal checks dependent consumption and reverses the owner aggregate coherently.

Older Factory 2 oven/Nesba/stage flows are not automatically revived. Resolve D-01/source changes before adding them to this run-based product.

## 9. Agriculture, contractors and transport — Yara

Seasons and bayfts have explicit data lifecycles and identifiers. Support eight current stages: harvest, fertilizer, seeds, pesticides, fuel, labor, equipment and other. Validate fields by type; preserve source and generated stock links. Harvest receives RM; material stages issue the actual AW item.

Posted-stage edits use a controlled amendment/reversal workflow, not delete/rewrite history. Equipment entries carry approved contractual amount. Labor entries accumulate actual days; advances and payments are financial records. If the daily rate/season closure is pending, due is `PendingRate`, never fabricated zero. Rate changes cannot rewrite already settled periods silently.

Trips retain vehicle/plate/driver snapshots, origin/destination/load/cost. Vehicle due and contractor due derive from recorded approved work minus valid allocated payouts. Payout is one cross-module transaction with finance; enforce remaining due and scope. Funding the agricultural cash account is a transfer, not new revenue or another expense. AW sales call the same trade/stock/finance workflow and cannot bypass confirmation policy through agricultural permissions.

## 10. Finance model and accounting policies — Mayar

Implement chart accounts, cash/bank/agricultural accounts, currencies/rate versions, periods, opening batches, receipts/payments, transfers, paid/accrued expenses, journals, settlement allocations, assets/loans/deposits and partner capital/withdrawals. Include screens present in the latest UI without assuming an unseen financial engine.

Opening figures are staged imports with source references, reconciliation differences and accountant acceptance. Never seed company paper figures as unquestioned current balances. Use one authoritative financial/open-item model so cash, party statements, trial balance and dashboard agree. Agricultural views reference the same account.

Journal rules: at least two eligible lines, debit XOR credit per line, positive amount, sum debit equals sum credit in base accounting representation, valid period/accounts/currency treatment and approval. Persist original currency/rate snapshots and rounding policy. A balanced entry can still be wrong; accountant-approved source templates and valuation policies remain necessary.

Cash transfers preserve both currency sides and an approved exchange-rate snapshot. Settlement locks open item/payment allocation totals to prevent overpayment/double allocation. Correct journals through linked reversal, preventing standalone reversal of source-generated journals that would detach stock/trade integrity.

Partner scope is separately protected. Capital and withdrawals are explicit entries. Management deduction, profit allocation, zakat, depreciation, loan schedules, taxes, FX gains/losses, cost allocation and stock valuation are accepted-policy features under D-04/D-05, not constants copied from demo. Return `POLICY_PENDING` only for calculations/actions relying on missing policy; manual approved accounting can proceed independently.

## 11. Trade workflows — Mayar with Yara

Sale/purchase creation captures party snapshot, warehouse, entered units/price/currency/rate, cash/credit terms, due date and planned payment. A draft changes no stock/cash. Submission/approval create the single linked storekeeper request, not a duplicate direct stock posting.

Actual confirmation finalization is an Application orchestration sharing a DB transaction: validate both versions and actual values -> issue/receive stock -> approved journal and payment/settlement -> finalize trade -> audit/outbox. If a financial participant fails, all effects roll back. The same request after lost response returns the prior outcome rather than producing a second collection.

Returns refer to actual original lines; enforce cumulative eligible quantity and the accepted return-price policy. A descriptive invoice number alone is insufficient integrity. Payment status is derived from valid allocations and reversals, not editable `paid` booleans. Overdue projection uses actual outstanding amount and server business date, with defined treatment of reversal/cancellation/future due dates.

## 12. Reports, exports and notifications — Mayar/Emad

Report groups mirror the latest UI: agriculture; manufacturing; warehouse; sales/purchases; finance; notifications. Every KPI has a definition, period/season, currency/unit, scope and drill-down source. Reuse normalized filters for screen and export. Never sum KG, L and COUNT or convert missing currencies with a default rate.

Run bounded report queries with projections/indexes; large PDF/XLSX jobs use leased workers and protected files outside public serving paths. Verify Arabic shaping/fonts, pagination/totals and correct rounding. Neutralize spreadsheet formula injection in user-controlled text. Reauthorize when downloading an export; scope revocation after job creation still applies.

Emad owns notification persistence/delivery; Yara/Mayar supply domain facts and recipient scopes. Implement current due/running/storekeeper rules and configurable thresholds. Avoid duplicate alerts for the same source/trigger version; acknowledgments do not alter the source business state.

## 13. Friend AI — Mohamed Nabil, with Mayar for Backend integration

Mohamed Nabil owns local Ollama installation/configuration, model selection/versioning, model adapter, prompt/tool protocol and answer evaluation. Mayar owns API/conversations, authorized data read tools and integration of the model port. Yousef owns runtime/network hardening; Flutter never calls Ollama directly. See [AI specification](../AI/SPECIFICATION.md).

Implement exactly the observed fourteen read tools: `item_balance`, `stock_by_warehouse`, `party_balance`, `debtors`, `creditors`, `overdue_invoices`, `open_orders`, `loss_summary`, `harvest`, `contractor_dues`, `agri_cash`, `sales_summary`, `purchases_summary`, `cash_balances`.

Each tool validates arguments and reuses scoped read services under the current user/session. The model has no direct database connection, arbitrary SQL, finance-write capability or unrestricted network URL. Tool output includes source IDs, filter/asOf context and a permitted deep link. No model-supplied user/scope overrides.

Ollama is server-local behind an allowlisted adapter. Apply per-user/model concurrency, bounded input/output/tool rounds and timeouts. Measure the Arabic model on the actual i7/32GB server; do not promise model size/latency from RAM alone. Core operations stay available if the model is absent; grounded rules fallback and explicit unknown/permission messages remain available. Conversations are owned by users with separately approved retention; content is not routine technical telemetry.

## 14. Central support, telemetry and operations — Emad with Yousef

Implement fleet registry, server/client/agent versions and heartbeat health, central log queries, diagnostic bundles, network capability/profile/preview/job APIs, VPN administration adapter, backup/restore status, release plans and step-up audit. Ayman implements the corresponding Flutter operations workspace. See the operations specification for the full configuration matrix and broker protocol.

Logs from every application device include device/session/stream/sequence, event template/severity/component/trace, client occurrence and server receive times. Ingestion is authenticated, quota-limited, redacted and deduplicated; do not trust client claims as authoritative business audit. Detect missing heartbeat, sequence gaps, overflow and clock drift. Offline/mobile records become available only when delivered.

The privileged broker and endpoint agent are separately deployed processes. API accepts typed operations and checks policy/session; broker independently verifies authenticated IPC, schema, allowlist, nonce, expiry and target. Persist immutable request and observed steps. Network rollback is broker-local and crash/reboot safe; API outage cannot disable the safety timer. No general remote shell, raw SQL or universal file manager.

## 15. Background workers and resource budgets

Use durable leased jobs with bounded batches for outbox, exports, telemetry maintenance, backups, imports and operational adapters. `FOR UPDATE SKIP LOCKED` claims work where appropriate; lease expiry recovers a crashed worker. Retries have bounded exponential backoff/jitter, error category and dead-letter/recovery visibility.

One server needs no Redis backplane/Kubernetes/message broker by default. Add infrastructure only after a measured requirement. Protect the core API/DB from expensive AI/export/log workloads with configured limits; no unbounded `Task.Run` spawning. Worker cancellation and host shutdown must preserve durable state and unlock/recover leases.

## 16. Testing and production handover

Use domain unit tests, Application validation/authorization tests, real PostgreSQL migration/concurrency/integration tests, API contract tests, operation-broker failure/recovery tests and physical Windows/mobile remote acceptance. xUnit and platform-supported PostgreSQL test containers or isolated instances are suitable; validate runner availability rather than assuming containers run on site.

Critical regression tests include the three prototype defects, same last-stock concurrency, invoice/confirmation version races, payment allocation races, refresh reuse, authorization changes during live connection, broker replay/injection, network rollback after process death, and log redaction/offline dedup. No feature is complete on mocked infrastructure alone.

Deliver source, locked dependencies, OpenAPI/event/operations schemas, EF migrations/reviewed SQL, seed definitions, test evidence, installers, API compatibility manifest and install/update/restore runbooks. Production releases follow the accepted gates; no deadline or duration is imposed by this document.
