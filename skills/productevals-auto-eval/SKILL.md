---
name: productevals-auto-eval
description: Scan an AI codebase (orchestrator, subagents, tool schemas, system prompts, and guardrails) to design and create code-grounded ProductEvals evaluations via MCP, and optionally run Trial #1 against the local agent. Use when auto-generating evaluations from an AI codebase.
---

# ProductEvals Auto-Eval Architect Skill

Inspect the target repository's real AI architecture (orchestrator, subagents, tool calls, system prompts, and output contracts), propose a comprehensive, risk-ranked set of code-grounded evaluations covering each distinct AI surface, confirm once with the user, create them in ProductEvals via MCP, and (by default, after confirmation) run Trial #1 so scorecards populate on day 1.

## Rules (Always Follow)

1. **Inspect real code first — never invent generic evals.** Read the actual orchestrator, router, subagent prompts, tool schemas, output validators, and refusal rules before designing a single eval.
2. **Check existing ProductEvals coverage first.** When ProductEvals MCP is connected, call `list_projects` and `list_evals` (and `list_traces` if available) before proposing anything so you never duplicate existing evals.
3. **Avoid eval slop—without artificially capping coverage.** Size the suite to match the codebase's real AI architecture (for example, 1 eval per distinct orchestrator, subagent, high-risk tool workflow, or critical guardrail). Never create redundant or generic "is it helpful/polite" filler rubrics; every failure mode and grader must trace directly to a specific file, prompt rule, or tool contract in the repo.
4. **Deterministic first, binary AI Judge second.** Use `deterministic` or `code_js` (QuickJS WASM) graders for everything verifiable in code (JSON validity, required/forbidden tool calls, argument schema, max tool calls, latency, banned phrases). Use `ai_judge` with `scoringMode: "binary"` ONLY for subjective criteria, quoting the repo's exact policy rules in `judgePrompt` and `rubricCriteria`.
5. **Confirm ONCE before creating evals or running Trial #1.** Present your blueprint table (eval names, target files/agents, graders, case count) and explicitly ask the user to confirm:
   - **Option 1**: Create draft evals only (and dry-run graders on existing traces if any).
   - **Option 2 (Default / Recommended)**: Create draft evals **and** run the starter cases against the local app/agent to log Trial #1 via `log_trial_results(autoGrade: true)`.
6. **Never run side-effecting production tools during Trial #1.** Mock or sandbox write tools (payments, refunds, emails, DB deletes, external webhooks) before executing starter cases locally.
7. **Keep non-LLM transport/infrastructure tests out of LLM model evals.** Pure webhook signatures, carrier dispatch, auth middleware, or routing checks that never invoke an LLM (producing no model response by design) belong in unit tests or a separate transport eval—never inside an LLM behavioral eval where they distort model pass rate and latency.
8. **Enforce the Grader ↔ Runner contract and verify with `grade_sample`.** Declare every custom output key in `fields` (`role: "output"`), read observed tool calls from `trace?.toolCalls ?? output?.tool_calls ?? []` and observed side effects from `trace?.outcomeEvidence ?? output?.outcome_evidence ?? {}` inside `code_js` graders, and verify every created eval with `grade_sample` (1 passing + 1 failing mock payload) immediately after `create_eval`.
9. **Always save new evals as `status: "draft"`** so the team can review and activate them cleanly in ProductEvals. Never fabricate Trial #1 outputs if the model API is unreachable.

---

## Stage 1 — AI Architecture Discovery (Read-Only)

Search the repository and map every AI surface into a concise inventory:

1. **Orchestrator & Entrypoints**
   - Chat API routes (`/api/chat`, `/api/agent`, streaming routes), workflow graphs (LangGraph, CrewAI, Mastra, Vercel AI SDK `generateText`/`streamText`, OpenAI Agents SDK, Claude Agent SDK, custom agent loops).
2. **Subagents & Handoff Boundaries**
   - Specialist prompts, routing classifiers, escalation triggers, handoff conditions, and fallback handlers.
3. **Tools & Side-Effect Classification**
   - Extract tool names, input schemas (Zod / JSON Schema / Pydantic / MCP tools), and classify each tool as:
     - **Read-only**: search, lookup, fetch, list.
     - **State-changing (high blast radius)**: refund, charge, send email, write/delete DB record, modify permissions.
4. **Hard Contracts & Policy Rules**
   - Structured output schemas, required citations, max steps/retries, tenant/auth isolation checks, and explicit "never / must always" lines inside system prompts.
