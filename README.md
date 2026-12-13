# Conector MCP.AI para a B3

### Sua carteira da B3 (Área do Investidor) no Claude, ChatGPT e agentes de IA

> ⚠️ A MCP.AI não é afiliada, patrocinada nem endossada pela B3. B3 e Área do Investidor são marcas da B3 S.A. - Brasil, Bolsa, Balcão, citadas apenas para indicar onde estão os seus dados. O conector lê a sua própria conta, com o seu login e o seu consentimento, somente leitura.

Conecte a sua conta da **Área do Investidor da B3** ao Claude, ChatGPT e agentes de IA e pergunte sobre a sua carteira consolidada: posição por ativo, patrimônio e evolução, negociações, proventos (recebidos e a receber) e movimentação, de todas as corretoras num lugar só. Somente leitura, dado D-1.

- 🧾 **Todas as corretoras numa carteira só**: posição por ativo, patrimônio e evolução
- 💸 **Proventos** (dividendos e JCP) recebidos e a receber, com datas e valores
- 📈 **Negociações e movimentação** por período, mais as ofertas públicas de que você participou
- 🔒 **Somente leitura** (dado D-1): a IA não compra, não vende e não move nada
- 🔑 **Conecta com o CPF e a senha da Área do Investidor** (e o código por e-mail, quando a B3 pedir). A plataforma lê os SEUS dados, com o seu consentimento
- 🏦 **Combina com o Banco MCP** (Open Finance): banco e cartões lá, carteira de investimentos aqui
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Conector MCP.AI para a B3` e **URL** `https://api.mcp.ai/p_b3`.

### Cursor

[➕ Instalar Conector MCP.AI para a B3 no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=b3&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9iMyJ9)

### VS Code (Copilot Chat)

[➕ Instalar Conector MCP.AI para a B3 no VS Code](vscode:mcp/install?name=b3&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_b3%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_b3
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto eu tenho investido hoje, somando todas as corretoras?
Quais proventos eu vou receber este mês?
Liste minhas negociações de ações nos últimos 30 dias
Como evoluiu o meu patrimônio neste ano?
```

---

## 14 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: B3 S.A. — Brasil, Bolsa, Balcão, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**A MCP.AI é afiliada à B3?**
A MCP.AI não é afiliada, patrocinada nem endossada pela B3. B3 e Área do Investidor são marcas da B3 S.A. - Brasil, Bolsa, Balcão, citadas apenas para indicar onde estão os seus dados. O conector lê a sua própria conta, com o seu login e o seu consentimento, somente leitura.

**Como funciona?**
Você conecta a sua conta da Área do Investidor com CPF e senha (e o código por e-mail, quando a B3 pedir). A MCP.AI guarda a sessão cifrada e lê a sua carteira consolidada. Somente leitura.

**A IA pode comprar ou vender?**
Não. É 100% leitura do dado D-1 que a B3 publica na Área do Investidor.

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [b3@mcp.ai](mailto:b3@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/b3-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_b3` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
