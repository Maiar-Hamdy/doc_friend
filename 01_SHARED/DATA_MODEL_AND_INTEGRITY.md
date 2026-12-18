# Relational Data Model and Integrity Specification

**Schema owner:** domain authors; **migration coordinator:** Emad. **AI runtime/model owner:** Mohamed Nabil; Mayar owns AI persistence/read-tool integration. PostgreSQL 17, EF Core Fluent API and reviewed migrations. This is a planned model; no executable schema or successful migration is claimed.

## 1. Conventions

UUID primary keys; UTC `timestamptz`; business `date`; bounded Unicode text; explicitly named foreign/unique/check constraints. Mutable aggregate headers carry `version bigint NOT NULL` as an EF concurrency token incremented on every mutation. Serialize versions as strings. Deactivate referenced master records; `ON DELETE RESTRICT` for business history.

Quantities `numeric(18,3)`, unit price `numeric(18,4)`, money `numeric(18,2)`, conversion/FX `numeric(18,6)`. A unit policy may require a separately reviewed precision change; never truncate silently. Store entered quantity/unit and frozen conversion into the base dimensional unit. KG, L and COUNT are distinct dimensions; packaging units may remain separately counted without guessed weights.

## 2. Relationship overview

```mermaid
erDiagram
  USERS ||--o{ SESSIONS : owns
  DEVICES ||--o{ SESSIONS : authenticates
  USERS ||--o{ RESOURCE_GRANTS : receives
  ITEMS ||--o{ ITEM_WAREHOUSES : assigned
  WAREHOUSES ||--o{ ITEM_WAREHOUSES : contains_catalog
  ITEMS ||--o{ LOTS : identifies
  DOCUMENTS ||--o{ DOCUMENT_LINES : owns
  DOCUMENTS ||--o| STOCK_DOCUMENTS : specializes
  DOCUMENTS ||--o| TRADE_DOCUMENTS : specializes
  DOCUMENTS ||--o| JOURNALS : specializes
  DOCUMENTS ||--o{ POSTING_BATCHES : finalizes
  POSTING_BATCHES ||--o{ STOCK_LEDGER_ENTRIES : appends
  LOTS ||--o{ STOCK_LEDGER_ENTRIES : tracks
  PRODUCTION_ORDERS ||--o{ PRODUCTION_LINES : records
  RUN_DEFINITIONS ||--o{ PRODUCTION_ORDERS : snapshots
  SEASONS ||--o{ BAYFTS : contains
  BAYFTS ||--o{ AGRICULTURAL_ENTRIES : records
  TRADE_DOCUMENTS ||--o{ TRADE_STOCK_LINKS : links
  STOCK_DOCUMENTS ||--o{ TRADE_STOCK_LINKS : confirms
  JOURNALS ||--o{ JOURNAL_LINES : contains
  FINANCIAL_DOCUMENTS ||--o{ SETTLEMENT_ALLOCATIONS : settles
  TRADE_DOCUMENTS ||--o{ SETTLEMENT_ALLOCATIONS : receives
  DOCUMENTS ||--o{ DOCUMENT_REVERSALS : corrects
  DEVICES ||--o{ TELEMETRY_STREAMS : emits
  TELEMETRY_STREAMS ||--o{ CLIENT_LOG_EVENTS : contains
  OPERATIONS_JOBS ||--o{ OPERATIONS_JOB_STEPS : records
  NETWORK_PROFILES ||--o{ NETWORK_CHANGE_PLANS : versions
```

Diagram is conceptual. Concrete child keys/FKs below must be maintained in the actual migration/data dictionary. No polymorphic ID without an integrity strategy is accepted as a substitute for a required FK.

## 3. Identity and platform tables

| Tables | Key fields, constraints and indexes | Owner |
| --- | --- | --- |
| `users`, `roles`, `permissions`, `user_roles`, `role_permissions` | Identity-compatible mappings; normalized login unique; active flag and authorization/security version | Emad |
| `resource_grants` | subject role/user, resource dimension and ID, action; checked subject and resource references; no empty=all convention | Emad |
| `devices`, `device_certificates`, `device_enrollments` | UUID, owner assignment, status, certificate public fingerprint/expiry, approval/revocation; unique fingerprint | Emad |
| `sessions`, `refresh_tokens` | user/device FK, token family, hashed refresh token unique, expiry/revoked/replaced state; active-session indexes | Emad |
| `mfa_challenges`, `recovery_tokens` | subject/session, hash/encrypted secret as appropriate, purpose, expiry, consumed time; anti-replay constraints | Emad |
| `idempotency_requests` | unique actor+operation+key, canonical payload hash, outcome resource/status, expiry; no secrets | Emad |
| `outbox_messages` | event type/version, aggregate key/version, payload, due time, lease, attempt and dead-letter state; due-unprocessed partial index | Emad |
| `audit_events` | actor type/user/session/device, action, target, redacted diff, traceId, server time; append-only; target/time and actor/time indexes | Emad |
| `settings_versions`, `policy_decisions` | key/version, typed non-secret payload or secret handle, decision state/owner/effective period | Emad |

