# Teste de Friedman

*Última atualização:* 23 de jul. de 2025

O teste de Friedman é um teste estatístico não paramétrico usado para detectar diferenças entre tratamentos em múltiplas tentativas de teste. É frequentemente utilizado quando os dados estão na forma de classificações ou dados ordinais, e quando se tem mais de dois grupos relacionados ou medidas repetidas. O teste de Friedman é a alternativa não paramétrica à ANOVA de medidas repetidas e é útil quando as premissas de normalidade e homogeneidade das variâncias não são atendidas .

O teste de Friedman é usado para comparar três ou mais grupos relacionados ou medidas repetidas. Ele analisa as classificações dos dados em vez dos valores brutos, o que o torna ideal para dados não paramétricos.

## Elementos do Teste de Friedman

- **Um grupo avaliado em múltiplas condições** : Um único grupo é avaliado em três ou mais condições ou ao longo do tempo.
- **Uma variável dependente** : A variável dependente pode ser um dado ordinal, intervalar ou de razão.

## Pressupostos do Teste de Friedman

- O grupo é uma amostra aleatória da população .
- As amostras não apresentam distribuição normal .

## Hipótese nula e hipótese alternativa do teste de Friedman

**Hipótese nula:** Não há diferença significativa entre as condições de medição dadas OU as distribuições de probabilidade para todas as condições são iguais. (As medianas são iguais)

**Hipótese alternativa:** Pelo menos duas delas diferem entre si.

$H_0 : M_1 = M_2 = M_3 = \dots M_k$ ; M= Mediana
$H_1$ : Pelo menos dois deles mostram diferença significativa.

## Fórmula do Teste de Friedman

Para calcular a estatística de teste para o teste de Friedman

$$F_R = \frac{12}{nk(k+1)} \sum R_i^2 - 3n(k+1)$$

Onde:

- n = Número de participantes ou observações (indivíduos).
- k = O número de condições ou medições (grupos ou amostras).
- $R_i$ = A soma das classificações para cada grupo ou condição.

## Regra de decisão para o teste de Friedman

Você pode tomar a decisão com base nas regras mencionadas abaixo:

- **Valor calculado versus valor tabelado:** Se $F_R$ for maior que os limites do valor crítico , rejeite a hipótese nula. Caso contrário, aceite a hipótese nula.
- **Abordagem do valor p:** Compare o valor p com o alfa (nível de significância). Se o valor p for menor ou igual ao alfa, rejeite a hipótese nula.

## Análise Post Hoc

Se a hipótese nula for rejeitada no teste de Friedman, a análise post hoc ajuda a identificar quais pares específicos de condições experimentais diferem. Isso pode ser feito usando testes como o teste de Wilcoxon com sinais ordenados ou o teste de Conover.

Para o teste de Wilcoxon com sinais ordenados , é possível obter resultados para todos os pares, mas é necessária uma correção de Bonferroni. Essa correção ajusta o nível de significância para (nível de significância dado / número total de pares) para controlar os erros do Tipo I.

## Passos para realizar o Teste de Friedman

Vejamos um exemplo para entender como realizar esse teste.

> [!example] Exemplo
> pessoas aleatórias receberam 3 drogas diferentes e, para cada pessoa, o tempo de reação correspondente a cada droga foi registrado. Teste a hipótese, com um nível de significância de 5%, de que todas as 3 drogas têm a mesma distribuição de probabilidade .

|     | Droga A | Droga B | Medicamento C |
| --- | ------- | ------- | ------------- |
| 1   | 1.24    | 1,50    | 1,62          |
| 2   | 1,71    | 1,85    | 2.05          |
| 3   | 1,37    | 2.12    | 1,68          |
| 4   | 2,53    | 1,87    | 2,62          |
| 5   | 1.23    | 1.34    | 1,51          |
| 6   | 1,94    | 2.33    | 2,86          |
| 7   | 1,72    | 1,43    | 2,86          |

### Passo 1: Defina a Hipótese Nula e a Hipótese Alternativa

- $H_0$ : Todas as três drogas têm a mesma distribuição de probabilidade. MA = MB = MC
- $H_1$ : Pelo menos duas delas diferem entre si.

