# Shared API, Events and Operations Contracts

**Contract coordinator:** Emad. **Domain authors:** Yara and Mayar. **Consumers:** Ayman Mossad and Shahanda Ashraf. **Operational review:** Yousef Hesham. **AI runtime/protocol co-owner:** Mohamed Nabil.

## 1. Protocol conventions

- Internal HTTPS REST base `/api/v1`; authenticated SignalR hub `/hubs/v1/changes`. No client access to PostgreSQL.
- JSON camelCase; UUID identifiers as strings. `version` is an incrementing PostgreSQL `bigint`, serialized as a decimal string. Do not copy SQL Server `rowversion`.
- Decimal quantities, prices, rates and amounts are JSON strings. Example: `"quantity":"0.750"`, `"unitCode":"L"`. Flutter never converts financial strings through `double` for authoritative calculations.
- Instants are UTC ISO-8601 with `Z`; business dates are `YYYY-MM-DD` plus explicit accounting period/season where relevant. Server supplies time; client timestamps are diagnostic evidence only.
- New resources: 201 + Location. Successful synchronous commands: 200/204. Durable jobs: 202 with `jobId` and status URL. Never return 200 `success:true` before a queued job actually finishes.
- Default pageSize 25, maximum 100. Keyset cursor for ledgers, logs and audit. Stable sort with ID tie-break. Filter/sort fields use allowlists. Exports reuse the same normalized filter and scope evaluation.
- Every business mutation requires `Idempotency-Key` (opaque bounded UUID/string) and current `If-Match` for an existing aggregate. Same actor/operation/key + same payload returns its prior committed outcome. Same key + changed payload returns 409 `IDEMPOTENCY_CONFLICT`.
- Authentication uses challenge/session anti-replay mechanisms; do not persist credentials or auth responses in a generic idempotency store. Telemetry ingestion deduplicates stream sequences. Read-only AI prompts do not create financial idempotency records.
- Missing required precondition: 428. Stale `If-Match`: 412. Insufficient quantity/invalid transition: 409. Invalid input: 400 with field errors. No session: 401. Insufficient permission/scope: 403, or 404 under a consistent non-disclosure policy.

## 2. Standard error

```json
{
  "type": "urn:friend-peanut:problem:insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "The requested input exceeds available quantity.",
  "instance": "/api/v1/production-orders/77777777-7777-4777-8777-777777777777/complete",
  "code": "INSUFFICIENT_STOCK",
  "messageAr": "الرصيد المتاح لا يكفي للعملية المطلوبة",
  "traceId": "example-trace-id",
  "errors": { "inputs[0].quantity": ["Quantity exceeds availability"] }
}
```

Use current Problem Details semantics (RFC 9457, successor to RFC 7807); preserve the structure expected by the reference standard. Never expose stack traces, SQL or secrets. Flutter maps `code` and field keys, not English text parsing.

## 3. Authentication, enrollment and bootstrap

| Method and path | Purpose / permission |
| --- | --- |
| POST `/auth/login` | credentials + enrolled device proof; creates challenge or session, with rate limits/lockout |
| POST `/auth/mfa/verify` | challengeId + OTP; rejects reused/expired challenge and OTP replay |
| POST `/auth/refresh` | rotating opaque refresh token + device proof; one session family, reuse revokes family |
| POST `/auth/logout`, `/auth/logout-all` | revoke current/all authorized sessions; close affected hubs |
| POST `/auth/password-reset-requests` | generic response; verified recovery/admin reset workflow, no demo bypass |
| POST `/auth/password-resets` | single-use proof + new password; revoke affected sessions |
| GET `/me/bootstrap` | user, permissions/scopes, session/device, serverTimeUtc, season/periods, server/API/client compatibility, capabilities |
| GET/PATCH `/me/preferences` | language, theme, display preferences; never security authority |
| POST `/device-enrollments` | short-lived enrollment request; no business access before approval |
| POST `/support/devices/{id}/approve`, `/revoke` | `support.devices.manage`; separate VPN/provider enrollment as applicable |

MFA setup/recovery endpoints use a dedicated challenge and return enrollment material only to the authenticated subject in a protected response. A privileged-support session requires recent step-up MFA for sensitive operations. Exact token/session timeouts are configuration reviewed in S0; they are operational policies, not sprint deadlines.

Bootstrap example:

