# Questões 1 a 20 — enunciados e respostas

> Documento de estudo com as respostas das 20 questões, consolidando o notebook de referência e o caderno de avaliação AV03. As questões 6, 7 e 11 a 14 foram completadas com os enunciados da AV03; ajustes de organização e clareza foram feitos sem alterar o conteúdo técnico.

<a id="indice"></a>
## Índice

| Questão | Tema | Situação |
|---|---|---|
| [01](#questao-01) | Fundamentos, regra manual e árvore | Respondida |
| [02](#questao-02) | Canvas e vazamento de dados | Respondida |
| [03](#questao-03) | Dicionário de dados e EDA | Respondida |
| [04](#questao-04) | Qualidade dos dados | Respondida |
| [05](#questao-05) | Escala, codificação e pipeline | Respondida |
| [06](#questao-06) | Regressão linear | Respondida |
| [07](#questao-07) | Regressão logística | Respondida |
| [08](#questao-08) | k-NN e árvore de decisão | Respondida |
| [09](#questao-09) | Random Forest | Respondida |
| [10](#questao-10) | SVM, kernels e parâmetro C | Respondida |
| [11](#questao-11) | Métricas de classificação, matriz de confusão e AUC | Respondida |
| [12](#questao-12) | Métricas de regressão e validação cruzada | Respondida |
| [13](#questao-13) | Overfitting e regularização | Respondida |
| [14](#questao-14) | K-Means por dentro | Respondida |
| [15](#questao-15) | Escolha de k e interpretação dos clusters | Respondida |
| [16](#questao-16) | Hierárquico e DBSCAN | Respondida |
| [17](#questao-17) | PCA e t-SNE | Respondida |
| [18](#questao-18) | Reprodutibilidade, interpretabilidade e análise de erros | Respondida |
| [19](#questao-19) | Comunicação de resultados | Respondida |
| [20](#questao-20) | Apresentação final e Canvas previsto × realizado | Respondida |

> Clique no número da questão para ir diretamente à respectiva seção.
---

<a id="questao-01"></a>
## Questão 1

### a) Classifique cada pergunta do projeto como classificação, regressão, agrupamento ou redução de dimensionalidade.

(i) Qual é a espécie desta flor?  
(ii) Qual é o comprimento da pétala?  
(iii) Existem grupos naturais de flores?  
(iv) Como resumir quatro medidas em duas para desenhar um gráfico?

**Resposta:**

- **(i) Classificação (supervisionado):** a resposta é uma categoria.
- **(ii) Regressão (supervisionado):** a resposta é um número em centímetros.
- **(iii) Agrupamento (não supervisionado):** não há resposta conhecida.
- **(iv) Redução de dimensionalidade (não supervisionado):** as quatro medidas são resumidas em menos variáveis para facilitar a visualização.

### b) A regra manual obteve acurácia de 0,960 e a árvore 0,907. Por que não se pode concluir que a regra manual é melhor?

**Resposta:**

A regra manual foi escrita olhando os gráficos da base inteira, inclusive da metade B. Portanto, ela já tinha “visto” os dados de conferência, o que torna sua nota otimista e caracteriza um tipo sutil de vazamento de dados.

A árvore só utilizou a metade A, então sua nota é uma avaliação mais honesta. A comparação justa exige que ambas as regras sejam criadas sem olhar a metade de conferência.

### c) Aplique as regras da árvore às flores com comprimento da pétala igual a 1,8 cm, 4,6 cm e 5,3 cm. Qual espécie a árvore prevê para cada uma?

**Resposta:**

- **1,8 cm:** como 1,8 ≤ 2,70, a previsão é **setosa**.
- **4,6 cm:** é maior que 2,70 e menor ou igual a 4,95; a previsão é **versicolor**.
- **5,3 cm:** como 5,3 > 4,95, a previsão é **virginica**.

### d) Por que é preciso medir o desempenho em dados que não foram usados para criar a regra?

**Resposta:**

Porque o desempenho nos dados usados para criar a regra pode ser otimista: a regra pode ter “decorado” esses casos. Somente dados novos mostram se ela consegue generalizar.


[↑ Voltar ao índice](#indice)

---

<a id="questao-02"></a>
## Questão 2

### a) O modelo apresenta vazamento de dados (data leakage)? Explique.

**Resposta:**

Sim. O modelo apresenta vazamento de dados, pois o campo codigo_etiqueta só é criado depois que o botânico identifica a espécie. Portanto, essa informação não estaria disponível no momento da previsão em campo.

A pergunta de verificação é: essa informação estaria disponível antes de identificar a espécie e realizar a previsão?

### b) Classifique as variáveis como vazamento ou não: (A) larg_sepala; (B) especie_confirmada_pelo_botanico; (C) comp_sepala.

**Resposta:**

- **(A) larg_sepala:** não é vazamento, pois é uma medida física da flor que pode ser coletada antes da identificação da espécie.
- **(B) especie_confirmada_pelo_botanico:** é vazamento, pois contém a resposta correta da identificação, que só estaria disponível depois da avaliação do botânico.
- **(C) comp_sepala:** não é vazamento, pois também é uma medida física que pode ser obtida antes da previsão.

### c) Quantos erros são permitidos para atingir acurácia mínima de 0,93 em um teste com 30 flores e recall mínimo de 0,90 em cada espécie?

**Resposta:**

O modelo precisa acertar pelo menos 28 das 30 flores:

28 ÷ 30 = **0,933 (93,3%)**.

Portanto, são permitidos no máximo **dois erros no total**. Para manter recall igual ou superior a 0,90 em cada espécie, cada espécie possui 10 flores no teste e precisa ter pelo menos nove acertos. Assim, é permitido no máximo **um erro por espécie**.

### d) Quais critérios definem o sucesso do modelo?

**Resposta:**

- **Métricas:** acurácia mínima de 0,93 e recall mínimo de 0,90 para cada espécie.
- **Baseline:** acurácia de 0,333 (33,3%), utilizando a previsão da espécie mais frequente.
- **Meta:** acurácia igual ou superior a 0,93 e recall igual ou superior a 0,90 por espécie.
- **Conjunto de avaliação:** teste final com 30 flores, sendo 10 de cada espécie, sem utilização desses dados durante o treinamento.
- **Regressão:** meta adicional de R² igual ou superior a 0,90 no conjunto de teste correspondente.


[↑ Voltar ao índice](#indice)

---

<a id="questao-03"></a>
## Questão 3

### a) Qual medida separa melhor a espécie setosa das demais? Justifique.

**Resposta:**

A medida comprimento da pétala (comp_petala) separa melhor a espécie setosa das demais, pois apresenta diferenças maiores entre as médias das espécies em comparação com os desvios-padrão.

A média da setosa é 1,46 cm, enquanto a versicolor apresenta 4,26 cm e a virginica 5,55 cm. Os desvios-padrão são relativamente pequenos (0,17; 0,47 e 0,55), indicando pouca sobreposição entre as distribuições.

Portanto, o comprimento da pétala é uma medida mais eficiente para diferenciar a setosa das outras espécies.

### b) Uma correlação de 0,96 entre duas medidas significa que uma causa a outra?

**Resposta:**

Não. Uma correlação de 0,96 indica uma forte relação positiva entre as duas medidas, mas não significa que uma causa a outra.

Parte dessa correlação acontece porque as espécies possuem tamanhos de pétalas diferentes. Por exemplo, a setosa apresenta médias de 1,46 cm de comprimento e 0,24 cm de largura, enquanto a virginica apresenta 5,55 cm e 2,03 cm, respectivamente.

Assim, a diferença entre as espécies contribui para a correlação observada, mas não comprova uma relação de causa e efeito.

### c) O que foi identificado na comparação entre o arquivo iris.csv e a versão do scikit-learn? Qual cuidado deve ser tomado?

**Resposta:**

O notebook identificou diferenças nas linhas 36 e 39 entre o arquivo iris.csv e a versão do scikit-learn. A versão do scikit-learn apresenta correções em registros que continham erros de digitação na cópia do UCI.

O projeto deve registrar a origem dos dados, a versão utilizada e as correções realizadas, mantendo a documentação dessas alterações. O risco é trabalhar com dados incorretos ou realizar alterações sem documentá-las, comprometendo a confiabilidade, a reprodução e a comparação dos resultados.

### d) Quais espécies apresentam maior sobreposição nas distribuições das medidas?

**Resposta:**

As espécies versicolor e virginica apresentam maior sobreposição nas distribuições das medidas, principalmente nas medidas da sépala e também nas medidas da pétala.

Isso indica que essas duas espécies possuem características mais semelhantes, dificultando sua diferenciação pelo modelo e aumentando a possibilidade de erros de classificação entre elas.


[↑ Voltar ao índice](#indice)

---

<a id="questao-04"></a>
## Questão 4

### a) Calcule os limites para identificação de candidatos a outliers usando Q1 = 2,80 e Q3 = 3,30.

**Resposta:**

Dados:

- Q1 = 2,80
- Q3 = 3,30
- IQR = Q3 − Q1 = 3,30 − 2,80 = 0,50

Cálculo dos limites:

- **Limite inferior:** 2,80 − (1,5 × 0,50) = **2,05 cm**.
- **Limite superior:** 3,30 + (1,5 × 0,50) = **4,05 cm**.

Portanto, os dois valores são candidatos a outliers:

- 4,4 cm está acima do limite superior de 4,05 cm.
- 2,0 cm está abaixo do limite inferior de 2,05 cm.

### b) Por que os outliers e as três linhas duplicadas foram mantidos?

**Resposta:**

Os outliers foram mantidos porque, apesar de serem valores fora dos limites do IQR, representam variações naturais das espécies, e não erros de medição.

As três linhas duplicadas também foram mantidas porque flores diferentes podem apresentar exatamente as mesmas medidas, principalmente porque os valores foram registrados com apenas uma casa decimal. Portanto, duplicidade não significa necessariamente erro.

### c) Qual a ordem das estratégias de imputação, considerando o RMSE do menor para o maior erro?

**Resposta:**

| Ordem | Estratégia | RMSE (cm) |
|---:|---|---:|
| 1 | k-NN (5 vizinhos) | 0,211 |
| 2 | Regressão iterativa | 0,261 |
| 3 | Média dentro da espécie | 0,322 |
| 4 | Média da coluna | 0,946 |
| 5 | Mediana da coluna | 1,010 |

As estratégias que utilizam informações de outras medidas e da espécie conseguem estimar melhor os valores ausentes.

As médias, medianas e os vizinhos devem ser calculados somente com os dados de treino para evitar vazamento de dados (data leakage), impedindo que informações do conjunto de teste influenciem o treinamento do modelo.

### d) Por que o total de células ausentes passou a ser 14?

**Resposta:**

Porque a base já possuía 12 células ausentes artificiais e, durante a limpeza, foram identificados mais dois valores impossíveis, que também foram convertidos para NaN.

Assim, o total passou a ser de **14 células ausentes (12 + 2)**.


[↑ Voltar ao índice](#indice)

---

<a id="questao-05"></a>
## Questão 5

### a) O que significa estratificar a divisão dos dados e por que isso é importante?

**Resposta:**

Significa que a divisão dos dados mantém a mesma proporção de espécies em cada conjunto (treino, validação e teste).

Isso é importante porque a base possui três espécies com 50 flores cada. A estratificação garante que todas estejam representadas proporcionalmente, evitando desequilíbrio e permitindo uma avaliação mais justa do modelo.

### b) Calcule a padronização z-score para 6,7 (média 5,837 e desvio-padrão 0,861).

**Resposta:**

Fórmula: Z = (Valor − Média) / Desvio-padrão

Z = (6,7 − 5,837) / 0,861  
Z = 0,863 / 0,861  
Z = **1,00**.

### c) Por que não devemos calcular a média e o desvio-padrão com todos os dados antes da divisão?

**Resposta:**

Porque utilizar todos os dados, incluindo validação e teste, causaria vazamento de dados (data leakage), permitindo que informações dos conjuntos de avaliação influenciassem o treinamento.

O Pipeline garante isso porque aprende os parâmetros de pré-processamento somente com os dados de treino e depois aplica as mesmas transformações aos conjuntos de validação, teste e aos novos dados, sem recalcular os parâmetros.

### d) Por que o OneHotEncoder com drop="first" gera duas colunas? Por que não usar códigos 0, 1 e 2 para as espécies?

**Resposta:**

Gera duas colunas, pois a opção drop="first" remove uma das três categorias para evitar redundância.

Não devemos codificar as espécies como 0, 1 e 2 porque elas não possuem uma ordem natural. Essa codificação poderia fazer o modelo interpretar que existe uma relação hierárquica ou numérica entre as espécies, o que não é verdadeiro.


[↑ Voltar ao índice](#indice)

---

<a id="questao-06"></a>
## Questão 6

### a) Use a reta simples para prever o comprimento da pétala de flores com larg_petala = 1,0 cm e 2,0 cm. Interprete b1.

**Resposta:**

A fórmula da reta é:

ŷ = b0 + b1x

Substituindo os valores:

- **Para larg_petala = 1,0 cm:**

  ŷ = 1,0657 + 2,2450 × 1 = **3,3107 cm**.

- **Para larg_petala = 2,0 cm:**

  ŷ = 1,0657 + 2,2450 × 2 = **5,5557 cm**.

O coeficiente b1 = 2,2450 indica que, a cada aumento de 1 cm na largura da pétala, o comprimento previsto aumenta, em média, 2,245 cm.

### b) Quanto o MAE caiu, em porcentagem, do modelo 1 para o modelo 3? Todos os modelos superam o baseline e a meta do projeto?

**Resposta:**

O MAE do modelo 1 é 0,431 e o do modelo 3 é 0,174.

Redução percentual:

(0,431 − 0,174) ÷ 0,431 × 100 = 0,257 ÷ 0,431 × 100 = **59,63%**.

Sim. Os três modelos de regressão superam o baseline, pois apresentam MAE e RMSE menores e R² maior. Também atingem a meta do projeto (R² ≥ 0,90):

- **Modelo 1:** R² = 0,907.
- **Modelo 2:** R² = 0,974.
- **Modelo 3:** R² = 0,982.

O baseline apresentou R² = −0,002 e não atingiu a meta.

### c) Nos resíduos do modelo 3, a média foi 0,060 cm, o desvio 0,229 cm e o maior erro por falta 0,561 cm. O que a média perto de zero indica? O que um padrão curvo no gráfico de resíduos indicaria?

**Resposta:**

A média dos resíduos próxima de zero indica que, em média, o modelo não apresenta uma tendência expressiva de superestimar ou subestimar os valores reais: os resíduos positivos e negativos tendem a se compensar.

Um padrão curvo no gráfico de resíduos indicaria que existe uma relação não linear não capturada pelo modelo. Isso sugeriria que a reta não representa adequadamente toda a relação entre as variáveis e que outro formato de modelo poderia ser necessário.

### d) No modelo 3, o coeficiente de especie_virginica é 1,886. O que ele significa?

**Resposta:**

Mantendo as demais variáveis constantes, o coeficiente indica que uma flor da categoria virginica tem comprimento de pétala previsto aproximadamente **1,886 cm maior** que o da categoria de referência utilizada na codificação da variável espécie.


[↑ Voltar ao índice](#indice)

---

<a id="questao-07"></a>
## Questão 7 — Regressão logística: probabilidade, odds e limiar

### a) A sigmoide é p = 1 / (1 + e^(−z)). Calcule p para z = 0, z = 2 e z = −2 (use e² ≈ 7,389).

**Resposta:**

A fórmula é:

p = 1 ÷ (1 + e^(−z))

- **Para z = 0:**

  p = 1 ÷ (1 + e⁰) = 1 ÷ (1 + 1) = **0,50**.

- **Para z = 2:**

  p = 1 ÷ (1 + e⁻²) = 1 ÷ (1 + 1/7,389) = **0,8808**.

- **Para z = −2:**

  p = 1 ÷ (1 + e²) = 1 ÷ (1 + 7,389) = **0,1192**.

Portanto, as probabilidades são **50%**, **88,08%** e **11,92%**, respectivamente.

### b) Interprete o odds ratio de 17,107 para larg_petala.

**Resposta:**

O odds ratio de 17,107 indica que, para cada aumento de uma unidade na variável padronizada larg_petala (equivalente a um desvio-padrão), as chances de a flor ser classificada como virginica são multiplicadas por aproximadamente **17,107**, mantendo as demais variáveis constantes.

Isso mostra que a largura da pétala tem forte associação com a identificação da espécie virginica pelo modelo.

### c) Com base na tabela, quantas virginicas verdadeiras foram encontradas em cada limiar (0,20; 0,50; 0,80)? Explique o compromisso entre precisão e recall.

**Resposta:**

A quantidade de virginicas verdadeiras identificadas corresponde aos verdadeiros positivos (TP). Podemos obtê-la multiplicando o número de flores previstas como virginica pela precisão:

- **Limiar 0,20:** 15 × 0,67 ≈ **10 verdadeiras**.
- **Limiar 0,50:** 10 × 0,90 = **9 verdadeiras**.
- **Limiar 0,80:** 6 × 1,00 = **6 verdadeiras**.

Quando o limiar diminui, o modelo tende a identificar mais casos positivos, aumentando o recall, mas também pode gerar mais falsos positivos e reduzir a precisão. Quando o limiar aumenta, a precisão tende a melhorar, mas o modelo pode deixar de identificar algumas virginicas verdadeiras, reduzindo o recall.

### d) Numa triagem em que deixar passar uma virginica é mais grave que um falso alarme, qual limiar você preferiria? Quem decide o limiar?

**Resposta:**

Eu escolheria o limiar **0,20**, pois ele apresenta recall de 1,00 (100%), identificando as 10 virginicas verdadeiras da validação. Apesar de gerar mais falsos positivos (precisão de 0,67), essa escolha reduz o risco de deixar passar uma flor que realmente pertence à espécie virginica.

O limiar deve ser definido pelos responsáveis pelo projeto, considerando o objetivo da aplicação e o custo de cada tipo de erro. Neste caso, como deixar passar uma virginica é mais grave que gerar um falso alarme, deve-se priorizar um limiar com recall elevado.


[↑ Voltar ao índice](#indice)

---

<a id="questao-08"></a>
## Questão 8

### a) Por que k = 1 tem acurácia 1,000 no treino e só 0,900 na validação? Por que o k-NN exige padronizar as medidas e a árvore não?

**Resposta:**

- Com k = 1, cada ponto de treino é o seu próprio vizinho mais próximo: acerta 100% do treino e decora o ruído (overfitting). Com k maior, a decisão é suavizada.
- O k-NN usa distâncias: uma medida de escala maior dominaria o cálculo.
- A árvore compara cada variável com um limite, de forma independente: a escala não altera as divisões.

### b) Calcule o Gini da raiz, dos filhos e o Gini ponderado.

**Resposta:**

- **Raiz:** 1 − 3 × (1/3)² = **0,667**.
- **Filho esquerdo (somente setosa):** **0**.
- **Filho direito (30 versicolor e 30 virginica):** 1 − 2 × (1/2)² = **0,500**.
- **Gini ponderado:** (30 × 0 + 60 × 0,5) / 90 = **0,333**.

A divisão reduziu a impureza de 0,667 para 0,333.

### c) Classifique as flores X, Y e Z pelas regras da árvore.

**Resposta:**

- **X:** comp_petala = 4,0; larg_petala = 1,3; comp_sepala = 5,6. Como 4,0 > 2,45, 1,3 ≤ 1,65 e 4,0 ≤ 5,00, a previsão é **versicolor**.
- **Y:** comp_petala = 5,2; larg_petala = 1,5; comp_sepala = 6,5. Como 5,2 > 2,45, 1,5 ≤ 1,65, 5,2 > 5,00 e 6,5 > 6,15, a previsão é **virginica**.
- **Z:** comp_petala = 5,0; larg_petala = 1,9; comp_sepala = 6,0. Como 5,0 > 2,45 e 1,9 > 1,65, a previsão é **virginica**.

### d) O que as importâncias da árvore dizem sobre o uso das medidas?

**Resposta:**

A árvore decide quase só com as medidas da pétala: comp_petala possui importância 0,516 e larg_petala 0,468. Juntas, representam 98,4% da importância.

A medida larg_sepala não foi usada (importância 0). Isso é coerente com a análise exploratória, pois a sépala separa pouco as espécies.


[↑ Voltar ao índice](#indice)

---

<a id="questao-09"></a>
## Questão 9

### a) Como a Random Forest é construída e por que ela é mais estável que uma árvore sozinha?

**Resposta:**

Cada árvore é treinada em uma amostra bootstrap (sorteio com reposição) e, em cada divisão, considera apenas um subconjunto aleatório de variáveis. A previsão final é feita pela votação das árvores.

Árvores sozinhas variam muito: a acurácia foi de 0,767 a 0,967, com amplitude de 0,200. A votação cancela erros que não são compartilhados. A floresta teve acurácia de 0,933, acima da média das árvores (0,911) e sem o risco de depender de uma árvore ruim.

### b) O que é a acurácia OOB e por que ela é útil? Qual fração aproximada das amostras fica fora de cada bootstrap?

**Resposta:**

Cada árvore não vê, em média, cerca de **36,8%** das amostras (e⁻¹). Essas amostras “fora da sacola” (out-of-bag) servem como validação interna.

A OOB (0,978) estima o desempenho usando somente o treino, sem gastar a validação nem o teste.

### c) Na regressão, a floresta (R² 0,983) mal supera a regressão linear (0,982). Qual modelo você escolheria e por quê? Qual limitação da floresta de regressão é mencionada?

**Resposta:**

A regressão linear, pois apresenta desempenho praticamente igual, é mais simples e fácil de explicar (regra da simplicidade).

A floresta não extrapola: nunca prevê um valor fora da faixa vista no treino.

### d) A importância de larg_petala (0,440) tem desvio de 0,356 entre as árvores. O que esse desvio alto indica?

**Resposta:**

Indica que a importância varia muito em cada árvore, dependendo das variáveis sorteadas e das amostras utilizadas.

As duas medidas da pétala são correlacionadas e dividem a importância entre si. Por isso, a média é mais confiável que o valor de uma árvore isolada.


[↑ Voltar ao índice](#indice)

---

<a id="questao-10"></a>
## Questão 10

### a) O que o parâmetro C controla? Use o número de vetores de suporte e as acurácias das linhas poly para ilustrar.

**Resposta:**

O parâmetro C controla a penalidade por erros no treino.

- **C pequeno:** permite mais erros, gera uma margem mais larga e tende a produzir um modelo mais simples.
- **C grande:** penaliza mais os erros e tenta ajustar melhor os dados de treino, aumentando o risco de overfitting.

No kernel polinomial, com C = 0,1, houve 66 vetores de suporte e acurácia de validação de 0,800. Com C = 10 e C = 100, houve 20 e 12 vetores de suporte, respectivamente, e a acurácia de validação foi 0,967.

### b) Por que o kernel RBF superou o linear nos dados em formato de lua? Por que esses dados não provam que o RBF é melhor para as íris?

**Resposta:**

O texto da resposta no PDF afirma: “As luas são separáveis por uma reta. O RBF cria fronteiras, ou seja, cria curvas. Esses dados são artificiais, criados para demonstração. Nas íris, as classes já são quase separáveis por retas, e a diferença entre kernels não é conclusiva.”

> **Observação de revisão:** a primeira frase parece contradizer a explicação seguinte sobre o uso de fronteiras curvas pelo RBF. A formulação foi preservada conforme o arquivo de origem; vale confirmar essa frase com o professor.

### c) Por que as diferenças entre kernels na validação das íris não são conclusivas? O que usar no lugar de uma única validação?

**Resposta:**

A validação tem apenas 30 flores: uma flor muda a acurácia em 3,3 pontos percentuais. A diferença de 0,967 para 0,933 corresponde a apenas uma flor.

Deve-se utilizar **validação cruzada**, que é mais estável do que uma única divisão entre treino e validação.

### d) Liste os passos do fluxo da prova prática simulada (Wine) e explique por que o resultado 0,972 no teste é confiável.

**Resposta:**

1. Separar os dados em treino, validação e teste.
2. Calcular o baseline (0,389).
3. Montar os pipelines com o pré-processamento e a escala necessários.
4. Comparar os modelos na validação.
5. Escolher o modelo com melhor resultado na validação.
6. Abrir o conjunto de teste uma única vez.

O resultado é confiável porque o conjunto de teste permaneceu separado durante as escolhas e o pré-processamento foi ajustado somente com os dados de treino. O teste foi utilizado apenas na avaliação final.


[↑ Voltar ao índice](#indice)

---

<a id="questao-11"></a>
## Questão 11

### a) Para a classe versicolor, determine VP, FN, FP e VN e calcule precisão, recall e F1.

**Resposta:**

Considerando a classe versicolor como positiva e as outras duas espécies como negativas:

- **VP (verdadeiros positivos):** 9.
- **FN (falsos negativos):** 1.
- **FP (falsos positivos):** 1.
- **VN (verdadeiros negativos):** 19.

O VN é 19 porque, entre as 20 flores que não são versicolor, 19 foram corretamente classificadas como não versicolor.

Cálculo das métricas:

- **Precisão:** VP / (VP + FP) = 9 / (9 + 1) = **0,90 (90%)**.
- **Recall:** VP / (VP + FN) = 9 / (9 + 1) = **0,90 (90%)**.
- **F1:** 2 × (Precisão × Recall) / (Precisão + Recall) = 2 × (0,90 × 0,90) / 1,80 = **0,90 (90%)**.

### b) Calcule a acurácia global e explique a diferença entre média macro e média ponderada.

**Resposta:**

A acurácia global é a soma dos valores da diagonal principal da matriz de confusão dividida pelo total de flores:

Acurácia = (10 + 9 + 9) / 30 = 28 / 30 = **0,933 (93,3%)**.

A **média macro** calcula a média das métricas de todas as classes, atribuindo o mesmo peso a cada classe. A **média ponderada** considera a quantidade de exemplos de cada classe como peso.

Neste caso, ambas são iguais: para precisão, recall e F1, as métricas por classe são 1,00 para setosa e 0,90 para versicolor e virginica. Como há 10 flores de cada espécie, a média macro e a ponderada resultam em **0,933 (93,3%)**.

### c) A AUC macro (OvR) foi 0,993 para o k-NN e 0,950 para a árvore. O que a AUC mede? Por que ela não depende de um limiar?

**Resposta:**

A AUC mede a capacidade do modelo de distinguir as classes, avaliando a relação entre a taxa de verdadeiros positivos (recall) e a taxa de falsos positivos em diferentes limiares de decisão, por meio da curva ROC.

Ela não depende de um único limiar porque considera o desempenho ao longo de vários valores possíveis de corte.

O k-NN apresentou AUC de **0,993**, enquanto a árvore apresentou **0,950**. Portanto, nesse critério, o k-NN demonstrou maior capacidade de discriminação entre as classes.

### d) Com custo 5 por FN e 1 por FP, calcule o custo total nos limiares 0,50 (2 FN e 1 FP) e 0,70 (6 FN e 0 FP). Qual é o limiar teórico FP/(FP + FN)?

**Resposta:**

O custo total é calculado multiplicando a quantidade de cada tipo de erro pelo seu respectivo custo:

- **Limiar 0,50:** 5 × 2 FN + 1 × 1 FP = 10 + 1 = **11**.
- **Limiar 0,70:** 5 × 6 FN + 1 × 0 FP = 30 + 0 = **30**.

Para calcular o limiar teórico, utilizamos os custos dos erros:

Limiar = custo do FP / (custo do FP + custo do FN)

Limiar = 1 / (1 + 5) = 1 / 6 = **0,167 (16,7%)**.

Esse valor indica que, como o falso negativo é mais caro, o limiar teórico deve ser mais baixo para reduzir a chance de deixar passar uma virginica.


[↑ Voltar ao índice](#indice)

---

<a id="questao-12"></a>
## Questão 12

### a) Com os cinco erros mostrados, calcule o MAE e o RMSE dessas cinco flores. Por que o RMSE é maior que o MAE?

**Resposta:**

Os erros são: −0,161; 0,001; 0,028; −0,274; 0,012.

**Cálculo do MAE:**

MAE = (|−0,161| + |0,001| + |0,028| + |−0,274| + |0,012|) / 5

MAE = (0,161 + 0,001 + 0,028 + 0,274 + 0,012) / 5

MAE = 0,476 / 5 = **0,0952 cm**.

**Cálculo do RMSE:**

RMSE = √[(−0,161)² + (0,001)² + (0,028)² + (−0,274)² + (0,012)²] / 5

RMSE = √(0,101926 / 5)

RMSE = √0,0203852 ≈ **0,1428 cm**.

O RMSE é maior que o MAE porque eleva os erros ao quadrado antes de calcular a média, dando peso maior aos erros de maior magnitude.

### b) Interprete R² = 0,982 e explique como ele é calculado a partir das somas de quadrados.

**Resposta:**

O R² = 0,982 indica que o modelo explica **98,2% da variação** dos valores reais em relação à média. Os 1,8% restantes não são explicados pelo modelo.

Ele é calculado pela relação entre a soma dos quadrados dos resíduos (SQres) e a soma total dos quadrados (SQtot):

R² = 1 − (SQres / SQtot).

Isso indica um excelente ajuste do modelo aos dados avaliados.

### c) Na tabela, a acurácia do k-NN variou de 0,833 a 1,000. Quantas flores a mais ou a menos isso representa em 30? Que lição o notebook tira?

**Resposta:**

A diferença entre as acurácias é:

1,000 − 0,833 = 0,167.

Em um conjunto de 30 flores:

0,167 × 30 ≈ **5 flores**.

Portanto, essa variação representa aproximadamente cinco flores classificadas corretamente a mais ou a menos, dependendo da divisão dos dados.

Isso mostra que, em conjuntos pequenos, poucas classificações podem alterar significativamente a acurácia. Por isso, não devemos confiar em apenas uma divisão de treino e validação; a validação cruzada fornece uma avaliação mais estável.

### d) Na validação cruzada de 5 dobras (120 flores), a logística teve acurácia média 0,958 (desvio 0,029) e o k-NN 0,925 (desvio 0,019); na validação única, o k-NN tinha 0,967. O que isso mostra? Quantas flores há em cada dobra?

**Resposta:**

Isso mostra que o resultado de uma única divisão pode ser diferente do desempenho médio obtido na validação cruzada. Embora o k-NN tenha alcançado 0,967 na validação única, sua média na validação cruzada foi 0,925. A regressão logística apresentou média maior, de 0,958.

Na validação cruzada de 5 dobras, as 120 flores são divididas em cinco partes:

120 ÷ 5 = **24 flores por dobra**.

Assim, cada dobra contém 24 flores para validação e as outras 96 são utilizadas para treinamento naquela rodada.


[↑ Voltar ao índice](#indice)

---

<a id="questao-13"></a>
## Questão 13

### a) Diagnostique as profundidades 1 e 6 (underfitting, equilíbrio ou overfitting) e calcule a distância treino − validação de cada uma.

**Resposta:**

- **Profundidade 1 — Underfitting (subajuste):** o modelo é excessivamente simples e apresenta desempenho baixo tanto no treino (0,633) quanto na validação (0,617). A distância é: 0,633 − 0,617 = **0,016**.
- **Profundidade 6 — Overfitting (sobreajuste):** o modelo ajusta-se muito aos dados de treino (0,890), mas perde capacidade de generalização na validação (0,725). A distância é: 0,890 − 0,725 = **0,165**.

### b) Por que o Lasso foi melhor que a regressão linear simples e o Ridge (alpha = 10) na demonstração com ruído? Por que isso não significa que o Lasso seja melhor no projeto real?

**Resposta:**

O Lasso (regularização L1) obteve o melhor R² de validação (**0,962**) porque pode zerar exatamente os coeficientes de variáveis pouco relevantes, realizando seleção de variáveis. Na demonstração, reduziu o número de coeficientes diferentes de zero de 23 para 9.

A regressão linear sem regularização manteve os 23 coeficientes, incluindo variáveis de ruído. Já o Ridge (alpha = 10) apenas reduziu o tamanho dos coeficientes, sem zerá-los, e apresentou R² de validação de **0,888**, indicando que essa penalização prejudicou o ajuste nesse experimento.

Isso não significa que o Lasso seja sempre melhor no projeto real, pois o resultado depende dos dados, das variáveis disponíveis e da validação utilizada. A demonstração com ruído artificial não garante que o mesmo comportamento será observado em dados reais.

### c) A logística (0,958) ficou abaixo do SVM (0,972). Por que o modelo final é mesmo a regressão logística? Aplique a regra "dentro de 1 desvio do melhor".

**Resposta:**

O SVM apresentou a maior acurácia média (0,972), com desvio-padrão de 0,026. Pela regra prática de ficar dentro de um desvio-padrão do melhor resultado:

0,972 − 0,026 = **0,946**.

A regressão logística obteve 0,958, portanto está acima de 0,946 e atende ao critério. Como é o modelo de menor complexidade (nível 1), aplica-se o princípio da parcimônia: escolhe-se o modelo mais simples, mais fácil de interpretar e com desempenho dentro da faixa aceita pela regra.

Essa regra é um critério prático de seleção de modelos, não uma demonstração formal de equivalência estatística.

### d) No teste, a acurácia foi 0,933 (IC 95% de 0,83 a 1,00). A meta (>= 0,93) foi atingida por qual margem? Por que o teste só pode ser aberto uma vez?

**Resposta:**

A meta era acurácia igual ou superior a 0,930. O resultado obtido foi 0,933.

Margem = 0,933 − 0,930 = **0,003**, ou seja, **0,3 ponto percentual** acima da meta.

O conjunto de teste deve ser aberto apenas uma vez para evitar vazamento de dados e que o modelo seja ajustado repetidamente com base nos resultados desse conjunto. Assim, preserva-se uma avaliação final mais imparcial da capacidade de generalização do modelo.


[↑ Voltar ao índice](#indice)

---

<a id="questao-14"></a>
## Questão 14

### a) Descreva os passos do algoritmo K-Means implementado no notebook.

**Resposta:**

1. Escolher os **k centróides iniciais**.
2. Atribuir cada ponto ao centróide mais próximo, utilizando a distância euclidiana.
3. Recalcular cada centróide pela média dos pontos pertencentes ao grupo.
4. Repetir os passos de atribuição e atualização dos centróides até atingir a convergência.

### b) O que é a inércia? Por que as variáveis foram padronizadas antes do agrupamento?

**Resposta:**

A inércia é a soma das distâncias quadráticas dos pontos até seus respectivos centróides. Ela mede a compactação dos clusters: quanto menor a inércia, mais próximos os pontos estão dos centróides.

A padronização evita que variáveis com escalas ou amplitudes maiores dominem o cálculo da distância euclidiana. Assim, as quatro medidas podem contribuir de forma comparável para o agrupamento.

### c) Por que a inicialização "random" teve inércia máxima de 192,037, enquanto a mínima foi 140,966? Que regra prática o notebook recomenda?

**Resposta:**

Na inicialização aleatória (*random*), os centróides iniciais podem ficar mal posicionados. Isso pode levar o algoritmo a convergir para mínimos locais diferentes, alguns com agrupamentos menos compactos. Por isso, a inércia máxima chegou a **192,037**, enquanto a mínima foi **140,966**.

A regra prática é utilizar a inicialização **k-means++** e realizar múltiplas reinicializações (parâmetro n_init), selecionando a solução com a menor inércia.

### d) Explique o ARI (0 a 1) e por que a espécie só é usada no final.

**Resposta:**

O ARI (*Adjusted Rand Index*) mede a concordância entre os agrupamentos gerados pelo algoritmo e as classes reais, descontando a concordância que poderia ocorrer ao acaso. Um valor próximo de **0** indica concordância semelhante à aleatória, enquanto **1** indica concordância perfeita.

A variável espécie só é utilizada no final porque o K-Means é um algoritmo não supervisionado: ele deve formar os grupos utilizando apenas as características das flores. Os rótulos reais são usados depois para avaliar externamente a qualidade dos agrupamentos, sem influenciar sua formação.


[↑ Voltar ao índice](#indice)

---

<a id="questao-15"></a>
## Questão 15

### a) Qual k a silhueta aponta como o melhor? Por que o notebook escolheu k = 3? Qual a lição?

**Resposta:**

A silhueta é maior em **k = 2 (0,580)**: há um grupo muito bem separado (setosa) e outro maior (versicolor + virginica, que se sobrepõem).

Escolheu-se k = 3 por razão de domínio (distinguir as três espécies), sabendo que o par versicolor/virginica não se separa de forma nítida.

A lição é que os indicadores orientam, mas a decisão final combina números e conhecimento do problema.

### b) Calcule a pureza do agrupamento com k = 3, rotulando cada grupo pela espécie majoritária.

**Resposta:**

(50 + 39 + 36) / 150 = 125/150 = **0,833**.

A pureza é de **83,3%**. Os 25 erros estão no par versicolor/virginica.

### c) A inércia de k = 2 para k = 3 caiu quanto? E de 3 para 4? Por que a inércia sozinha não serve para escolher k?

**Resposta:**

- De k = 2 para k = 3: 223,732 − 140,966 = **82,766**.
- De k = 3 para k = 4: 140,966 − 114,618 = **26,348**.

O “cotovelo” está em k = 3. A inércia sempre diminui quando k aumenta (com k = n seria zero). Por isso, é preciso observar a queda e utilizar outros critérios, como silhueta, Davies-Bouldin e Calinski-Harabasz.

### d) Por que a padronização piorou o ARI e a silhueta neste caso? Qual cuidado geral decorre disso?

**Resposta:**

Todas as medidas já estão em centímetros e em escalas parecidas. Ao padronizar, a largura da sépala (que pouco separa as espécies) passa a pesar tanto quanto as medidas da pétala (que separam muito).

A regra geral é: **padronize, mas confira os resultados**. Não existe uma receita única para todos os conjuntos de dados.


[↑ Voltar ao índice](#indice)

---

<a id="questao-16"></a>
## Questão 16

### a) Por que a ligação single teve a maior silhueta (0,503) mesmo sendo a pior na prática? O que o dendrograma mostra?

**Resposta:**

A ligação single une flores em corrente e isola pontos extremos, podendo formar um grupo com apenas uma flor. Esses grupos minúsculos inflam a silhueta; portanto, um número isolado pode enganar.

O dendrograma mostra a sequência de fusões e a altura em que ocorrem. Cortá-lo em uma determinada altura define o número de grupos.

### b) No DBSCAN, o que são eps e min_samples? Por que eps = 0,3 foi rejeitado e eps = 0,7 escolhido? Verifique a porcentagem de ruído de eps = 0,7.

**Resposta:**

- **eps:** raio da vizinhança.
- **min_samples:** número mínimo de pontos na vizinhança para um ponto ser considerado “central”. Pontos sem vizinhança suficiente são classificados como ruído.
- **eps = 0,3:** 120 de 150 pontos = **80% de ruído**, sendo inaceitável.
- **eps = 0,7:** 8 de 150 pontos = **5,3% de ruído** e dois grupos. Atende à regra de pelo menos dois grupos e no máximo 10% de ruído.

### c) Em luas e círculos (conjuntos artificiais), o K-Means teve ARI de 0,247 e −0,003, enquanto o DBSCAN teve 1,000. Explique.

**Resposta:**

O K-Means assume grupos esféricos ou convexos em torno de centroides. Por isso, não separa bem formas curvas ou aninhadas; nos círculos, o ARI próximo de zero equivale a um resultado semelhante ao acaso.

O DBSCAN agrupa por densidade, aceita formatos livres e identifica pontos de ruído. Portanto, consegue reconhecer melhor as formas de luas e círculos. Não existe um método melhor para todos os casos.

### d) Nas íris, qual método você recomendaria para descrever “três espécies” e qual para descrever a estrutura natural dos dados? Justifique.

**Resposta:**

- **Para três grupos descritíveis:** K-Means (k = 3), com ARI de 0,620, ou hierárquico Ward, com ARI de 0,615. Ambos produzem grupos de tamanhos parecidos e fáceis de explicar.
- **Para a estrutura natural:** DBSCAN (eps = 0,7), pois revela dois blocos: setosa e o conjunto versicolor + virginica, coerente com a estrutura de densidade dos dados.

A escolha deve considerar o formato esperado dos grupos, o tamanho da base e a necessidade de explicar o resultado.


[↑ Voltar ao índice](#indice)

---

<a id="questao-17"></a>
## Questão 17

### a) Quantos componentes são necessários para manter pelo menos 99% da variância? O que se perde ao resumir as quatro medidas em dois componentes?

**Resposta:**

São necessários **três componentes**, que mantêm 99,48% da variância.

Com dois componentes, mantêm-se 95,80% da variância e perdem-se 4,20%. A acurácia da regressão logística cai de 0,958 para 0,917, pois alguma informação útil para separar versicolor e virginica fica nos componentes descartados.

### b) Interprete PC1 e PC2 a partir das cargas.

**Resposta:**

- **PC1:** comp_petala, larg_petala e comp_sepala têm o mesmo sinal e pesos parecidos. É um eixo de “tamanho geral da flor” e explica 72,77% da variância.
- **PC2:** é dominado por larg_sepala (carga 0,926), separando flores de sépala larga e estreita, independentemente do tamanho.

### c) Cite três cuidados ao usar o t-SNE. Escolher a perplexity 20 só porque a trustworthiness foi maior é suficiente?

**Resposta:**

Três cuidados:

1. Executar com mais de uma perplexity e mais de uma semente.
2. Não medir ou interpretar literalmente as distâncias entre grupos.
3. Não utilizar o t-SNE como entrada de modelos preditivos; sua finalidade aqui é visualização.

Não é suficiente escolher perplexity 20 apenas por apresentar trustworthiness maior. As diferenças observadas são pequenas (0,990 contra 0,987); a figura e a estabilidade entre sementes também devem ser avaliadas.

### d) O que significa a queda da razão (maior − menor)/menor das distâncias de 289,739 (2 dimensões) para 0,158 (1.000 dimensões)?

**Resposta:**

Em muitas dimensões, as distâncias entre pontos ficam quase iguais. Assim, a diferença entre “perto” e “longe” perde significado, fenômeno conhecido como concentração de distâncias.

Métodos baseados em distância, como k-NN, K-Means e DBSCAN, podem perder qualidade. Por isso, são utilizadas técnicas de seleção de variáveis e redução de dimensionalidade, como PCA. No conjunto Iris há apenas quatro dimensões, então esse problema não aparece de forma relevante.


[↑ Voltar ao índice](#indice)

---

<a id="questao-18"></a>
## Questão 18

### a) Quantos valores distintos de acurácia aparecem sem semente e com semente? Por que fixar a semente é indispensável para reproduzir um resultado?

**Resposta:**

Sem semente aparecem **dois valores distintos** (0,933 e 0,900). Com semente aparece **um único valor**.

A semente fixa os sorteios (divisões, bootstrap e inicializações). Sem ela, o mesmo código pode produzir resultados diferentes em cada execução, dificultando a reprodução do estudo.

### b) Liste os seis arquivos da pasta entrega_projeto_iris/ e a função de cada um. Cite um item que deve ir no .gitignore e um que nunca pode subir ao GitHub.

**Resposta:**

| Arquivo | Função |
|---|---|
| README.md | Documentação do projeto |
| iris.csv | Dados utilizados |
| metricas.json | Números e métricas do teste |
| modelo_classificacao.joblib | Modelo de classificação salvo |
| modelo_regressao.joblib | Modelo de regressão salvo |
| requirements.txt | Versões das bibliotecas utilizadas |

No .gitignore podem ficar itens como __pycache__/, .ipynb_checkpoints/ ou *.joblib (quando os modelos forem grandes).

Nunca devem ser enviados ao GitHub senhas, chaves de API ou dados pessoais reais protegidos pela LGPD.

### c) Compare as três importâncias da tabela. Elas concordam? Por que podem discordar e por que importância não é causa?

**Resposta:**

Concordam no essencial: larg_petala e comp_petala lideram em todos os métodos. A ordem de larg_sepala e comp_sepala varia; a logística dá mais peso a comp_sepala, enquanto a floresta quase ignora larg_sepala.

Cada método responde a uma pergunta diferente: coeficiente padronizado, divisões da árvore e queda de desempenho ao embaralhar a coluna.

Importância mostra o que o modelo utiliza, não o que “faz” a flor ser de uma espécie. Variáveis correlacionadas podem dividir a importância entre si.

### d) Calcule a acurácia global em validação cruzada e o recall de cada espécie. Onde estão os erros e o que o projeto deve fazer com eles?

**Resposta:**

- **Acurácia:** (40 + 38 + 37) / 120 = 115/120 = **0,958**.
- **Recall da setosa:** 40/40 = **1,000**.
- **Recall da versicolor:** 38/40 = **0,950**.
- **Recall da virginica:** 37/40 = **0,925**.

Os cinco erros estão no par versicolor/virginica; não houve erro na setosa. A ação recomendada é encaminhar os casos dessa região, especialmente os de baixa confiança, para conferência do botânico.


[↑ Voltar ao índice](#indice)

---

<a id="questao-19"></a>
## Questão 19

### a) A partir da tabela, calcule o total de flores, de acertos e de erros e a acurácia geral. Em quais faixas estão os erros?

**Resposta:**

- **Total de flores:** 3 + 25 + 44 + 48 = **120**.
- **Total de acertos:** 1 + 22 + 44 + 48 = **115**.
- **Total de erros:** **5** (dois na faixa abaixo de 0,60 e três na faixa de 0,60 a 0,80).
- **Acurácia:** 115/120 = **0,958**.

### b) Proponha a regra “confiança < 0,80 vai ao botânico”. Quantas flores seriam encaminhadas e qual é o custo dessa regra?

**Resposta:**

Seriam encaminhadas 3 + 25 = **28 flores**, o que representa **23,3%** da base (28/120).

A regra captura os **5 dos 5 erros**. O custo é que o botânico precisaria conferir aproximadamente uma em cada quatro flores. A maioria dessas 28 flores estava correta: 23 acertos entre as 28 encaminhadas.

O limite de 0,80 é uma proposta didática e deve ser discutido com os profissionais que utilizarão o modelo.

### c) Escreva um resumo de até cinco linhas, sem jargão, para um gestor, usando os números do notebook.

**Resposta modelo:**

“Medimos 150 flores de íris (três espécies) e treinamos modelos para descobrir a espécie pelas medidas. Em 30 flores nunca vistas, o melhor modelo acertou cerca de 93% (intervalo provável: 83% a 100%). A setosa é fácil de identificar; o difícil é separar versicolor de virginica. Como a base é pequena, casos duvidosos devem ser conferidos por um especialista.”

### d) Aplique a rubrica do ensaio a uma equipe com notas 4, 3, 3 e 4 e converta para nota de 0 a 10. Mostre a fórmula.

**Resposta:**

Fórmula: Nota = (soma das notas / (4 × número de critérios)) × 10

Substituindo:

Nota = (4 + 3 + 3 + 4) / (4 × 4) × 10  
Nota = 14 / 16 × 10 = 8,75

Arredondando para uma casa decimal, a nota é **8,8**.


[↑ Voltar ao índice](#indice)

---

<a id="questao-20"></a>
## Questão 20

### a) Calcule a nota de uma equipe com notas 3, 4, 4, 3, 2 e 4 (na ordem dos critérios acima).

**Resposta:**

A nota é calculada multiplicando cada nota da equipe pelo peso do critério, dividido por 4:

- Domínio técnico: (3/4) × 2,5 = **1,875**.
- Clareza e linguagem: (4/4) × 2,0 = **2,000**.
- Uso do tempo: (4/4) × 1,5 = **1,500**.
- Qualidade dos visuais: (3/4) × 1,5 = **1,125**.
- Respostas às perguntas: (2/4) × 1,5 = **0,750**.
- Trabalho em equipe: (4/4) × 1,0 = **1,000**.

Somando os resultados:

1,875 + 2,000 + 1,500 + 1,125 + 0,750 + 1,000 = **8,25 pontos em 10**.

### b) Verifique se o roteiro de 10 minutos (1,0; 1,5; 2,0; 2,0; 1,5; 1,5; 0,5 min) soma o tempo. Se a equipe estourar 1 minuto, qual bloco você encurtaria e por quê?

**Resposta:**

Somando os tempos:

1,0 + 1,5 + 2,0 + 2,0 + 1,5 + 1,5 + 0,5 = **10,0 minutos**.

Portanto, o roteiro está dentro do tempo previsto. Se a equipe ultrapassar o limite em 1 minuto, uma opção é encurtar o bloco de **dados e preparação** ou o de **grupos naturais**, mantendo os resultados do teste e as limitações do modelo, que são informações essenciais para a apresentação.

### c) No Canvas previsto × realizado, todas as metas foram atingidas? Aponte a mais frágil e diga o que a equipe deve declarar à plateia.

**Resposta:**

Sim. Todas as metas foram atingidas:

- **Acurácia:** 0,933 ≥ 0,930.
- **Menor recall por espécie:** 0,900 ≥ 0,900.
- **R² da regressão:** 0,970 ≥ 0,900.

As metas mais frágeis são a acurácia e o menor recall por espécie, pois foram atingidas com pouca margem. Com uma classificação correta a menos no teste, a acurácia cairia de 28/30 (0,933) para 27/30 (0,900). Da mesma forma, se uma espécie tivesse um acerto a menos, seu recall cairia de 9/10 (0,900) para 8/10 (0,800).

A equipe deve declarar essa limitação à plateia e apresentar também o intervalo de confiança de 95% da acurácia (**0,83 a 1,00**), em vez de informar somente o valor pontual de 0,933. O intervalo é amplo porque o conjunto de teste contém apenas 30 flores.

### d) Responda, como equipe, à pergunta da plateia: "Por que escolheram o modelo mais simples?" Use os números da comparação de modelos (Tabela 13.7).

**Resposta:**

O SVM (busca em grade) apresentou a maior acurácia média, de **0,972 ± 0,026**. Entretanto, a regressão logística obteve **0,958 ± 0,031**, resultado que está dentro da faixa definida pela regra de um desvio-padrão abaixo do melhor modelo:

0,972 − 0,026 = **0,946**.

Como 0,958 é maior que 0,946, a regressão logística atende ao critério. Entre modelos com desempenho dentro dessa faixa, escolhemos o de menor complexidade (nível 1), por ser mais simples de interpretar, manter e justificar aos usuários, além de reduzir a complexidade desnecessária do projeto.


[↑ Voltar ao índice](#indice)

---


## Observação final

Este documento reúne as respostas das questões 1 a 20 com base nos materiais enviados e na avaliação AV03. As questões 6, 7 e 11 a 14 foram completadas a partir dos enunciados da avaliação; as respostas da questão 20 também foram incorporadas.
