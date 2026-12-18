# Engineering Charter and Agent Execution Rules

**Engineering leadership overlay (edition 2.0):** Ayman Mossad is CTO and Flutter Team Lead; Mayar is Backend Team Lead. Existing implementation ownership, Emad migration coordination, domain owners and the independent cross-review ring remain in force. A lead/CTO title never substitutes for a second person reviewing that author's code.

## 1. Engineering notice

> **MANDATORY ENGINEERING NOTICE**  
> Implement the documented Friend Peanut use case through its complete architecture, data model, authorization, failure handling and acceptance evidence. A visually complete screen, generated endpoint or successful mock response is not a completed feature. Never fabricate financial policies, network capabilities, API contracts, test results or production readiness. Unresolved decisions must be explicit and localized to affected behavior.

This notice applies to human and AI-assisted work. The package borrows JobDrop's specification discipline, while all domain behavior belongs to Friend Peanut.

## 2. Source precedence

1. The owner's explicit current instructions and subsequent recorded decisions.
2. This edition's cross-cutting contracts, scope registry and decision register.
3. Latest Friend Peanut HTML/full-details as visual and observed behavior evidence.
4. Available earlier Friend Peanut specifications, where compatible.
5. JobDrop and the earlier engineering standard for applicable engineering practices only.

The HTML and its machine-extracted details are related evidence, not two independent approvals. Policy described as proposed remains pending. The nineteen source decision files referenced by the details were not independently available in the reviewed local package. Do not invent their contents or describe them as reviewed.

## 3. Clean Architecture

- `FriendPeanut.Domain`: entities, aggregate invariants, value objects, domain events, pure calculations; no external NuGet packages, EF, HTTP, UI or provider dependencies.
- `FriendPeanut.Application`: use cases, validators, DTOs and I/O ports. Depends on Domain. Use feature-specific handlers with explicit orchestration; framework choice for dispatch does not change boundaries.
- `FriendPeanut.Infrastructure`: EF configurations/migrations, identity, storage, telemetry, VPN/broker adapters, workers and provider implementations. Implements Application ports.
- `FriendPeanut.Api`: thin transport layer, authentication middleware, endpoint authorization, Problem Details, OpenAPI and composition root. Delegates to Application; no financial or stock logic in endpoints.
- Flutter separates presentation, application/domain and data adapters by feature. No HTTP or database calls inside Widgets; no production rules enforced only by BLoC.

Domain services express actual rules, such as production reconciliation. Do not introduce an interface for every class, a generic repository hiding transactional SQL, or a new service boundary without a demonstrated need.

## 4. Data and concurrency discipline

- One authoritative database; all clients use API. Never share PostgreSQL data files or `.mdb` files with clients.
- EF Fluent API and reviewed migrations own schema; no `EnsureCreated`, startup DDL or accidental production sample seeds.
- Decimal quantities/prices/money; explicit dimensional units. No binary floating-point financial calculations.
- Append-only stock/journal/audit history protected by constraints, triggers/privileges and correction workflows. Historical master data is deactivated, not deleted.
- Read queries use `AsNoTracking`, projections, bounded deterministic pagination and scope filters. Tracking is valid for command aggregates.
- Propagate `CancellationToken` to request I/O. Durable jobs have their own cancellation/lifecycle rather than inheriting an expired request token.
- No `async void`, `.Result`, `.Wait()`, mutable global state or swallowed exceptions. No unbounded loading, N+1 queries or network calls inside an open stock transaction.
- Posting uses one transaction, ordered balance locks, idempotency, document-version checks, immutable snapshots, audit and outbox. Retry transient serialization/deadlock failures only within a bounded, idempotent operation.

## 5. Security and support boundaries

Every resource ID requires an authorization decision at the server. Account, action, warehouse/factory/finance scope, current session and approved device are separate checks. Empty scope grants no resources. TechnicalSupport grants operational control; business permissions require an explicit separate grant.

Never log passwords, OTPs, JWTs, refresh tokens, enrollment secrets, certificate private keys, connection strings, complete invoice bodies or AI conversations by default. Client application logs and authoritative business audit are separate stores and evidence classes.

The API and Flutter app never run as unrestricted Windows administrators. OS changes use the Operations Broker contract. No remote shell, raw SQL console, user-supplied PowerShell, arbitrary URL fetch or arbitrary file-path browser is part of the support workspace.

## 6. AI-assisted implementation protocol

Before writing code:

1. Read this charter, your personal work package, the relevant department specification and shared contracts.
2. Select a requirement ID, its inputs/outputs, dependencies and acceptance scenario.
3. Inspect the existing code and dependency lockfiles. Do not assume a package or API exists.
4. Identify whether the affected behavior is planned, decision-dependent or explicitly excluded.
5. Record a short implementation note with actual paths and the smallest coherent change.

During implementation:

- Implement only the selected requirement and necessary dependencies. Do not copy JobDrop entities or revive removed Friend Peanut features.
- A test double must be clearly confined to tests/development. Production adapters must fail truthfully when unavailable.
- Do not generate a new endpoint, DTO field, enum, role, table, financial strategy or package without updating its authoritative contract and obtaining the named peer review. Routine design choices within an existing contract proceed normally.
- Do not replace missing policy with zero, a hard-coded exchange rate or a plausible-looking number. Return a typed pending-policy result for the affected action.
- Never mark a test passed unless it ran successfully; distinguish not run, blocked, failed and passed.
- Read diffs and remove unrelated changes, generated debris, secrets and duplicate models before review.

Completion evidence must state requirement IDs, behavior delivered, files, contract/migration changes, commands actually run, results, limitations and reviewer. Passing all executed tests is not 100 percent coverage or proof of every scenario.

## 7. Review and collaboration

Use small PRs by requirement and module. The author does not approve their own work. Backend primary review: Emad reviews Yara; Yara reviews Mayar; Mayar reviews Emad. Yousef additionally reviews identity, broker, remote access, log privacy, network and deployment changes. Ayman and Shahanda cross-review Flutter; backend owner reviews each integration contract.

Mohamed Nabil owns AI runtime/model/protocol/evaluation and reviews that integration with Mayar; Yara validates operational source facts, and Yousef reviews runtime isolation. No separate model installation is assigned to Flutter or duplicated by Backend owners.

Migration coordination belongs to Emad, but each domain owner authors and tests their own mappings. Serialize migrations touching shared tables. No team member edits another owner's contract silently. Record incompatibilities in the decision register and maintain old-client compatibility where specified.

## 8. Required delivery evidence

Each feature carries business tests where relevant, invalid/missing/boundary inputs, resource access denial, concurrency/idempotency for mutations, and failure/recovery checks. Use real PostgreSQL integration tests for locks and transactions. Do not substitute EF InMemory for transaction evidence.

CI must include architecture checks, build/analyzers, targeted unit/integration suites, API contract diff, migration validation, Flutter analyze/tests, dependency/secret checks and release packaging verification appropriate to the change. Tests should verify meaningful behavior rather than mirror trivial implementation details.

No unattended production schema migration, remote network mutation or destructive data import occurs merely because a development agent generated it. Implementation produces reviewed artifacts and runbooks; actual deployment follows the release procedure and owner-authorized operational scope.
