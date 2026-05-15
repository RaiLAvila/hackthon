# 📊 RELATÓRIO EXECUTIVO
## Análise Macroeconômica Brasileira (2011-2024)
### Identificação de Choques e Modelagem Preditiva

---

## 📋 SUMÁRIO EXECUTIVO

Este relatório apresenta uma análise completa da economia brasileira no período 2011-2024, com foco na identificação de períodos de choque econômico e desenvolvimento de modelos preditivos para PIB e Câmbio.

### Principais Resultados:
* ✅ **4 períodos de choque identificados** com 80% de acurácia (Isolation Forest)
* ✅ **Modelo preditivo PIB com 2.46% de erro** (Linear Regression)
* ⚠️ **Modelo preditivo Câmbio com 53.35% de erro** (Random Forest)
* ✅ **56.52% da variância explicada em 2 dimensões** (PCA)

---

## 1️⃣ METODOLOGIA

### 1.1 Fonte de Dados
* **Banco Central do Brasil (BCB)** - API oficial
* **IPEADATA** - Base de dados macroeconômicos
* **Período**: 2011-2024 (14 anos)
* **Frequência**: Anual

### 1.2 Variáveis Coletadas
| Variável | Código API | Descrição |
|----------|-----------|-----------|
| **IPCA** | 433 | Inflação acumulada (%) |
| **SELIC** | 4189 | Taxa de juros meta COPOM (% a.a.) |
| **Câmbio** | 3698 | USD/BRL comercial (R$) |
| **PIB** | 22109 | Variação trimestral (R$ milhões) |
| **Desemprego** | 24369 | Taxa desocupação PNAD (%) |

### 1.3 Feature Engineering
**20 features criadas:**
* 4 variações YoY (Year-over-Year)
* 6 lags (t-1, t-2)
* 3 médias móveis (janela de 3 anos)
* 2 volatilidades (desvio padrão 3 anos)
* 1 taxa real (SELIC - IPCA)
* 4 flags binárias de choque

---

## 2️⃣ PREPARAÇÃO DOS DADOS

### 2.1 Tratamento de Qualidade
✅ **Interpolação de Nulos**: 1 valor (Desemprego 2011)  
✅ **Winsorização**: Outliers ajustados para percentis 5-95%  
✅ **Padronização**: StandardScaler para modelagem  

### 2.2 Resultado Final
* **Tabela**: `workspace.hackathon.macro_anual_preparado`
* **Dimensões**: 14 anos × 27 colunas
* **Completude**: 100% (0 nulos)

---

## 3️⃣ ANÁLISE EXPLORATÓRIA (EDA)

### 3.1 Períodos Identificados
| Período | Anos | Características |
|---------|------|----------------|
| **Pré-2014** | 2011-2013 | Crescimento moderado, IPCA ~6%, SELIC ~9% |
| **Normal** | 2014, 2017-2019, 2023-2024 | Variação dentro de padrões históricos |
| **Crise Fiscal** | 2015-2016 | IPCA ~10%, SELIC ~14%, recessão |
| **COVID-19** | 2020 | Câmbio R$ 5.16, SELIC 3.85%, desemprego 13.47% |
| **Inflação/Supply** | 2021-2022 | IPCA 7.64%, SELIC média 8.43% |

### 3.2 Correlações Principais
* **SELIC ↔ Taxa Real**: 0.85 (forte positiva)
* **IPCA ↔ Câmbio**: 0.45 (moderada positiva)
* **Desemprego ↔ PIB**: -0.32 (fraca negativa)

### 3.3 Volatilidade
**Anos de maior volatilidade:**
1. 2020 (COVID-19): Câmbio vol. = 0.92
2. 2015 (Crise): IPCA vol. = 2.34
3. 2021 (Inflação): Câmbio vol. = 0.48

---

## 4️⃣ CLUSTERING E DETECÇÃO DE ANOMALIAS

### 4.1 K-Means Clustering (K=4)

**Cluster 0** (4 anos): 2011-2014  
→ Período pré-crise, estabilidade relativa

**Cluster 1** (3 anos): 2022-2024  
→ Pós-inflação, normalização

**Cluster 2** (3 anos): 2015-2017  
→ **Crise Fiscal** e recuperação

**Cluster 3** (4 anos): 2018-2021  
→ Normal, **COVID-19** e início inflação

### 4.2 PCA (Análise de Componentes Principais)
* **PC1**: 31.39% da variância
* **PC2**: 25.13% da variância
* **Total explicado**: 56.52%

### 4.3 Isolation Forest - Anomalias Detectadas

| Ano | Período | Score | Ranking |
|-----|---------|-------|---------|
| **2021** | Inflação/Supply | -0.5965 | 1º mais anômalo |
| **2015** | Crise Fiscal | -0.5554 | 2º mais anômalo |
| **2020** | COVID-19 | -0.5426 | 3º mais anômalo |
| **2022** | Inflação/Supply | -0.5297 | 4º mais anômalo |

