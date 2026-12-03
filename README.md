# Entendendo o Desafio
O objetivo deste desafio é criar um dashboard de vendas, com foco na organização e visualização de dados. O objetivo é transformar dados brutos em informações visuais claras e úteis, permitindo uma análise eficaz do desempenho de vendas e a tomada de decisões baseadas em dados.

# O que fazer?
Criar um dashboard de vendas no Excel.


# Desafio Excel — 001 base_inicial.xlsx

Este repositório contém uma planilha Excel com uma base de assinaturas do **Xbox Game Pass** e um **dashboard** construído a partir de métricas (via Tabelas Dinâmicas e fórmulas).

## O que foi feito
Arquivo `002 DashBoard_xbox_dio.xlsx`

O arquivo foi organizado em 4 abas:

- **`A̳ssets`**: paleta de cores e elementos visuais usados no dashboard.
- **`B̳ases`**: base de dados tratada e estruturada como **Tabela do Excel** (`Tabela1`) para facilitar filtros, Tabelas Dinâmicas e atualizações.
- **`C̳álculos`**: área de apoio com as **perguntas de negócio** e as **Tabelas Dinâmicas/valores** que alimentam o dashboard.
- **`D̳ashboard`**: painel final com os indicadores e gráfico(s).

## Estrutura da base (aba `B̳ases`)

Campos identificados na base:

- **Subscriber ID**: identificador do assinante (usado para contagem).
- **Name**: nome do assinante.
- **Plan**: plano adquirido.
- **Start Date**: data de início.
- **Auto Renewal**: indicação de renovação automática (Yes/No).
- **Subscription Price**: preço da assinatura principal.
- **Subscription Type**: tipo/periodicidade (ex.: Monthly/Quarterly).
- **EA Play Season Pass** / **EA Play Season Pass Price**: add-on EA Play e seu preço.
- **Minecraft Season Pass** / **Minecraft Season Pass Price**: add-on Minecraft e seu preço.
- **Coupon Value**: desconto aplicado.
- **Total Value**: valor total (assinatura + add-ons − descontos), usado como base de faturamento.

## Métricas utilizadas (aba `C̳álculos`)

As métricas foram montadas para responder perguntas de negócio e alimentar o dashboard. As principais agregações observadas no arquivo:

### Pergunta 1 — Faturamento total (planos anuais / assinaturas agregadas)

- **Métrica**: Soma de **`Total Value`**


### Pergunta 2 — Faturamento por Auto Renewal

- **Métrica**: Soma de **`Total Value`** por **`Auto Renewal`** (Yes/No)
- 

### Pergunta 3 — Total de vendas do EA Play

- **Métrica**: Soma de **`EA Play Season Pass`** (e/ou preço relacionado, conforme o modelo) por **`Subscription Type`**

### Pergunta 4 — Total de vendas do Minecraft Season Pass

- **Métrica**: Soma de **`Minecraft Season Pass Price`** por **`Subscription Type`**

### Pergunta 5 — Total de assinaturas por Plano

- **Métrica**: Soma de **`Total Value`** por **`Plan`**

### Pergunta 6 — Total de Cupons de Desconto por assinatura

- **Métrica**: Soma de **`Total Value`** por **`Coupon Value`**

## Como o dashboard foi construído (aba `D̳ashboard`)

O dashboard consolida as métricas acima em visualizações (KPIs e gráfico):

- **KPIs**
-  Cartões/indicadores com totais: Soma do valor da assinatura Minicraft, Soma do valor da assinatura EAPlay, soma de Totas as assinaturas e Soma de Todos os Cupons de Desconto.
- Grafico comparação por **Auto Renewal** (Yes vs No).
- Gráfico comparativo de Valor da assinatura e valor de cupom de desconto.

- **Filtros/segmentações**: existe segmentação associada ao campo **`Subscription Type` , `Plan` e `Star Date` ** , permitindo analisar o painel por periodo e por plao.


## Estrutura
- 001 base_inicial.xlsx - (fornecido sem cálculos/dashboard preenchidos)
- 002_DashBoard_xbox_dio.xlsx - arquivo de entregad do desafio
- 003_Xbox_dashboard -  Print dashboard criado
- README.md

## Como reproduzir
Baixe este repositório
Abra o arquivo 002_DashBoard_xbox_dio.xlsx no Excel.
Se aparecer um aviso de segurança, clique em Habilitar Edição .
Os filtros do dashboard estão na parte superior e são utilizados ​​para explorar os dados.