```json
{
  "user": {"id":"11111111-1111-4111-8111-111111111111", "displayName":"Example", "accessProfiles":["TechnicalSupport"]},
  "permissions":["support.devices.view","support.logs.read"],
  "scopes":{"warehouseIds":[],"factoryIds":[],"financeAccountIds":[]},
  "session":{"id":"22222222-2222-4222-8222-222222222222","remote":true,"mfaSatisfied":true},
  "device":{"id":"33333333-3333-4333-8333-333333333333","status":"Approved"},
  "serverTimeUtc":"2026-12-15T10:00:00Z",
  "capabilities":{"stockTransfers":"Superseded","networkBroker":"Available"},
  "compatibility":{"apiMajor":1,"minimumClientVersion":"1.0.0"}
}
```

## 4. Business route catalog

Rows define route families; OpenAPI must enumerate concrete operations and DTOs before its sprint integration. Never infer unrestricted generic CRUD from a route family.

| Family | Required reads and commands | Owner |
| --- | --- | --- |
| `/catalog/items`, `/units`, `/warehouses`, `/factories`, `/run-definitions` | scoped lists/detail; create/deactivate where allowed; aliases; item-warehouse assignments; versioned run definitions | Yara |
| `/parties`, `/cost-centers`, `/currencies`, `/exchange-rates` | parties and snapshots; allowed currencies; effective FX versions; approvals where required | Mayar |
| `/stock-documents` | create draft, patch draft, submit, approve, reject, cancel, post; lifecycle guards | Yara |
| `/stock-documents/{id}/confirmation` | proposed actual lines + discrepancy reason; staged actual confirmation, not silent invoice edits | Yara |
| `/stock-documents/{id}/reversals` | reason + original version; reverse owning workflow with finance participant | Yara |
| `/stock/balances`, `/stock/movements`, `/stock/reconciliations` | scoped quantity reads; authorized reconciliation job and discrepancy result | Yara |
| `/stock-counts` | physical counts and variance approval only if proposed addition ADD-02 is activated | Yara |
| `/production-orders` | create/edit running, completion preview, complete, cancel before posting, workflow reversal | Yara |
| `/seasons`, `/bayfts`, `/agricultural-entries` | season/work-unit records, eight stage types; amendment/correction with linked stock effect | Yara |
| `/contractors`, `/labor-advances`, `/labor-closures` | equipment/labor records, daily quantities, rates and settlement commands | Yara; Mayar finance participant |
| `/vehicles`, `/trips` | transport records, cost and due projections; linked payout | Yara; Mayar finance participant |
| `/sales`, `/purchases`, `/trade-returns` | create/edit draft, submit/approve/reject/cancel, actual-quantity review, linked stock/financial status | Mayar; Yara posting port |
| `/trade-documents/{id}/settlements` | allocate approved receipt/payment; validate remaining amount/currency | Mayar |
| `/finance/accounts`, `/finance/opening-batches` | scoped cash/bank setup, reviewed opening import/approval/posting | Mayar |
| `/finance/receipts`, `/payments`, `/cash-transfers`, `/expenses` | create, submit, approve, post, correct; exact transition endpoint per resource | Mayar |
| `/journals`, `/journals/{id}/reversals` | draft balanced journal, approve/post and reverse with source link | Mayar |
| `/assets`, `/loans`, `/deposits`, `/partners` | opening/current views and explicitly approved operations; no assumed amortization/profit engine | Mayar |
| `/reports/{reportCode}`, `/dashboard` | scoped projections with normalized dates/season and source drill-down | Mayar |
| `/exports` | create read-authorized job, inspect status, authorized download; CSV/XLSX/PDF formats by report | Mayar |
| `/notifications` | scoped unread/list/read-state; server-derived triggers and threshold versions | Emad; domain owners supply facts |
| `/friend-ai/conversations`, `/messages` | user-owned conversation reads/commands; read-only tool execution under current scope | Mayar |
| `/admin/users`, `/roles`, `/grants`, `/settings` | explicit manage permissions, last-owner protection, versioned policy changes | Emad |
| `/audit-events` | authoritative paginated business/security audit, separately authorized export | Emad |

Permission names follow `resource.action`: `stock.view`, `stock.create`, `stock.confirm`, `stock.approve`, `stock.post`, `stock.reverse`, `production.complete`, `agriculture.manage`, `trade.approve`, `finance.post`, `partners.view`, `reports.export`, `ai.use`. Every permission has required resource-scope dimensions in OpenAPI/security tests. A broad legacy `approve` flag does not grant all commands.

## 5. Confirmation contract and atomic finance integration

```json
{
  "actualLines":[{"lineId":"88888888-8888-4888-8888-888888888888","quantity":"0.750","unitCode":"L"}],
  "discrepancyReason":"Example reason when actual differs",
  "linkedTradeVersion":"7"
}
```

Response distinguishes requested, approved and actual values; `reviewRequired` and capability policy state are explicit. If discrepancy policy is unresolved, persist a non-posting review record or reject posting with `POLICY_PENDING`; do not silently change approved invoice lines. Whether stock may post before financial discrepancy approval is a business decision (D-03); the implemented contract must represent it accurately. Until resolved, the cross-domain finalization command is blocked for mismatches only; exact matches can follow approved rules.

