# 📊 Projeto de Análise de Dados – Impacto de Descontos em E-commerce

## 📌 Visão Geral

Este projeto tem como objetivo analisar o impacto da aplicação de descontos na saúde financeira de um e-commerce, avaliando como diferentes níveis de desconto afetam o volume de vendas, a receita total e o comportamento de compra dos clientes.

A motivação central do projeto é responder à pergunta:

> **Existe um ponto ótimo de desconto que maximize vendas sem comprometer a receita do negócio?**

O projeto foi desenvolvido como parte de uma atividade prática, com foco em análise exploratória de dados (EDA), geração de insights e visualização de resultados para apoio à tomada de decisão.

---

## 🧩 Problema de Negócio

Descontos são amplamente utilizados como estratégia para impulsionar vendas, porém, quando aplicados de forma inadequada, podem reduzir significativamente a receita e prejudicar a saúde financeira do negócio.

Sem o uso de dados, decisões sobre descontos tendem a ser baseadas em intuição ou experiências passadas, o que pode gerar perdas financeiras.

A análise de dados permite:

* Avaliar a efetividade real dos descontos
* Identificar faixas de desconto mais eficientes
* Entender diferenças de resposta por categoria de produto e segmento de cliente

---

## 📂 Fonte de Dados

* **Origem:** Dataset público de vendas de e-commerce: https://www.kaggle.com/datasets/nevildhinoja/e-commerce-sales-prediction-dataset?utm_source=chatgpt.com
* **Tipo:** Dados estruturados (tabulares)
* **Método de coleta:** Download direto

### Principais Colunas do Dataset

* `Date`
* `Product_Category`
* `Price`
* `Discount`
* `Customer_Segment`
* `Marketing_Spend`
* `Units_Sold`

⚠️ **Observação:** O dataset não possui dados de custo ou margem real, o que limita a análise de lucro.

---

## ⚙️ Ferramentas Utilizadas

* **PySpark** – Processamento e análise de dados
* **Spark SQL** – Consultas analíticas
* **Google Drive** – Armazenamento dos dados
* **BigQuery** – Camada de integração
* **Looker Studio** – Visualização e dashboards

---

## 🔎 Etapas do Projeto

### 1️⃣ Ingestão dos Dados

* Leitura do dataset no Spark
* Criação de DataFrame principal

### 2️⃣ Limpeza e Pré-processamento

* Verificar valores nulos
* Remoção de registros duplicados
* Tratamento do campo de data
* Validação de valores inválidos de preço e desconto

### 3️⃣ Engenharia de Features

* Criação da coluna de receita
* Criação de faixas de desconto
* Cálculo de ticket médio

### 4️⃣ Análise Exploratória de Dados (EDA)

* Análise de vendas e receita por:

  * Faixa de desconto
  * Categoria de produto
  * Segmento de cliente

### 5️⃣ Geração de Insights

Principais descobertas:

* Faixas altas de desconto (41–50%) são pouco efetivas
* Descontos baixos e moderados apresentam melhor equilíbrio entre volume e receita
* Categorias respondem de forma diferente aos descontos
* Segmento Premium apresenta pior desempenho mesmo com descontos similares

### 6️⃣ Visualização de Dados
Link do DashBoard: https://lookerstudio.google.com/u/0/reporting/403836c3-f053-4e69-a7dc-5b1230004d1e/page/p_poykbqa4zd/edit
## 📊 Estrutura do Dashboard

### Página 1 – Visão Geral

### Página 2 – Impacto dos Descontos

### Página 3 – Analise por Categorias

### Página 4 – Analise por Segmentos

---

## 📌 Conclusões

* Descontos elevados não se mostraram eficazes para maximizar receita
* Descontos moderados e baixos apresentam melhor desempenho geral
* A resposta aos descontos varia por categoria e segmento
* Estratégias genéricas de desconto podem prejudicar o negócio

---

## ✅ Recomendações

* Priorizar descontos baixos e moderados
* Aplicar descontos elevados apenas para produtos encalhados
* Criar estratégias específicas por categoria
* Repensar a abordagem de descontos para o segmento Premium
