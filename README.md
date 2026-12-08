# ProductEvals Agent Skills

Official Agent Skills for integrating [ProductEvals](https://productevals.ai) trace logging and AI evaluation workflows with coding agents (Claude Code, Cursor, Codex, Antigravity, and any Agent Skills-compatible client).

## Install

```bash
npx skills add ProductEvals/skills --skill productevals-ai
```

## Included Skills

- **`productevals-ai`** ([`skills/productevals-ai/SKILL.md`](./skills/productevals-ai/SKILL.md)) — Inspects existing telemetry, chooses OpenTelemetry OTLP/HTTP JSON (JS/TS) or non-blocking HTTP JSON (TypeScript, Python, MCP servers), configures environment variables safely, and verifies the first real interaction in ProductEvals.

## Links

- Website & Dashboard: [https://productevals.ai](https://productevals.ai)
- Hosted MCP Server: `https://productevals.ai/api/mcp`
- Documentation Index: [https://productevals.ai/llms.txt](https://productevals.ai/llms.txt)
