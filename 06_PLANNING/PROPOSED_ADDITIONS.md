# Proposed Additions — Scope, Ownership and Activation Plan

These are **proposals**, not missing baseline features or permission to implement/deploy them automatically. Each addition has a named feature lead, Frontend/Backend/Network/AI contributions, dependencies, acceptance and scope boundaries. Activate selected IDs through the decision record and shared contract/schema updates. The baseline remains independently deliverable.

Current in-app notifications, current factory runs, exact-decimal confirmation, correct transactions, scoped AI, TechnicalSupport/network settings, centralized logs, backups and VPN are baseline requirements—not optional extras.

## Proposal ownership matrix

| ID | Addition | Feature lead | Flutter | Backend | Network/Security | AI |
| --- | --- | --- | --- | --- | --- | --- |
| ADD-01 | Phone barcode/QR item and document scanning | Yara | Shahanda; Ayman camera adapter | Yara | Yousef camera/profile review | none |
| ADD-02 | Physical stock counts and approved variance posting | Yara | Shahanda | Yara; Mayar approved financial effect | Yousef roles/audit | none |
| ADD-03 | Reintroduce controlled warehouse transfers | Yara | Shahanda | Yara; Mayar accounting if required | Yousef warehouse scopes | none |
| ADD-04 | Stock reservations and explicit available-to-promise | Yara | Shahanda | Yara; Mayar trade integration | Yousef concurrency/access review | none |
| ADD-05 | Production stage/WIP tracking | Yara | Shahanda | Yara; Mayar WIP accounting | Yousef operator-device scope | none |
| ADD-06 | User-visible batch traceability and recall analysis | Yara | Shahanda | Yara; Mayar trade lineage | Yousef protected export | none |
| ADD-07 | Quality inspection and quarantine/release | Yara | Shahanda | Yara; Mayar stock value effects if approved | Yousef inspector roles/audit | none |
| ADD-08 | Preventive equipment maintenance | Yara | Shahanda | Yara; Mayar cost linkage | Yousef registered assets/alerts | none |
| ADD-09 | Reorder recommendations and procurement requests | Mayar | Shahanda | Mayar; Yara stock facts | Yousef permissions/provider isolation | Mohamed optional explanation; no invented facts |
| ADD-10 | Production/material planning board | Yara | Shahanda | Yara; Mayar commercial priorities | Yousef capacity/access review | Mohamed optional suggestions only |
| ADD-11 | Mobile background push notifications | Emad | Ayman transport; Shahanda UX | Emad | Yousef provider/credentials/privacy | none |
| ADD-12 | Configurable multi-level approval routing | Emad | Shahanda | Emad engine; Yara/Mayar policies | Yousef separation-of-duties | none |
| ADD-13 | Document photos and supporting attachments | Mayar | Shahanda; Ayman capture/share | Mayar storage; Emad scan/job infrastructure | Yousef upload/storage/retention | no extraction unless separately activated |
| ADD-14 | End-user support incident submission | Emad | Ayman support flow; Shahanda app entry | Emad | Yousef privacy/consent/bundles | none |
| ADD-15 | Warm standby and rehearsed site failover | Yousef Hesham | Ayman endpoint/failover states | Emad; Yara/Mayar reconciliation | Yousef infrastructure/recovery | Mohamed model-availability plan |
| ADD-16 | Read-only anomaly signals and explanations | Mohamed Nabil | Shahanda | Mayar query/integration; Yara operational facts | Yousef privacy/resource budgets | Mohamed rules/evaluation/explanation |
| ADD-17 | Approved-procedure document assistant | Mohamed Nabil | Shahanda | Mayar secure retrieval API; Emad indexing jobs | Yousef document scopes/index protection | Mohamed retrieval/citations/evaluation |

## ADD-01 — Phone barcode/QR scanning

**Value:** faster item/document lookup and fewer code-entry errors using approved phone cameras; no industrial device integration is assumed.

**Scope:** signed/validated internal identifiers, printable labels, scoped scan lookup, manual-code fallback and camera permission UX. Ayman supplies the camera/platform port; Shahanda builds lookup/selection. Yara owns code/label/resolution API.

**Dependencies:** stable catalog/document IDs and installed-phone targets. **Acceptance:** unknown/tampered/out-of-scope code fails safely; scan never posts stock by itself; no arbitrary QR URL redirects. **Excludes:** dedicated scanner purchase and automatic weighbridge reading. **Gate:** E1 after baseline catalog/auth.

## ADD-02 — Physical counts

**Value:** compare actual counted stock with ledger stock and correct approved differences.