## 6. Support and network route catalog

| Method and path | Inputs / result | Permission |
| --- | --- | --- |
| GET `/support/overview` | server/services/VPN/backup/log-ingestion status; no secrets | `support.overview.read` |
| GET `/support/devices`, `/{id}` | identity, assigned person, app/OS/agent version, last seen and diagnostics | `support.devices.view` |
| GET `/support/logs` | device, session, level, traceId, component, time, cursor | `support.logs.read` |
| POST `/telemetry/batches` | bounded authenticated device stream batch; ACK sequence | enrolled device + own identity |
| POST `/devices/heartbeats` | app/agent health and version, observedAt; server receivedAt recorded | enrolled device |
| GET `/support/network/targets`, `/{id}/capabilities` | supported read/write settings and provider limitations | `support.network.read` |
| POST `/support/network/change-previews` | typed desired config + expected observed version | `support.network.plan` |
| POST `/support/operations` | operationType, targetId, validated planId, reason | operation-specific permission + step-up |
| GET `/support/operations/{id}` | durable state, redacted steps, rollback result | authorized target scope |
| POST `/support/operations/{id}/confirm` | confirmation nonce + observed-path proof | `support.network.apply` + job subject |
| POST `/support/operations/{id}/cancel` | only pre-apply states, or explicit rollback command | permission for original operation |
| GET `/support/vpn/devices`, `/policy` | provider observed state/version, desired grants | `support.vpn.read` |
| POST `/support/diagnostic-bundles` | scoped target/filter selection; redacted export job | `support.diagnostics.export` |
| GET `/support/backups`, `/restore-drills` | status, size, failure, measured recovery results | `support.backup.read` |
| POST `/support/updates/plans` | signed release manifest + compatibility preview | `support.updates.plan` |
| GET `/health/live`, `/health/ready` | minimal probes, detailed internals restricted | deployment policy |

Backup/restore, service restart, VPN apply and release apply are typed operation variants. Restores use an isolated target by default; a live replacement is a release/maintenance workflow with explicit plan and affected-user visibility. No endpoint accepts arbitrary commands or paths.

## 7. Operations Broker request/result

Request fields: `jobId`, `operationType`, `targetAssetId`, `actorId`, `sessionId`, `permissionSnapshotVersion`, `configurationVersion`, `planHash`, `parameters` (typed per operation), `expiresAtUtc`, `nonce`, `signature`. The broker verifies channel identity, signer, schema, allowlist, expiry, target, nonce and local policy. It does not trust an arbitrary role string supplied in parameters.

Result fields: `jobId`, `state`, `stepCode`, `observedConfigVersion`, `rollbackArmed`, `confirmationRequired`, `errorCode`, `traceId`, `startedAtUtc`, `completedAtUtc`. Secrets are referenced by protected handles, never returned. Unknown schema/operation/provider capability is rejected.

## 8. SignalR event contract

```json
{
  "eventId":"44444444-4444-4444-8444-444444444444",
  "type":"StockBalanceChanged",
  "schemaVersion":1,
  "resourceType":"Warehouse",
  "resourceId":"55555555-5555-4555-8555-555555555555",
  "resourceVersion":"42",
  "occurredAtUtc":"2026-12-15T10:00:00Z",
  "traceId":"example-trace-id",
  "payload":{"refreshRequired":true}
}
```

Events include `DocumentStatusChanged`, `StockBalanceChanged`, `ProductionOrderChanged`, `TradeDocumentChanged`, `FinanceBalanceChanged`, `NotificationCreated`, `PermissionsChanged`, `DeviceHealthChanged`, `OperationsJobChanged`, `ExportJobChanged` and `TelemetryHealthChanged`. Send minimal refresh hints, not complete company datasets. Server-owned group membership is based on current session/action/resource scope. Clients cannot join arbitrary warehouse/support groups.

Hub authorization caches can become stale. Check current session/authorization versions when routing sensitive events and invoking commands; disconnect/rejoin affected connections on revoke/grant changes. Expiring bearer tokens close/re-authenticate connections as configured. Reconnect triggers `/me/bootstrap` and authorized page refresh, not faith in a local event cursor.

## 9. OpenAPI and contract delivery

Each sprint freezes the endpoints needed by its vertical slice before UI integration. Check in generated OpenAPI, examples and event schemas. Flutter DTO generation is optional; generated types must not replace domain models. Backend integration and consumer tests validate example payloads, string decimals, error codes, versions and permissions. No endpoint is marked implemented in this planning package.
