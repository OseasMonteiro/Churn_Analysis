
# 📊 Churn Analysis - Modelagem Estatística e Interpretação

## 📋 Descrição do Projeto

Este projeto realiza uma análise completa e estatisticamente rigorosa de **Churn** (cancelamento/rotatividade de clientes) em uma empresa fictícia de telecomunicações chamada **Neutrino Stream**. O objetivo principal é identificar os fatores-chave que influenciam a decisão dos clientes de cancelarem seus serviços e gerar recomendações acionáveis para estratégias de retenção.

---

## 🎯 Problema de Negócio

A Neutrino Stream enfrenta uma taxa de cancelamento de serviços acima da média do setor, causando impacto financeiro significativo. A diretoria precisa de respostas claras e baseadas em dados para:

**"Quais são os principais fatores que levam nossos clientes a cancelar o serviço?"**

Este projeto utiliza **modelagem estatística** para compreender as relações entre variáveis e a probabilidade de churn, diferenciando-se de abordagens puramente preditivas por focar na **interpretabilidade e compreensão causal**.

---

## 🎯 Objetivos do Projeto

1. **Identificar os Fatores-Chave**: Determinar quais variáveis têm impacto estatisticamente significativo na probabilidade de churn (tipo de contrato, tempo de fidelidade, fatura mensal, tipo de serviço de internet)

2. **Quantificar o Impacto**: Medir a força da influência de cada fator no risco de cancelamento usando coeficientes e odds ratios

3. **Gerar Recomendações**: Traduzir os resultados estatísticos em estratégias acionáveis de retenção de clientes

4. **Fornecer Interpretabilidade**: Explicar os resultados do modelo de forma acessível à diretoria e times de negócio

---

## 📊 Conjuntos de Dados

O projeto utiliza um dataset sintético mas realista com **2.000 clientes** e as seguintes variáveis:

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `ID_Cliente` | Inteiro | Identificador único do cliente |
| `Fidelidade_Meses` | Inteiro | Número de meses como cliente (1-72) |
| `Tipo_Contrato` | Categórico | Mensal, Anual, Dois anos |
| `Servico_Internet` | Categórico | Fibra Óptica, DSL, Não |
| `Fatura_Mensal` | Numérico | Valor da fatura mensal em reais (20-120) |
| `Churn` | Binário | 1 = Cancelou, 0 = Mantém-se cliente |

**Taxa de Churn Geral**: ~49% dos clientes cancelaram (balanceamento natural)

---

## 📈 Metodologia e Análises

### 1. **Análise Exploratória de Dados (EDA)**
- Exploração de variáveis numéricas e categóricas
- Distribuição da variável-alvo (Churn)
- Estatísticas descritivas e padrões iniciais

### 2. **Modelagem Estatística**
- **Modelo Principal**: Regressão Logística
- **Justificativa**: Para variáveis-alvo binárias, permite interpretação clara através de coeficientes e odds ratios

### 3. **Interpretação de Resultados**
- Análise de coeficientes (β) do modelo
- Cálculo de Odds Ratios (razão de chances)
- Testes de significância estatística (p-values)
- Intervalos de confiança (95%)

### 4. **Visualizações Interativas**
- Gráficos com Matplotlib e Seaborn
- Dashboards interativos com Plotly
- Interpretação dos padrões identificados

---

## 🛠️ Tecnologias e Bibliotecas

| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **Python** | 3.x | Linguagem principal |
| **Jupyter Notebook** | - | Ambiente de desenvolvimento interativo |
| **Pandas** | 2.2.3 | Manipulação e análise de dados |
| **NumPy** | 2.3.2 | Computação numérica |
| **Statsmodels** | 0.14.4 | Modelagem estatística e inferência |
| **Scikit-learn** | - | Machine Learning |
| **Matplotlib** | 3.10.0 | Visualização estática |
| **Seaborn** | 0.13.2 | Gráficos estatísticos avançados |
| **Plotly** | 5.24.1 | Visualizações interativas |

---

## 🚀 Estrutura do Projeto

```
Churn_Analysis/
├── Modelagem_Estatística_e_Interpretação_de_Resultados_na_Análise_de_Churn.ipynb
└── README.md
```

### Conteúdo do Notebook

1. **Setup e Importações** - Instalação de pacotes e bibliotecas necessárias
2. **Definição do Problema de Negócio** - Contexto e objetivos
3. **Extração dos Dados** - Geração de dataset sintético realista
4. **Análise Exploratória (EDA)** - Compreensão dos dados
5. **Modelagem Estatística** - Regressão Logística e estimação
6. **Interpretação de Resultados** - Análise dos coeficientes e impacto
7. **Recomendações de Negócio** - Insights acionáveis

---

## 📊 Insights Principais Esperados

Com base na estrutura do modelo, espera-se identificar:

- ✅ **Tipo de Contrato**: Contratos mensais têm muito maior risco de churn
- ✅ **Fidelidade**: Clientes com mais meses de fidelidade têm menor chance de cancelar
- ✅ **Fatura Mensal**: Faturas muito altas podem aumentar a probabilidade de churn
- ✅ **Tipo de Serviço**: Diferenças entre Fibra Óptica, DSL e sem serviço de internet
- ✅ **Interações**: Efeitos combinados de múltiplas variáveis

---

## 📝 Como Usar

### Opção 1: Executar Localmente

1. **Clone o repositório**
   ```bash
   git clone https://github.com/OseasMonteiro/Churn_Analysis.git
   cd Churn_Analysis
   ```

2. **Crie um ambiente virtual (opcional, mas recomendado)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # ou
   venv\Scripts\activate  # Windows
   ```

3. **Instale as dependências**
   ```bash
   pip install pandas numpy statsmodels seaborn matplotlib plotly jupyter ipython
   ```

4. **Abra o Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Navegue e abra o arquivo do notebook**

### Opção 2: Executar no Google Colab

O notebook possui link direto para executar no Google Colab (veja o botão no início do notebook)

---

## 📚 Referências Teóricas

- **Regressão Logística**: Modelos lineares generalizados para classificação binária
- **Odds Ratios**: Interpretação de coeficientes em termos de razão de chances
- **P-values**: Testes de significância estatística
- **Intervalos de Confiança**: Estimativas de incerteza dos parâmetros

---

## 👨‍💻 Autor

**Oseas Mattoso Monteiro**

---

## 💡 Observações Importantes

- Os dados utilizados são **sintéticos e realistas** para fins educacionais
- O foco é em **interpretabilidade estatística** e não apenas em acurácia preditiva
- As recomendações de negócio devem ser validadas com dados reais
- Este projeto é ideal para aprender sobre **modelagem estatística e interpretação de resultados**

---

## 🔗 Links Úteis

- [Documentação Statsmodels](https://www.statsmodels.org/)
- [Regressão Logística - Scikit-learn](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression)
- [Interpretação de Coeficientes em Regressão Logística](https://stats.stackexchange.com/questions/25386/interpretation-of-parameter-estimates-in-logistic-regression)

---

**Data de Atualização**: Março de 2026  