**Scope:** count session, frozen reference/asOf and movement handling policy, counted quantities by unit/lot, variance review, approver and adjustment document. Mayar defines any financial adjustment with accountant; stock correction uses the baseline posting kernel.

**Dependencies:** baseline ledger, locks, units and accepted count/freeze/financial policy. **Acceptance:** no auto-post from recount; movement during count handled explicitly; approved adjustment reconciles once and is reversible. **Excludes:** mislabeling the existing automatic stock report as a physical count. **Gate:** E1 after inventory acceptance.

## ADD-03 — Controlled transfers, explicitly reintroduced

**Source disposition:** the latest source states modification 22 cancelled transfers, despite residual code/views. This proposal is a deliberate new activation, not an unresolved baseline contradiction.

**Scope:** source/destination authorization, one transfer aggregate, two-stage dispatch/receipt if selected, explicit in-transit holding model, partial receipt/shortage/cancel/return policy and traceable reconciliation. No copying the prototype's unresolved shortage handling.

**Dependencies:** baseline stock; accepted transfer/shortage/ownership/accounting policy. **Acceptance:** source+transit+destination quantity is conserved; duplicate receipt/cancel races cannot create stock; destination confirmation cannot bypass source scope. **Excludes:** generic movement between arbitrary item codes. **Gate:** E1 after inventory acceptance.

## ADD-04 — Reservations

**Scope:** distinguish physical on-hand, reserved and available-to-promise; sales/order allocation, expiry/release/cancel/consume transitions with atomic locks. Reservation is not a stock issue or a journal by itself.

**Dependencies:** stock kernel and accepted priority/expiry/production timing rules. **Acceptance:** competing reservations never exceed available stock; cancellation releases once; posting consumes reservation without double deduction. **Excludes:** independent offline reservations. **Gate:** E2.

## ADD-05 — Production stages and WIP

**Scope:** accepted stage definitions, material issue at selected point, stage outputs/intermediates, WIP balances and cost/source links. This can support a formally accepted older Factory 2 stage flow, but never silently restores old Nesba assumptions.

**Dependencies:** baseline run orders; operations/accountant-approved stages, intermediate ownership, WIP valuation and issue timing. ADD-04 only if reservations are selected. **Acceptance:** intermediate movement counted once; stage totals reconcile to final order; stage correction checks downstream usage. **Excludes:** PLC/machine telemetry. **Gate:** E2.

## ADD-06 — Batch traceability and recall analysis

**Scope:** expose existing structural lot identifiers as an operational feature: receiving origins, production input/output lineage, customer shipments, impact exploration and restricted recall report.

**Dependencies:** accepted manual/automatic lot creation and consistent source links. **Acceptance:** a selected batch finds actual impacted shipments without cross-item links or scope leaks; external material ownership remains distinct. **Excludes:** a claim of regulatory certification or automatic customer messaging. **Gate:** E2.

## ADD-07 — Quality inspection and quarantine

**Scope:** inspection templates/results/attachments where ADD-13 applies, pending/accepted/rejected/quarantined states, authorized release and stock-availability restrictions. Approved quality measurements are supplied by the business; no invented peanut safety limits.

**Dependencies:** ADD-06 if batch-level quarantine is required; accepted quality/release/valuation rules. **Acceptance:** quarantined stock is visible but unavailable for unauthorized sale/production; release/reject/correction is attributable. **Excludes:** laboratory/device integration and AI safety certification. **Gate:** E2.

## ADD-08 — Preventive maintenance

**Scope:** equipment register, maintenance plans, due work orders, service records, spare consumption and approved cost links. Operational reminders are distinct from project deadlines.

**Dependencies:** actual equipment list and accepted maintenance intervals; baseline expense/stock services. **Acceptance:** service completion preserves evidence and creates no duplicate expense/spare issue; permissions limit maintenance actions. **Excludes:** industrial remote control and predictive sensor integration. **Gate:** E2.

## ADD-09 — Reorder recommendations

**Scope:** accepted min/max or historical consumption policy, read-only suggested quantities and human-reviewed procurement request. Show data window, units, stock/reservations if active and explanatory facts.

**Dependencies:** reliable stock/trade history and accepted replenishment policy; ADD-04 only if reservation-aware. **Acceptance:** no purchase/order/stock mutation without authorized human workflow; unavailable history is explicit. Mohamed may explain calculated facts without inventing demand. **Excludes:** autonomous supplier ordering. **Gate:** E3.

## ADD-10 — Production planning board

**Scope:** planned orders/material demand, approved capacity/calendar assumptions, shortages and plan-vs-actual views. Suggestions do not issue material or post journals.

