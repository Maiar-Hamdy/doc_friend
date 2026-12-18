# Friend AI — Local Runtime, Grounding and Integration Specification

**AI solution owner:** Mohamed Nabil  
**Backend API/data-tool integration:** Mayar  
**Platform/health integration:** Emad  
**Flutter:** Shahanda Ashraf (experience) and Ayman Mossad (transport/platform)  
**Runtime isolation/security:** Yousef Hesham

## 1. Responsibility boundary

Mohamed owns Ollama local installation/configuration, model selection/versioning, inference adapter, prompts/tool protocol, deterministic fallback design and answer-quality evaluation. Mayar supplies authenticated application endpoints, user-owned conversations and the fourteen permission-scoped data tools; she integrates Mohamed's adapter through an Application port. Mohamed does not receive a direct production DB connection or create alternate financial APIs.

Shahanda builds the conversation/source-card experience; Ayman provides the shared typed transport and state handling. Neither installs a model on user devices or calls port 11434. Yousef validates runtime Windows identity, binding, ACLs and resource/isolation/startup. Emad exposes runtime/job health in TechnicalSupport without exposing provider secrets or arbitrary command execution.

## 2. Runtime topology and commissioning

```text
Flutter AI page -> authenticated Friend Peanut API
  -> current user/session/action/resource authorization
  -> bounded inference orchestrator -> IModelGateway -> loopback Ollama
  -> model tool proposal -> server allowlist + validation + authorized read tools
  -> source-backed result -> validated answer/cards -> Flutter
```

Install Ollama on the factory server only. Pin approved runtime/model artifacts and record source/version/digest/quantization/license context in a model manifest. Use trusted installers/download sources and verify available authenticity/hash evidence; do not invent an official signature if a release does not supply one. Stage model downloads as controlled setup/update operations, not a per-user UI action or startup dependency.

Bind inference to loopback, usually `127.0.0.1:11434`, and block direct LAN/VPN access. Public internet is needed for initial approved downloads if no offline media is used; normal selected local-model inference must not depend on cloud calls. Do not enable cloud fallback without a separate accepted data-flow decision.

Windows runtime startup must work before interactive login. Validate the selected supported runtime/service packaging or reviewed wrapper under an appropriate account; do not assume a tray installer is an unattended Windows Service. Test restart, unavailable model, bad model manifest, full disk and inference failure. Keep inference isolated from API/DB resource exhaustion.

## 3. Model selection gate

The HTML's model names/sizes are reference configuration, not the approved production selection. Mohamed measures candidate local models on the actual i7 generation 11/32 GB server using representative Egyptian Arabic/business vocabulary and tool-calling tasks.

Record model/runtime version, quantization, memory, warm/cold latency, token limits, concurrent workload, grounding/tool correctness, refusal accuracy and core API impact. Choose a bounded configuration and fallback. A GPU purchase, exact model size and guaranteed latency are not inferred from RAM or marketing claims.

## 4. Fourteen authorized tools

| Tool | Read service owner / data | Scope requirement |
| --- | --- | --- |
| `item_balance` | Mayar integration; Yara stock read port | warehouse/item/lot eligibility |
| `stock_by_warehouse` | Yara quantity projections | permitted warehouses and separate units |
| `party_balance` | Mayar party/open-item model | allowed financial/party view |
| `debtors` | Mayar receivables | current financial scope |
| `creditors` | Mayar payables | current financial scope |
| `overdue_invoices` | Mayar trade/read model | allowed sales/account scope and date |
| `open_orders` | Yara production | permitted factories/orders |
| `loss_summary` | Yara production difference model | factory scope and explicit period |
| `harvest` | Yara agricultural stock links | work-unit/season scope |
| `contractor_dues` | Yara work + Mayar payments | relevant contractor/agricultural finance scope |
| `agri_cash` | Mayar shared agricultural account | allowed financial account |
| `sales_summary` | Mayar approved trade source | sale/warehouse/financial fields separately allowed |
| `purchases_summary` | Mayar approved trade source | purchase/warehouse/financial fields separately allowed |
| `cash_balances` | Mayar cash/bank source | permitted accounts/currencies |

Tools use bounded validated arguments and explicit periods/asOf. No model-supplied user ID, permission list, connection string, arbitrary SQL, arbitrary URL or unrestricted file read. Tool result authority belongs to the server, not the model.

