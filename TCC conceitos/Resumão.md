### 1. Fundamentos de aprendizado de máquina

**Inteligência Artificial (IA) e Aprendizado de Máquina (ML).** IA é a área que busca fazer computadores realizarem tarefas que antes dependiam de pessoas. ML é a parte da IA em que o sistema aprende padrões a partir de dados, em vez de alguém programar regras explícitas como "se o valor for maior que X, é fraude".

**Aprendizado supervisionado.** O modelo é treinado com exemplos que já têm a resposta (o rótulo). No seu caso, cada transação vem com `Class = 0` (legítima) ou `Class = 1` (fraude), e o modelo aprende a prever esse rótulo em transações novas.

**Classificação binária.** É uma tarefa supervisionada com apenas duas classes possíveis: fraude ou não fraude.

**Atributos (features) e vetor de atributos.** São as variáveis de entrada que descrevem cada exemplo. Cada transação é um vetor de 30 números: Time, Amount e V1 a V28. Também se chamam _variáveis preditoras_.

**Generalização.** É a capacidade do modelo de acertar em dados que ele não viu no treino. Esse é o objetivo real; ir bem só no treino não serve.

**Overfitting e underfitting.** No overfitting (sobreajuste), o modelo "decora" o treino, inclusive o ruído, e generaliza mal. No underfitting (subajuste), o modelo é simples demais e não capta o padrão. No KNN, um k pequeno puxa para o overfitting e um k grande puxa para o underfitting.

---

### 2. Pipeline de preparação de dados

**Pipeline.** É a sequência de transformações aplicadas aos dados brutos até chegarem ao modelo: carregar os dados, explorar, tratar valores ausentes e outliers, escalonar e, por fim, treinar. No seu experimento o pipeline é **escalonador → SMOTE → KNN**.

**Análise exploratória de dados.** É a etapa de olhar os dados antes de modelar: estatísticas, gráficos, distribuições e problemas como duplicatas. Foi nela que você descobriu a assimetria de Amount, a escala de Time e as 1.081 linhas duplicadas.

**Vazamento de dados (data leakage).** Acontece quando informação do conjunto de teste "vaza" para o treino e deixa as métricas artificialmente boas. Há dois exemplos no seu trabalho:

- Normalizar o conjunto inteiro antes de separar treino e teste faz com que a média, o mínimo e o máximo já "conheçam" o teste.
- Duplicatas divididas entre treino e teste fazem o KNN encontrar um vizinho a distância zero, ou seja, a resposta já está no treino.

Por isso você removeu as duplicatas antes de dividir os dados e ajustou o pipeline separadamente em cada fold.

**fit e transform.** `fit` aprende os parâmetros (por exemplo, a média e o desvio padrão) usando **apenas o treino**. `transform` aplica esses parâmetros ao treino e também ao teste.

**PCA (Análise de Componentes Principais).** Cria novos eixos, as componentes principais, que são combinações lineares das variáveis originais. Esses eixos ficam ortogonais entre si e são ordenados da direção de maior variância para a de menor. No dataset, a PCA serviu para **anonimizar** as variáveis originais (V1 a V28). Para o seu trabalho, um ponto é central:

- As componentes têm **média zero**, ou seja, estão _centralizadas_.
- Elas **não** têm variância 1, ou seja, não estão _padronizadas_. O desvio padrão de V1 é 1,96 e o de V28 é 0,33, então V1 pesa cerca de seis vezes mais na distância. Isso justifica normalizar também essas variáveis.

**Combinação linear e ortogonalidade.** Uma combinação linear é uma soma de variáveis multiplicadas por pesos. Eixos ortogonais são perpendiculares, o que significa que não carregam informação redundante entre si.

---

### 3. Escalonamento, normalização e padronização

Na prática esses termos são usados como sinônimos, mas o TCC os distingue:

- **Escalonamento (scaling):** termo geral para qualquer transformação que mude a magnitude dos valores.
- **Normalização (sentido estrito):** leva os valores para um intervalo fixo, geralmente [0, 1].
- **Padronização (standardization):** deixa os valores com média 0 e desvio padrão 1, sem limitar a um intervalo.

**Por que isso importa?** Sem esse ajuste, variáveis com números grandes dominam as que têm números pequenos. É o caso de Time, que vai até 172.792, frente às componentes PCA, que ficam na casa das unidades.