### Etapa 2: Defina o nível de significância (Alfa) do seu estado.

Alfa = 0,05

### Etapa 3: Calcular os graus de liberdade

DF = K-1
K = número de blocos a serem medidos.
Aqui, DF = 3-1 = 2.

### Passo 4: Descubra o valor crítico do Qui-quadrado.

Use esta tabela para descobrir o valor crítico do qui-quadrado para alfa = 0,05 e DF = 2.

$$\chi^2_{\text{crítico}} = 5.991$$

### Etapa 5: Regra de decisão do Estado

Você pode verificar qualquer uma das duas regras:

- Se $F_R > 5{,}991$, rejeite a Hipótese Nula ($H_0$).
- Se $F_R \le 5{,}991$, não se deve rejeitar $H_0$.

### Etapa 6: Atribua classificações aos medicamentos correspondentes a cada pessoa e calcule a soma.

As classificações serão em ordem crescente.

**Classificações**

|     | Droga A | Droga B | Medicamento C |
| --- | ------- | ------- | ------------- |
| 1   | 1       | 2       | 3             |
| 2   | 1       | 2       | 3             |
| 3   | 1       | 3       | 2             |
| 4   | 2       | 1       | 3             |
| 5   | 1       | 2       | 3             |
| 6   | 1       | 2       | 3             |
| 7   | 2       | 1       | 3             |
|     | ∑ = 9   | ∑ = 13  | ∑ = 20        |

> [!note] Observação
> Se em uma mesma linha duas ou mais colunas tiverem o mesmo valor, a classificação atribuída a elas será a média das classificações obtidas. Por exemplo: se uma linha tiver duas colunas com o valor x e as classificações obtidas forem 4 e 5, então ambas as colunas receberão a classificação (4+5)/2, que é 4,5.

### Etapa 7: Calcular a estatística de teste

A fórmula da estatística do teste de Friedman é:

$$F_R = \frac{12}{nK(K+1)} \sum R_j^2 - 3n(K+1)$$

Onde:

- n = 7 (Número de pessoas)
- K = 3 (Número de medicamentos)
- $R_j^2$ são as somas dos quadrados dos postos :

$$F_R = \frac{12}{7(3)(3+1)} \left[ (9^2 + 13^2 + 20^2) \right] - 3(7)(4)$$

$$F_R = \frac{12}{7(3)(4)} \left[ 81 + 169 + 400 \right] - 84$$

$$F_R = \frac{12}{84} \left[ 650 \right] - 84$$

$$F_R = \frac{7800}{84} - 84$$

$$F_R = 8{,}857$$

### Etapa 8: Resultados do Estado

Como $F_R$ é maior que 5,991, rejeitamos a hipótese nula.

### Etapa 9: Declaração de Conclusão

Os três medicamentos não possuem a mesma distribuição de probabilidade.
Você pode aplicar a análise Post Hoc com o teste de Wilcoxon para saber quais pares apresentam diferença significativa entre si.
Aqui,

- O número total de pares pode ser 3 (Droga A - Droga B, Droga B - Droga C, Droga A - Droga C).
- O novo nível de significância a ser considerado para cada par será 0,05/3 = 0,0166.

## Implementação do Teste de Friedman usando R

```r
# R program to illustrate 
# Friedman Test 

#input the data
y <- matrix(c(1.24,1.50,1.62,
              1.71,1.85,2.05,
              1.37,2.12,1.68,
              2.53,1.87,2.62,
              1.23,1.34,1.51,
              1.94,2.33,2.86,
              1.72,1.43,2.86),
nrow = 7, byrow = TRUE,
dimnames = list(Person= as.character(1:7),Drugs = c("Drug A","Drug B","Drug C")))

#display the sample data
print(y)
```

Saída:

Clique para ampliar

```r
#perform friedman test on the sample
result = friedman.test(y)
print(result)
```

Saída:

Clique para ampliar

Como o valor p é menor que o nível de significância (5%), pode-se concluir que existem diferenças significativas na distribuição de probabilidade.
