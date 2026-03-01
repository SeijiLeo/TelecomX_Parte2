# 📊 TelecomX – Análise e Previsão de Evasão de Clientes (Churn)

## 📌 Sobre o Projeto

Este projeto tem como objetivo analisar o comportamento de clientes da TelecomX e desenvolver modelos de Machine Learning capazes de prever **evasão de clientes (Churn)**.

A evasão representa clientes que cancelaram seus serviços, impactando diretamente a receita da empresa. Através de análise exploratória e modelagem preditiva, buscamos identificar os principais fatores que influenciam o churn e propor soluções estratégicas.

---

## 🎯 Objetivos

- Realizar análise exploratória dos dados
- Entender padrões de evasão
- Preparar os dados para modelagem
- Treinar e comparar diferentes modelos de classificação
- Avaliar desempenho e identificar overfitting/underfitting
- Analisar importância das variáveis
- Gerar insights estratégicos para retenção de clientes

---

## 🗂️ Estrutura do Projeto

O notebook está organizado nas seguintes etapas:

### 1️⃣ Importação das Bibliotecas
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Plotly  
- Scikit-Learn  

---

### 2️⃣ Coleta e Entendimento dos Dados

- Carregamento do dataset (`dados_tratados.csv`)
- Análise de:
  - Estrutura (`.info()`)
  - Dimensões (`.shape`)
  - Colunas disponíveis
  - Tipos de variáveis

---

### 3️⃣ Pré-Processamento dos Dados

#### ✔️ Remoção de Colunas Irrelevantes
- Exclusão de `CustomerID` por não agregar valor preditivo.

#### ✔️ Agrupamento de Categorias
- Padronização de categorias como `"No"` e `"No service"`.

#### ✔️ Verificação de Valores Nulos
- Conferência da integridade do dataset.

---

## 📊 Análise Exploratória (EDA)

Foram realizadas análises para entender:

- Correlação entre variáveis numéricas
- Proporção de evasão por categoria
- Distribuição da variável alvo (Churn)
- Relação entre tipo de contrato e evasão
- Impacto de serviços adicionais na retenção

### 🔎 Principais insights observados:

- Clientes com contrato mensal apresentam maior taxa de churn.
- Clientes com menor tempo de permanência tendem a cancelar mais.
- Métodos de pagamento automáticos reduzem evasão.
- Serviços adicionais (como segurança online e suporte técnico) influenciam na retenção.

---

## 🔧 Preparação para Modelagem

### Separação de Variáveis

- Variáveis explicativas (X)
- Variável alvo (y → Churn)

### Encoding

- Transformação de variáveis categóricas
- Conversão para formato numérico

### Divisão dos Dados

- Treino
- Teste

### Normalização

- Aplicada para modelos sensíveis à escala (ex: KNN e Regressão Logística)

---

# 🤖 Modelos Implementados

Foram testados diferentes algoritmos de classificação:

## 🔹 Modelo Base (Dummy)
Utilizado como benchmark inicial.

---

## 🌳 Árvore de Decisão

**Vantagens:**
- Fácil interpretação
- Identificação clara de regras

**Limitações:**
- Tendência ao overfitting

---

## 🌲 Random Forest

**Vantagens:**
- Melhor generalização
- Redução de overfitting
- Melhor desempenho geral

---

## 👥 K-Nearest Neighbors (KNN)

**Vantagens:**
- Simples implementação

**Limitações:**
- Sensível à escala
- Pode sofrer com alta dimensionalidade

---

## 📈 Regressão Logística

**Vantagens:**
- Interpretável
- Boa performance para problemas lineares
- Permite análise de importância das variáveis

---

# 📊 Avaliação dos Modelos

Foram analisadas métricas como:

- Acurácia
- Precisão
- Recall
- F1-score
- Comparação entre treino e teste
- Identificação de overfitting ou underfitting

---

# 🏆 Melhor Modelo

O **Random Forest** apresentou melhor equilíbrio entre:

- Performance
- Generalização
- Robustez

Demonstrou menor overfitting e melhor capacidade preditiva comparado aos demais modelos.

---

# 📌 Análise de Importância das Variáveis

A análise mostrou que as variáveis mais relevantes para prever churn estão relacionadas a:

- Tipo de contrato
- Tempo de permanência
- Valor mensal
- Forma de pagamento
- Serviços adicionais contratados

Isso fornece direcionamento estratégico para ações de retenção.

---

# 💡 Insights Estratégicos para o Negócio

Com base na análise:

1. Incentivar contratos anuais ou bienais  
2. Criar estratégias de retenção nos primeiros meses  
3. Oferecer benefícios para clientes com pagamento automático  
4. Ofertar pacotes com serviços adicionais  
5. Monitorar clientes com baixo tempo de permanência  

---

# 🛠️ Tecnologias Utilizadas

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Plotly  
- Scikit-Learn  

---

# 🚀 Como Executar o Projeto

## 1️⃣ Clone o repositório ou baixe o arquivo .ipynb

```bash
git clone https://github.com/SeijiLeo/TelecomX_Parte2
```
## 2️⃣ Baixe o arquivo dados_tratados.csv

```bash
dados_tratados.csv
```
## 3️⃣ Executar a primeira linha de código, isso irá importar todas as bibliotecas

## 4️⃣ Carregar o dataset no notebook (dados_tratados.csv)

## 5️⃣ Por fim executar tudo para que o projeto carregue


