# Projeto de Machine Learning — Iris

Projeto de estudo e portfólio com o conjunto de dados **Iris**, utilizando Python e Scikit-learn para explorar técnicas fundamentais de Ciência de Dados e Aprendizado de Máquina.

[AV03 do aluno](av03_aluno/README.md) · [Questões 01 a 20](questoes/README.md) · [Galeria de gráficos](graficos/README.md)

## Objetivos

- Realizar análise exploratória e visualização dos dados.
- Comparar algoritmos de classificação.
- Avaliar o modelo final por meio de métricas e matriz de confusão.
- Aplicar regressão, agrupamento com K-Means e redução de dimensionalidade com PCA.
- Documentar resultados em tabelas, gráficos e relatório.

## Tecnologias

Python · pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook / Google Colab

## Estrutura do repositório

    .
    ├── av03_aluno/
    │   ├── README.md
    │   └── apresentacao_previa_README.md
    ├── data/
    │   ├── comparacao_modelos.csv
    │   ├── distribuicao_especies.csv
    │   ├── kmeans_grupos_especies.csv
    │   ├── matriz_confusao.csv
    │   ├── medias_petala_especie.csv
    │   └── metricas_resumo.csv
    ├── docs/
    │   └── relatorio_projeto_iris.md
    ├── graficos/
    │   ├── comparacao_modelos.svg
    │   ├── distribuicao_especies.svg
    │   ├── kmeans_grupos_especies.svg
    │   ├── matriz_confusao.svg
    │   ├── medidas_petala_por_especie.svg
    │   └── pca_variancia.svg
    ├── questoes/
    │   ├── README.md
    │   └── questoes_01_a_20.md
    └── README.md

## Visualizações

### Distribuição das espécies
![Distribuição das espécies](graficos/distribuicao_especies.svg)

### Comparação dos modelos
![Comparação de modelos](graficos/comparacao_modelos.svg)

### Médias das medidas das pétalas
![Médias das pétalas](graficos/medidas_petala_por_especie.svg)

### Matriz de confusão
![Matriz de confusão](graficos/matriz_confusao.svg)

### Agrupamento com K-Means
![Grupos K-Means](graficos/kmeans_grupos_especies.svg)

### Variância explicada pela PCA
![Variância explicada pela PCA](graficos/pca_variancia.svg)

## Resultados e relatório

O relatório detalhado, incluindo tabelas e interpretação dos resultados, está em [docs/relatorio_projeto_iris.md](docs/relatorio_projeto_iris.md).

Os arquivos CSV derivados estão na pasta [data/](data/).

## Reprodutibilidade

Este repositório contém tabelas derivadas, visualizações e documentação dos resultados apresentados no material de referência. A exportação original do Google Colab em PDF não é um notebook executável. Para reproduzir integralmente as análises, adicione também o arquivo-fonte original **.ipynb**, com o código e a sequência de execução.

---
Projeto educacional para aprendizagem e portfólio em Ciência de Dados e Machine Learning.
