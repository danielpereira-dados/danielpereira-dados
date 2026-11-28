# Daniel da Silva Pereira

**Analista de Dados | Analytics Engineer** · Dados para Finanças e Auditoria · Goiânia, Brasil

Comecei na auditoria, conferindo perdas operacionais. Hoje construo pipelines, portais web de BI e automações que levam os dados da operação até a decisão financeira, com um filtro de auditor: se o número não fecha com o financeiro, ele não está pronto.

[LinkedIn](https://www.linkedin.com/in/daniel-da-silva-pereira-17224219a/)

## Stack

`SQL` · `Python` · `Google BigQuery` · `Prefect` · `SQL Server` · `Power BI` · `TypeScript` · `React` · `Fastify` · `Git`

## O que construí no trabalho

Os sistemas abaixo rodam em produção numa rede de postos de combustíveis. O código pertence à empresa e fica em repositórios privados; o gráfico de contribuições deste perfil mostra a atividade nesses repositórios, sem expor código nem dados.

| Projeto | O que resolve |
| --- | --- |
| Automação Fiscal | Confere as NF-e de entrada: lançamento no ERP × XML do fornecedor × tributação por UF e NCM, com 43 regras de alerta e o impacto em R$ |
| Diferença de Caixa | Faltas e sobras de caixa por unidade e operador, com acesso restrito por unidade |
| Conciliação PIX | Cada PIX recebido no banco conferido contra o PDV e o ERP |
| Custo de Frete | Frete de combustível por filial (R$/L), preço NF-e + frete e piso mínimo da ANTT |
| Auditoria de Margens | Cupons de venda × transações de cartão, por cliente e carteira |
| Compras e Estoque | Necessidade de compra × estoque disponível, giro e transferência entre filiais |
| Compensação PA × NF | Notas canceladas com título ou pagamento antecipado ativo, e rebate por nota |
| Consulta de Preço | O cliente lê o código de barras com o celular e vê o preço da unidade |
| Painel de Fechamento | Fechamento financeiro do mês em tempo real, inclusive nas TVs da equipe |
| Pipelines de dados | Cargas em Python orquestradas no Prefect para a plataforma no BigQuery, com validação contra a origem |

Arquitetura comum dos portais: API em Fastify + front em React, login unificado, deploy em contêiner, dados do data warehouse.

## Projetos públicos

Código escrito do zero para este portfólio, com dados públicos ou fictícios.

| Repositório | Assunto | Dados |
| --- | --- | --- |
| [anp-precos-combustiveis](https://github.com/danielpereira-dados/anp-precos-combustiveis) | Pipeline e painel dos preços de combustíveis no Brasil | Abertos, da ANP |

## Formação

- Tecnologia da Informação (UNIALFA) e Administração (Faculdade Padrão)
- Data Science Academy: Machine Learning, Estatística, Séries Temporais com Spark e Databricks, Cloud, Power BI, Python
- Alura: Formação SQL Server 2022
