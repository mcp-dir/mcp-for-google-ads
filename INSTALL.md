# Instalação rápida

MCP for Google Ads é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_google_ads_official`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `MCP for Google Ads` / `https://api.mcp.ai/p_google_ads_official`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "google_ads_official": { "type": "http", "url": "https://api.mcp.ai/p_google_ads_official" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=google_ads_official&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9nb29nbGVfYWRzX29mZmljaWFsIn0=)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "google_ads_official": { "url": "https://api.mcp.ai/p_google_ads_official" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=google_ads_official&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_google_ads_official%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "google_ads_official": { "type": "http", "url": "https://api.mcp.ai/p_google_ads_official" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_google_ads_official
```

Dúvidas? [google_ads_official@mcp.ai](mailto:google_ads_official@mcp.ai)
