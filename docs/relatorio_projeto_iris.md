# Relatório — Projeto de Machine Learning com Iris

## 1. Visão geral

Este projeto explora o conjunto de dados Iris (150 observações, três espécies e quatro atributos de medidas florais) por meio de técnicas de análise exploratória e aprendizado de máquina.

## 2. Distribuição dos dados

A base contém 50 observações de cada espécie: setosa, versicolor e virginica. A distribuição é equilibrada, com aproximadamente 33,3% por classe.

![Distribuição das espécies](../graficos/distribuicao_especies.svg)

## 3. Comparação de classificadores

A tabela apresenta as acurácias médias de validação cruzada reportadas na análise.

| Modelo | Acurácia média |
|---|---:|
| SVM (busca em grade) | 0,972 |
| Random Forest | 0,961 |
| SVM (kernel polinomial) | 0,958 |
| Regressão logística | 0,958 |
| Árvore de decisão | 0,947 |
| Naive Bayes Gaussiano | 0,947 |
| k-NN | 0,933 |

![Comparação de modelos](../graficos/comparacao_modelos.svg)

## 4. Avaliação do modelo final

A regressão logística apresentou acurácia de teste de 0,933 em um conjunto de 30 observações. A matriz de confusão registrada foi:

| Classe real / prevista | setosa | versicolor | virginica |
|---|---:|---:|---:|
| setosa | 10 | 0 | 0 |
| versicolor | 0 | 9 | 1 |
| virginica | 0 | 1 | 9 |

![Matriz de confusão](../graficos/matriz_confusao.svg)

## 5. Regressão

Na tarefa de regressão, foram reportados MAE de 0,231 cm, RMSE de 0,304 cm e R² de 0,970.

## 6. Agrupamento com K-Means

Com três grupos, o índice de Rand ajustado (ARI) reportado foi 0,620 e a pureza foi 83,3%. A distribuição dos grupos em relação às espécies está em [kmeans_grupos_especies.csv](../data/kmeans_grupos_especies.csv).

## 7. Redução de dimensionalidade — PCA

A variância explicada pelos componentes foi: PC1 = 72,77%, PC2 = 23,03%, PC3 = 3,68% e PC4 = 0,52%. Os dois primeiros componentes acumulam 95,80% da variância.

![Variância explicada pela PCA](../graficos/pca_variancia.svg)

## 8. Arquivos de dados

Os dados tabulares derivados estão em [data/](../data/). Eles incluem distribuição das espécies, médias das pétalas, comparação de modelos, matriz de confusão, resultados do K-Means e métricas resumidas.

## 9. Reprodutibilidade e limitações

Este relatório organiza os resultados apresentados na exportação do notebook em PDF. A exportação em PDF não substitui o arquivo-fonte executável `.ipynb`. Para reproduzir integralmente as análises, adicione ao repositório o notebook original do Google Colab, com as células de código e a sequência de execução.

Os resultados devem ser interpretados no contexto didático do conjunto Iris e da configuração de avaliação utilizada no notebook de origem.
