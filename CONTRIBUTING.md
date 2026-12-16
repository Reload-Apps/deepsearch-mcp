# Contributing

Thanks for helping improve the DeepSearch MCP package.

## What lives here

This repo holds the hosted server's client configs, Cursor and Claude Code
plugins, the MCP Registry manifest (`server.json`), skills, and docs. The
hosted service at `https://deepsearch.app/api/mcp` is proprietary.

## Good first contributions

- A client config that is missing or outdated (Cursor, VS Code, Claude, …)
- A worked example prompt with the tool calls it produced
- Docs fixes: unclear auth, scopes, or error handling (`401` vs `403`)
- Plugin metadata or icon issues

## Before you open a PR

1. Validate the plugin: `claude plugin validate .` (see `SETUP.md`).
2. Keep claims sourced and uncertainty explicit — mirror the README's
   acceptable-use language; never promise a lookup always finds a result.
3. Do not commit API keys, tokens, or personal data about real people.
   Use fictional examples (e.g. a `555` phone number).

## Reporting problems

Open an issue with your client + version, the tool you called, and the
(redacted) error. Never paste a live API key or OAuth token.