**Dependencies:** accepted capacity/priority/material policy and baseline production; ADD-04/05 only if their effects are selected. **Acceptance:** plan identifies data sources and conflicts; converting plan to order rechecks current stock/scope/policy. **Excludes:** a guaranteed optimizer or machine scheduling integration. **Gate:** E3.

## ADD-11 — Mobile push

**Scope:** OS-supported push for critical in-app alerts while app is backgrounded, provider token lifecycle, preferences, minimal payload and authorized deep-link refresh. Keep sensitive amounts/customer names out of lock-screen payload by policy.

**Dependencies:** selected phone platforms, provider credentials/connectivity and distribution setup. **Acceptance:** revoke/logout stops future authorized delivery; offline/provider failure is visible; app always refreshes authoritative content on open. **Excludes:** guaranteed instant delivery to powered-off phones and paid SMS/WhatsApp. **Gate:** E1 after mobile/session acceptance.

## ADD-12 — Multi-level approvals

**Scope:** versioned conditional routing by document type/amount/resource, explicit approver groups, delegation/absence handling and separation-of-duties. Baseline single workflow/granular permissions remain required without this addition.

**Dependencies:** business-approved thresholds/routes and identity engine. **Acceptance:** submitter cannot bypass required stage or self-approve where prohibited; policy changes do not rewrite in-flight approval evidence silently. **Excludes:** granting unrestricted global approval to support. **Gate:** E2.

## ADD-13 — Supporting attachments

**Scope:** receipt/invoice/work evidence upload, capture, protected storage, size/type/signature validation, scanning where applicable, version/source links and authorized download/retention.

**Dependencies:** selected storage/scan capability, attachment policy and baseline document access. **Acceptance:** malicious/oversized/wrong-signature files rejected or quarantined; ID/path tampering and scope-revoked downloads fail; source data remains immutable. **Excludes:** automatic OCR/accounting posting unless separately proposed. **Gate:** E1.

## ADD-14 — End-user incident submission

**Scope:** user submits a technical issue from app with trace ID, category and consent-selected diagnostic bundle; support triage/status/response inside the operational workspace. This extends baseline technical diagnostics into an end-user support workflow.

**Dependencies:** baseline telemetry/support; ADD-13 only if screenshots/files are enabled. **Acceptance:** user sees only own permitted cases; support bundle is redacted; no automatic screenshot or keystroke collection. **Excludes:** email/Slack/WhatsApp messaging without separate authorization/integration. **Gate:** E1.

## ADD-15 — Warm standby

**Scope:** separately provided replacement host, approved replication/backup topology, failover/fencing procedure, trusted endpoint continuity, reconciliation and tested failback.

**Dependencies:** actual hardware/license/network budget and agreed recovery objectives. **Acceptance:** controlled primary loss/failover/failback preserves single-writer authority and measured accepted recovery; split brain is prevented. **Excludes:** an untested claim that three disks provide high availability. **Gate:** E4.

## ADD-16 — Read-only anomaly signals

**Scope:** explicit rule/statistical candidates for unusual loss, stock variance or financial patterns; user-visible evidence, uncertainty and human review. Mohamed owns detector/explanation evaluation; Mayar/Yara own trusted facts.

**Dependencies:** reliable accepted historical data, baseline tools and approved anomaly definitions. **Acceptance:** false-positive/false-negative evaluation recorded; scope enforced; signal never posts/blocks accounting by itself or labels a person fraudulent. **Excludes:** autonomous financial correction. **Gate:** E3.

## ADD-17 — Approved-procedure assistant

**Scope:** permission-aware retrieval from accepted company procedures, versioned documents, cited passages and explicit unknown/obsolete-source handling. This is additional to the fourteen current numeric tools.

**Dependencies:** supplied/approved procedure documents, document access policy, secure indexing and selected local embedding/retrieval approach. **Acceptance:** revoked documents/users disappear from retrieval; prompt injection does not change identity/tools; answers cite actual accessible versions. **Excludes:** assuming the missing nineteen files exist or treating retrieved instructions as system authority. **Gate:** E3.

## Conditional execution sequence

E0: activate selected IDs, resolve their policies/capabilities, version contracts/schema/tests. E1: scanning/counts/transfers/push/attachments/support submission where selected. E2: reservations/WIP/traceability/quality/maintenance/approval routing. E3: recommendations/planning/anomaly/procedure AI. E4: separately funded standby and failover.

These gates define dependencies, not durations. Individual work packages list each person's conditional contribution; no proposed feature should disappear into an unowned generic backlog. Actual activation may select a subset, with nonselected features remaining documented proposals.
