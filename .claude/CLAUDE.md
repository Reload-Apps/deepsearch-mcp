# AGENTS.md

Instructions for AI coding agents working in `Reload-Apps/deepsearch-mcp`.

## What this repository owns

This repository publishes the official DeepSearch MCP configuration, Agent Plugin manifests (`plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `plugins/claude/.claude-plugin/plugin.json`), MCP Registry metadata (`server.json`), and installable agent skills (`skills/`).

DeepSearch's hosted remote MCP server runs at `https://deepsearch.app/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration or `Authorization: Bearer dsk_...`). A separate read-only documentation MCP server runs at `https://deepsearch.app/api/docs/mcp` with no credentials required.

## Rules when editing this repository

- Keep every `plugin.json` manifest valid JSON conforming to `"$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json"`.
- Keep MCP endpoint URLs aligned with `https://deepsearch.app/api/mcp` and live discovery documents:
  - OpenAPI 3.1: `https://deepsearch.app/openapi.json`
  - MCP server card: `https://deepsearch.app/.well-known/mcp/server-card.json`
  - Agent skills index: `https://deepsearch.app/.well-known/agent-skills/index.json`
  - Auth guide: `https://deepsearch.app/auth.md`
  - Onboarding skill: `https://deepsearch.app/SKILL.md`
  - MPP pay-per-call & prepaid agent wallets: `https://deepsearch.app/api/v1/mpp/*`
- Do not fabricate tool names, scopes, or pricing. Discover live tool schemas via `tools/list` on `https://deepsearch.app/api/mcp`.
- Never embed secrets, API keys, or OAuth tokens in committed files.
- Preserve responsible-use boundaries in every skill and description: public sources only; never for stalking, harassment, doxxing, or FCRA-regulated decisions (employment, credit, housing, or insurance).

## Verification

- Validate every JSON manifest (`node -e 'for (const f of ["plugin.json", ".claude-plugin/plugin.json", ".cursor-plugin/plugin.json", "plugins/claude/.claude-plugin/plugin.json", "mcp.json", ".mcp.json", "server.json"]) JSON.parse(require("fs").readFileSync(f, "utf8"))'`).
- Confirm every referenced local asset (`assets/logo.png`, `plugins/claude/.claude-plugin/icon.png`) and `skills/*/SKILL.md` file exists.
