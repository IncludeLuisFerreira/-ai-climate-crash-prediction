# 🌍 Climate Model Simulation Crashes — Análise Preditiva

Projeto de **Inteligência Artificial** que prevê **falhas em simulações de modelos climáticos** (CCSM4-POP2, Lawrence Livermore National Laboratory) a partir de 18 parâmetros de entrada.

🎯 **Objetivo:** classificar se uma simulação vai falhar (`0`) ou ter sucesso (`1`), mesmo em uma base severamente desbalanceada (~91% sucesso vs ~9% falha).

---

## 📊 Sobre a base de dados

| | |
|---|---|
| **Origem** | UCI Machine Learning Repository (ID 252) |
| **Registros** | 540 simulações |
| **Atributos** | 18 parâmetros do modelo oceânico POP2 (LHS, escalados em [0,1]) |
| **Alvo** | `outcome` — sucesso (1) ou falha (0) |

---

## 🛠️ O que o notebook faz

- **Pré-processamento:** análise exploratória, medidas de localidade/distribuição, remoção de atributos irrelevantes e outliers
- **Desbalanceamento:** Random Oversampling + geração sintética de dados
- **Redução de dimensionalidade:** filtro de variância e separação de médias
- **Validação:** K-Fold Cross-Validation
- **Modelos:** Baseline · K-NN · Árvore de Decisão · MLP (Rede Neural)

---

## 🏆 Resultados (foco na detecção de falhas — Recall classe 0)

| Modelo | Acurácia | Recall (0) | F1 (0) |
|---|---|---|---|
| Baseline | 91.4% | 0.0000 | 0.0000 |
| K-NN | 92.0% | 0.3571 | 0.4348 |
| Árvore de Decisão | 88.3% | **0.8571** | **0.5581** |
| MLP | 92.6% | 0.4286 | 0.5000 |

🏅 **Vencedor:** Árvore de Decisão — detectou **85,7% das falhas**, contra 0% do baseline. A acurácia isolada se mostrou enganosa em bases desbalanceadas.

---

## 🚀 Como usar

1. Clone o repositório
2. Abra o notebook no **Jupyter** (ou Google Colab):

```bash
jupyter notebook notebook_v0.1.ipynb
```

3. Execute as células na ordem e acompanhe as análises em cada seção.

> 💡 **Recomendação:** abra `notebook_v0.1.ipynb` e execute célula a célula — todo o pipeline (pré-processamento → treinamento → avaliação) está documentado com comentários.

---

**Disciplina:** Inteligência Artificial · **Base:** UCI Climate Model Simulation Crashes
