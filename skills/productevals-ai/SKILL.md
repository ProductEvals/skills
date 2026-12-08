---
name: productevals-ai
description: Instrument an AI application, agent, or MCP server to log real production traces to ProductEvals and verify the first real interaction. Use when setting up ProductEvals trace logging, OpenTelemetry OTLP/HTTP export, or HTTP trace ingestion.
---

# ProductEvals Trace Instrumentation Skill

Instrument the target application to send real AI interactions (chats, agent runs, tool calls, or MCP server calls) to ProductEvals, then verify one real interaction end to end.

## Rules (Always Follow)

1. **Inspect existing code and telemetry first.** Find the real chat route, agent loop, LLM client wrapper, or MCP server entrypoint before proposing changes.
2. **Keep existing telemetry.** If OpenTelemetry is already configured (e.g. Datadog, Sentry, Honeycomb), attach an additional `BatchSpanProcessor` rather than replacing the existing exporter.
3. **Use ONE integration per call path.** Do not wrap the same call with both OpenTelemetry and a manual HTTP POST (this creates duplicate traces).
4. **Never hardcode or commit credentials.** Store `PRODUCTEVALS_INGEST_KEY` and `PRODUCTEVALS_PROJECT_ID` in `.env.local` (or `.env`, ensuring it is gitignored). Ingest keys (`pe_ingest_*`) are write-only for a single project and grant zero dashboard read access.
5. **Confirm once before editing files.** Tell the user the exact file(s) and route (OTLP/HTTP JSON vs HTTP JSON) you plan to use and ask once to confirm (unless they already confirmed in the conversation).
6. **Never declare success from a synthetic `curl` test.** Start the app normally, trigger one real chat, agent action, or MCP tool call through the real entrypoint, and verify it arrived in ProductEvals.

---

## Endpoints & Environment Variables

```bash
# .env.local (do not commit)
PRODUCTEVALS_PROJECT_ID="<project-id>"
PRODUCTEVALS_INGEST_KEY="<pe_ingest_key>"
```

- **OpenTelemetry OTLP/HTTP JSON (JS/TS frameworks)**: `POST https://productevals.ai/api/v1/otel/v1/traces`
- **Direct Trace HTTP JSON (TypeScript, Python, Go, MCP servers, custom)**: `POST https://productevals.ai/api/v1/traces`
- **Auth header**: `Authorization: Bearer $PRODUCTEVALS_INGEST_KEY` (or `x-productevals-key: $PRODUCTEVALS_INGEST_KEY`)

---

## Choosing the Right Route

| Stack | Recommended Route | Why |
| --- | --- | --- |
| **Next.js / Node.js with Vercel AI SDK, Mastra, or JS OpenTelemetry** | **OTLP/HTTP JSON** (`POST /api/v1/otel/v1/traces`) | `@opentelemetry/exporter-trace-otlp-http` sends `application/json`; ProductEvals maps `gen_ai.*`, `ai.*`, and OpenInference spans automatically (including nested tool spans). |
| **TypeScript / Node.js custom route (no OTel)** | **HTTP JSON** (`POST /api/v1/traces`) | Zero dependencies; single non-blocking `fetch`. |
| **Python (OpenAI, Anthropic, Gemini, LangGraph, CrewAI, PydanticAI)** | **HTTP JSON** (`POST /api/v1/traces`) | Important: Python's `opentelemetry-exporter-otlp-proto-http` emits Protobuf (`application/x-protobuf`), whereas `/api/v1/otel/v1/traces` expects OTLP/HTTP JSON (`application/json`). |
| **MCP Server** | **HTTP JSON** (`POST /api/v1/traces`) | Wrap tool handlers cleanly and record `toolCalls`, `latencyMs`, `status`, `sessionId`, and `userId`. |

---

## Implementation Recipes

### 1. Vercel AI SDK / JS OpenTelemetry (OTLP/HTTP JSON)

Install `@opentelemetry/exporter-trace-otlp-http` and `@opentelemetry/sdk-trace-base` if not already installed, and attach a processor to the existing `TracerProvider`:

```ts
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace-base";

export const productEvalsProcessor = new BatchSpanProcessor(
  new OTLPTraceExporter({
    url: "https://productevals.ai/api/v1/otel/v1/traces",
    headers: {
      Authorization: `Bearer ${process.env.PRODUCTEVALS_INGEST_KEY}`,
    },
  })
);
```

Enable telemetry on `generateText` / `streamText`:

```ts
experimental_telemetry: {
  isEnabled: true,
  functionId: "your-agent-name",
  metadata: {
    sessionId,
    userId,
  },
}
```

### 2. Custom TypeScript / Node.js Route (Non-Blocking HTTP JSON)

