# Olist — Dashboard de Análise de Vendas e Logística

Projeto de análise de dados desenvolvido com **Power BI**, utilizando dados públicos do e-commerce brasileiro Olist. O objetivo é transformar dados de vendas, pedidos, avaliações e entregas em informações visuais que permitam compreender o desempenho comercial e logístico da operação.

## Visão geral

O dashboard foi desenvolvido para analisar indicadores relacionados a:

- Desempenho de vendas e faturamento;
- Quantidade de pedidos;
- Ticket médio;
- Avaliação dos clientes;
- Desempenho de vendas por categoria de produto;
- Distribuição geográfica das vendas;
- Evolução mensal da receita;
- Desempenho logístico e atrasos nas entregas;
- Relação entre prazo de entrega e satisfação dos clientes.

## Tecnologias utilizadas

- **Power BI:** desenvolvimento e visualização dos dashboards.
- **Power Query:** importação, limpeza e transformação dos dados.
- **DAX (Data Analysis Expressions):** criação de medidas e indicadores.
- **Modelagem de dados:** organização das tabelas e criação de relacionamentos.

## Estrutura do dashboard

O projeto está dividido em duas páginas principais.

### 1. Análise de Vendas

Esta página apresenta uma visão geral do desempenho comercial da operação, com indicadores e gráficos para acompanhar:

- Receita total;
- Crescimento da receita;
- Quantidade de pedidos;
- Ticket médio;
- Nota média das avaliações;
- Receita por categoria de produto;
- Receita por estado;
- Evolução mensal do faturamento.

### 2. Análise de Logística

Esta página tem como foco o desempenho das entregas e sua relação com a experiência dos clientes.

São analisados:

- Percentual de pedidos entregues com atraso;
- Tempo médio de entrega;
- Percentual de atrasos por estado;
- Comparação entre as avaliações de pedidos entregues no prazo e pedidos atrasados.

## Tratamento e preparação dos dados

Antes da construção dos dashboards, os dados passaram por etapas de preparação no Power Query, incluindo:

- Importação das bases de dados;
- Ajuste dos nomes e cabeçalhos das colunas;
- Correção dos tipos de dados;
- Tratamento de valores numéricos e datas;
- Organização das tabelas;
- Integração dos dados de produtos com a tradução das categorias;
- Preparação das tabelas para a modelagem.

## Modelagem de dados

Foi construída uma estrutura de relacionamentos entre as tabelas para permitir a análise integrada das informações.

Entre as principais tabelas utilizadas estão:

- `Pedidos`
- `Itens`
- `Clientes`
- `Produtos`
- `Avaliacoes`
- `Calendario`

A modelagem permite cruzar informações comerciais, cadastrais, temporais e logísticas.

## Principais indicadores

O dashboard apresenta indicadores como receita, quantidade de pedidos, ticket médio, avaliação média, percentual de atrasos e tempo médio de entrega.

Os valores apresentados dependem dos filtros e do período selecionado no relatório.

## Visualizações

As capturas de tela das páginas do dashboard estão disponíveis na pasta `imagens/`.

**Análise de Vendas**

<img width="1919" height="1144" alt="dashboard-logistica png" src="https://github.com/user-attachments/assets/fd46516f-a805-4cd5-8826-9905090025f0" />


**Análise de Logística**

<img width="1919" height="1199" alt="dashboard-vendas png" src="https://github.com/user-attachments/assets/7a0eaca5-ed37-4e13-899d-048527a8f2b9" />


## Fonte dos dados

Os dados utilizados são provenientes do conjunto público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado na plataforma Kaggle.

Fonte: [Olist Brazilian E-Commerce Dataset — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Como visualizar o projeto

1. Faça o download do arquivo `.pbix` disponível na pasta `dashboard/`.
2. Abra o arquivo utilizando o Microsoft Power BI Desktop.
3. Caso necessário, ajuste os caminhos das fontes de dados.
4. Atualize os dados, se as bases originais estiverem disponíveis.
5. Navegue pelas páginas do relatório para explorar os indicadores.

O relatório em PDF também está disponível na pasta `relatorio/`.

## Objetivo do projeto

Este projeto foi desenvolvido com o objetivo de praticar e demonstrar conhecimentos em análise de dados, transformação de informações, modelagem de dados e construção de dashboards interativos.

Além de apresentar indicadores, o trabalho busca transformar dados brutos em informações úteis para apoiar a análise do desempenho comercial e logístico de um negócio.

---

**Desenvolvido como projeto de portfólio na área de Análise de Dados e Business Intelligence.**
