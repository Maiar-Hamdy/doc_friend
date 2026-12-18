# Dependency-Based Sprint Delivery Plan

**Governance overlay:** Backend Team Lead Mayar and Flutter Team Lead Ayman consolidate the existing contributor evidence per gate. CTO Ayman handles cross-team technical decisions and release governance. Individual rows and acceptance dependencies below are unchanged; no completed work is implied.

S0–S10 are ordered integration gates, not calendar commitments. There are no durations, dates or deadlines assigned to people. Independent finance, UI, operations and business slices may proceed once their stated contracts/dependencies are ready; a later label does not force unrelated work to wait.

Every sprint starts with accepted input contracts and ends with demonstrated behavior plus test/review evidence. Personal packages contain the detailed individual tasks. The scope registry is authoritative for requirement IDs.

## S0 — Baseline, decisions and architecture

**Entry:** current source files and owner's installed-client/site constraints.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | compatible Flutter/Windows/mobile toolchain spike; API/secure-storage/SignalR adapter feasibility; client layer skeleton proposal |
| Shahanda Ashraf | map source views/forms to modules and design tokens; desktop/mobile navigation prototype; identify removed/pending views |
| Emad | four-project skeleton, contract/version conventions, Identity/operations protocol design, migration coordination policy |
| Yara | exact fixed item/run mapping; document/stock aggregate boundaries; resolve transfer/count/timing questions with source evidence |
| Mayar | finance/trade/report definitions; accountant decision worksheet and cross-module posting participant contract |
| Yousef Hesham | actual site/OS/disk/UPS/router inventory, threat model, remote/VPN and privileged capability matrix |
| Mohamed Nabil | AI runtime/model architecture, Arabic/tool-calling evaluation plan and read-tool/model-port contract with Mayar |

**Exit:** build/toolchain evidence, source/requirement map, dependency diagram, agreed first vertical-slice contract, capability inventory and decision owners. Do not claim unresolved hardware/financial policies approved.

## S1 — Identity and installed application foundation

**Entry:** S0 architecture/contract baseline; local test PostgreSQL and Windows target.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | typed HTTPS client, Problem Details, protected credentials, bootstrap, correlation/telemetry, local resources |
| Shahanda Ashraf | design system, login/MFA/recovery/profile views, permission-aware shell and truthful failure states |
| Emad | Identity/lockout/MFA/session rotation, device enrollment, action/scopes, third support profile and protected bootstrap |
| Yara | reference catalog mappings and stock command DTOs; review resource-scope contract and base units |
| Mayar | party/cost-center/currency DTOs and pending-policy representation; review Emad's auth/session changes |
| Yousef Hesham | local TLS/DNS trust, service identity and enrollment hardening; approve no-internet LAN dependency design |
| Mohamed Nabil | isolated local runtime installation rehearsal and model adapter contract fixtures; no production credentials in code |

**Exit:** real Windows client login/MFA -> scoped bootstrap; rejected/expired/revoked cases; no demo reset/secrets in logs; new installation starts with local assets without internet.

## S2 — Reference data, live connectivity and support observability

**Entry:** S1 current-session/device authorization and stable client API adapter.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | SignalR spike promoted to tested adapter; stale/resync UX; TechnicalSupport fleet/log/diagnostics screens |
| Shahanda Ashraf | reference/catalog/admin views, eligible selectors, dashboard shell and observed support deep links |
| Emad | outbox/hub, remote eligibility, user/grant changes, telemetry batch/ACK/log query APIs and support health projections |
| Yara | six warehouses, three factories, fifty-four fixed items plus AW, retired codes, units and twenty-one runs |
| Mayar | parties/centers/FX-reference versions and read projections; frontend fixtures and AI model-port integration contract with Mohamed |
| Yousef Hesham | test actual VPN restrictions, device revocation, central telemetry redaction/quotas and offline LAN behavior |
| Mohamed Nabil | server-local Ollama installation/configuration, initial selected-model smoke test and bounded model gateway with Mayar |

**Exit:** two installed devices converge after event/reconnect; current scopes survive revocation; support traces an operation across devices/services; offline backlog and missing-device state are visible.

## S3 — Inventory kernel and first business vertical slice

