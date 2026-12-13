# MCP.AI connector for B3 (unofficial)

### Your B3 (Área do Investidor) portfolio in Claude, ChatGPT and AI agents

> ⚠️ MCP.AI is not affiliated with, sponsored or endorsed by B3. B3 and Área do Investidor are trademarks of B3 S.A. - Brasil, Bolsa, Balcão, mentioned only to indicate where your data lives. The connector reads your own account, with your login and consent, read-only.

Connect your **B3 Área do Investidor** account to Claude, ChatGPT and AI agents and ask about your consolidated Brazilian portfolio: holdings by asset, net worth and its evolution, trades, dividends (received and upcoming) and movements, across all brokers in one place. Read-only, D-1 data.

- 🧾 **Every broker in one portfolio**: holdings by asset, net worth and its evolution
- 💸 **Dividends and interest-on-equity**, received and upcoming, with dates and amounts
- 📈 **Trades and movements** by period, plus the public offerings you took part in
- 🔒 **Read-only** (D-1 data): the AI cannot buy, sell or move anything
- 🔑 **Connects with your Área do Investidor CPF and password** (plus the e-mail code when B3 asks). The platform reads YOUR data, with your consent
- 🏦 **Pairs with the Banco MCP** (Open Finance): banking and cards there, investment portfolio here
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Conector MCP.AI para a B3` and **URL** `https://api.mcp.ai/p_b3`.

### Cursor

[➕ Install Conector MCP.AI para a B3 in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=b3&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9iMyJ9)

### VS Code (Copilot Chat)

[➕ Install Conector MCP.AI para a B3 in VS Code](vscode:mcp/install?name=b3&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_b3%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_b3
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much do I have invested today, across all brokers?
Which dividends will I receive this month?
List my stock trades in the last 30 days
How did my net worth evolve this year?
```

---

## 14 tools available

| Tool | Description |
|---|---|
| `b3_list_accounts` | Lista as contas da Área do Investidor B3 conectadas a este install — id, label. |
| `b3_get_patrimonio` | Patrimônio total consolidado na B3 (soma de todas as corretoras) numa data. |
| `b3_get_carteira` | Resumo da carteira agrupado por classe de ativo (ações, FIIs, renda fixa, etc.) com valor e percentual de cada grupo. |
| `b3_get_posicao` | Posição DETALHADA por ativo numa data: ticker (codigoNegociacao), quantidade, preço de fechamento, valor atualizado, ISIN, instituição. |
| `b3_list_ativos` | Drill-down nos ativos de UM tipo de produto (informe `codigoProduto`), com valor e percentual de cada ativo do grupo. |
| `b3_get_evolucao_patrimonial` | Série histórica de evolução do patrimônio na B3. |
| `b3_list_negociacoes` | Negociações (compras/vendas) num intervalo de datas. |
| `b3_list_movimentacao` | Movimentação de ativos (entradas/saídas: transferências, subscrições, bonificações, etc.) num intervalo. |
| `b3_list_proventos_a_receber` | Proventos provisionados a receber (dividendos/JCP futuros) numa data de referência. |
| `b3_list_proventos_recebidos` | Proventos já recebidos (dividendos/JCP pagos) num intervalo de datas. |
| `b3_list_ofertas_publicas` | Ofertas públicas (IPOs/subscrições) do investidor num intervalo. |
| `b3_get_perfil` | Cadastro/perfil do investidor (identidade da conta B3 conectada). |
| `b3_list_instituicoes` | Instituições (corretoras) vinculadas ao investidor na B3. |
| `b3_get_ultima_atualizacao` | Data/hora da última carga de dados da B3 (a base é D-1). |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Plans start at a free tier. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: B3 S.A. — Brasil, Bolsa, Balcão, the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is MCP.AI affiliated with B3?**
MCP.AI is not affiliated with, sponsored or endorsed by B3. B3 and Área do Investidor are trademarks of B3 S.A. - Brasil, Bolsa, Balcão, mentioned only to indicate where your data lives. The connector reads your own account, with your login and consent, read-only.

**How does it work?**
You connect your Área do Investidor account with your CPF and password (plus the e-mail code when B3 asks). MCP.AI keeps the session encrypted and reads your consolidated portfolio. Read-only.

**Can the AI buy or sell?**
No. It only reads the D-1 data B3 publishes in the Área do Investidor.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [b3@mcp.ai](mailto:b3@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/b3-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_b3` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
