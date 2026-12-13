# Ferramentas

Conector MCP.AI para a B3 expõe 14 ferramentas (todas somente leitura).

### 1. `b3_list_accounts`
**Input**: `account` (opcional)

Lista as contas da Área do Investidor B3 conectadas a este install — id, label.

### 2. `b3_get_patrimonio`
**Input**: `data` (opcional), `account` (opcional)

Patrimônio total consolidado na B3 (soma de todas as corretoras) numa data.

### 3. `b3_get_carteira`
**Input**: `agrupamento` (opcional), `quantidade` (opcional), `account` (opcional)

Resumo da carteira agrupado por classe de ativo (ações, FIIs, renda fixa, etc.) com valor e percentual de cada grupo.

### 4. `b3_get_posicao`
**Input**: `data` (opcional), `pagina` (opcional), `account` (opcional)

Posição DETALHADA por ativo numa data: ticker (codigoNegociacao), quantidade, preço de fechamento, valor atualizado, ISIN, instituição.

### 5. `b3_list_ativos`
**Input**: `codigoProduto`, `agrupamento` (opcional), `account` (opcional)

Drill-down nos ativos de UM tipo de produto (informe `codigoProduto`), com valor e percentual de cada ativo do grupo.

### 6. `b3_get_evolucao_patrimonial`
**Input**: `data` (opcional), `ap` (opcional), `account` (opcional)

Série histórica de evolução do patrimônio na B3.

### 7. `b3_list_negociacoes`
**Input**: `dataInicio` (opcional), `dataFim` (opcional), `page` (opcional), `account` (opcional)

Negociações (compras/vendas) num intervalo de datas.

### 8. `b3_list_movimentacao`
**Input**: `dataInicio` (opcional), `dataFim` (opcional), `pagina` (opcional), `account` (opcional)

Movimentação de ativos (entradas/saídas: transferências, subscrições, bonificações, etc.) num intervalo.

### 9. `b3_list_proventos_a_receber`
**Input**: `data` (opcional), `pagina` (opcional), `account` (opcional)

Proventos provisionados a receber (dividendos/JCP futuros) numa data de referência.

### 10. `b3_list_proventos_recebidos`
**Input**: `dataInicio` (opcional), `dataFim` (opcional), `page` (opcional), `account` (opcional)

Proventos já recebidos (dividendos/JCP pagos) num intervalo de datas.

### 11. `b3_list_ofertas_publicas`
**Input**: `dataInicio` (opcional), `dataFim` (opcional), `page` (opcional), `account` (opcional)

Ofertas públicas (IPOs/subscrições) do investidor num intervalo.

### 12. `b3_get_perfil`
**Input**: `account` (opcional)

Cadastro/perfil do investidor (identidade da conta B3 conectada).

### 13. `b3_list_instituicoes`
**Input**: `account` (opcional)

Instituições (corretoras) vinculadas ao investidor na B3.

### 14. `b3_get_ultima_atualizacao`
**Input**: `account` (opcional)

Data/hora da última carga de dados da B3 (a base é D-1).

## Prompts de exemplo

```
Quanto eu tenho investido hoje, somando todas as corretoras?
Quais proventos eu vou receber este mês?
Liste minhas negociações de ações nos últimos 30 dias
Como evoluiu o meu patrimônio neste ano?
```