**Entry:** S2 catalog, current authorization, transaction/outbox contracts; decision outcome for exact-match confirmation path.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | mutation idempotency/version/unknown-outcome integration, stock event refresh and trace correlation |
| Shahanda Ashraf | warehouse lists/detail/movements, stock draft/lifecycle, storekeeper actual/review/correction forms |
| Emad | transaction/idempotency infrastructure, schema coordination, posting outbox support; review Yara's kernel |
| Yara | stock posting/locks/ledger/balances, numbering, snapshots, confirmation and reversal/reconciliation |
| Mayar | approved/no-policy financial participant boundary, test journal-failure rollback with Yara |
| Yousef Hesham | least-privilege DB/service review and resource-denial/concurrent-write test review |
| Mohamed Nabil | evaluate stock tool payload/source fidelity with Yara/Mayar; prove inference cannot alter posting |

**Exit:** exact receipt/issue confirmation works on real PostgreSQL; 0.750 L preserved; last-stock and same-item return tests pass; injected downstream failure leaves no partial effect; retry has one result. No unapproved transfer/count feature enabled.

## S4 — Manufacturing

**Entry:** S3 stock kernel; accepted production issue timing and run catalog.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | run/order realtime invalidation, conflict/retry integration and desktop/mobile long-form behavior review |
| Shahanda Ashraf | three factories, run-specific order forms, actual outputs, completion/external service/source documents |
| Emad | event/permission infrastructure integration and migration review |
| Yara | all run families, mass reconciliation, MZ-012 waste, distinct loss, external ownership and coherent correction |
| Mayar | external production approved service revenue participant and financial reconciliation |
| Yousef Hesham | operator resource scopes and capacity-impact review |
| Mohamed Nabil | evaluate production/waste/loss vocabulary and source references on approved test tool results |

**Exit:** representative internal, re-sort and external run per factory; invalid path/outputs rejected; one completion effect; company/customer ownership preserved; no duplicate child posting.

## S5 — Agriculture, contractors and transport

**Entry:** S3 stock kernel; season/work-unit model and due/settlement contracts.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | season selection/resync integration, common connectivity/telemetry and mobile workflow validation |
| Shahanda Ashraf | bayfts/eight stage forms, equipment/labor/advances/closure, vehicles/trips and agricultural cash/payout views |
| Emad | shared identity/job/audit integration; review generated-operation actor boundary |
| Yara | agricultural entries/stock links, contractor/transport due and rate versioning; coherent stage corrections |
| Mayar | funding and cash/payout integration with one financial account and no duplicate expense |
| Yousef Hesham | site device visibility, agricultural staff scope tests and safe offline behavior |
| Mohamed Nabil | evaluate agricultural/contractor/rate-pending questions without fabricated numbers |

**Exit:** harvest/material effects, pending labor rate, advance/closure/payout and vehicle due reconcile; posted changes preserve history; no `sys()` permission bypass.

## S6 — Finance and partner accounting

**Entry:** S3 transaction/kernel interface; finance policies accepted for enabled behaviors. Independent finance groundwork can start earlier.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | secure view/cache invalidation, decimal DTO and print/export platform integration |
| Shahanda Ashraf | cash/bank/receipt/payment/transfer/expense/journal/statement/opening and partner/register views |
| Emad | session/grant revocation and protected audit integration; shared-schema coordination |
| Yara | source/stock reconciliation and finance participant integration; review Mayar's financial invariants |
| Mayar | accounts/periods/openings, journals/reversals, settlement locks, approved accounting templates and partner movements |
| Yousef Hesham | finance/partner data access, log privacy and backup-sensitive key review |
| Mohamed Nabil | evaluate finance/currency/partner-denial cases; support exact tool-backed answers only |

**Exit:** accepted opening test batch reconciles; balanced journal and controlled reversal; no duplicate or over-allocated payment; closed periods protected; pending valuation/profit policies cannot fabricate results.

## S7 — Trade integration

**Entry:** S3 stock kernel + enabled S6 financial effects; accepted discrepancy/return policy for affected paths.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | multi-resource conflict/outcome-resolution and live trade/stock/finance refresh |
| Shahanda Ashraf | sales/purchases/returns/terms/approval/confirmation/collection and overdue views |
| Emad | integration infrastructure and security checks; no independent nested transactions |
| Yara | single linked stock requests and actual-confirmation orchestrations with Mayar |
| Mayar | trade lifecycle, quantities/snapshots, finalization/settlements/returns and statements |
| Yousef Hesham | real authorized remote business transaction and IDOR/permission negative evidence |
| Mohamed Nabil | evaluate invoice/return/overdue questions and permission boundaries with Mayar |

**Exit:** purchase/sale/return/collection end to end; actual discrepancy behavior matches decision; journal/payment failure rolls everything back; retry after timeout has one committed effect.

## S8 — Reports, exports, notifications and Friend AI

