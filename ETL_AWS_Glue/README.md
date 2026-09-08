# Implementando um pipeline ETL com AWS Glue

Repositório contendo os scripts desenvolvidos no **AWS Glue Studio** para implementação de uma pipeline ETL completa em um projeto de **Engenharia de Analytics** utilizando serviços da AWS.

Os scripts foram desenvolvidos durante os cursos "Engenharia de Analytics: Implementando um pipeline ETL com AWS Glue" e "Engenharia de Analytics: Construindo uma pipeline automatizada", da Alura.

Os jobs da camada **Silver** foram desenvolvidos em **PySpark** e executados no **AWS Glue**, realizando a transformação de dados armazenados na camada **Bronze** do Amazon S3. Já os jobs da camada **Gold** foram criados no **AWS Glue Visual ETL**, especializando os dados da Silver em tabelas prontas para consumo analítico. Toda a pipeline é orquestrada por uma máquina de estados do **AWS Step Functions**, que executa os Jobs Glue em sequência, trata erros e envia notificações por e-mail via **Amazon SNS**.

---

## Arquitetura da solução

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
     AWS Glue ETL Jobs (Camada Silver)
                  │
                  ▼
         Amazon S3 (Silver)
                  │
                  ▼
   AWS Glue Visual ETL Jobs (Camada Gold)
                  │
                  ▼
          Amazon S3 (Gold)
                  │
                  ▼
            Amazon Athena

     Orquestração: AWS Step Functions
     (executa Jobs Silver → Jobs Gold →
      notificação de sucesso/falha via SNS)
```

---

## Estrutura do repositório

```text
AWS-ETL-Jobs/
│
├── readme.md
├── ETL-step_functions.png
│
├── camada_silver/
│   ├── etl_estoques.py
│   ├── etl_redes_sociais.py
│   └── etl_vendas.py
│
└── camada_gold/
    ├── impacto_avaliacoes_vendas.sql
    ├── top_10_produtos_menor_estoque.sql
    └── top_10_produtos_por_regiao.sql
