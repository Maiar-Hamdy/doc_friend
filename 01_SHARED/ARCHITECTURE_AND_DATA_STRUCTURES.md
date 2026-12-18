# Architecture, Algorithms and Data Structures

## 1. System topology

```mermaid
flowchart LR
  PC[Installed Flutter Windows clients] -->|LAN HTTPS| EDGE[IIS TLS boundary]
  MOB[Approved Flutter mobile or Windows client] --> VPN[Private VPN]
  VPN --> EDGE
  EDGE --> API[.NET API / Windows Service]
  API --> PG[(PostgreSQL / localhost)]
  API --> WORK[Outbox and bounded workers]
  WORK --> HUB[Authorized SignalR events]
  HUB --> PC
  HUB --> MOB
  API --> AI[Ollama / loopback]
  API -->|Authenticated local IPC| BROKER[Windows Operations Broker]
  BROKER --> OS[Allowlisted Windows / VPN / network adapters]
  ENDPOINT[Managed Windows endpoint agent] -->|Authenticated outbound channel| API
  ENDPOINT --> LOCAL[Allowlisted local diagnostics and network adapter]
```

IIS terminates TLS and forwards to a loopback-only Kestrel service. Forwarded headers are accepted only from the configured local proxy. WebSockets are enabled for SignalR. The API, operations broker and managed-endpoint service use separate service identities and privileges. No public application/DB/RDP/Ollama forwarding.

Endpoint service installation is required for OS-level management of Windows clients; the Flutter process alone provides app settings and app diagnostics. Mobile clients provide app diagnostics/settings; platform restrictions prevent promising complete mobile OS network control.

## 2. Proposed repository structure

Paths below are planned, not existing implementation claims.

```text
friend-peanut/
  docs/                           # this specification package and accepted decisions
  contracts/
    openapi/                      # exported from API; versioned contract snapshot
    events/                       # SignalR event JSON schemas and examples
    operations/                   # typed broker request/result schemas
  src/
    backend/
      FriendPeanut.sln
      FriendPeanut.Domain/
        Common/ ValueObjects/ Identity/ Catalog/ Inventory/
        Manufacturing/ Agriculture/ Finance/ Trade/ Operations/
      FriendPeanut.Application/
        Common/Authorization/ Common/Validation/ Common/Transactions/
        Ports/Persistence/ Ports/Identity/ Ports/Operations/ Ports/Telemetry/
        Features/Auth/ Features/Catalog/ Features/Stock/ Features/Production/
        Features/Agriculture/ Features/Finance/ Features/Trade/
        Features/Reports/ Features/Support/ Features/FriendAi/
      FriendPeanut.Infrastructure/
        Persistence/Configurations/ Persistence/Migrations/ Persistence/Seed/
        Identity/ Outbox/ Realtime/ Telemetry/ Operations/ Reports/ Ai/
      FriendPeanut.Api/
        Endpoints/ Middleware/ Hubs/ Configuration/ Program.cs
    operations/
      FriendPeanut.OperationsBroker/     # server-local privileged service
      FriendPeanut.EndpointAgent/        # managed Windows endpoints only
      SharedProtocol/                   # transport DTOs, no business entities
    flutter/
      lib/
        app/                            # DI, routing, bootstrap, session shell
        core/network/ core/security/ core/realtime/ core/telemetry/
        core/design_system/ core/formatting/ core/platform/
        features/
          auth/ home/ catalog/ warehouses/ manufacturing/ agriculture/
          trade/ finance/ reports/ friend_ai/ settings/ technical_support/
            presentation/{pages,widgets,bloc}/
            domain/{entities,repositories,use_cases}/
            data/{dto,mappers,data_sources,repositories}/
      test/ integration_test/ windows/ android/ ios/
  tests/backend/
    Domain.UnitTests/ Application.UnitTests/ PostgreSql.IntegrationTests/
    Api.ContractTests/ SecurityTests/ Operations.IntegrationTests/
  deploy/windows/                  # installers, service definitions, offline prerequisites
  tools/migration/                 # read-only extraction + staging/import tooling
```

## 3. Dependency and ownership rules

Domain <- Application <- Infrastructure; API is the composition root and references Application and Infrastructure. Domain does not know DTOs or frameworks. Use explicit Application ports such as `IStockPostingService`, `IFinancialPostingParticipant`, `IResourceAuthorization`, `IOperationsGateway`, `IClientTelemetrySink`, `IReportQuery` and `IAiReadTools`.

Yara owns stock posting and production invariants. Mayar supplies approved accounting participants called within the same local DB transaction. Emad owns transaction/idempotency infrastructure, identity and operational orchestration. Mohamed Nabil owns the `IModelGateway` runtime adapter and model evaluation; Mayar owns AI API/read-tool orchestration. Do not nest independent commits when a trade confirmation changes both stock and finance. A single operation context shares the DB transaction; post-commit providers go through outbox.

## 4. Aggregate and value-object design