```ts
export async function logProductEvalsTrace(payload: {
  input: string | Record<string, unknown>;
  output: string | Record<string, unknown>;
  messages?: Array<{ role: "system" | "user" | "assistant" | "tool"; content: string }>;
  toolCalls?: Array<{
    name: string;
    arguments?: Record<string, unknown>;
    result?: unknown;
    error?: string;
    latencyMs?: number;
  }>;
  model?: string;
  latencyMs?: number;
  sessionId?: string;
  userId?: string;
  status?: "ok" | "error";
  errorMessage?: string;
  metadata?: Record<string, unknown>;
}) {
  const apiKey = process.env.PRODUCTEVALS_INGEST_KEY;
  const projectId = process.env.PRODUCTEVALS_PROJECT_ID;
  if (!apiKey || !projectId) return;

  try {
    await fetch("https://productevals.ai/api/v1/traces", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        projectId,
        environment: process.env.NODE_ENV === "production" ? "production" : "development",
        status: "ok",
        ...payload,
      }),
    });
  } catch {
    // Never block or fail user-facing responses on telemetry errors
  }
}
```

### 3. Python (OpenAI, Anthropic, Gemini, LangGraph, CrewAI, Custom)

```python
import os
import threading
import requests

def log_productevals_trace(
    *,
    input_data,
    output_data,
    model: str | None = None,
    latency_ms: float = 0,
    tool_calls: list | None = None,
    messages: list | None = None,
    session_id: str | None = None,
    user_id: str | None = None,
    status: str = "ok",
    error_message: str | None = None,
    metadata: dict | None = None,
) -> None:
    api_key = os.getenv("PRODUCTEVALS_INGEST_KEY")
    project_id = os.getenv("PRODUCTEVALS_PROJECT_ID")
    if not api_key or not project_id:
        return

    payload = {
        "projectId": project_id,
        "environment": os.getenv("APP_ENV", "development"),
        "input": input_data if isinstance(input_data, dict) else {"user_message": str(input_data)},
        "output": output_data if isinstance(output_data, dict) else {"response": str(output_data)},
        "model": model,
        "latencyMs": max(0, int(latency_ms)),
        "toolCalls": tool_calls or [],
        "messages": messages,
        "sessionId": session_id,
        "userId": user_id,
        "status": status,
        "errorMessage": error_message,
        "metadata": metadata or {},
    }

    def _send():
        try:
            requests.post(
                "https://productevals.ai/api/v1/traces",
                headers={"Authorization": f"Bearer {api_key}"},
                json=payload,
                timeout=5,
            )
        except Exception:
            pass

    threading.Thread(target=_send, daemon=True).start()
```

### 4. MCP Server Tool Calls

Wrap tool execution handlers so every tool call logs `input` (arguments), `output` (result), `toolCalls: [{ name, arguments, result, error, latencyMs }]`, `latencyMs`, `status`, `errorMessage`, `sessionId`, and `userId`.

---

## Payload Schema (`POST /api/v1/traces`)

Accepts either a single trace object or `{ "projectId": "...", "traces": [ ... ] }` (up to 100 traces per batch).

- `input`: object or string (strings auto-wrap as `{ text }`)
- `output`: object or string (strings auto-wrap as `{ text }`)
- `messages`: optional `[{ role, content, name?, toolCallId? }]`
- `toolCalls`: optional `[{ name, arguments, result?, error?, latencyMs? }]`
- `spans`: optional `[{ id, parentId?, name, kind, startMs, durationMs, status }]`
- `model`: model ID string
- `latencyMs`: end-to-end duration in ms
- `sessionId`: conversation or session ID (groups turns in the Sessions view)
- `userId`: stable user ID
- `status`: `"ok" | "error"` (plus `errorMessage` on failure)
- `environment`: `"production" | "staging" | "development"`
- `metadata`: arbitrary key/value object (agent name, prompt version, etc.)

---

## Verification & Final Report

1. Restart the application normally so `.env.local` and instrumentation load.
2. Trigger **one real** chat, agent action, or MCP tool call through the actual app.
3. Confirm the trace arrived in ProductEvals:
   - Check for `HTTP 200` / `201` with `X-ProductEvals-Ingested` response header, **or**
   - Call `list_traces(projectId)` if the ProductEvals MCP server is connected, **or**
   - Ask the user to confirm in `https://productevals.ai/traces`.
4. Verify the trace includes accurate `input`, `output`, `userId`, `sessionId`, `status`, and `model` / `toolCalls`.
5. Report back concisely:
   - **Route used** (OTLP/HTTP JSON vs HTTP JSON)
   - **Files changed**
   - **Required environment variables**
   - **Exact real interaction verified**