**Taxa de Detecção de Choques**: 80% (4 de 5 anos)  
❌ **Não detectado**: 2016 (score -0.5228, limítrofe)

### 4.4 Validação das Hipóteses

✅ **2015 e 2016 no mesmo cluster?** → SIM (Cluster 2)  
✅ **2020 isolado/anomalia?** → SIM (anomalia detectada)  
⚠️ **2021 e 2022 próximos?** → PARCIAL (clusters diferentes, distância PCA = 7.12)  
✅ **Isolation Forest detectou choques?** → SIM (80% de acurácia)

---

## 5️⃣ MODELAGEM PREDITIVA

### 5.1 Metodologia
* **Treino**: 2011-2023 (13 anos)
* **Teste**: 2024 (1 ano)
* **Modelos**: Linear Regression, Ridge, Random Forest, Gradient Boosting
* **Validação**: MAE, MAPE, R²

### 5.2 Resultados PIB 2024

| Modelo | Previsão | Erro Abs | Erro % | R² |
|--------|----------|----------|--------|-----|
| **Linear Regression** ✅ | 990,381.51 | 23,767.34 | **2.46%** | 0.991 |
| Ridge Regression | 884,327.92 | 82,286.24 | 8.51% | 0.978 |
| Gradient Boosting | 865,117.66 | 101,496.50 | 10.50% | 1.000 |
| Random Forest | 829,337.45 | 137,276.72 | 14.20% | 0.973 |

**Valor Real**: 966,614.17 R$ milhões

**✅ DESEMPENHO: EXCELENTE** (erro < 5%)

### 5.3 Resultados Câmbio 2024

| Modelo | Previsão | Erro Abs | Erro % | R² |
|--------|----------|----------|--------|-----|
| **Random Forest** ✅ | R$ 2.51 | R$ 2.88 | **53.35%** | 0.943 |
| Gradient Boosting | R$ 2.12 | R$ 3.27 | 60.71% | 1.000 |
| Ridge Regression | R$ 2.09 | R$ 3.30 | 61.20% | 0.901 |
| Linear Regression | R$ 2.01 | R$ 3.38 | 62.63% | 0.917 |

**Valor Real**: R$ 5.39

**⚠️ DESEMPENHO: LIMITADO** (erro > 50%)

### 5.4 Feature Importance

**PIB - Top 3:**
1. **Câmbio MA3** (45.86%) - Média móvel do câmbio
2. **Câmbio Médio** (26.66%) - Câmbio do ano
3. **Taxa Real** (8.01%) - SELIC menos IPCA

**Câmbio - Top 3:**
1. **SELIC MA3** (33.83%) - Média móvel da SELIC
2. **Desemprego** (32.71%) - Taxa de desocupação
3. **IPCA Vol3** (14.67%) - Volatilidade da inflação

---

## 6️⃣ INSIGHTS E CONCLUSÕES

### 6.1 Principais Descobertas

✅ **Identificação de Choques**
* Isolation Forest detectou corretamente 80% dos períodos de choque
* Crise Fiscal (2015-2016) agrupada consistentemente no mesmo cluster
* COVID-19 (2020) claramente identificado como anomalia
* Período Inflação/Supply (2021-2022) mostrou perfis distintos mas ambos anômalos

✅ **Previsão PIB**
* Linear Regression superou modelos complexos (2.46% erro)
* Relação forte entre Câmbio e PIB (45.86% importância)
* Modelos lineares capturam bem a dinâmica do PIB
* Previsão utilizável para planejamento estratégico

⚠️ **Previsão Câmbio**
* Todos os modelos **subestimaram** significativamente
* Alta volatilidade e fatores externos limitam previsibilidade
* Erro de 53.35% indica necessidade de abordagens alternativas
* Variáveis macroeconômicas internas insuficientes

### 6.2 Fatores Explicativos

**PIB é influenciado por:**
* Câmbio (especialmente média móvel de 3 anos)
* Taxa de juros real
* Desemprego

**Câmbio é influenciado por:**
* SELIC (política monetária)
* Desemprego (indicador de atividade)
* Volatilidade da inflação
* **Fatores externos não capturados** (geopolítica, commodities)

### 6.3 Períodos de Choque - Caracterização

**Crise Fiscal (2015-2016)**
* IPCA saltou para ~10%
* SELIC elevada (~14%)
* Recessão econômica
* Padrão detectado: alta inflação + juros altos

**COVID-19 (2020)**
* Câmbio disparou (R$ 5.16)
* SELIC mínima histórica (3.85%)
* Desemprego recorde (13.47%)
* Padrão detectado: choque cambial + afrouxamento monetário

**Inflação/Supply (2021-2022)**
* IPCA voltou a 7.64%
* Normalização gradual da SELIC
* Pressões inflacionárias globais
* Padrão detectado: perfis distintos mas ambos anômalos

---

## 7️⃣ LIMITAÇÕES E RECOMENDAÇÕES

### 7.1 Limitações

📉 **Amostra Pequena**
* Apenas 13 anos de treino (2011-2023)
* Poucos períodos de choque para aprendizado
* Limitação estatística para modelos complexos

