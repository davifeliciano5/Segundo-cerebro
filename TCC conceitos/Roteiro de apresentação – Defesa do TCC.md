---
title: Roteiro de apresentação – Defesa do TCC
autor: Davi Feliciano Oliveira de Sousa
orientador: Prof. Dr. Relyson Lima de Magalhães Ramos
tema: Técnicas de Normalização de Dados e o Desempenho do Algoritmo KNN
duracao: 20 min
slides: 38
tags:
  - tcc
  - defesa
  - roteiro
---

# Roteiro de apresentação – Defesa do TCC

## Como usar este roteiro

O roteiro cobre os 38 slides em cerca de 20 minutos, com uma fala curta por slide e a frase de transição para o próximo. As falas são versões enxutas das anotações do apresentador. Use as anotações completas do PowerPoint se a banca der mais tempo.

| Bloco | Slides | Tempo |
| --- | --- | --- |
| [[#Abertura e introdução (slides 1 a 4 · 2 min)\|Abertura e introdução]] | 1 a 4 | 2 min |
| [[#Conjunto de dados e análise exploratória (slides 5 a 9 · 2,5 min)\|Conjunto de dados e análise exploratória]] | 5 a 9 | 2,5 min |
| [[#Fundamentação teórica (slides 10 a 19 · 5 min)\|Fundamentação teórica]] | 10 a 19 | 5 min |
| [[#Hipóteses e metodologia (slides 20 a 22 · 2 min)\|Hipóteses e metodologia]] | 20 a 22 | 2 min |
| [[#Resultados e discussão (slides 23 a 32 · 6 min)\|Resultados e discussão]] | 23 a 32 | 6 min |
| [[#Conclusões e encerramento (slides 33 a 38 · 2,5 min)\|Conclusões e encerramento]] | 33 a 38 | 2,5 min |

> [!tip] Dicas para a fala
> - Na fundamentação, os slides 12 a 19 são conceitos que a banca conhece. Passe rápido e guarde o tempo para os resultados e a discussão.
> - Os slides 29 a 31 são o coração do trabalho: explicam o porquê dos resultados. Fale mais devagar ali.
> - Diga os números redondos em voz alta ("cerca de 0,6") e deixe os decimais exatos na tela.
> - Ensaie com cronômetro. Se passar de 21 minutos, encurte os slides 16 a 19 primeiro.

---

## Abertura e introdução (slides 1 a 4 · 2 min)

### Slide 1 – Capa (20 s)

"Bom dia a todos. Meu nome é Davi Feliciano Oliveira de Sousa e vou apresentar meu Trabalho de Conclusão de Curso, orientado pelo professor doutor Relyson Lima de Magalhães Ramos. O tema é como as técnicas de normalização de dados afetam o algoritmo KNN na detecção de fraudes em cartões de crédito. Agradeço à banca pela presença."

### Slide 2 – Contexto e motivação (35 s)

"O sucesso de um modelo de aprendizado de máquina depende muito da qualidade dos dados. Uma etapa central do pré-processamento é a normalização, que coloca as variáveis numa escala comum. Ela pesa especialmente no KNN, porque o algoritmo decide pela distância: se uma variável tem valores muito maiores, ela domina o cálculo. Escolhi a detecção de fraudes porque esse conjunto tem só 0,17% de fraudes e um valor de transação muito assimétrico, o que deixa o efeito da normalização bem visível."

> [!note] Transição
> "Isso levou à pergunta que guiou o trabalho."

### Slide 3 – Pergunta de pesquisa (30 s)

"A pergunta tem duas partes. A primeira é quantitativa: quanto a técnica de normalização muda o desempenho do KNN. A segunda é explicativa: por quais mecanismos isso acontece. Academicamente, o trabalho organiza o conhecimento sobre uma etapa que costuma ser tratada como detalhe. Na prática, ajuda a escolher o pré-processamento com critério em áreas em que um erro custa caro."

### Slide 4 – Objetivos (35 s)

"O objetivo geral é comparar quatro técnicas – Min-Max, Z-Score, Robust Scaler e Normalização L2 – com um grupo de controle sem normalização. Para isso defini seis objetivos específicos: fundamentar a teoria, mostrar por que o KNN é sensível à escala, descrever o conjunto de dados, implementar os experimentos em Python, avaliar com métricas e testes adequados a dados desbalanceados e discutir quando cada técnica funciona melhor."

> [!note] Transição
> "Começo pelo conjunto de dados."

---

## Conjunto de dados e análise exploratória (slides 5 a 9 · 2,5 min)

### Slide 5 – Credit Card Fraud Detection (35 s)

"Usei o Credit Card Fraud Detection, muito usado na literatura: 284.807 transações de cartões europeus em dois dias de setembro de 2013, com só 492 fraudes. Na verificação de integridade encontrei 1.081 linhas duplicadas e removi antes de dividir os dados. Se uma cópia ficasse no treino e outra no teste, o KNN acharia um vizinho idêntico e as métricas ficariam infladas. Ficaram 283.726 transações, com 473 fraudes."

### Slide 6 – As variáveis do conjunto (30 s)

"São 30 variáveis preditoras. Time é um contador de segundos que vai até cerca de 172 mil. V1 a V28 vêm de uma PCA aplicada pelo banco para esconder os dados originais. Amount é o valor da transação, muito assimétrico. Class é o rótulo. Normalizei as 30 preditoras, mas guardem Time e Amount: são elas que explicam a maior parte das diferenças entre as técnicas."

### Slide 7 – Desbalanceamento extremo (25 s)

"É uma fraude para cada 578 transações legítimas. Por isso a acurácia engana: um modelo que nunca aponta fraude teria 99,83% de acurácia. Isso me levou a usar métricas focadas na classe de fraude e o SMOTE no treino."

### Slide 8 – Fraudes não têm valores mais altos (30 s)

"Ao contrário do que se imagina, as fraudes não se destacam por valores altos. A mediana das fraudes, 9 dólares, é menos da metade da das legítimas, e mais de um terço das fraudes é de até 1 dólar. A diferença é significativa, mas as distribuições se sobrepõem muito. Isso vai importar na discussão."

### Slide 9 – Quatro características que orientam o estudo (30 s)

"Resumindo a análise exploratória: o desbalanceamento pede métricas adequadas e SMOTE; a cauda pesada de Amount torna as técnicas sensíveis à forma como medem a dispersão; Time está várias ordens de grandeza acima das demais; e as componentes PCA têm variâncias diferentes – V1 pesa cerca de seis vezes mais que V28 na distância."

> [!note] Transição
> "Com os dados apresentados, passo aos conceitos que sustentam o trabalho."

---

## Fundamentação teórica (slides 10 a 19 · 5 min)

### Slide 10 – O algoritmo KNN (40 s)

"O KNN, de Cover e Hart, classifica um exemplo novo pelos k vizinhos mais próximos no treino e atribui a classe da maioria. Na ilustração, quatro dos cinco vizinhos são fraudes, então o losango é classificado como fraude. A proximidade é medida pela distância euclidiana, e aí está a fragilidade: como a fórmula soma diferenças ao quadrado, uma variável na casa dos milhares domina a soma. Usei k igual a 5 em todos os experimentos, para que a normalização fosse o único fator de variação."

### Slide 11 – PCA (25 s)

"A PCA projeta os dados em eixos ortogonais na direção de maior variância. O ponto importante aqui é que as componentes V1 a V28 têm média zero, mas não variância um. Estão centralizadas, mas não padronizadas, e por isso também precisam ser normalizadas."

### Slide 12 – Escalonamento, normalização e padronização (25 s)

"Os três termos costumam ser usados como sinônimos. Escalonamento é o mais amplo; normalização, em sentido estrito, limita os valores a um intervalo; padronização deixa média zero e desvio um. A distinção mais importante para o trabalho é a direção: três técnicas atuam por coluna e a L2 atua por linha."

### Slide 13 – Técnicas aplicadas por coluna (40 s)

"O Min-Max leva cada variável a zero a um com o mínimo e o máximo do treino; a teoria aponta que é sensível a outliers. O Z-Score subtrai a média e divide pelo desvio padrão. O Robust Scaler usa mediana e intervalo interquartil, pouco afetados por outliers, e é o recomendado pela documentação do scikit-learn para dados como Amount. Guardem essas expectativas, porque os resultados vão contrariar várias delas."

### Slide 14 – Normalização L2 (25 s)

"A L2 olha cada transação: divide o vetor inteiro pela sua norma euclidiana, e todas as amostras vão para a hiperesfera unitária. É comum em texto, em que importa a direção do vetor. Um detalhe que volta depois: a norma é calculada com os valores originais, então uma variável muito grande domina a norma."

### Slide 15 – Implementação das fórmulas em Python (35 s)

"Aqui estão essas quatro fórmulas em código. Cada função recebe X_tr, o treino do fold, e é dele que saem os parâmetros: mínimo e máximo, média e desvio, ou os quartis. Esses parâmetros são aplicados ao treino e ao teste, o que evita vazamento de dados. A L2 não estima nada, por isso recebe só X. Nos experimentos usei as classes equivalentes do scikit-learn, à direita, e conferi que as quatro funções dão exatamente o mesmo resultado."

> [!note] Transição
> "Para lidar com o desbalanceamento, usei o SMOTE."

### Slide 16 – SMOTE (35 s)

"Para cada fraude, o SMOTE encontra as cinco fraudes mais próximas e cria fraudes sintéticas sobre o segmento entre elas. Apliquei só no treino, até a proporção de 1 para 1; o teste mantém a proporção real. O ponto-chave: o SMOTE também usa distância euclidiana. Ao trocar a normalização, muda também onde as fraudes sintéticas nascem. Essa interação aparece nos resultados."

### Slide 17 – Métricas para dados desbalanceados (35 s)

"Usei cinco métricas. A Precisão penaliza alarmes falsos; a Revocação penaliza fraudes perdidas; o F1 é a média harmônica das duas. A AUC-ROC mede a separação das classes, mas é otimista com desbalanceamento. Por isso incluí a AUC-PR, sensível aos falsos positivos, cujo valor aleatório é 0,0017 e não 0,5."

### Slide 18 – Testes estatísticos (30 s)

"Segui o procedimento de Demšar. Primeiro o teste de Friedman, que compara os postos das condições nos dez folds. Havendo diferença, o Nemenyi, mais conservador, e o Wilcoxon par a par com correção de Holm. Um detalhe que explica a tabela de resultados: com dez folds, o menor p possível após Holm é 0,020."

### Slide 19 – Trabalhos relacionados (30 s)

"Vários estudos já compararam técnicas de normalização. Singh e Singh, com o KNN, viram o Z-Score entre os melhores. De Amorim e colegas, com 82 conjuntos, mostraram que uma técnica inadequada pode ser pior que não escalonar. A lacuna é que esses trabalhos raramente explicam o porquê das diferenças e não isolam a interação com a reamostragem. É isso que este trabalho acrescenta."

> [!note] Transição
> "Com essa base, formulei três hipóteses."

---

## Hipóteses e metodologia (slides 20 a 22 · 2 min)

### Slide 20 – O que esperávamos encontrar (40 s)

"H1: normalizar melhora o KNN em relação aos dados brutos; é confirmada se as quatro técnicas superarem o controle com diferença significativa. H2: as técnicas diferem entre si, avaliada pelo Friedman só com as quatro. H3, a mais específica: como Amount tem muitos outliers e a documentação recomenda estatísticas robustas, esperávamos que o Robust Scaler fosse o melhor. As métricas que decidem são o F1 e a AUC-PR."

### Slide 21 – Caracterização da pesquisa (30 s)

"É uma pesquisa aplicada, quantitativa e experimental. A variável independente é a técnica de normalização, com cinco níveis; as dependentes são as cinco métricas. Implementei tudo em Python com scikit-learn, imbalanced-learn e pandas, com sementes fixas, então os resultados podem ser reproduzidos com os scripts dos apêndices."

### Slide 22 – Protocolo experimental (50 s)

"O protocolo tem cinco etapas. Removo as duplicatas; uso validação cruzada estratificada com dez folds, o que dá dez medidas por métrica e permite comparar as técnicas fold a fold. Em cada fold, o escalonador é ajustado só com o treino; o SMOTE vem depois, também só no treino; e o KNN classifica. Tudo isso fica num pipeline do imbalanced-learn, refeito em cada fold, o que garante que não há vazamento. Além do cenário principal, rodei dois complementares: sem a variável Time e sem o SMOTE."

> [!note] Transição
> "Vamos aos resultados."

---

## Resultados e discussão (slides 23 a 32 · 6 min)

### Slide 23 – Desempenho por técnica (40 s)

"Sem normalização, o F1 médio foi 0,032 e a AUC-PR 0,030, perto de um classificador aleatório. Com qualquer técnica, o F1 foi para a faixa de 0,4 a 0,6. Min-Max e Z-Score ficaram no topo, praticamente empatados. O Robust Scaler teve a maior Revocação, mas Precisão bem menor, e a L2 ficou em último. Reparem que a Revocação é parecida em todas; o que muda é a Precisão."

### Slide 24 – Desempenho médio na validação cruzada (20 s)

"O gráfico mostra a mesma coisa. O controle, em cinza, fica quase zerado. Na Revocação as quatro técnicas empatam; na Precisão, no F1 e na AUC-PR aparece uma escada: Min-Max e Z-Score, depois Robust, depois L2."

### Slide 25 – Normalizar vs. não normalizar (35 s)

"Em números absolutos: sem normalização, o modelo achou 241 das 473 fraudes e gerou mais de 14 mil alarmes falsos. Com o Min-Max, achou 393 e gerou 443. O motivo é o previsto: Time, com desvio de 47 mil, decide sozinha a distância, e os vizinhos passam a ser transações dos mesmos segundos, não de perfil parecido. O controle perdeu para cada técnica em todos os folds."

### Slide 26 – Matrizes de confusão (30 s)

"Entre as quatro técnicas, as fraudes perdidas quase não mudam: de 76 a 85. O que muda são os alarmes falsos: de 443 no Min-Max a 1.056 na L2, 138% a mais. Ou seja, a técnica afetou quantos alarmes falsos o modelo gera, não quantas fraudes ele encontra."

### Slide 27 – Comparação estatística (40 s)

"Com o controle, o Friedman rejeita a igualdade em todas as métricas. Só entre as técnicas, as diferenças são significativas em Precisão, F1 e AUC-PR, mas não em Revocação. Nos pares, Min-Max e Z-Score não diferem; os dois superam o Robust, que supera a L2. O Nemenyi, mais conservador, confirma só as diferenças extremas, então a diferença para o Robust deve ser lida com um pouco de cautela."

### Slide 28 – Trade-off entre Precisão e Revocação (30 s)

"Fold a fold, a nuvem do Robust desce, perde Precisão, mas não vai para a direita. Ele achou 4 fraudes a mais que o Min-Max ao custo de 243 alarmes falsos: cerca de 61 alarmes por fraude extra. E esse ganho de Revocação nem é estatisticamente significativo."

> [!note] Transição
> "A pergunta natural é: por que o Robust Scaler, recomendado para outliers, ficou abaixo?"

### Slide 29 – Robust Scaler: robustez não é compressão (45 s)

> [!warning] Fale devagar

"O Robust Scaler é robusto na estimação: mediana e IQR não são distorcidos pelos outliers. Mas isso não quer dizer que ele comprime os outliers no resultado. O IQR de Amount, cerca de 72, é bem menor que o desvio padrão, cerca de 252. Dividir pelo IQR leva o máximo a cerca de 357, contra 102 no Z-Score. Amount fica com amplitude 11,5 vezes a das componentes PCA e volta a dominar a distância. Essa razão explica a ordem: 1 vez no Min-Max, 3 no Z-Score, quase 12 no Robust."

### Slide 30 – Normalização L2 e o papel de Time (45 s)

> [!warning] Fale devagar

"A L2 foi a pior técnica por causa de Time. Como ela divide cada transação pela norma calculada com os valores originais, a norma é praticamente o próprio Time: em 99,7% das transações, Time responde por mais de 99% da norma. As outras variáveis ficam comprimidas perto de zero, e o mesmo perfil em horários diferentes fica separado. Para confirmar, rodei sem Time: o controle foi de 0,032 para 0,462 de F1, e a L2 de 0,408 para 0,551, enquanto as técnicas por coluna quase não mudaram."

### Slide 31 – Interação entre normalização e SMOTE (45 s)

> [!warning] Fale devagar

"Como o SMOTE também usa distâncias, repeti tudo sem ele. Três resultados. Primeiro, normalizar continua essencial: sem SMOTE e sem normalização, o modelo achou só 14 fraudes. Segundo, sem SMOTE o Robust empata com Min-Max e Z-Score. A perda dele nasce na reamostragem: com Amount ampliado, o SMOTE cria fraudes sintéticas em regiões de transações legítimas. Terceiro, o SMOTE aumenta a Revocação, mas multiplica os alarmes falsos: no Min-Max, de 24 para 443."

### Slide 32 – Curvas ROC e Precisão-Revocação (30 s)

"A AUC-ROC ficou numa faixa estreita, sem diferença significativa; a AUC-PR repetiu a separação da Precisão. Isso porque 60 falsos positivos a mais por fold são só 0,2% das legítimas: quase não movem a ROC, mas derrubam a Precisão. Por isso a AUC-PR foi a métrica mais informativa. As curvas são angulosas porque, com k igual a 5, a probabilidade do KNN só assume seis valores."

> [!note] Transição
> "Com isso, volto às hipóteses."

---

## Conclusões e encerramento (slides 33 a 38 · 2,5 min)

### Slide 33 – Resposta às hipóteses (35 s)

"H1 foi confirmada: todas as técnicas superaram o controle em todas as métricas, e o efeito se manteve sem SMOTE e sem Time. H2 foi parcialmente confirmada: as técnicas diferiram em Precisão, F1 e AUC-PR, mas não em Revocação. Na prática, a técnica decidiu o volume de alarmes falsos, não quantas fraudes são encontradas. H3 foi refutada: o Robust Scaler ficou abaixo de Min-Max e Z-Score e, sem SMOTE, apenas empatou."

### Slide 34 – Principal contribuição (35 s)

"Esta é a frase que resume o trabalho: estimar os parâmetros de escala com robustez não é o mesmo que neutralizar o efeito dos outliers sobre a geometria do espaço. Para o KNN e o SMOTE, que trabalham por proximidade, só a segunda propriedade importa. Identifiquei três mecanismos: Time dominando a distância sem normalização, o Robust ampliando os extremos de Amount e Time dominando a norma na L2. Isso não invalida a recomendação do Robust; mostra que ela depende do algoritmo e do pipeline."

### Slide 35 – Quando usar cada técnica (30 s)

"Em problemas parecidos, Min-Max e Z-Score são as escolhas indicadas: reduzem alarmes falsos sem perder Revocação. O Robust faz sentido sem reamostragem por distância ou limitando os extremos. A L2 não serve quando um atributo domina a norma. E não normalizar não foi adequado em nenhum cenário. A lição prática é olhar a amplitude resultante das variáveis, e não escolher a técnica pela reputação."

### Slide 36 – Limitações e trabalhos futuros (30 s)

"Como limitações: a validação cruzada rodou uma vez, com semente fixa; usei limiar fixo, um único algoritmo e um único conjunto de dados já transformado por PCA. Como trabalhos futuros, sugiro ajustar o limiar pelo custo dos erros, repetir a validação com várias sementes, comparar alternativas ao SMOTE, testar variantes do Robust que limitem os extremos e replicar em outros algoritmos e conjuntos."

### Slide 37 – Principais referências (5 s)

"Estas são as principais referências; a lista completa está no trabalho escrito." Passe direto.

### Slide 38 – Obrigado (15 s)

"Com isso encerro a apresentação. Agradeço ao meu orientador, à banca e a todos pela atenção. Fico à disposição para perguntas."

- [ ] Trocar o texto "[seu e-mail]" deste slide pelo seu e-mail de verdade antes da defesa.

---

## Perguntas prováveis da banca

Respostas curtas, todas tiradas do texto do TCC. Responda com calma e, sempre que der, aponte o slide que sustenta a resposta.

> [!question]- Por que k = 5 e por que não otimizou os hiperparâmetros?
> "Fixei k = 5, que é o padrão do scikit-learn, para que a normalização fosse o único fator de variação. Se eu otimizasse o k para cada técnica, misturaria o efeito da escala com o do ajuste. Testar k maiores e pesos por distância está nos trabalhos futuros."

> [!question]- Se o SMOTE piorou o F1, por que usá-lo?
> "Porque é a prática mais comum com dados desbalanceados, e a pergunta era justamente como a normalização se comporta nesse pipeline. Ele aumentou a Revocação do Min-Max de 0,755 para 0,831, mas multiplicou os alarmes falsos de 24 para 443. Se essa troca vale a pena depende do custo de cada erro. O cenário sem SMOTE (slide 31) foi feito para separar esses efeitos."

> [!question]- Por que não removeu Time desde o início?
> "Mantive o conjunto como publicado, como faz a maior parte da literatura, e medi o efeito de Time num cenário complementar (slide 30). Sem Time, o F1 do controle sobe de 0,032 para 0,462, mas a normalização continua superior. Para uma aplicação real, recomendo remover Time ou recodificá-la como hora do dia."

> [!question]- Os testes estatísticos são válidos, já que os folds compartilham dados?
> "É uma limitação que reconheço: os treinos compartilham cerca de 89% das transações, o que deixa os testes um pouco liberais. Por isso leio os valores-p como indicativos e sempre junto com a magnitude das diferenças. O Nemenyi, mais conservador, confirma as diferenças extremas. Como trabalho futuro, sugiro repetir a validação e usar o teste t corrigido de Nadeau e Bengio."

> [!question]- Se o Min-Max é sensível a outliers, por que foi o melhor?
> "Ele comprime Amount: o máximo vira 1 e quase todos os valores ficam perto de zero. Isso não prejudicou porque as fraudes não se distinguem por valores altos (slide 8). O que importa para o KNN é a amplitude final: 1 vez no Min-Max contra 11,5 no Robust."

> [!question]- Por que usar limiar fixo de 0,5?
> "É o limiar padrão, e mantê-lo fixo deixou as técnicas comparáveis. A AUC-ROC e a AUC-PR, que não dependem do limiar, atenuam essa limitação. Ajustar o limiar pelo custo de cada erro é o primeiro trabalho futuro."

> [!question]- Por que não usou o MCC?
> "Priorizei as métricas recomendadas para o conjunto, sobretudo a AUC-PR, mas o MCC seria uma boa adição para dados desbalanceados, como recomendam Chicco e Jurman. Está listado nas limitações."

> [!question]- Os resultados valem para outros conjuntos de dados?
> "Os números são deste conjunto, que tem 28 variáveis já transformadas por PCA. Os mecanismos, porém, valem para qualquer método baseado em distância: uma variável com amplitude desproporcional domina o cálculo. A recomendação geral é inspecionar a amplitude resultante antes de escolher a técnica."

> [!question]- Como você garantiu que não houve vazamento de dados?
> "Removi as duplicatas antes de dividir os dados e coloquei escalonador, SMOTE e KNN num pipeline do imbalanced-learn, ajustado do zero em cada fold. Assim, nenhuma informação do teste entra no escalonamento ou na geração das fraudes sintéticas (slides 15 e 22)."
