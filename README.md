# Machine Learning: Estudo

Repositório com meus estudos de machine learning, seguindo o livro
*Hands-On Machine Learning* (Aurélien Géron).

## Projeto atual: previsão de preços de imóveis

Modelo de **regressão supervisionada** para prever o valor mediano de imóveis
na Califórnia a partir de atributos como renda, localização e número de cômodos.

**O que foi feito**
- Separação treino/teste e exploração dos dados (`scatter_matrix`, correlações)
- Pré-processamento com `Pipeline` e `ColumnTransformer`:
  imputação pela mediana, atributos combinados, escala e one-hot encoding
- Comparação de modelos com validação cruzada: Regressão Linear,
  Árvore de Decisão e Random Forest
- Ajuste de hiperparâmetros com `GridSearchCV` e `RandomizedSearchCV`
- Teste com SVR e análise de importância dos atributos
- Modelo final salvo com `joblib`

**Resultados (RMSE na validação cruzada)**

| Modelo | RMSE |
|---|---|
| Regressão Linear | ~68.627 |
| Árvore de Decisão | ~71.357 |
| Random Forest | ~50.378 |

**Resultados (RMSE na RandomizedSearchCV)**
| modelo | RMSE |
|---|---|
| Maquina de Vetor de Suporte| ~63.029 |