Application roles cannot update/delete audit/ledger rows. Separate migration/maintenance identities own DDL and narrowly authorized retention. High-volume telemetry retention is distinct from protected business audit retention.

## 4. Catalog and stock tables

| Tables | Key fields, constraints and indexes | Owner |
| --- | --- | --- |
| `warehouses`, `factories` | unique immutable code, localized name, active, version; six/three approved seed rows, no hardcoded UI count guard | Yara |
| `units`, `unit_conversions` | unique code, dimension, scale, effective version; conversion only within same dimension | Yara |
| `items`, `item_aliases`, `retired_item_codes` | unique normalized code, canonical Arabic name, unit/dimension, group, active; aliases searchable; retired code cannot be reused | Yara |
| `item_warehouses` | unique item+warehouse, active assignment; item can exist in multiple warehouses without duplicate identity | Yara |
| `lots` | item FK, lot code, system-untracked marker; unique item+lot; composite `(id,item_id)` key for movement integrity | Yara |
| `documents` | canonical ID, document kind, business date, server created/posted times, number/year/sequence, lifecycle, creator/approver, version | Yara (shared with Mayar) |
| `document_number_sequences` | unique series+yearLabel, transaction-safe next counter; period reset policy version | Yara |
| `document_lines` | document FK, ordinal, item and frozen name/unit/conversion/entered qty/base qty; unique document+ordinal | Yara |
| `stock_documents` | `document_id` PK/FK, warehouse, stock operation type, confirmation policy, source aggregate link | Yara |
| `stock_confirmations`, `stock_confirmation_lines` | original line FK, requested/approved/actual, discrepancy reason, state/actor/time; preserve original lines | Yara |
| `posting_batches` | owning aggregate/document FK, posting kind, unique posting guard, reversal link, server time | Yara |
| `stock_ledger_entries` | batch FK, document line/source line FK, warehouse,item,lot, signed base qty, posting timestamp; nonzero delta; composite item/lot FK | Yara |
| `stock_balances` | PK warehouse+item+lot, base qty and version; no NULL lot keys; balance policy constraints | Yara |
| `document_reversals` | original FK + reversing FK, reason/actor; original unique for full reversal; no self-link | Yara + Mayar |
| `stock_reconciliation_jobs`, `stock_reconciliation_rows` | snapshot/asOf, ledger sum, cached qty, discrepancy and repair evidence | Yara |

Here `document_lines` stores physical stock-document lines. `trade_lines` and `journal_lines` are their typed commercial/accounting lines, linked explicitly to generated stock effects; they are not independently mutable duplicate mirrors of the same record.

Use a system lot per untracked item to prevent duplicate NULL logical keys. Lot tracking is structural and may be hidden from users if the workflow does not require manual lots; do not invent mandatory manual batch entry from that structure alone. Physical-count and transfer workflows are outside the active baseline; activate their schemas only with ADD-02/ADD-03 acceptance.

## 5. Manufacturing and agriculture tables

| Tables | Required model | Owner |
| --- | --- | --- |
| `run_definitions`, `run_definition_items` | immutable code/version, factory FK, internal/external, allowed input/output item FKs, output warehouse mapping, difference treatment | Yara |
| `production_orders`, `production_lines` | own ID and canonical document reference if document-backed; running/completed state, run snapshot, external owner, actual inputs/outputs, posted batch; unique completion guard | Yara |
| `production_stock_links` | exact order and generated stock document FKs; child stock docs not independently postable/reversible | Yara |
| `seasons`, `bayfts` | start/end/status, business code/name/area with units; bayft-season relationship versioned | Yara |
| `agricultural_entries`, `agricultural_stock_links` | eight stage types, work unit/date, quantities/description/contractor, exact generated stock doc FK; amendments retain history | Yara |
| `contractors`, `equipment_entries`, `labor_entries` | equipment/labor kind, quantities/days/amount, season/work unit, actor and version | Yara |
| `labor_rate_versions`, `labor_closures` | contractor+season, effective rate snapshot, approval, outstanding advances; no retrospective overwrite of settled calculations | Yara |
| `vehicles`, `transport_trips` | vehicle identifier/plate/driver snapshot, origin/destination/load/cost/date/season | Yara |
| `contractor_finance_links`, `trip_finance_links` | typed contractor/trip and financial-document FKs; prevents double payout and duplicate agricultural expense recognition | Yara + Mayar |

External customer raw material/output is recorded with ownership and quantities but never included in company-owned stock balances. Service revenue is a separate approved financial effect, not a purchase of the customer's stock.

## 6. Finance, trade and reports tables