| Type | Responsibility | Required invariants |
| --- | --- | --- |
| `Quantity` | decimal value + dimensional unit | positive input where required; no implicit mass/count/volume conversion |
| `Money` | decimal amount + ISO currency | currency equality for arithmetic unless approved conversion supplied |
| `ExchangeRateSnapshot` | currency pair, rate, effective date, source/version | positive; immutable per document; never default missing FX to 1 |
| `ResourceScope` | explicit allowed warehouse/factory/finance IDs | empty means none; all-resources is an explicit grant |
| `Document` | canonical ID, numbering, lifecycle and version | only defined transitions; posted payload immutable |
| `StockPostingBatch` | full input and output movements | issue availability checked before receipts; one commit |
| `ProductionOrder` | run definition version, actual inputs/outputs, difference | run belongs to factory; permitted item paths; outputs cannot exceed inputs |
| `TradeDocument` | party snapshot, lines, terms, confirmation link | preserve ordered/approved/actual values; no silent rewriting of approval |
| `Journal` | balanced approved entry | each line one debit or credit; currency/base values coherent |
| `OperationsJob` | immutable typed request + observed progress | exact target, policy, actor, expiry, nonce; no arbitrary executable payload |

## 5. Data structures and complexity

| Workload | Structure | Why / limits |
| --- | --- | --- |
| Aggregate movements by stock key | dictionary keyed by `(warehouseId,itemId,lotId)` | O(n) aggregation; retain separate issue totals and receipt totals, not net-only validation |
| Prevent deadlocks | sorted unique stock keys | O(k log k); every stock writer locks in identical order |
| Catalog and permission membership | bounded maps/sets by ID | O(1) expected lookup; never cache an entire unbounded company ledger on clients |
| State transitions | explicit transition table / typed methods | deterministic, unit-testable; workflow-specific substate separated from document lifecycle |
| Reversal dependency check | indexed adjacency query with visited set | detect referenced downstream movements and cycles; do not recursively delete history |
| Outbox and export queues | persistent rows + indexed due time + leases | bounded batches; `SKIP LOCKED`; recover expired leases; not memory-only queues |
| Log/ledger navigation | keyset cursor over `(occurredAt,id)` or ingest sequence | stable bounded reads, no growing offset scan for large ledgers |
| Device registry | indexed device/certificate/session tables | fast revocation and heartbeat lookup; device label is not authentication |
| Client telemetry backlog | bounded encrypted spool + sequence/ACK | deduplicate `(deviceId,streamId,sequence)`; quota/retention and overflow marker |
| UI lists | immutable page models + selected-ID set | paginate/filter at server; avoid rebuilding/loading all historic rows |
| Event deduplication | bounded event-ID set plus per-resource revision | duplicates harmless; full authorized resync when gap is detected |

Do not use a global event cursor alone as proof that every scope received every event: resource permissions filter delivery. Use an authorized resync response and per-resource versions. Scope changes invalidate affected caches.

## 6. Stock posting algorithm

1. Validate syntax, active account/session/device, action and every involved resource scope.
2. Resolve document version, approved policy versions, units and immutable item/party snapshots.
3. Begin DB transaction. Reserve operation idempotency record under unique actor/operation/key; reject a payload mismatch.
4. Guard document state/version. Create absent balance keys safely (`INSERT ... ON CONFLICT DO NOTHING`) before locking them in canonical order.
5. Sum required **issues** per stock key; validate against opening available stock before considering output receipts. Handle reservations only if the explicit timing policy enables them.
6. Append signed ledger entries and update derived balances. Apply any approved journal/settlement participant in this same transaction.
7. Persist document/confirmation state, authoritative audit and durable outbox events; store the successful idempotent outcome.
8. Commit. Publish asynchronously. A provider outage never changes the already committed financial outcome or fabricates success before commit.

Rollback everything on validation, journal, DB or persistence failure. Never repair by restoring only the visible status. A bounded retry creates no extra posting batch or document number. The unique posting link is the final defense against double posting even after idempotency retention expires.

## 7. Reconciliation and reversal

Balance = sum of committed signed ledger entries, including opening and reversal entries. Rebuild verifies cached balances and produces a discrepancy report before an authorized repair. Repairs do not rewrite the ledger. Reversal creates a new posted document linked uniquely to the original; original content remains posted and immutable, with effective reversal state derived from links.

Validate downstream usage and resulting stock availability. For a manufacturing issue/receipt pair, reverse the owning aggregate, not an auto-generated child document independently. Finance reversal belongs to the same coherent correction workflow. Partial reversal is disabled unless a defined business policy explicitly introduces it.

## 8. Offline, caching and event semantics

An installed app works over LAN without public internet; central writes require the server. Display last successful sync and stale indicators. Do not queue financial approvals or stock postings as if already successful. A retry preserves the same idempotency key and payload. Returning from mobile background always refreshes active data.

The outbox provides durable at-least-once publication, not exactly-once delivery or a guarantee of phone background execution. SignalR is a notification transport; API reads re-check permissions. Core writes survive SignalR/Ollama/VPN-provider failures.

## 9. Operational safety architecture

Network changes use a persisted finite-state machine: `Draft -> Validated -> Queued -> Applying -> AwaitingConfirmation -> Confirmed`, with `Failed`, `Expired`, `RolledBack` and `RecoveryRequired`. The broker snapshots configuration and arms its own durable rollback before applying. It must recover after API crash or reboot without depending on the broken connection.

An authenticated user sees desired and observed configuration separately. Confirmation is accepted only after a fresh reachability probe from an authorized app over the expected new path, tied to job ID and nonce. Local recovery remains necessary when a physical cable, gateway or server is down.
