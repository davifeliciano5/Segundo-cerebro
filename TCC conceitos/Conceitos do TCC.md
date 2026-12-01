---
title: Conceitos do TCC – Normalização de Dados e KNN
tags:
  - tcc
  - machine-learning
  - knn
  - normalizacao
  - estatistica
  - deteccao-de-fraudes
aliases:
  - Glossário do TCC
  - Conceitos TCC
---

# Conceitos do TCC – Normalização de Dados e KNN

> [!info] Sobre esta nota
> Explicação de todos os conceitos abordados no TCC *"Técnicas de Normalização de Dados e o Desempenho do Algoritmo KNN: um estudo comparativo aplicado à detecção de fraudes em cartões de crédito"*. Sempre que possível, os exemplos usam os números do próprio trabalho.

## Sumário

1. [[#1. Fundamentos de aprendizado de máquina]]
2. [[#2. Pipeline de preparação de dados]]
3. [[#3. Escalonamento, normalização e padronização]]
4. [[#4. Estatística descritiva]]
5. [[#5. O algoritmo KNN]]
6. [[#6. Desbalanceamento de classes e SMOTE]]
7. [[#7. Métricas de avaliação]]
8. [[#8. Metodologia de pesquisa e experimentação]]
9. [[#9. Estatística inferencial (os testes)]]
10. [[#10. Ferramentas e implementação]]
11. [[#11. O conjunto de dados]]
12. [[#12. Conceitos da discussão e dos trabalhos relacionados]]

---

## 1. Fundamentos de aprendizado de máquina

### Inteligência Artificial (IA) e Aprendizado de Máquina (ML)
IA é a área que busca fazer computadores realizarem tarefas que antes dependiam de pessoas. ML é a parte da IA em que o sistema **aprende padrões a partir de dados**, em vez de alguém programar regras explícitas como "se o valor for maior que X, é fraude".

### Aprendizado supervisionado
O modelo é treinado com exemplos que já têm a resposta (o **rótulo**). No TCC, cada transação vem com `Class = 0` (legítima) ou `Class = 1` (fraude), e o modelo aprende a prever esse rótulo em transações novas.

### Classificação binária
É uma tarefa supervisionada com apenas duas classes possíveis: fraude ou não fraude.

### Atributos (features) e vetor de atributos
São as variáveis de entrada que descrevem cada exemplo. Cada transação é um vetor de 30 números: `Time`, `Amount` e `V1` a `V28`. Também se chamam *variáveis preditoras*.

### Generalização
É a capacidade do modelo de acertar em dados que ele **não viu** no treino. Esse é o objetivo real; ir bem só no treino não serve.

### Overfitting e underfitting
- **Overfitting (sobreajuste):** o modelo "decora" o treino, inclusive o ruído, e generaliza mal.
- **Underfitting (subajuste):** o modelo é simples demais e não capta o padrão.
- No KNN, um *k* pequeno puxa para o overfitting e um *k* grande puxa para o underfitting.

---

## 2. Pipeline de preparação de dados

### Pipeline
É a sequência de transformações aplicadas aos dados brutos até chegarem ao modelo: carregar os dados, explorar, tratar valores ausentes e outliers, escalonar e, por fim, treinar.

No experimento: **escalonador → SMOTE → KNN**.

### Análise exploratória de dados
É a etapa de olhar os dados antes de modelar: estatísticas, gráficos, distribuições e problemas como duplicatas. Foi nela que se descobriu a assimetria de `Amount`, a escala de `Time` e as 1.081 linhas duplicadas.

### Vazamento de dados (data leakage)
Acontece quando informação do conjunto de **teste** "vaza" para o **treino** e deixa as métricas artificialmente boas.

> [!example] Exemplos no TCC
> - Normalizar o conjunto inteiro antes de separar treino e teste faz com que a média, o mínimo e o máximo já "conheçam" o teste.
> - Duplicatas divididas entre treino e teste fazem o KNN encontrar um vizinho a **distância zero**, ou seja, a resposta já está no treino.
>
> Por isso as duplicatas foram removidas antes da divisão e o pipeline foi ajustado separadamente em cada fold.

### fit e transform
- `fit`: aprende os parâmetros (por exemplo, a média e o desvio padrão) usando **apenas o treino**.
- `transform`: aplica esses parâmetros ao treino e também ao teste.

### PCA (Análise de Componentes Principais)
Cria novos eixos, as **componentes principais**, que são combinações lineares das variáveis originais. Esses eixos são ortogonais entre si e ordenados da direção de maior variância para a de menor. No dataset, a PCA serviu para **anonimizar** as variáveis originais (`V1` a `V28`).

> [!important] Ponto central para o TCC
> - As componentes têm **média zero**, ou seja, estão *centralizadas*.
> - Elas **não** têm variância 1, ou seja, não estão *padronizadas*. O desvio padrão de V1 é 1,96 e o de V28 é 0,33, então V1 pesa cerca de **6×** mais na distância.
> - Isso justifica normalizar também `V1` a `V28`.

### Combinação linear e ortogonalidade
- **Combinação linear:** uma soma de variáveis multiplicadas por pesos.
- **Eixos ortogonais:** eixos perpendiculares, que não carregam informação redundante entre si.

---

## 3. Escalonamento, normalização e padronização

Na prática esses termos são usados como sinônimos, mas o TCC os distingue:

| Termo | Significado |
|---|---|
| **Escalonamento (scaling)** | Termo geral para qualquer transformação que mude a magnitude dos valores |
| **Normalização** (sentido estrito) | Leva os valores para um intervalo fixo, geralmente $[0, 1]$ |
| **Padronização (standardization)** | Deixa os valores com média 0 e desvio padrão 1, sem limitar a um intervalo |

**Por que isso importa?** Sem esse ajuste, variáveis com números grandes dominam as que têm números pequenos. É o caso de `Time`, que vai até 172.792, frente às componentes PCA, que ficam na casa das unidades.

### Transformação linear
Multiplica e soma constantes ($x' = a \cdot x + b$). Ela **preserva a forma da distribuição**: uma variável assimétrica continua assimétrica. Min-Max, Z-Score e Robust Scaler são lineares por coluna.

### Por coluna × por linha
- **Por coluna:** Min-Max, Z-Score e Robust Scaler calculam parâmetros para cada variável.
- **Por linha:** a Normalização L2 trabalha em cada transação separadamente.

### As quatro técnicas

#### Min-Max Scaling (`MinMaxScaler`)

$$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

- Leva cada variável para $[0, 1]$.
- **Ponto fraco teórico:** sensibilidade a outliers. Um único valor extremo vira o máximo e comprime todos os outros. Como o máximo de `Amount` é \$ 25.691, cerca de 99% das transações ficaram entre 0 e 0,04.
- **O que o TCC mostrou:** essa compressão **não prejudicou** o KNN. Ela diminuiu o peso de `Amount` na distância, e `Amount` não separa bem as classes.

#### Padronização Z-Score (`StandardScaler`)

$$x' = \frac{x - \mu}{\sigma}$$

- $\mu$ é a média e $\sigma$ é o desvio padrão. O resultado tem média 0 e desvio 1.
- É associada à distribuição normal porque, nesse caso, o z-score tem leitura probabilística direta. Mas a técnica **não exige** normalidade.
- **O que o TCC mostrou:** a cauda pesada de `Amount` **infla $\sigma$** (\$ 250), e por isso dividir por $\sigma$ comprime bastante `Amount`. A "falha" de normalidade acabou ajudando.

#### Robust Scaler (`RobustScaler`)

$$x' = \frac{x - Q_2}{Q_3 - Q_1}$$

- Usa a mediana ($Q_2$) e o IQR, que são **estatísticas robustas**, ou seja, estatísticas que os outliers quase não alteram.
- **O que o TCC mostrou:** robustez na estimativa **não é o mesmo** que comprimir os extremos. Como o IQR de `Amount` é pequeno (\$ 71,56), dividir por ele **amplia** os valores extremos. O máximo vai para cerca de **357**, contra cerca de 102 no Z-Score e 1 no Min-Max. `Amount` volta a dominar a distância.

#### Normalização L2 (`Normalizer`)

$$x' = \frac{x}{\lVert x \rVert_2}, \qquad \lVert x \rVert_2 = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2}$$

- Divide cada transação pelo próprio "comprimento", a **norma euclidiana**. Todos os pontos passam a ter comprimento 1 e ficam sobre uma **hiperesfera unitária**. O que importa passa a ser a *direção* do vetor, não o tamanho.
- É comum em processamento de texto.
- **O que o TCC mostrou:** como `Time` é enorme, a norma de cada transação é praticamente igual ao valor de `Time`. Isso acontece em 99,7% dos casos, em que `Time` responde por mais de 99% da norma ao quadrado. Na prática, todas as outras variáveis acabam divididas por `Time`, o que mistura o perfil da transação com o horário em que ela ocorreu.

---

## 4. Estatística descritiva

*(Referência: Tabela 4.1)*

| Conceito | Explicação |
|---|---|
| **Média** | Soma dividida pela quantidade. É muito puxada por valores extremos |
| **Mediana ($Q_2$)** | O valor do meio quando os dados são ordenados. Os extremos quase não a afetam |
| **Desvio padrão** | Dispersão média em torno da média. Também é inflado por extremos |
| **Quartis ($Q_1, Q_2, Q_3$)** | Valores que dividem os dados ordenados em quatro partes iguais (25%, 50% e 75%) |
| **IQR ($Q_3 - Q_1$)** | A dispersão dos 50% centrais. Ignora as caudas |
| **Percentil** | O percentil 99 é o valor abaixo do qual estão 99% dos dados (\$ 1.017,97 em `Amount`) |
| **Assimetria (skewness)** | Mede se a distribuição "puxa" para um lado. Vale 0 se for simétrica. `Amount` tem 16,98, uma assimetria forte à direita |
| **Curtose (excesso)** | Mede o "peso das caudas" em relação à normal, que vale 0. A de `Amount` é 845, ou seja, caudas extremamente pesadas |
| **Cauda pesada** | Quando valores extremos são muito mais frequentes do que numa normal |
| **Outlier (regra 1,5 × IQR)** | Qualquer valor abaixo de $Q_1 - 1{,}5 \cdot IQR$ ou acima de $Q_3 + 1{,}5 \cdot IQR$. Em `Amount`, isso dá 11,20% |
| **Distribuição bimodal** | Uma distribuição com dois picos. A de `Time` reflete os dois dias, com os vales nas madrugadas |
| **Distribuição normal** | A curva em forma de sino, simétrica |
| **Escala logarítmica** | Um eixo em que cada passo multiplica o valor (1, 10, 100…). Serve para mostrar juntos valores muito pequenos e muito grandes |
| **Amplitude** | Máximo menos mínimo. A Tabela 4.6 a usa para mostrar quanto `Amount` "pesa" depois de cada técnica |

> [!tip] Relação-chave
> O desvio padrão de `Amount` (\$ 250,12) é **3,5×** maior que o IQR (\$ 71,56). Por isso o Robust Scaler gera valores cerca de 3,5× maiores que o Z-Score.

---

## 5. O algoritmo KNN

### KNN (K-Vizinhos Mais Próximos)
Para classificar uma transação nova, o algoritmo encontra as *k* transações de treino **mais parecidas** com ela e atribui a classe da maioria. A ideia é que exemplos parecidos tendem a ter a mesma classe. Foi proposto por Cover e Hart (1967).

### Aprendizado baseado em instâncias (lazy learning)
O KNN não constrói um modelo no treino. Ele guarda os exemplos e faz todo o trabalho na hora de prever.

### Distância euclidiana

$$d(a,b) = \sqrt{\sum_{i=1}^{n} (a_i - b_i)^2}$$

- É a distância em "linha reta". Como as diferenças são elevadas ao quadrado e somadas, **a variável com números maiores domina o resultado**. Essa é a razão de todo o TCC.
- Sem normalização, os "vizinhos" de uma transação passam a ser as transações que aconteceram nos mesmos segundos, não as de perfil parecido.

### Hiperparâmetro *k*
É um valor escolhido antes do treino, não aprendido pelo modelo. Fixou-se $k = 5$ para que a normalização fosse a **única** coisa variando no experimento.

### Espaço de atributos e geometria
Cada transação é um ponto num espaço de 30 dimensões. Normalizar muda as distâncias entre os pontos e, portanto, **quem é vizinho de quem**.

### `predict_proba` e limiar de decisão
- A "probabilidade" que o KNN devolve é a **fração de vizinhos fraudulentos**.
- Com $k = 5$, ela só pode valer: 0; 0,2; 0,4; 0,6; 0,8 ou 1.
- **Limiar de 0,5:** a transação é classificada como fraude quando 3 ou mais dos 5 vizinhos são fraudes.

### Granularidade das probabilidades
Como só existem seis valores possíveis, as curvas ROC e PR ficam "quebradas", com milhares de **empates**. Esses empates limitam as métricas AUC.

### Pesos uniformes × `weights='distance'`
- **Uniforme:** todo vizinho vale um voto.
- **Por distância:** vizinhos mais próximos pesam mais, o que gera probabilidades mais variadas. Aparece como trabalho futuro.

---

## 6. Desbalanceamento de classes e SMOTE

### Desbalanceamento de classes
Acontece quando uma classe é muito mais rara que a outra. No dataset, **0,17%** das transações são fraudes, cerca de 1 para cada 578 legítimas.

### Paradoxo da acurácia
Um modelo que diz "nunca é fraude" acerta **99,83%** das vezes sem detectar nenhuma fraude. Por isso a acurácia não serve aqui.

### Prevalência
É a proporção de positivos nos dados (0,0017). Ela é a referência de AUC-PR para um classificador aleatório.

### Oversampling, undersampling e ponderação de classes
- **Oversampling:** aumenta a classe rara.
- **Undersampling:** reduz a classe comum.
- **Ponderação de classes:** dá mais peso aos erros na classe rara, sem criar nem remover dados.

### SMOTE (Synthetic Minority Oversampling Technique)
Para cada fraude, o SMOTE encontra os 5 vizinhos fraudulentos mais próximos, sorteia um deles e cria uma fraude **sintética** num ponto da reta entre os dois:

$$x_{\text{novo}} = x + \lambda \cdot (x_{\text{vizinho}} - x), \qquad \lambda \in [0, 1]$$

No TCC, o SMOTE foi aplicado até deixar as classes na proporção **1:1**, **apenas no treino**. Foi proposto por Chawla et al. (2002).

### Interação normalização × SMOTE
O próprio SMOTE usa distância euclidiana. Por isso, a normalização muda também **onde** as fraudes sintéticas são criadas. No espaço do Robust Scaler, essas fraudes se espalham ao longo do eixo de `Amount` e invadem regiões de transações legítimas, o que gera mais falsos positivos.

### Fator de confusão
É uma segunda variável que se mistura ao efeito que se quer medir. No experimento principal, não dá para separar o efeito da normalização sobre o KNN do efeito sobre o SMOTE. Por isso foi feito o cenário **sem SMOTE**.

### SMOTE como deslocamento do limiar
Equilibrar as classes no treino empurra a fronteira de decisão a favor da fraude, o que equivale a **baixar o limiar**. O resultado é mais revocação e mais alarmes falsos.

---

## 7. Métricas de avaliação

### Matriz de confusão

| | Previsto legítima | Previsto fraude |
|---|---|---|
| **Real legítima** | VN (verdadeiro negativo) | FP (falso positivo, alarme falso) |
| **Real fraude** | FN (falso negativo, fraude não detectada) | VP (verdadeiro positivo) |

### Precisão

$$\text{Precisão} = \frac{VP}{VP + FP}$$

De tudo o que o modelo chamou de fraude, quanto era fraude de fato? Mede o quanto o modelo evita alarmes falsos.
Exemplo (Min-Max): $393 / (393 + 443) \approx 0{,}47$.

### Revocação (Recall, sensibilidade)

$$\text{Revocação} = \frac{VP}{VP + FN}$$

De todas as fraudes reais, quantas o modelo pegou?
Exemplo (Min-Max): $393 / 473 \approx 0{,}83$.

### Trade-off precisão × revocação
Ganhar em uma costuma custar a outra. O Robust Scaler pegou 4 fraudes a mais que o Min-Max ao custo de 243 alarmes falsos a mais, cerca de **61 alarmes por fraude adicional**.

### F1-Score

$$F_1 = \frac{2 \cdot P \cdot R}{P + R}$$

É a **média harmônica** de precisão e revocação. Diferente da média comum, ela despenca se qualquer uma das duas for baixa. É o caso do controle: revocação 0,51 e precisão 0,016 dão F1 de 0,032.

### Curva ROC e AUC-ROC
A curva ROC mostra a taxa de verdadeiros positivos (a revocação) contra a taxa de falsos positivos para todos os limiares possíveis:

$$TFP = \frac{FP}{FP + VN}$$

- A AUC é a área sob essa curva: 1 é perfeito e 0,5 é aleatório.
- É **independente de limiar**.

> [!warning] Problema em dados desbalanceados
> O denominador da taxa de falsos positivos tem cerca de 28 mil legítimas por fold. Sessenta alarmes falsos a mais mudam essa taxa em apenas 0,2%, então a curva quase não se mexe. Por isso a ROC é **otimista** nesse cenário.

### Curva Precisão-Revocação (PR) e AUC-PR
Usa a precisão no lugar da taxa de falsos positivos. Como o denominador são as predições positivas, os alarmes falsos aparecem com força. É a métrica **mais informativa** em desbalanceamento extremo e é a recomendada pelos autores do dataset.

### Average Precision (Precisão Média)
É a forma usual de calcular a área sob a curva PR: a soma da precisão em cada ponto, ponderada pelo ganho de revocação.

$$AP = \sum_n (R_n - R_{n-1}) \cdot P_n$$

### Dominância de curvas (Davis e Goadrich, 2006)
Se um classificador é melhor que outro em toda a curva ROC, também é melhor em toda a curva PR. A diferença é que no espaço PR a vantagem fica muito mais visível.

### MCC (Coeficiente de Correlação de Matthews)
É uma métrica que usa as quatro células da matriz de confusão e é considerada mais equilibrada em desbalanceamento. Não foi usada no TCC e foi citada como limitação (Chicco e Jurman, 2020).

### Métricas de limiar fixo × métricas de ranqueamento
- **Limiar fixo:** precisão, revocação e F1 dependem do limiar de 0,5.
- **Ranqueamento:** as AUCs avaliam quão bem o modelo *ordena* fraudes acima de legítimas, considerando todos os limiares.

---

## 8. Metodologia de pesquisa e experimentação

### Pesquisa aplicada, quantitativa e experimental
- **Aplicada:** resolve um problema prático.
- **Quantitativa:** trabalha com números e métricas.
- **Experimental:** manipula uma variável e mede o efeito em condições controladas (Gil, 2002).

### Variável independente e variáveis dependentes
- **Independente:** o que é manipulado, ou seja, a técnica de normalização, com 5 níveis.
- **Dependentes:** o que é medido, ou seja, as métricas de desempenho.

### Grupo de controle
É a condição sem tratamento (sem normalização), que serve de linha de base. Sem ela, não dá para afirmar que a normalização *causa* melhora.

### Hipóteses
| Hipótese | Enunciado | Resultado |
|---|---|---|
| **H1** | A normalização melhora o KNN em relação aos dados brutos | ✅ Confirmada |
| **H2** | As técnicas produzem desempenhos estatisticamente diferentes | ⚠️ Confirmada parcialmente (não na Revocação) |
| **H3** | O Robust Scaler é a melhor técnica | ❌ Refutada |

### Validade interna
É a garantia de que a diferença observada vem mesmo da técnica e não de outro fator. Por isso todos os outros parâmetros ficaram fixos.

### Validação cruzada k-fold (10 folds)
Os dados são divididos em 10 partes. Em cada rodada, 9 partes servem de treino e 1 de teste, e a parte de teste vai mudando. Cada transação é testada **exatamente uma vez**. O resultado são 10 medidas por técnica em vez de uma só, o que permite calcular média e desvio padrão.

### Estratificada
Cada fold mantém a proporção original de fraudes, cerca de 47 em cada 28.373 transações. Sem isso, algum fold poderia ficar quase sem fraudes.

### Comparação pareada
Todas as técnicas foram testadas nos **mesmos** 10 folds. Assim, cada fold funciona como um "bloco", e é possível comparar a técnica A com a técnica B dentro do mesmo fold.

### Predições out-of-fold
São as probabilidades de cada transação obtidas quando ela estava no fold de teste. Juntando todas, foram montadas as curvas da Figura 4.7.

### Semente aleatória (`random_state = 42`)
Fixa o sorteio dos folds e do SMOTE para que o experimento possa ser **reproduzido** exatamente. Fixar a semente **não** equivale a repetir o experimento.

### Validação cruzada repetida e aninhada
- **Repetida (5×2, 10×10):** a validação inteira é executada várias vezes com sementes diferentes.
- **Aninhada:** um laço interno de validação ajusta os hiperparâmetros e um laço externo avalia o modelo.
- Ambas aparecem como trabalhos futuros.

---

## 9. Estatística inferencial (os testes)

### Hipótese nula ($H_0$)
É a suposição de "nenhuma diferença", que o teste tenta rejeitar.

### Valor-p
É a probabilidade de observar uma diferença pelo menos tão grande quanto a encontrada **se $H_0$ fosse verdadeira**. Quanto menor, mais evidência contra $H_0$.

### Nível de significância ($\alpha = 0{,}05$)
É o limite de decisão: se $p < 0{,}05$, a diferença é considerada estatisticamente significativa.

### Testes não paramétricos
São testes que não supõem que os dados sigam uma distribuição normal e trabalham com **postos (ranks)**, ou seja, com a posição ordenada dos valores. São adequados com apenas 10 observações (Demšar, 2006).

### Teste de Friedman
Em cada fold, as técnicas são ordenadas da melhor para a pior. O teste verifica se os postos médios diferem mais do que o acaso explicaria, com a estatística $\chi^2$ (qui-quadrado).
Ele responde **"pelo menos uma técnica é diferente?"**, mas não diz qual.

### Testes post hoc
São aplicados *depois* de um Friedman significativo, para descobrir quais pares diferem.

### Teste de Nemenyi
Compara todos os pares pelos postos médios. É **conservador**, ou seja, exige diferenças grandes para declarar significância. Por isso só confirmou as diferenças extremas.

### Teste de Wilcoxon dos postos sinalizados
Compara duas técnicas pareadas. Ele calcula a diferença em cada fold, ordena essas diferenças pelo tamanho e verifica se as positivas pesam mais que as negativas.

> [!note] Menor valor-p possível
> Com 10 folds, o menor valor-p possível é $2 / 2^{10} \approx 0{,}002$, que é o que acontece quando uma técnica vence nos 10 folds.

### Comparações múltiplas e correção de Holm
Ao fazer 10 testes com $\alpha = 0{,}05$, a chance de ao menos um falso positivo estatístico aumenta muito. O método de **Holm** ordena os valores-p e multiplica o menor por 10, o seguinte por 9, e assim por diante. Isso controla o **erro global** (family-wise error rate). É por isso que 0,002 vira cerca de 0,020 nas tabelas.

### Teste liberal × conservador
- **Liberal:** declara significância com facilidade demais.
- **Conservador:** declara significância com dificuldade.
- Os testes do TCC tendem a ser um pouco **liberais** porque os folds compartilham cerca de 89% do treino, o que viola a suposição de **independência** entre observações (Dietterich, 1998; Nadeau e Bengio, 2003).

### Teste t corrigido de Nadeau e Bengio
É uma versão do teste t que corrige essa dependência entre folds. Aparece como sugestão futura.

### Teste de McNemar
Compara dois classificadores numa **única** divisão treino/teste. Não se encaixa em 10 folds.

### Teste de Mann-Whitney
É um teste não paramétrico para dois grupos **independentes**. Foi usado para mostrar que `Amount` difere entre fraudes e legítimas ($p < 0{,}001$).

### Significância estatística × magnitude
Uma diferença pode ser significativa e pequena, ou grande e não significativa. Por isso os valores-p foram interpretados junto com o tamanho das diferenças.

---

## 10. Ferramentas e implementação

| Ferramenta | Papel no TCC |
|---|---|
| **Python 3.11** | A linguagem usada |
| **pandas** | Manipulação de tabelas (DataFrames): carregar o CSV, remover duplicatas, calcular estatísticas |
| **scikit-learn** | Escalonadores (`MinMaxScaler`, `StandardScaler`, `RobustScaler`, `Normalizer`), `KNeighborsClassifier`, `StratifiedKFold` e as métricas |
| **imbalanced-learn** | O `SMOTE` e um `Pipeline` que aceita etapas de reamostragem e as executa **só no fit**, nunca na predição |
| **SciPy** | Testes de Friedman e Wilcoxon |
| **statsmodels** | Correção de Holm |
| **scikit-posthocs** | Teste de Nemenyi |
| **matplotlib** | Os gráficos |

- **`passthrough`:** uma etapa do pipeline que não faz nada. Foi assim que o grupo de controle foi representado.
- **`clone`:** cria uma cópia "zerada" do escalonador a cada fold, para que nenhum parâmetro passe de um fold para outro.

> [!important] Por que o Pipeline do imbalanced-learn?
> Ele garante **por construção** que o teste nunca recebe fraudes sintéticas e que nenhuma informação do teste entra no escalonamento.

---

## 11. O conjunto de dados

- **Credit Card Fraud Detection (Kaggle / ULB):** 284.807 transações de cartões europeus em dois dias de setembro de 2013. Depois de remover as duplicatas, ficaram **283.726** transações, das quais **473** são fraudes.
- **`V1`–`V28`:** componentes de PCA, anônimas.
- **`Time`:** segundos desde a primeira transação do conjunto. É um **contador sequencial**, sem significado preditivo direto. Em produção não seria reproduzível, porque o mesmo valor nunca se repete.
- **`Amount`:** o valor da transação. Tem forte assimetria e as fraudes **não** são as mais caras: 36,8% delas têm valor de até \$ 1.
- **`Class`:** o rótulo (0 = legítima, 1 = fraude).
- **Representação cíclica da hora:** uma forma de transformar `Time` em "hora do dia", geralmente com seno e cosseno, para que 23h e 0h fiquem próximas. É a recomendação para uso real.

---

## 12. Conceitos da discussão e dos trabalhos relacionados

> [!abstract] Contribuição principal: robustez × compressão
> Estimar a escala de forma robusta, sem que os outliers distorçam os parâmetros, é diferente de **neutralizar os outliers no espaço transformado**. Para o KNN e o SMOTE, só a segunda propriedade importa.

- **Razão de amplitudes:** a amplitude de `Amount` dividida pela amplitude mediana das variáveis PCA (1× no Min-Max, cerca de 3× no Z-Score e cerca de 12× no Robust). Ela explica por que o Robust fica abaixo das outras duas.
- **Árvores de decisão (CART):** modelos que dividem os dados com perguntas do tipo "Amount > 50?". São **insensíveis à escala**, então a ampliação dos extremos pelo Robust Scaler não as afetaria.
- **Ensembles (comitês):** combinação de vários modelos.
- **SVM com kernel RBF e redes neurais:** outros algoritmos sensíveis à escala, sugeridos para trabalhos futuros.
- **Clipping:** limitar os valores a um teto, por exemplo cortando no percentil 99.
- **Transformação logarítmica:** aplicar $\log(x)$ para "achatar" uma cauda longa como a de `Amount`.
- **`QuantileTransformer`:** transforma cada variável com base nos seus quantis, levando-a a uma distribuição uniforme ou normal. Elimina a influência dos extremos.
- **Pareto scaling:** divide pela raiz do desvio padrão.
- **Decimal scaling:** divide por uma potência de 10.
- **MAD (desvio absoluto mediano):** uma medida robusta de dispersão, parecida com o IQR.
- **Ant Lion Optimization:** um algoritmo de otimização inspirado na natureza, usado por Singh e Singh (2020) para selecionar e ponderar atributos.
- **Calibração de probabilidades:** ajustar as probabilidades que o modelo devolve para que reflitam as frequências reais. Foi o tema do artigo original do dataset (Dal Pozzolo et al., 2015).
- **Data streams:** dados que chegam continuamente, como num sistema de fraude em produção.
- **Métricas de custo:** avaliar o modelo pelo custo financeiro dos erros, por exemplo quanto custa uma fraude não detectada e quanto custa investigar um alarme falso.

---

## Resumo dos resultados

| Técnica | Precisão | Revocação | F1 | AUC-PR | FP (10 folds) |
|---|---|---|---|---|---|
| Sem normalização | 0,016 | 0,509 | 0,032 | 0,030 | 14.515 |
| Min-Max | 0,475 | 0,831 | **0,603** | 0,616 | **443** |
| Z-Score | 0,466 | 0,837 | 0,597 | **0,618** | 460 |
| Robust Scaler | 0,367 | **0,839** | 0,510 | 0,528 | 686 |
| L2 | 0,274 | 0,820 | 0,408 | 0,451 | 1.056 |

> [!success] Mecanismos identificados
> 1. **Sem normalização:** `Time` domina a distância euclidiana.
> 2. **Robust Scaler:** dividir pelo IQR amplia os extremos de `Amount`, o que prejudica principalmente o SMOTE.
> 3. **L2:** a norma de cada transação é dominada por `Time`.