| Tables | Required integrity | Owner |
| --- | --- | --- |
| `parties`, `party_kinds`, `cost_centers` | customer/supplier membership, currency policy, active; immutable snapshots in issued docs | Mayar |
| `currencies`, `exchange_rate_versions`, `accounting_periods` | currency pair/source/effective date, positive rate; period state and close/reopen audit | Mayar |
| `chart_accounts`, `financial_accounts` | hierarchical parent FK with cycle prevention; cash/bank/agricultural-account currency; explicit posting permissions | Mayar |
| `financial_documents` | canonical document FK, receipt/payment/transfer/expense kind, account(s), original/base amounts, FX snapshot, source links | Mayar |
| `journals`, `journal_lines` | document PK/FK, account/party/cost-center FKs; positive debit XOR credit, balance enforced before commit and protected posting | Mayar |
| `trade_documents`, `trade_lines` | sale/purchase/return kind; party snapshot, entered and approved qty, unit price, currency, due/terms, original invoice line FK for returns | Mayar |
| `trade_stock_links` | exact trade and stock doc FKs, effect kind, uniqueness preventing duplicate automatic/manual stock posting | Mayar + Yara |
| `settlement_allocations` | financial doc FK, invoice FK, allocated original/base amount; locks prevent over-allocation and duplicate payment effect | Mayar |
| `opening_batches`, `opening_rows` | source evidence and mapping, review/approval/posting status, balanced totals; no direct balance edits | Mayar |
| `assets`, `loans`, `deposits` | opening/current approved records, parent financial account links; schedule engines remain policy-dependent | Mayar |
| `partners`, `partner_capital_entries`, `partner_distribution_batches` | attributable capital/withdrawal effects; distribution policy version and authorization; never a fixed demo percentage engine | Mayar |
| `report_export_jobs`, `report_export_files` | requester/scope/filter snapshot, format, job/lease/state, protected file key, expiry | Mayar |
| `ai_conversations`, `ai_messages`, `ai_tool_executions` | user ownership, bounded retention, tool name and source references; no financial write authority or unrestricted SQL | Mayar |
| `notifications`, `notification_reads` | recipient/scoped resource references, trigger version and dedup key | Emad + domain facts |

Cash, party statements, trial balance and dashboard must reconcile to a defined authoritative journal/open-item model. Do not preserve independent JSON totals that diverge. No final profit or stock valuation without approved cost/valuation policies.

## 7. Technical support and telemetry tables

| Tables | Required integrity | Owner |
| --- | --- | --- |
| `managed_assets`, `asset_capabilities` | server/Windows endpoint/router/provider asset, capability snapshot and observed version | Emad; Yousef validates adapters |
| `device_heartbeats` | server receive time, app/agent versions and last-seen; current record plus bounded history | Emad |
| `telemetry_streams`, `client_log_events` | device/stream/session/sequence/traceId/component/severity, redacted event template/properties; unique stream+sequence | Emad |
| `telemetry_ingest_receipts` | highest contiguous ACK + missing ranges if used, quota/drop counts | Emad |
| `support_cases`, `diagnostic_bundle_jobs` | case/reason/requester/scope, redacted export file and audit | Emad |
| `network_profiles`, `network_profile_versions` | desired typed configuration; protected secret references; observed state is separate | Emad + Yousef |
| `network_change_plans` | target/config version, exact diff/hash, impact, preflight, rollback snapshot reference | Emad |
| `operations_jobs`, `operations_job_steps` | nonce/signature/policy/target, durable state, lease, rollback/confirmation state; immutable request | Emad |
| `broker_receipts`, `used_operation_nonces` | durable replay protection and verified result, unique job/nonce | Emad + Yousef |
| `backup_runs`, `restore_drills`, `release_manifests`, `release_jobs` | artifact hashes, signing identity, versions, compatibility, recovery outcomes | Emad + Yousef |
| `import_batches`, `import_mapping_rows`, `import_errors` | source fingerprint/table/key, deterministic target ID, run status and reconciliation evidence | domain authors; Emad coordinates |

Support console query scale does not justify storing limitless logs in the operational DB. Start with indexed bounded storage, configurable quotas and retention; measure before partitioning or adding a search engine. Broker rollback state also lives in broker-protected local durable storage so recovery works while the DB/API path is unreachable.

## 8. Integrity mechanisms and migration process

1. Domain owner supplies model, FK/cardinality, precision, indexes, transition and write privileges.
2. Emad coordinates one migration sequence, reviewing shared document keys and enum/version changes.
3. Test fresh database and upgrade from the previous supported release, including posted-data immutability and app-role privilege limits.
4. Take tested backups and inspect SQL before applying to site. No API-start automatic migration.
5. Use expand/contract for client-compatible changes where practical; a single-server upgrade may require a declared maintenance window. Do not promise zero downtime or automatic rollback of arbitrary data transformations.
6. Destructive schema rollback is not the default. Prefer forward correction; restoring a prior backup requires reconciliation of any newer writes and an explicit recovery plan.

## 9. Legacy Access import

Source discovery found `.mdb` and archive copies in year-named folders; schemas were not inspected. Read immutable copies using an isolated extraction tool with required Access provider, never production server code that mutates old files. Identify the authoritative database/year before import. Source-key uniqueness prevents importing backups twice.

Use extract -> normalize -> map -> stage -> validate -> dry-run -> reconcile -> accepted cutover. Import stock through opening documents/posting, finance through approved opening batches, not direct balance inserts. Full historical import is a distinct decision from opening-only migration. Keep row-level provenance and error reports, and verify Arabic encoding, currencies, dates and decimal scale.