```

---

## Tecnologias utilizadas

- Amazon S3
- AWS Glue Studio
- AWS Glue ETL Jobs (Script Editor e Visual ETL)
- AWS Glue Data Catalog
- AWS Glue Crawlers
- AWS Step Functions
- Amazon SNS
- Amazon Athena
- PySpark
- AWS Glue DynamicFrame
- Apache Spark
- SQL

---

# Camada Silver

## etl_redes_sociais.py

Realiza o processamento da base de redes sociais.

### Principais transformações

- Leitura dos dados a partir do Glue Data Catalog
- Conversão de DynamicFrame para Spark DataFrame
- Extração da nota da avaliação presente no texto dos comentários
- Remoção da expressão "Nota X" do comentário
- Conversão para DynamicFrame
- Padronização dos nomes e tipos das colunas
- Escrita da tabela tratada na camada Silver em formato Parquet

---

## etl_estoques.py

Responsável pelo tratamento da base de estoques.

### Principais transformações

- Padronização dos nomes dos produtos
- Conversão da coluna de datas para o tipo Date
- Mapeamento dos tipos das colunas
- Escrita da camada Silver
- Atualização automática do Glue Data Catalog

---

## etl_vendas.py

Job responsável pelo tratamento da base de vendas.

### Principais transformações

- Criação de uma coluna única de data a partir de dia, mês e ano
- Conversão dos estados brasileiros para suas respectivas siglas utilizando UDF
- Preenchimento automático de categorias ausentes utilizando um dicionário de produtos
- Conversão entre DataFrame e DynamicFrame
- Padronização dos nomes das colunas
- Escrita da camada Silver em formato Parquet

---

# Camada Gold

Jobs criados no **AWS Glue Visual ETL**, responsáveis por especializar os dados da camada Silver em tabelas de negócio prontas para consumo analítico no Amazon Athena.

## top_10_produtos_por_regiao.sql

Cruza as tabelas de vendas e estoque para identificar os 10 produtos mais vendidos em cada região.

### Principais consultas

- Agrupamento das vendas por produto e região
- Ordenação e ranqueamento dos produtos por volume de vendas
- Seleção dos 10 produtos mais vendidos por região

---

## top_10_produtos_menor_estoque.sql

Identifica os 10 produtos com menor quantidade disponível em estoque.

### Principais consultas

- Leitura da tabela de estoque tratada na camada Silver
- Ordenação dos produtos por quantidade em estoque
- Seleção dos 10 produtos com menor estoque

---

## impacto_avaliacoes_vendas.sql

Relaciona as avaliações recebidas nas redes sociais com o desempenho de vendas dos produtos.

### Principais consultas

- Cruzamento das tabelas de vendas e de avaliações de redes sociais
- Cálculo da nota média de avaliação por produto
- Análise do impacto da nota média sobre o volume de vendas

---

# Orquestração da pipeline com Step Functions

A imagem `ETL-step_functions.png` documenta a máquina de estados criada no **AWS Step Functions** para orquestrar toda a pipeline, do tratamento da camada Silver até a especialização na camada Gold.

### Fluxo da máquina de estados

1. **Start**
2. `AWS Glue: StartJobRun` — Camada Silver - Tratar Vendas
3. `AWS Glue: StartJobRun` — Camada Silver - Tratar Estoque
4. `AWS Glue: StartJobRun` — Camada Silver - Tratar Redes Sociais
5. `AWS Glue: StartJobRun` — Camada Gold - Top 10 Produtos Mais Vendidos
6. `AWS Glue: StartJobRun` — Camada Gold - Top 10 Produtos Por Região
7. `AWS Glue: StartJobRun` — Camada Gold - Impacto Avaliações
8. **Pass state** — Converter saída de texto para JSON
9. `Amazon SNS: Publish` — Enviar e-mail de **SUCESSO**, caso todas as etapas sejam concluídas
10. `Amazon SNS: Publish` — Enviar e-mail de **FALHA**, caso qualquer etapa (Catch) falhe
11. **End**

Cada etapa de execução dos Jobs Glue possui um tratamento de erro (`Catch`) que redireciona o fluxo diretamente para o envio do e-mail de falha, garantindo que qualquer problema na pipeline seja notificado sem interromper silenciosamente o processo.

---

## Fluxo geral da pipeline

1. Dados armazenados no Amazon S3 (Bronze)
2. Catalogação automática com AWS Glue Crawler
3. Registro das tabelas no Glue Data Catalog
4. Execução dos ETL Jobs da camada Silver no AWS Glue
5. Escrita dos dados tratados na camada Silver em formato Parquet
6. Execução dos Jobs Visual ETL da camada Gold, especializando os dados de negócio
7. Orquestração de toda a execução via AWS Step Functions, com tratamento de erros e notificação por e-mail (Amazon SNS)
8. Consultas analíticas utilizando Amazon Athena

---

## Resultado

Após a execução completa da pipeline, os dados ficam disponíveis nas camadas Silver e Gold para consultas analíticas no **Amazon Athena**, permitindo responder perguntas de negócio, como:

> **Quais são os produtos mais vendidos por região, quais têm menor estoque e qual o impacto das avaliações dos clientes nas vendas?**

---

## Aprendizados

Este projeto permitiu aplicar conceitos de:

- Engenharia de Analytics
- ETL em ambiente Cloud
- AWS Glue (Script Editor e Visual ETL)
- Apache Spark com PySpark
- DynamicFrames
- Data Lakes
- Arquitetura Bronze, Silver e Gold
- Data Catalog
- Orquestração de pipelines com AWS Step Functions
- Tratamento de erros e notificações com Amazon SNS
- Consultas SQL com Amazon Athena
- Governança e organização de dados

---

## Autor

**Vinícius Cunha**

LinkedIn: https://www.linkedin.com/in/viniciuscunhadata

GitHub: https://github.com/vcbonani
