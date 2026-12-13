# Instalação detalhada

Conector MCP.AI para a B3 é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_b3`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_b3` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_b3` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_b3` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.b3` (ou `servers.b3` no VS Code) do config do cliente e reinicie.