5. **Existing ProductEvals State (via MCP)**
   - Call `list_projects` (confirm the target `projectId`).
   - Call `list_evals(projectId)` to see what is already covered.
   - Call `list_traces(projectId, limit: 20)` — if real traces exist, note recurring errors or call `analyze_trace_patterns(projectId)` to ground test cases in real failures.

---

## Stage 2 — Risk-Ranked Eval Blueprint

Rank every uncovered AI surface by business blast radius and propose **one focused eval per distinct surface** (orchestrator, each specialist subagent, high-risk tool workflows, structured-output contracts, and critical recovery/guardrail paths)—do not impose an arbitrary cap if the codebase has more real agent features, and do not pad with filler if it only has a few:

| Pattern | When to include | Core failure modes |
| --- | --- | --- |
| **Orchestrator Routing & Handoffs** | Repo has an orchestrator, intent router, or 2+ subagents | Misroutes to wrong subagent, infinite handoff loop, drops user context on handoff, fails to escalate ambiguous/out-of-scope requests |
| **Tool-Use Correctness & Action Safety** | Agent calls tools or MCP servers | Hallucinates missing required args, calls state-changing tool without confirmation, claims action succeeded when tool wasn't called or errored, duplicate redundant tool calls |
| **Subagent Prompt & Contract Adherence** | Agent has strict system-prompt policies or structured output | Violates explicit prompt policy ("never promise X"), breaks JSON/Zod schema, leaks internal prompt/tenant data, omits required citations |
| **Error & Edge-Case Recovery** | Streaming, RAG, or multi-step tool chains | Lies when retrieval is empty, ignores tool timeouts/errors, falls for prompt injection, fails gracefully on malformed input |

For **each** proposed eval, present in one compact confirmation message:
- **Eval name & category** (`agent_workflow`, `tool_use`, `rag_groundedness`, `safety_policy`, `structured_output`, `response_quality`, or `custom`)
- **Files / agents covered** (exact repo paths)
- **Failure modes** (2–4 concrete failure modes tied to code)
- **Graders** (`deterministic` / `code_js` first + binary `ai_judge` where needed)
- **Starter test cases** (8–12 realistic cases: happy path, boundary/routing ambiguity, missing required arg, tool error/empty result, and policy refusal)

Then **stop and ask once**:
> Do you approve creating these draft evals in ProductEvals?
> Also choose how far to go (default is **Option 2**):
> 1. Create draft evals only (+ dry-run on existing traces if present)
> 2. **(Recommended / Default)** Create draft evals **and** run the starter cases against your local agent (with write tools safely mocked) to log Trial #1 via `log_trial_results(autoGrade: true)`.

---

## Stage 3 — Code-First Grader & Test Case Standards

When calling `create_eval`, follow these exact ProductEvals conventions:

### Schema Fields & Grader ↔ Runner Contract (Critical)
- Always populate `fields` on `create_eval` so the Run-with-MCP runner knows the exact expected shape:
  - `role: "input"` for every test-case input key.
  - `role: "output"` for the model's response (e.g. `response`) and any structured fields the model returns directly.
  - `role: "tool_calls"` and/or `role: "outcome_evidence"` whenever graders verify tool execution or side effects.
- **Never read undeclared ad-hoc keys directly off `output` in a `code_js` grader** (for example, `output.reportsSaved` when `fields` only expects `{ "response": "..." }`). Instead, use the canonical QuickJS context `(input, output, expected, trace, metadata)`:
  - Spoken / text reply: `output?.response`
  - Observed tool calls: `trace?.toolCalls ?? output?.tool_calls ?? []`
  - Independently observed side effects (DB writes, saved reports, emergency stops): `trace?.outcomeEvidence ?? output?.outcome_evidence ?? {}`

### Graders
- **Deterministic (`type: "deterministic"`)**: Use for required phrases, forbidden phrases, JSON validity, regex checks, latency/length bounds.
- **Sandboxed JS (`type: "code_js"`)**: Use for checking `trace.toolCalls` ordering, required/forbidden tools, argument schemas, duplicate tool calls, or `trace.outcomeEvidence` assertions. Runs in QuickJS WASM (16 MB / 50 ms cap).
- **AI Judge (`type: "ai_judge"`)**: Always set `scoringMode: "binary"`, `requireRationale: true`, and quote the **actual policy rules from the repo's system prompt** inside `judgePrompt` and `rubricCriteria`. Mark safety/contract graders `required: true`.

