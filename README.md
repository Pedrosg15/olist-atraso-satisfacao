# O atraso na entrega reduz a satisfação do cliente?

Análise de pedidos do e-commerce brasileiro com SQL, Python, Machine Learning e Power BI, usando a base pública da Olist.

![Painel no Power BI](painel.png)

## Principais resultados

- **Poucos pedidos atrasam, mas a nota cai muito.** Só 6,8% dos pedidos atrasam. A nota média passa de 4,3 (no prazo) para 2,3 (atrasado).
- **Quanto maior o atraso, menor a nota:**

| Situação da entrega | Nota média (1 a 5) |
|---|---|
| No prazo | 4,3 |
| 1 a 3 dias de atraso | 3,3 |
| 4 a 7 dias de atraso | 2,1 |
| 8 dias ou mais | cerca de 1,7 |

- **O que pesa é a promessa.** Com atraso, 62% dos clientes dão nota 1 ou 2. No prazo, são 9%. O valor do pedido e o frete quase não se relacionam com a nota.
- **O atraso não explica tudo.** Um dos três perfis de pedidos encontrados reúne 15% dos pedidos e tem nota média de 1,6. Nesse grupo, 66% receberam no prazo.

## Como foi feito

### Fase 1: modelagem e exploração

1. **Modelagem dimensional:** star schema com três tabelas fato e cinco dimensões.
2. **Banco de dados (PostgreSQL):** criação das tabelas e carga dos dados em SQL, com verificação de integridade.
3. **Análise exploratória (Python e pandas):** média, mediana, outliers, correlações, comparação por estado e evolução mensal.
4. **Indicadores:** KPIs ligados a metas de entrega e satisfação.

![Modelo dimensional](star_schema.png)

### Fase 2: mineração, previsão e painel

1. **Preparação dos dados:** uma linha por pedido, só com pedidos entregues e avaliados. Total: 95.824 pedidos.
2. **Agrupamento (K-Means):** separação dos pedidos em três perfis.
3. **Previsão de nota baixa (Random Forest):** AUC de 0,744. O modelo identifica cerca de metade dos clientes insatisfeitos.
4. **Painel (Power BI):** medidas em DAX, filtros, análise por estado e por perfil, e controle de acesso por estado (RLS).

## Limitações

- Os dados são de 2016 a 2018 e podem não refletir o cenário atual.
- A análise mostra que atraso e nota baixa andam juntos, mas não prova sozinha que um causa o outro.
- O modelo deixa de identificar cerca de metade dos clientes insatisfeitos.

## Arquivos

- `1_modelagem_e_exploracao.ipynb`: modelo dimensional, SQL, análise exploratória e indicadores
- `2_mineracao_e_machine_learning.ipynb`: preparação dos dados, agrupamento e modelo
- `olist_clusters.csv`: resultado do agrupamento
- `painel.png`: imagem do painel do Power BI
- `star_schema.png`: diagrama do modelo dimensional

## Fonte dos dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), disponível no Kaggle.

## Autor

Pedro Siqueira Galvão. Projeto da disciplina de Business Intelligence do CEUB (2026).