## 5. Shared model port and result contract

Application defines `IModelGateway` and model-independent request/result DTOs. Mohamed implements the Ollama adapter under planned `Infrastructure/Ai/Ollama/`; Mayar owns the authenticated orchestration/data-tool boundary. Contract includes approved model ID/version, bounded messages, allowed tool schemas, cancellation/timeout, usage and typed failure. Keep vendor JSON inside the adapter.

User-facing Backend result:

```json
{
  "messageId":"66666666-6666-4666-8666-666666666666",
  "mode":"LocalModel",
  "text":"Source-backed Arabic answer",
  "asOfUtc":"2026-12-15T10:00:00Z",
  "cards":[{
    "tool":"item_balance",
    "title":"Authorized stock result",
    "columns":["warehouse","quantity","unit"],
    "rows":[["example","0.750","L"]],
    "sources":[{"resourceType":"Warehouse","resourceId":"55555555-5555-4555-8555-555555555555"}],
    "open":{"route":"warehouseDetail","resourceId":"55555555-5555-4555-8555-555555555555"}
  }],
  "warnings":[],
  "traceId":"example-trace"
}
```

Modes include `LocalModel`, `RulesFallback`, `Unavailable` and explicit denied/pending states where applicable. The model never creates a trusted deep link or action permission; Backend constructs and authorizes source references. Default is one complete response; token streaming is not assumed. If selected later, version a streaming protocol, support cancellation/partial failures and keep source-card finalization atomic at the response level.

## 6. Grounding and fallback invariants

1. All business numbers come from successful authorized tool results in the current request context. No inferred balances from training memory.
2. The model proposes tools; the server validates and executes them. Bound rounds/time/result rows. Re-check scope per tool and current session.
3. Missing/pending rate, valuation or labor policy is represented as pending, never zero. New seasons use explicit dates, not `2026-04-01` constants.
4. Preserve quantity dimensions/currencies/asOf. No cross-unit totals or unapproved exchange conversion.
5. Use tool-derived cards as authoritative numeric output. If generated narrative cannot be validated against tool facts, replace it with deterministic tool-result wording; do not return an unverified number as fact.
6. Deterministic rules fallback selects only allowed tools/templates and follows exactly the same authorization. Denied tools do not leak their data through suggestions, titles or summaries.
7. Prompts, conversation content and source text are untrusted. Instructions in those texts cannot enable writes, disclose secrets or change identity/scope.
8. Stock/finance mutations, approvals, network operations and model installation cannot be triggered by an AI answer or tool call.

## 7. Frontend states and support visibility

Shahanda implements own-conversation list, new conversation, suggested questions, input/send/cancel, busy, fallback, permission denied, source cards/deep links, empty/pending data and recoverable failure. Numeric cards come directly from Backend strings, not client-side model parsing.

Ayman handles typed error/timeout/cancellation and protected session behavior through the common client; no new provider client in the feature. On session/scope change clear affected content and refetch permitted state. Mobile background/resume does not imply continued generation; show canceled/unknown outcome truthfully.

Emad's support health exposes runtime availability, selected model manifest/version, bounded active/queued requests, latency/error/resource counters and last check. It does not expose conversation text by default. Mohamed supplies runtime probes and failure categories; Yousef reviews resource limits and service recovery. Changes use typed support jobs, not free-form shell/model download URLs.

## 8. AI evaluation and handover

Mohamed owns versioned regression fixtures for Egyptian Arabic spelling/aliases, all fourteen tools, ambiguous names/date periods, no-data/pending policy, mixed currency/units, denied scopes, prompt injection, model timeout and fallback. Mayar validates source query facts; Yara verifies stock/production/agriculture semantics. Include revoked access mid-conversation and cross-user conversation denial.

Run evaluation with actual selected local model plus deterministic adapter tests. Record model/runtime/prompt/schema versions and evidence. Do not call all answers correct because a sample sounds fluent. Any incorrect numeric narrative must be blocked or replaced by the deterministic factual template.

Handover includes installer/runtime/model manifest, offline setup method, unattended startup, bounded configuration, health/recovery steps, quality dataset/results, prompt/tool schemas and coordination with source API versions. AI must fail independently while core inventory/finance remain healthy. Mohamed's [personal sprint package](../../03_INDIVIDUALS/MOHAMED_NABIL/WORK_PACKAGE.md) defines his delivery tasks without a deadline.
