# Projeto de Machine Learning — Iris

Projeto de estudo e portfólio com o conjunto de dados **Iris**, utilizando Python e Scikit-learn para explorar técnicas fundamentais de Ciência de Dados e Aprendizado de Máquina.

[AV03 do aluno](av03_aluno/README.md) · [Questões 01 a 20](questoes/README.md) · [Galeria de gráficos](graficos/README.md)

## Identificação acadêmica

| Campo | Informação |
|---|---|
| **Instituição** | CETAM – Centro de Educação Tecnológica do Amazonas (Manaus – AM) |
| **Curso** | Técnico de Nível Médio em Inteligência Artificial |
| **Componente Curricular** | Machine Learning Aplicado – 60h |
| **Professora** | Priscila Gonçalves |
| **Aluno 1** | Jessica Lange Miranda Barbosa |
| **Aluno 2** | Bruno Leandro Teixeira da Silva |
| **Aluno 3** | Mario Vinícius Souza de Carvalho |
| **Turma / Turno** | 2026/1 – Noturno |
| **Avaliação** | AV03 — Caderno de 20 Questões + Notebook Colab + Entrega Técnica GitHub |
| **Semente de Reprodutibilidade** | `SEED = 42` |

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
    ├── notebook/
    │   └── ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb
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

O notebook executável com as aulas 1 a 20 está em [notebook/ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb](notebook/ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb). Ele preserva as células de código e texto e pode ser aberto no Jupyter Notebook ou no Google Colab.

---
Projeto educacional para aprendizagem e portfólio em Ciência de Dados e Machine Learning.
