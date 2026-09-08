# AWS Engenharia de Analytics

Repositório mestre com os projetos práticos desenvolvidos na trilha de **Engenharia de Analytics** da Alura, utilizando serviços da AWS (Glue, Step Functions, SNS, Athena, S3) para construir uma pipeline de dados completa e automatizada: da ingestão e tratamento (ETL) até a especialização dos dados, orquestração da pipeline e geração de insights de negócio.

O cenário utilizado é o de uma loja fictícia, a **Zoop**, cujos dados de vendas, estoque e redes sociais são processados e analisados ao longo dos dois projetos abaixo.

---

## Arquitetura geral

```text
        Amazon S3 (Bronze)
                │
                ▼
         AWS Glue Crawler
                │
                ▼
        AWS Glue Data Catalog
                │
                ▼
   ETL_AWS_Glue (camada Silver)
                │
                ▼
         Amazon S3 (Silver)
                │
                ▼
   ETL_AWS_Glue (camada Gold - Visual ETL)
                │
                ▼
          Amazon S3 (Gold)
                │
        ┌───────┴───────┐
        ▼               ▼
Analise_Dados_Athena_AWS_Glue
 (notebooks PySpark)   Amazon Athena
        │               │
        ▼               ▼
     Gráficos        Respostas às
                    perguntas de negócio

  Orquestração: AWS Step Functions
  (executa Jobs Silver → Jobs Gold →
   notificação de sucesso/falha via SNS)
```

---

## Estrutura do repositório

```text
AWS-Engenharia-Analytics/
│
├── README.md
├── ETL_AWS_Glue/
│   ├── readme.md
│   ├── ETL-step_functions.png
│   ├── camada_silver/
│   │   ├── etl_estoques.py
│   │   ├── etl_redes_sociais.py
│   │   └── etl_vendas.py
│   └── camada_gold/
│       ├── impacto_avaliacoes_vendas.sql
│       ├── top_10_produtos_menor_estoque.sql
│       └── top_10_produtos_por_regiao.sql
│
└── Analise_Dados_Athena_AWS_Glue/
    ├── README.md
    ├── scripts_AWS_Athena.sql
    ├── zoop_dados_1.ipynb
    └── zoop_dados_2.ipynb
```

---

## Projetos

### 📥 [ETL_AWS_Glue](./ETL_AWS_Glue)

Pipeline de ETL completa e automatizada no **AWS Glue**. Jobs em **PySpark** transformam os dados brutos da camada **Bronze** (vendas, estoque e redes sociais) e os disponibilizam tratados na camada **Silver**. Em seguida, Jobs criados no **AWS Glue Visual ETL** especializam esses dados em tabelas de negócio na camada **Gold** (produtos mais vendidos por região, produtos com menor estoque e impacto das avaliações nas vendas). Toda a execução é orquestrada por uma máquina de estados no **AWS Step Functions**, que trata erros e envia notificações por e-mail via **Amazon SNS**.

### 📊 [Analise_Dados_Athena_AWS_Glue](./Analise_Dados_Athena_AWS_Glue)

Consultas SQL no **Amazon Athena** e notebooks **AWS Glue (PySpark)** que exploram os dados tratados nas camadas Silver e Gold, respondendo perguntas de negócio como produtos mais vendidos por região/canal, necessidade de reposição de estoque e relação entre avaliações e volume de vendas.

---

## Tecnologias utilizadas

- Amazon S3
- AWS Glue Studio (Jobs, Visual ETL e Notebooks)
- AWS Glue Data Catalog
- AWS Glue Crawlers
- AWS Step Functions
- Amazon SNS
- Amazon Athena
- PySpark / Apache Spark
- AWS Glue DynamicFrame
- Python (Pandas, Matplotlib, Seaborn)
- SQL

---

## Fluxo da pipeline

1. Dados brutos armazenados no Amazon S3 (Bronze)
2. Catalogação automática com AWS Glue Crawler
3. Tratamento dos dados pelos ETL Jobs da camada Silver (`ETL_AWS_Glue`)
4. Escrita dos dados tratados na camada Silver
5. Especialização dos dados pelos Jobs Visual ETL da camada Gold
6. Orquestração de toda a execução via AWS Step Functions, com tratamento de erros e notificação por e-mail (Amazon SNS)
7. Análise dos dados via Amazon Athena e notebooks Glue (`Analise_Dados_Athena_AWS_Glue`)
8. Geração de insights para responder perguntas de negócio

---

## Resultado

A pipeline completa e automatizada permite transformar dados brutos de uma loja fictícia em insights acionáveis, respondendo perguntas como:

> **Quais produtos vendem mais em cada região e canal, quais precisam de reposição urgente de estoque, e como as avaliações nas redes sociais se relacionam com o volume de vendas?**

---

## Aprendizados

Este repositório consolida a prática de uma pipeline de dados completa e automatizada na AWS, aplicando conceitos de:

- Engenharia de Analytics ponta a ponta (ETL + especialização + análise)
- Data Lakes e arquitetura em camadas (Bronze, Silver e Gold)
- AWS Glue (Jobs, Visual ETL, Notebooks e Data Catalog)
- Orquestração de pipelines com AWS Step Functions
- Tratamento de erros e notificações com Amazon SNS
- Apache Spark com PySpark
- Consultas SQL com Amazon Athena
- Visualização de dados com Matplotlib e Seaborn
- Governança e organização de dados

---

## Autor

**Vinícius Cunha**

LinkedIn: https://www.linkedin.com/in/viniciuscunhadata

GitHub: https://github.com/vcbonani
