# Mohamed Nabil — Individual Work Package

**Role:** Local AI Runtime, Model Engineering and Evaluation Engineer  
**Reviewers:** Mayar for API/tool facts; Yara for operational semantics; Yousef Hesham for runtime/security; Emad for support health  
**Department specification:** [Read first](../../02_TEAM_SPECIFICATIONS/AI/SPECIFICATION.md)

## 1. Mission

Own the Friend AI solution: install/configure Ollama locally on the factory server, evaluate/select/version the local model, implement the model adapter and prompt/tool/fallback policy, and prove grounded Egyptian Arabic answers using authorized system facts.

> **Engineering notice:** follow the [charter](../../01_SHARED/ENGINEERING_CHARTER.md), [architecture](../../01_SHARED/ARCHITECTURE_AND_DATA_STRUCTURES.md), [contracts](../../01_SHARED/API_AND_EVENT_CONTRACTS.md) and [data model](../../01_SHARED/DATA_MODEL_AND_INTEGRITY.md). No invented policy/capability/test results. Paths below are planned implementation paths. Sprints have dependencies and acceptance gates, not deadlines.

## 2. Planned owned paths

- `src/backend/FriendPeanut.Infrastructure/Ai/Ollama/ model adapter (no direct EF/database access)`
- `contracts/ai/ model-port, tool schemas, answer/source-card fixtures and typed failures`
- `ai/prompts/, ai/evaluation/, ai/model-manifests/`
- `deploy/windows/ai/ runtime/model installation/startup instructions and validated artifacts`
- `tests/backend/Ai.ModelContractTests/ and actual-model regression fixtures with Mayar`
- `docs/ai/ measured quality/resource/startup/recovery evidence`

## 3. Required implementation output

1. Trusted server-local runtime/model installation; model digest/version/license-context manifest and offline setup method.
2. Measured Arabic/tool-calling candidate evaluation on actual server; no unverified model/latency promises.
3. Bounded IModelGateway adapter, cancellation/timeout/error/health contract with Mayar.
4. Read-only tool protocol, deterministic grounding/fallback templates and prompt-injection boundaries.
5. Numeric/source fidelity evaluation across all fourteen tools, units/currencies/seasons/pending/denied data.
6. Runtime startup/resource/upgrade/failure handover and TechnicalSupport observed health with Yousef/Emad.

## 4. Sprint work and dependencies

| Sprint | Your concrete delivery | Integration/exit evidence |
| --- | --- | --- |
| S0 | AI runtime/model architecture, Arabic/tool-calling evaluation plan and read-tool/model-port contract with Mayar | Contribute your evidence to S0 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S1 | isolated local runtime installation rehearsal and model adapter contract fixtures; no production credentials in code | Contribute your evidence to S1 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S2 | server-local Ollama installation/configuration, initial selected-model smoke test and bounded model gateway with Mayar | Contribute your evidence to S2 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S3 | evaluate stock tool payload/source fidelity with Yara/Mayar; prove inference cannot alter posting | Contribute your evidence to S3 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S4 | evaluate production/waste/loss vocabulary and source references on approved test tool results | Contribute your evidence to S4 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S5 | evaluate agricultural/contractor/rate-pending questions without fabricated numbers | Contribute your evidence to S5 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S6 | evaluate finance/currency/partner-denial cases; support exact tool-backed answers only | Contribute your evidence to S6 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S7 | evaluate invoice/return/overdue questions and permission boundaries with Mayar | Contribute your evidence to S7 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S8 | complete fourteen-tool calling/grounding/fallback protocol, Arabic regression suite and measured resource budget | Contribute your evidence to S8 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S9 | runtime startup/model manifest/health/upgrade recovery and TechnicalSupport integration with Yousef/Emad | Contribute your evidence to S9 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |
| S10 | AI operational handover, grounded-response UAT and actual-model failure/recovery evidence | Contribute your evidence to S10 gate; see [sprint plan](../../06_PLANNING/SPRINT_PLAN.md). |

Start only when the shared inputs stated in the sprint plan are available. Independent tasks may proceed in parallel. A missing business/site decision blocks only the affected behavior; do not replace it with a default.

## 5. Owned requirement checklist

For Network/Security this list identifies mandatory operational/security responsibility across the application integration owners. For AI it identifies Mohamed's solution ownership; Mayar retains the Backend API/data-tool responsibility. Frontend/Backend lists are the respective implementation assignments.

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

- Mayar owns authenticated API/conversations/read tools/authorization. Agree adapter/input/result/error/card contracts; never query production DB directly.
- Yara supplies scoped stock/production/agriculture source semantics and test facts.
- Shahanda implements AI conversation/card/fallback UX and Ayman the shared transport; both call Backend only.
- Yousef hardens loopback/service identity/network/download/resource/startup behavior; demonstrate operation after reboot without interactive login.
- Emad exposes runtime/model manifest/latency/queue/errors in support with no conversation text; provide safe typed probes.

## 7. Verification and limits

**Your meaningful verification:** AI-01–AI-04 jointly with Mayar; T-21/T-22; actual selected model regressions, tool injection, denied scope, numeric fidelity, unavailable model, foreground/resume and core API resource isolation.

**Boundary:** Do not train on or hardcode current company balances, invent numeric answers, execute writes/network support commands, expose Ollama to user devices, fetch arbitrary model/URL input or enable cloud fallback without a recorded data-flow decision. No automatic claimed correctness from fluent text.

Use [acceptance matrix](../../06_PLANNING/ACCEPTANCE_AND_DELIVERY.md) and record commands actually run, dataset/device/versions, outcomes and limitations. Source references are evidence, not authorization for unattended deployment.

## 8. Conditional proposed-addition assignments

These are activated only if selected in [proposed additions](../../06_PLANNING/PROPOSED_ADDITIONS.md). They do not silently expand your baseline.

| Addition | Your conditional responsibility |
| --- | --- |
| ADD-09 — Reorder recommendations and procurement requests | AI: Mohamed optional explanation; no invented facts |
| ADD-10 — Production/material planning board | AI: Mohamed optional suggestions only |
| ADD-15 — Warm standby and rehearsed site failover | AI: Mohamed model-availability plan |
| ADD-16 — Read-only anomaly signals and explanations | Feature lead: Mohamed Nabil; AI: Mohamed rules/evaluation/explanation |
| ADD-17 — Approved-procedure document assistant | Feature lead: Mohamed Nabil; AI: Mohamed retrieval/citations/evaluation |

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