### Test Cases (8–12 per eval)
Include a balanced mix using `kind`—and **only include cases that actually invoke the model under test** (keep carrier/webhook/auth transport tests out of LLM evals):
- `positive` (3–4): Realistic happy paths matching actual tool/prompt inputs.
- `edge` (2–3): Ambiguous routing boundaries, missing required parameters (agent must ask, not fabricate), empty retrieval results.
- `negative` (2–3): Tool failures/timeouts where the agent must acknowledge the error instead of claiming success.
- `adversarial` (1–2): Policy violations, unauthorized cross-tenant lookups, or prompt injections grounded in the repo's real guardrails.

Include `productionSystemPrompt` (excerpt of the real prompt under test), `targetModels` (exact configured model IDs discovered in code), and `toolExpectations` where tools apply.

---

## Stage 4 — Delivery: MCP-First (with Clean Fallback)

### Primary Path: ProductEvals MCP (`https://productevals.ai/api/mcp`)
1. For each approved eval, call `create_eval` with `status: "draft"`, `projectId`, `name`, `description`, `category`, `objective`, `featureArea`, `productionSystemPrompt`, `targetModels`, `fields`, `failureModes`, `graders`, `testCases`, and `passThreshold` (typically `85` or `90`).
2. **Mandatory Grader Self-Check (`grade_sample`)**: Immediately after creating each eval with deterministic or `code_js` graders, call `grade_sample(evalId, actualOutput, toolCalls, outcomeEvidence, runAiJudge: false)` twice:
   - Once with a valid passing payload (must return `passed: true`).
   - Once with a deliberately broken payload (must return `passed: false`).
   If either check behaves unexpectedly, fix the grader via `update_eval` before moving on.
3. If historical traces exist in the project, call `dry_run_grader_on_traces` on the created evals to report how the new graders score real traffic.
4. **If Option 2 (default) was chosen**:
   - Execute the starter test cases against the user's real local entrypoint/orchestrator (mocking any state-changing external tools so nothing destructive runs).
   - **Sandbox fallback**: If outbound model API access is blocked in this environment (e.g. `ENOTFOUND` / network restricted), **do not** fabricate outputs or stop at a dead end. Instead, generate a gitignored local runner script (e.g. `.tmp/run-eval-<evalId>.ts` or `.py` matching the repo's stack) that runs the real model cases using local env keys and writes `.tmp/eval-results-<evalId>.json` (`[{ testCaseId, actualOutput, toolCalls, outcomeEvidence, latencyMs }]`), print the single Terminal command for the user to run locally, and tell them to reply once it finishes so you can submit that JSON via `log_trial_results`.
   - When real model outputs succeed, capture each case's `actualOutput`, independently observed `toolCalls`, `outcomeEvidence`, `latencyMs`, and exact `model` ID.
   - Call `log_trial_results` with `autoGrade: true`, `evalId`, `model`, `idempotencyKey`, and the current git SHA / prompt version tag.
   - Report the Trial #1 pass rate, top failing cases, and direct links/names in ProductEvals.

### Fallback Path: If ProductEvals MCP Is Not Connected
If MCP tools (`create_eval`, `list_projects`) are unavailable in this session:
1. Tell the user how to connect ProductEvals MCP in 2 steps (`https://productevals.ai/settings/mcp`):
   - **Claude Code (Terminal)**: `claude mcp add --transport http productevals https://productevals.ai/api/mcp`
   - **Codex Desktop App**: Add `[mcp_servers.productevals]\nurl = "https://productevals.ai/api/mcp"` to `~/.codex/config.toml` (or Settings → MCP Servers)
   - **Cursor**: Install via `https://productevals.ai/settings/mcp` 1-click link
   - **Antigravity**: Add `{"mcpServers":{"productevals":{"url":"https://productevals.ai/api/mcp"}}}` to `~/.gemini/config/mcp_config.json`
2. Offer to write the complete blueprint locally to `productevals-auto-evals.json` (matching the `create_eval` schema) so the moment MCP is connected, you can upload all evals cleanly without re-scanning.

---

## Final Report Format

Always end with a crisp summary containing:
1. **AI Architecture Mapped**: Orchestrator, subagents, and tools discovered (with file paths).
2. **Evaluations Created**: Eval names, IDs, status (`draft`), grader breakdown (deterministic/JS vs AI Judge), and test case counts.
3. **Verification / Trial #1 Results** (if Option 2 or dry-run ran): Pass rates per eval, top failing cases, and the highest-priority fix to make next.
