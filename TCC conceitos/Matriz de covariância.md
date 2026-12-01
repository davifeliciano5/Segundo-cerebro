![[matriz_de_covariância_2.webp]]
![[matriz_de_covariância_3.webp]]

Elas nos ajudam a identificar a direção das relações (positivas ou negativas) entre variáveis e são essenciais para a compreensão e análise de conjuntos de dados de alta dimensão.

## Definição Matemática

A matriz de variância -covariância é uma matriz quadrada com elementos diagonais que representam a variância e componentes não diagonais que expressam a covariância.

- A covariância de uma variável pode assumir qualquer valor real: positivo, negativo ou zero.
- Uma covariância positiva sugere que as duas variáveis têm uma relação positiva, enquanto uma covariância negativa indica que não a têm.
- Se dois elementos não variam juntos, eles têm covariância zero.

> [!example] Exemplo
> Suponha que existam dois conjuntos de dados, X = [10, 5] e Y = [3, 9]. A variância do conjunto X é 6,25 e a variância do conjunto Y é 9. A covariância entre as duas variáveis é -15. A matriz de covariância é a seguinte:

**Solução:**

Os valores fornecidos são:

- Variância de X = 6,25
- Variância de Y = 9
- Número de observações (N) = 2

⇒ Calculando a média de ambos os conjuntos de dados.

Média de X:

$$\bar{X} = \frac{10 + 5}{2} = \frac{15}{2} = 7{,}5$$

Média de Y:

$$\bar{Y} = \frac{3 + 9}{2} = \frac{12}{2} = 6$$

⇒ Calculando a covariância.

$$Cov(X,Y) = \frac{\sum (X_i - \bar{X})(Y_i - \bar{Y})}{N}$$

Substituindo os valores:

$$= \frac{(10 - 7{,}5)(3 - 6) + (5 - 7{,}5)(9 - 6)}{2}$$

$$= \frac{(2{,}5)(-3) + (-2{,}5)(3)}{2}$$

$$= \frac{-7{,}5 - 7{,}5}{2}$$

$$= \frac{-15}{2} = -7{,}5$$

⇒ A matriz de covariância é:

$$C = \begin{bmatrix} \text{Variância de Definir X} & \text{Covariância de Ambos Conjuntos} \\ \text{Covariância de Ambos Conjuntos} & \text{Variância de Definir Y} \end{bmatrix}$$

$$C = \begin{bmatrix} 6{,}25 & -7{,}5 \\ -7{,}5 & 9 \end{bmatrix}$$

## Fórmula

A forma geral de uma matriz de covariância é dada a seguir:

$$\begin{bmatrix} Var(x_1) & \cdots & Cov(x_n, x_1) \\ \vdots & \ddots & \vdots \\ Cov(x_n, x_1) & \cdots & Var(x_n) \end{bmatrix}$$

Onde,

- **Variância da amostra:** $var(x_1) = \dfrac{\sum_{1}^{n} (x_i - \bar{x})^2}{n - 1}$
- **Covariância da amostra:** $cov(x_1, y_1) = \dfrac{\sum_{1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{n - 1}$
- **Variância populacional:** $var(x_n) = \dfrac{\sum_{1}^{n} (x_i - \mu)^2}{n}$
- **Covariância populacional:** $cov(x_n, y_n) = \dfrac{\sum_{1}^{n} (x_i - \mu_x)(y_i - \mu_y)}{n}$

Aqui,

- μ é a média da população.
- $\bar{x}$ é a média da amostra
- n é o número de observações.
- $x_i$ é a observação no conjunto de dados x

## Matriz de covariância 2 × 2

Sabemos que em uma matriz 2 × 2 existem duas linhas e duas colunas.

Portanto, a matriz de covariância 2 × 2 pode ser expressa como

$$\begin{bmatrix} var(x) & cov(x,y) \\ cov(x,y) & var(y) \end{bmatrix}$$

## Matriz de covariância 3 × 3

Em uma matriz 3x3, há 3 linhas e 3 colunas. Sabemos que, em uma matriz de covariância, os elementos da diagonal principal representam a variância e os elementos fora da diagonal principal representam a covariância.

Portanto, uma matriz de covariância 3 × 3 pode ser dada como

$$\begin{bmatrix} var(x) & cov(x,y) & cov(x,z) \\ cov(x,y) & var(y) & cov(y,z) \\ cov(x,z) & cov(y,z) & var(z) \end{bmatrix}$$

## Métodos para calcular a matriz de covariância

As dimensões de uma matriz de covariância são determinadas pelo número de variáveis em um determinado conjunto de dados. Se houver apenas duas variáveis em um conjunto, a matriz de covariância terá duas linhas e duas colunas. Da mesma forma, se um conjunto de dados tiver três variáveis, sua matriz de covariância terá três linhas e três colunas.

Os dados referem-se às notas obtidas por Anna, Caroline e Laura em Psicologia e História. Elabore uma matriz de covariância.

| Aluno    | Psicologia (X) | Histórico (Y) |
| -------- | -------------- | ------------- |
| Anna     | 80             | 70            |
| Caroline | 63             | 20            |
| Laura    | 100            | 50            |

Os seguintes passos devem ser seguidos:

**Passo 1:** Encontre a média da variável X. Some todas as observações da variável X e divida a soma obtida pelo número de termos. Assim, (80 + 63 + 100)/3 = 81.

**Passo 2:** Subtraia a média de todas as observações. (80 - 81), (63 - 81), (100 - 81).

**Passo 3:** Pegue os quadrados das diferenças obtidas acima e depois some-os. Assim, (80 - 81)² + (63 - 81)² + (100 - 81)².

**Passo 4:** Encontre a variância de X dividindo o valor obtido no Passo 3 por 1 a menos que o número total de observações. var(X) = [(80 - 81)² + (63 - 81)² + (100 - 81)²] / (3 - 1) = 343.

**Passo 5:** Da mesma forma, repita os passos 1 a 4 para calcular a variância de Y. Var(Y) = 633,333

**Passo 6:** Escolha um par de variáveis.

**Passo 7:** Subtraia a média da primeira variável (X) de todas as observações; (80 - 81), (63 - 81), (100 - 81).

**Passo 8:** Repita o mesmo para a variável Y; (70 - 47), (20 - 47), (50 - 47).

**Passo 9:** Multiplique os termos correspondentes: (80 - 81)(70 - 47), (63 - 81)(20 - 47), (100 - 81)(50 - 47).

**Passo 10:** Encontre a covariância somando esses valores e dividindo-os por (n - 1). Cov(X, Y) = [(80 - 81)(70 - 47) + (63 - 81)(20 - 47) + (100 - 81)(50 - 47)]/(3-1) = 260.

**Passo 11:** Utilize a fórmula geral da matriz de covariância para organizar os termos. A matriz fica assim:

$$\begin{bmatrix} 343 & 260 \\ 260 & 633.333 \end{bmatrix}$$

## Aplicações na vida real

- **Mercado de ações** - Os investidores usam uma matriz de covariância para ver como diferentes ações se comportam em conjunto.
- **Previsão do tempo** - Os meteorologistas a utilizam para estudar como a temperatura, a umidade e a velocidade do vento se relacionam ao longo do tempo.
- **Processamento de Imagens** - No reconhecimento facial, a covariância nos ajuda a identificar padrões e diferenças entre imagens através da análise das relações entre pixels.
- **Economia** - Os economistas utilizam essa ferramenta para analisar como diferentes indicadores econômicos se comportam em conjunto.