**Entry:** posted business data and scope-aware read services; accepted report/policy definitions.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | native print/save/share, job progress and source deep-link/telemetry integration |
| Shahanda Ashraf | complete six-group report UI, filters/drill-down/export, notification views and Friend AI conversations/cards |
| Emad | notification/outbox, report/export/AI worker budgets, observability and access revocation |
| Yara | stock/production/agriculture source projections and reconciliation with Mayar |
| Mayar | report definitions/projections/files, all fourteen authorized read tools, user conversations and integration of Mohamed's model/fallback port |
| Yousef Hesham | export/AI privacy, protected file downloads, Arabic output and capacity isolation review |
| Mohamed Nabil | complete fourteen-tool calling/grounding/fallback protocol, Arabic regression suite and measured resource budget |

**Exit:** screen/report/export agree under identical scope/filter; Arabic output correct; model outage leaves core available; AI cannot write or reveal inaccessible resources; load evidence uses representative data.

## S9 — Complete in-app operations and release infrastructure

**Entry:** S2 support observability plus tested lab server/agent/provider capabilities; S0 site inventory resolved for supported controls.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | complete network/support/operations UI, confirmation/rollback states, signed-profile and Windows/mobile packaging |
| Shahanda Ashraf | capability-aware integration, final business UI/accessibility/print regression and release status presentation |
| Emad | operations job gateway/protocol, broker host/endpoint channel, backup/update job APIs and immutable operational audit |
| Yara | release/data upgrade reconciliation, stock smoke/regression and version compatibility evidence |
| Mayar | finance/report upgrade reconciliation, protected export and policy-state regression |
| Yousef Hesham | privileged OS/VPN adapters, firewall/TLS/service hardening, independent rollback/reboot/rescue, signed deployment/backup/remote configuration |
| Mohamed Nabil | runtime startup/model manifest/health/upgrade recovery and TechnicalSupport integration with Yousef/Emad |

**Exit:** support configures supported settings from app; arbitrary/replayed jobs fail; lost connection/process/reboot rollback succeeds; RDP/app paths differ; unattended restart, signed update and isolated restore verified. Unsupported hardware/mobile controls remain explicit.

## S10 — Legacy migration, site acceptance and handover

**Entry:** accepted prior gates, approved migration scope, restore plan, financial mappings and representative devices.

| Person | Concrete deliverable |
| --- | --- |
| Ayman Mossad | fresh installation/upgrade on real targets, remote mobile acceptance, support incident walkthrough |
| Shahanda Ashraf | complete source-view/form reconciliation, role-based UAT, user guide and remaining UI fixes |
| Emad | release/contract/migration evidence bundle, import orchestration and operational handover coordination |
| Yara | catalog/stock/manufacturing/agriculture extraction maps and accepted quantity reconciliation |
| Mayar | finance/party/currency/capital mappings and accepted monetary reconciliation |
| Yousef Hesham | site cutover, backups and measured restore drill, failover limitations, access revocation and support runbook rehearsal |
| Mohamed Nabil | AI operational handover, grounded-response UAT and actual-model failure/recovery evidence |

**Exit:** source-code/installer/contracts/migrations/runbooks delivered; accepted import and signed reconciliation; fifteen-PC and approved remote-device flows demonstrated; business owner/accountant/operations role acceptance recorded; unresolved additions remain separately visible.

## Handoff contracts and parallel work

| Producer | Consumer | Artifact required before integration |
| --- | --- | --- |
| Emad | all | Identity/session/bootstrap/errors/version/idempotency conventions; DB transaction context and outbox ports |
| Yara | Mayar/Shahanda | stock posting, actual confirmation, catalog/run DTOs and correction ownership |
| Mayar | Yara/Shahanda | finance participant, settlement/trade/return policy states and report definitions |
| Ayman | Shahanda | typed client/session/realtime/telemetry/platform adapters and UI state contracts |
| Shahanda | Ayman/Backend owners | source-mapped view/form requirements and actual contract integration feedback |
| Yousef | Emad/Ayman | asset capability/trust/VPN/broker/rollback/install contract and site/lab evidence |
| Mohamed Nabil | Mayar/Emad/Ayman/Shahanda/Yousef | local-runtime/model manifest, bounded inference/fallback protocol, grounded answer/source-card fixtures and measured health/quality evidence |

UI can use clearly marked contract fixtures in development while awaiting API, but only real integration qualifies for a gate. Finance, manufacturing, agriculture and operations can develop concurrently after shared boundaries stabilize; no team creates private incompatible versions of those boundaries.
