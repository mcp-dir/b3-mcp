# Instalação rápida

Conector MCP.AI para a B3 é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_b3`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Conector MCP.AI para a B3` / `https://api.mcp.ai/p_b3`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "b3": { "type": "http", "url": "https://api.mcp.ai/p_b3" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=b3&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9iMyJ9)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "b3": { "url": "https://api.mcp.ai/p_b3" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=b3&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_b3%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "b3": { "type": "http", "url": "https://api.mcp.ai/p_b3" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_b3
```

Dúvidas? [b3@mcp.ai](mailto:b3@mcp.ai)