**Transformação linear.** Multiplica e soma constantes (x' = a·x + b). Ela **preserva a forma da distribuição**: uma variável assimétrica continua assimétrica. Min-Max, Z-Score e Robust Scaler são lineares por coluna.

**Por coluna × por linha.** As três primeiras técnicas calculam parâmetros para cada variável (coluna). A L2 trabalha em cada transação (linha) separadamente.

#### As quatro técnicas

**Min-Max Scaling:** x' = (x − mín) / (máx − mín)

- Leva cada variável para [0, 1].
- O ponto fraco teórico é a sensibilidade a outliers. Um único valor extremo vira o máximo e comprime todos os outros. No seu caso, como o máximo de Amount é $ 25.691, cerca de 99% das transações ficaram entre 0 e 0,04.
- O que você mostrou: essa compressão **não prejudicou** o KNN. Ela diminuiu o peso de Amount na distância, e Amount não separa bem as classes.

**Padronização Z-Score (StandardScaler):** x' = (x − μ) / σ

- μ é a média e σ é o desvio padrão. O resultado tem média 0 e desvio 1.
- É associada à distribuição normal porque, nesse caso, o z-score tem leitura probabilística direta. Mas a técnica **não exige** normalidade.
- O que você mostrou: a cauda pesada de Amount **infla σ** ($ 250), e por isso dividir por σ comprime bastante Amount. A "falha" de normalidade acabou ajudando.

**Robust Scaler:** x' = (x − mediana) / IQR

- Usa estatísticas robustas, ou seja, estatísticas que os outliers quase não alteram.
- O que você mostrou: **robustez na estimativa não é o mesmo que comprimir os extremos.** Como o IQR de Amount é pequeno ($ 71,56), dividir por ele **amplia** os valores extremos. O máximo vai para cerca de 357, contra cerca de 102 no Z-Score e 1 no Min-Max. Amount volta a dominar a distância.

**Normalização L2 (Normalizer):** x' = x / ‖x‖₂, onde ‖x‖₂ = √(x₁² + x₂² + … + xₙ²)

- Divide cada transação pelo próprio "comprimento", a norma euclidiana. Todos os pontos passam a ter comprimento 1 e ficam sobre uma **hiperesfera unitária**. O que importa passa a ser a _direção_ do vetor, não o tamanho.
- É comum em processamento de texto.
- O que você mostrou: como Time é enorme, a norma de cada transação é praticamente igual ao valor de Time. Isso acontece em 99,7% dos casos, em que Time responde por mais de 99% da norma ao quadrado. Na prática, todas as outras variáveis acabam divididas por Time, o que mistura o perfil da transação com o horário em que ela ocorreu.

---

### 4. Estatística descritiva (Tabela 4.1)

- **Média:** soma dividida pela quantidade. É muito puxada por valores extremos.
- **Mediana (Q2):** o valor do meio quando os dados são ordenados. Os extremos quase não a afetam.
- **Desvio padrão:** dispersão média em torno da média. Também é inflado por extremos.
- **Quartis (Q1, Q2, Q3):** valores que dividem os dados ordenados em quatro partes iguais (25%, 50% e 75%).
- **Intervalo interquartil (IQR = Q3 − Q1):** a dispersão dos 50% centrais. Ignora as caudas.
- **Percentil:** o percentil 99 é o valor abaixo do qual estão 99% dos dados ($ 1.017,97 em Amount).
- **Assimetria (skewness):** mede se a distribuição "puxa" para um lado. Vale 0 em uma distribuição simétrica. Amount tem 16,98, uma assimetria forte à direita, com muitos valores pequenos e poucos muito grandes.
- **Curtose (excesso):** mede o "peso das caudas" em relação à normal, que vale 0. A de Amount é 845, ou seja, caudas extremamente pesadas.
- **Cauda pesada:** quando valores extremos são muito mais frequentes do que numa distribuição normal.
- **Outlier pela regra 1,5 × IQR:** é qualquer valor abaixo de Q1 − 1,5·IQR ou acima de Q3 + 1,5·IQR. Em Amount, isso dá 11,20% das transações.
- **Distribuição bimodal:** uma distribuição com dois picos. A de Time reflete os dois dias, com os vales nas madrugadas.
- **Distribuição normal (gaussiana):** a curva em forma de sino, simétrica.
- **Escala logarítmica:** um eixo em que cada passo multiplica o valor (1, 10, 100…). Serve para mostrar juntos valores muito pequenos e muito grandes, como a barra das fraudes ao lado da barra das legítimas.
- **Amplitude:** máximo menos mínimo. A Tabela 4.6 usa a amplitude para mostrar quanto Amount "pesa" depois de cada técnica.

---

### 5. O algoritmo KNN

**KNN (K-Vizinhos Mais Próximos).** Para classificar uma transação nova, o algoritmo encontra as k transações de treino mais parecidas com ela e atribui a classe da maioria. A ideia é que exemplos parecidos tendem a ter a mesma classe.

**Aprendizado baseado em instâncias (lazy learning).** O KNN não constrói um modelo no treino. Ele guarda os exemplos e faz todo o trabalho na hora de prever.

**Distância euclidiana:** d(a,b) = √[(a₁−b₁)² + (a₂−b₂)² + … + (aₙ−bₙ)²]

- É a distância em "linha reta". Como as diferenças são elevadas ao quadrado e somadas, **a variável com números maiores domina o resultado**. Essa é a razão de todo o TCC.
- Sem normalização, os "vizinhos" de uma transação passam a ser as transações que aconteceram nos mesmos segundos, não as de perfil parecido.

**Hiperparâmetro k.** É um valor escolhido antes do treino, não aprendido pelo modelo. Você fixou k = 5 para que a normalização fosse a única coisa variando no experimento.

**Espaço de atributos e geometria.** Cada transação é um ponto num espaço de 30 dimensões. Normalizar muda as distâncias entre os pontos e, portanto, quem é vizinho de quem.

**predict_proba e limiar de decisão.** A "probabilidade" que o KNN devolve é a fração de vizinhos fraudulentos. Com k = 5, ela só pode valer 0; 0,2; 0,4; 0,6; 0,8 ou 1. O **limiar de 0,5** significa que a transação é classificada como fraude quando 3 ou mais dos 5 vizinhos são fraudes.

**Granularidade das probabilidades.** Como só existem seis valores possíveis, as curvas ROC e PR ficam "quebradas", com milhares de empates. Esses empates limitam as métricas AUC.

**Pesos uniformes × weights='distance'.** Com pesos uniformes, todo vizinho vale um voto. Com ponderação pela distância, vizinhos mais próximos pesam mais, o que gera probabilidades mais variadas. Você sugeriu isso como trabalho futuro.

---

### 6. Desbalanceamento de classes e SMOTE

**Desbalanceamento de classes.** Acontece quando uma classe é muito mais rara que a outra. No seu dataset, 0,17% das transações são fraudes, cerca de 1 para cada 578 legítimas.

**Paradoxo da acurácia.** Um modelo que diz "nunca é fraude" acerta 99,83% das vezes sem detectar nenhuma fraude. Por isso a acurácia não serve aqui.

**Prevalência.** É a proporção de positivos nos dados (0,0017). Ela é a referência de AUC-PR para um classificador aleatório.

**Oversampling e undersampling.** Oversampling aumenta a classe rara; undersampling reduz a classe comum. **Ponderação de classes** é a alternativa de dar mais peso aos erros na classe rara, sem criar nem remover dados.

**SMOTE (Synthetic Minority Oversampling Technique).** Para cada fraude, o SMOTE encontra os 5 vizinhos fraudulentos mais próximos, sorteia um deles e cria uma fraude _sintética_ num ponto da reta entre os dois: x_novo = x + λ·(vizinho − x), com λ entre 0 e 1. Você aplicou o SMOTE até deixar as classes na proporção 1:1, **apenas no treino**.

**Interação normalização × SMOTE.** O próprio SMOTE usa distância euclidiana. Por isso, a normalização muda também _onde_ as fraudes sintéticas são criadas. No espaço do Robust Scaler, essas fraudes se espalham ao longo do eixo de Amount e invadem regiões de transações legítimas, o que gera mais falsos positivos.

**Fator de confusão.** É uma segunda variável que se mistura ao efeito que se quer medir. No experimento principal, não dá para separar o efeito da normalização sobre o KNN do efeito sobre o SMOTE. Por isso você rodou o cenário **sem SMOTE**.

**SMOTE como deslocamento do limiar.** Equilibrar as classes no treino empurra a fronteira de decisão a favor da fraude, o que equivale a baixar o limiar. O resultado é mais revocação e mais alarmes falsos.

---

### 7. Métricas de avaliação

**Matriz de confusão:**

||Previsto legítima|Previsto fraude|
|---|---|---|
|**Real legítima**|VN (verdadeiro negativo)|FP (falso positivo, alarme falso)|
|**Real fraude**|FN (falso negativo, fraude não detectada)|VP (verdadeiro positivo)|

**Precisão = VP / (VP + FP).** De tudo o que o modelo chamou de fraude, quanto era fraude de fato? Mede o quanto o modelo evita alarmes falsos. Com o Min-Max: 393 / (393 + 443) ≈ 0,47.

**Revocação (Recall, sensibilidade) = VP / (VP + FN).** De todas as fraudes reais, quantas o modelo pegou? Com o Min-Max: 393 / 473 ≈ 0,83.

**Trade-off precisão × revocação.** Ganhar em uma costuma custar a outra. O Robust Scaler pegou 4 fraudes a mais que o Min-Max ao custo de 243 alarmes falsos a mais, cerca de 61 alarmes por fraude adicional.

**F1-Score = 2·P·R / (P + R).** É a **média harmônica** de precisão e revocação. Diferente da média comum, ela despenca se qualquer uma das duas for baixa. É o caso do controle: revocação 0,51 e precisão 0,016 dão F1 de 0,032.

**Curva ROC e AUC-ROC.** A curva ROC mostra a taxa de verdadeiros positivos (a revocação) contra a taxa de falsos positivos, FP / (FP + VN), para todos os limiares possíveis. A AUC é a área sob essa curva: 1 é perfeito e 0,5 é aleatório. A métrica é **independente de limiar**.

- O problema em dados desbalanceados é que o denominador da taxa de falsos positivos tem cerca de 28 mil legítimas por fold. Sessenta alarmes falsos a mais mudam essa taxa em apenas 0,2%, então a curva quase não se mexe. Por isso a ROC é **otimista** nesse cenário.

**Curva Precisão-Revocação (PR) e AUC-PR.** Usa a precisão no lugar da taxa de falsos positivos. Como o denominador são as predições positivas, os alarmes falsos aparecem com força. É a métrica mais informativa em desbalanceamento extremo e é a recomendada pelos autores do dataset.

**Average Precision (Precisão Média).** É a forma usual de calcular a área sob a curva PR: a soma da precisão em cada ponto, ponderada pelo ganho de revocação.

**Dominância de curvas (Davis e Goadrich).** Se um classificador é melhor que outro em toda a curva ROC, também é melhor em toda a curva PR. A diferença é que no espaço PR a vantagem fica muito mais visível.

**MCC (Coeficiente de Correlação de Matthews).** É uma métrica que usa as quatro células da matriz de confusão e é considerada mais equilibrada em desbalanceamento. Você não a usou e a citou como limitação.

**Métricas de limiar fixo × métricas de ranqueamento.** Precisão, revocação e F1 dependem do limiar de 0,5. As AUCs avaliam quão bem o modelo _ordena_ fraudes acima de legítimas, considerando todos os limiares.

---

### 8. Metodologia de pesquisa e experimentação

**Pesquisa aplicada, quantitativa e experimental.** É aplicada porque resolve um problema prático, quantitativa porque trabalha com números e métricas, e experimental porque manipula uma variável e mede o efeito em condições controladas.

**Variável independente e variáveis dependentes.** A variável independente é o que você manipula: a técnica de normalização, com 5 níveis. As dependentes são o que você mede: as métricas de desempenho.

**Grupo de controle.** É a condição sem tratamento (sem normalização), que serve de linha de base. Sem ela, não dá para afirmar que a normalização _causa_ melhora.

**Hipóteses (H1, H2, H3).** São afirmações testáveis formuladas antes do experimento. H1 foi confirmada, H2 foi confirmada parcialmente e H3 foi refutada.

**Validade interna.** É a garantia de que a diferença observada vem mesmo da técnica e não de outro fator. Por isso todos os outros parâmetros ficaram fixos.

**Validação cruzada k-fold (10 folds).** Os dados são divididos em 10 partes. Em cada rodada, 9 partes servem de treino e 1 de teste, e a parte de teste vai mudando. Cada transação é testada exatamente uma vez. O resultado são 10 medidas por técnica em vez de uma só, o que permite calcular média e desvio padrão.

**Estratificada.** Cada fold mantém a proporção original de fraudes, cerca de 47 em cada 28.373 transações. Sem isso, algum fold poderia ficar quase sem fraudes.

**Comparação pareada.** Todas as técnicas foram testadas nos _mesmos_ 10 folds. Assim, cada fold funciona como um "bloco", e é possível comparar a técnica A com a técnica B dentro do mesmo fold.

**Predições out-of-fold.** São as probabilidades de cada transação obtidas quando ela estava no fold de teste. Juntando todas, você montou as curvas da Figura 4.7.

**Semente aleatória (random_state = 42).** Fixa o sorteio dos folds e do SMOTE para que o experimento possa ser **reproduzido** exatamente. Fixar a semente não equivale a repetir o experimento.

**Validação cruzada repetida (5×2, 10×10) e aninhada.** Na repetida, a validação inteira é executada várias vezes com sementes diferentes. Na aninhada, um laço interno de validação ajusta os hiperparâmetros e um laço externo avalia o modelo. Ambas aparecem como trabalhos futuros.

---

### 9. Estatística inferencial (os testes)

**Hipótese nula (H₀).** É a suposição de "nenhuma diferença", que o teste tenta rejeitar.

**Valor-p.** É a probabilidade de observar uma diferença pelo menos tão grande quanto a encontrada _se H₀ fosse verdadeira_. Quanto menor, mais evidência contra H₀.

**Nível de significância (α = 0,05).** É o limite de decisão: se p < 0,05, a diferença é considerada estatisticamente significativa.

**Testes não paramétricos.** São testes que não supõem que os dados sigam uma distribuição normal e trabalham com **postos (ranks)**, ou seja, com a posição ordenada dos valores. São adequados com apenas 10 observações.

**Teste de Friedman.** Em cada fold, as técnicas são ordenadas da melhor para a pior. O teste verifica se os postos médios diferem mais do que o acaso explicaria, com a estatística χ² (qui-quadrado). Ele responde "pelo menos uma técnica é diferente?", mas não diz qual.

**Testes post hoc.** São aplicados _depois_ de um Friedman significativo, para descobrir quais pares diferem.

**Teste de Nemenyi.** Compara todos os pares pelos postos médios. É **conservador**, ou seja, exige diferenças grandes para declarar significância. Por isso só confirmou as diferenças extremas.

**Teste de Wilcoxon dos postos sinalizados.** Compara duas técnicas pareadas. Ele calcula a diferença em cada fold, ordena essas diferenças pelo tamanho e verifica se as positivas pesam mais que as negativas. Com 10 folds, o menor valor-p possível é 2/2¹⁰ ≈ 0,002, que é o que acontece quando uma técnica vence nos 10 folds.

**Problema das comparações múltiplas e correção de Holm.** Ao fazer 10 testes com α = 0,05, a chance de ao menos um falso positivo estatístico aumenta muito. O método de Holm ordena os valores-p e multiplica o menor por 10, o seguinte por 9, e assim por diante. Isso controla o erro global, e é por isso que 0,002 vira cerca de 0,020 na sua tabela.

**Teste liberal × conservador.** Um teste liberal declara significância com facilidade demais; um conservador, com dificuldade. Seus testes tendem a ser um pouco liberais porque os folds compartilham cerca de 89% do treino, o que viola a suposição de **independência** entre observações.

**Teste t corrigido de Nadeau e Bengio.** É uma versão do teste t que corrige essa dependência entre folds. Aparece como sugestão futura.

**Teste de McNemar.** Compara dois classificadores numa _única_ divisão treino/teste. Não se encaixa em 10 folds.

**Teste de Mann-Whitney.** É um teste não paramétrico para dois grupos _independentes_. Você o usou para mostrar que Amount difere entre fraudes e legítimas (p < 0,001).

**Significância estatística × magnitude.** Uma diferença pode ser significativa e pequena, ou grande e não significativa. Por isso você interpreta os valores-p junto com o tamanho das diferenças.

---

### 10. Ferramentas e implementação

- **Python 3.11:** a linguagem usada.
- **pandas:** manipulação de tabelas (DataFrames): carregar o CSV, remover duplicatas, calcular estatísticas.
- **scikit-learn:** a biblioteca de ML. Fornece os escalonadores (MinMaxScaler, StandardScaler, RobustScaler, Normalizer), o KNeighborsClassifier, o StratifiedKFold e as métricas.
- **imbalanced-learn:** fornece o SMOTE e um **Pipeline** que aceita etapas de reamostragem e as executa **só no fit**, nunca na predição. É isso que garante que o teste nunca recebe fraudes sintéticas.
- **passthrough:** uma etapa do pipeline que não faz nada. Foi assim que você representou o grupo de controle.
- **clone:** cria uma cópia "zerada" do escalonador a cada fold, para que nenhum parâmetro passe de um fold para outro.
- **SciPy, statsmodels e scikit-posthocs:** os testes de Friedman e Wilcoxon, a correção de Holm e o teste de Nemenyi, respectivamente.
- **matplotlib:** os gráficos.

---

### 11. O conjunto de dados

- **Credit Card Fraud Detection (Kaggle / ULB):** 284.807 transações de cartões europeus em dois dias de setembro de 2013. Depois de remover as duplicatas, ficaram 283.726 transações, das quais 473 são fraudes.
- **V1 a V28:** componentes de PCA, anônimas.
- **Time:** segundos desde a primeira transação do conjunto. É um **contador sequencial**, sem significado preditivo direto. Em produção não seria reproduzível, porque o mesmo valor nunca se repete.
- **Amount:** o valor da transação. Tem forte assimetria e as fraudes **não** são as mais caras: 36,8% delas têm valor de até $ 1.
- **Class:** o rótulo (0 = legítima, 1 = fraude).
- **Representação cíclica da hora:** uma forma de transformar Time em "hora do dia", geralmente com seno e cosseno, para que 23h e 0h fiquem próximas. É a sua recomendação para uso real.

---

### 12. Conceitos da discussão e dos trabalhos relacionados

- **Robustez × compressão:** a principal contribuição conceitual do trabalho. Estimar a escala de forma robusta, sem que os outliers distorçam os parâmetros, é diferente de neutralizar os outliers no espaço transformado. Para o KNN e o SMOTE, só a segunda propriedade importa.
- **Razão de amplitudes:** a amplitude de Amount dividida pela amplitude mediana das variáveis PCA (1× no Min-Max, cerca de 3× no Z-Score e cerca de 12× no Robust). Ela explica por que o Robust fica abaixo das outras duas.
- **Árvores de decisão (CART):** modelos que dividem os dados com perguntas do tipo "Amount > 50?". São **insensíveis à escala**, então a ampliação dos extremos pelo Robust Scaler não as afetaria.
- **Ensembles (comitês):** combinação de vários modelos.
- **SVM com kernel RBF e redes neurais:** outros algoritmos sensíveis à escala, sugeridos para trabalhos futuros.
- **Clipping:** limitar os valores a um teto, por exemplo cortando no percentil 99.
- **Transformação logarítmica:** aplicar log(x) para "achatar" uma cauda longa como a de Amount.
- **QuantileTransformer:** transforma cada variável com base nos seus quantis, levando-a a uma distribuição uniforme ou normal. Elimina a influência dos extremos.
- **Pareto scaling, decimal scaling e MAD:** técnicas citadas nos estudos relacionados. O Pareto scaling divide pela raiz do desvio padrão. O decimal scaling divide por uma potência de 10. O MAD (desvio absoluto mediano) é uma medida robusta de dispersão, parecida com o IQR.
- **Ant Lion Optimization:** um algoritmo de otimização inspirado na natureza, usado por Singh e Singh para selecionar e ponderar atributos.
- **Calibração de probabilidades:** ajustar as probabilidades que o modelo devolve para que reflitam as frequências reais. Foi o tema do artigo original do dataset.
- **Data streams:** dados que chegam continuamente, como num sistema de fraude em produção.
- **Métricas de custo:** avaliar o modelo pelo custo financeiro dos erros, por exemplo quanto custa uma fraude não detectada e quanto custa investigar um alarme falso.