🌍 **Fatores Externos**
* Câmbio sofre forte influência de eventos globais
* Geopolítica não modelada
* Commodities (petróleo, soja) não incluídas
* Fluxos de capital internacionais ausentes

📊 **Frequência Anual**
* Perde dinâmicas intra-anuais importantes
* Choque pode ocorrer em meses específicos
* Volatilidade mensal não capturada

### 7.2 Recomendações para Melhorias

🔧 **Dados**
* Incluir frequência mensal para maior granularidade
* Adicionar variáveis externas (VIX, commodities, Fed rate)
* Incorporar índices de confiança (FGV, FIPE)
* Dados fiscais (dívida pública, déficit primário)

🤖 **Modelagem**
* Testar modelos de séries temporais (ARIMA, VAR, VECM)
* Deep Learning (LSTM, Transformer) para Câmbio
* Ensemble de modelos para robustez
* Validação cruzada temporal

📈 **Análise**
* Testes de causalidade de Granger
* Análise de quebras estruturais
* Modelos com regimes (Markov-Switching)
* Incorporar expectativas de mercado (Focus/BCB)

---

## 8️⃣ ARQUIVOS GERADOS

### 8.1 Dados
* `workspace.hackathon.macro_anual_preparado` - Tabela Unity Catalog
* `tabela_interpretacao_clustering.csv` - Resultados clustering
* `tabela_resumo_modelos_2024.csv` - Performance modelos
* `feature_importance_modelos.csv` - Importância features

### 8.2 Visualizações (300 DPI)

**Séries Temporais:**
* `ipca_serie.png`, `selic_serie.png`, `cambio_serie.png`
* `desemprego_serie.png`, `pib_serie.png`, `taxa_real_serie.png`

**Boxplots:**
* `ipca_boxplot.png`, `selic_boxplot.png`, `cambio_boxplot.png`
* `desemprego_boxplot.png`, `taxa_real_boxplot.png`, `ipca_vol_boxplot.png`

**Clustering:**
* `matriz_correlacao.png`
* `pca_clusters_kmeans.png`
* `pca_anomalias_isolation_forest.png`

**Modelagem:**
* `modelo_pib_2024_comparacao.png`
* `modelo_cambio_2024_comparacao.png`

### 8.3 Documentação
* `resumo_etapa4_clustering.txt`
* `resumo_etapa5_modelagem.txt`
* `RELATORIO_EXECUTIVO_HACKATHON.md` (este arquivo)

---

## 9️⃣ CONCLUSÃO

Este projeto demonstrou com sucesso a aplicação de técnicas de **Machine Learning** e **Análise de Dados** para:

1. ✅ **Identificar períodos de choque econômico** com 80% de acurácia
2. ✅ **Prever PIB com alta precisão** (2.46% de erro)
3. ⚠️ **Modelar Câmbio** (limitações identificadas e documentadas)
4. ✅ **Caracterizar padrões macroeconômicos** através de clustering

### Principais Contribuições:
* **Metodologia replicável** para análise macroeconômica
* **Pipeline completo** de coleta, limpeza, análise e modelagem
* **Insights acionáveis** sobre relações entre variáveis macro
* **Identificação de limitações** e caminhos para melhorias

### Aplicabilidade:
* **Planejamento estratégico** empresarial
* **Análise de risco** macroeconômico
* **Pesquisa acadêmica** em economia aplicada
* **Base para modelos** mais sofisticados

---

## 📊 MÉTRICAS FINAIS

| Métrica | Valor |
|---------|-------|
| **Período Analisado** | 2011-2024 (14 anos) |
| **Variáveis Originais** | 5 |
| **Features Engenhadas** | 22 |
| **Total de Features** | 27 |
| **Visualizações Criadas** | 20+ (300 DPI) |
| **Modelos Treinados** | 8 |
| **Acurácia Detecção Choques** | 80% |
| **Erro PIB 2024** | 2.46% |
| **Erro Câmbio 2024** | 53.35% |
| **Variância PCA 2D** | 56.52% |

---

## 👥 INFORMAÇÕES DO PROJETO

**Instituição**: IBMEC  
**Período de Desenvolvimento**: 2025  
**Ferramentas**: Databricks, Python, scikit-learn, pandas, matplotlib, seaborn  
**Dados**: Banco Central do Brasil, IPEADATA

---

## 📚 REFERÊNCIAS

1. Banco Central do Brasil - API de Dados Abertos: https://www3.bcb.gov.br/sgspub
2. IPEADATA - Base de Dados Macroeconômicos: http://www.ipeadata.gov.br
3. Scikit-learn Documentation: https://scikit-learn.org
4. Isolation Forest (Liu et al., 2008): Original paper on anomaly detection
5. K-Means Clustering (MacQueen, 1967): Classic clustering algorithm

---

**© 2025 - Análise Macroeconômica Brasileira - Projeto Hackathon**

*Este relatório foi gerado automaticamente com base em análises de dados reais.*
