# Módulo 1: Fundamentos de Dados e NumPy - Exercícios

Neste módulo os exercícios devem preferencialmente ser feitos utilizando o Jupyter Notebook (.ipynb). O `import numpy as np` é assumido em todos eles. **Regra de ouro:** Tente não usar `for` ou `while` em nenhum exercício.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Criação de arrays e o poder do Broadcasting (matemática veloz sem loops).

1. **A Conversão:** Crie uma lista comum do Python de 1 a 5. Converta-a para um array NumPy e imprima seu tipo (`type()`) e o tipo dos dados dentro dele (`array.dtype`).
2. **Geradores 1:** Crie um array de 10 zeros. Depois, um de 10 uns. Em seguida, um array com 10 números "5".
3. **Geradores 2:** Crie um array de números inteiros sequenciais de 10 a 50 (incluso).
4. **Reshape Básico:** Pegue um array de números de 0 a 8 e transforme-o em uma Matriz 3x3 usando a função `.reshape(linhas, colunas)`.
5. **Broadcasting de Soma:** Crie um array contendo os preços `[100, 250, 300]`. Aplique um imposto de 15% somando em todos de uma vez só usando operações matemáticas (+, *).
6. **Slicing Clássico:** Dado o array `a = np.arange(10, 21)`, selecione e imprima apenas os elementos do índice 2 até o 5.
7. **Inversão Rápida:** Inverta a ordem de um array de 1 a 10 usando fatiamento reverso (`[::-1]`).
8. **Matemática Vetorial:** Crie dois arrays 1D de tamanho 4. O primeiro sendo a Base e o segundo a Altura de vários retângulos. Calcule e crie um novo array com as áreas (Base * Altura) de cada um.
9. **Identidade:** Crie uma matriz Identidade de tamanho 3x3 usando a função `np.eye()`.
10. **Estatísticas Essenciais:** Crie um array com 20 números aleatórios (`np.random.rand()`). Encontre e imprima a média, o valor mínimo, o valor máximo e o desvio padrão (`.std()`).

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Matrizes Multidimensionais, Slicing complexo e Filtros Máscara (Boolean Masking).

11. **Filtro Máscara:** Dado o array `idades = np.array([15, 22, 17, 30, 45, 12, 18])`. Crie um novo array apenas com as pessoas MAIORES DE IDADE (>= 18) usando indexação booleana.
12. **Filtro Múltiplo:** Num array de números aleatórios inteiros de 1 a 100 (tamanho 20), extraia apenas os números que são pares E maiores que 50.
13. **Substituição Condicional (`np.where`):** Você tem um array de notas `[4.0, 7.5, 8.0, 3.2, 5.5]`. Usando a função mágica `np.where(condicao, valor_se_verdadeiro, valor_se_falso)`, substitua todas as notas menores que 6.0 pela string 'Reprovado', e as maiores/iguais a 6.0 por 'Aprovado'.
14. **Slicing de Matriz (2D):** Crie uma matriz 5x5 com valores de 1 a 25. Extraia e imprima apenas a "sub-matriz" interna 3x3 do meio (ignorando as bordas).
15. **Busca de Eixos (Axis 0 e 1):** Crie uma matriz 4x3 representando 4 funcionários e seus 3 salários (mês 1, 2, 3). Calcule o salário médio de CADA funcionário (axis=1) e a soma de salários pagos a CADA mês pela empresa (axis=0).
16. **Achando o Índice:** Você tem uma matriz 1D gigante de temperaturas aleatórias de 0 a 40 ao longo do ano. Ache a temperatura máxima E mostre também em qual DIA (índice) ela ocorreu usando `.argmax()`.
17. **Aleatoriedade de Sementes:** Use `np.random.seed(42)`. Depois, crie uma matriz 2x2 com números aleatórios. O que acontece se você rodar a célula várias vezes? O que a semente (seed) garante na Ciência de Dados?
18. **Linspace e Gráficos:** Crie o array X usando `np.linspace` que vá de 0 a $2\pi$ (use `np.pi`) com 100 pontos. Calcule o array Y como sendo `np.sin(X)`. (Se souber matplotlib, plote o gráfico de Y em função de X. Se não, apenas veja os dados numéricos).
19. **Transposição de Matriz:** Crie uma matriz 2x5. Transforme-a numa matriz 5x2 usando a propriedade de transposição `matriz.T`.
20. **Normalização Min-Max:** Dado um array aleatório de valores entre 10 e 90, normalize todo o array para que os valores fiquem entre 0 e 1, usando a fórmula: $X_{norm} = \frac{X - X_{min}}{X_{max} - X_{min}}$.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Operações de conjunto, ordenação multieixos, leitura/escrita em disco nativa e empilhamento de matrizes.

21. **Set no NumPy:** Crie dois arrays A e B com alguns números repetidos em comum. Use as funções de conjunto do Numpy como `np.intersect1d(a, b)` para achar os elementos comuns e `np.setdiff1d(a, b)` para achar os que estão em A mas não em B.
22. **Stacking (Empilhamento):** Você tem duas matrizes 2x2. Crie uma matriz 4x2 empilhando-as verticalmente com `np.vstack()`, e depois uma matriz 2x4 empilhando-as horizontalmente com `np.hstack()`.
23. **Ordenação Clássica vs Argsort:** Crie um array desordenado. Ordene-o usando `np.sort()`. Agora imagine que você tem um array `nomes = ['Ze', 'Ana', 'Bia']` e `idades = [30, 20, 25]`. Use o super poderoso `np.argsort(idades)` para obter os índices de ordenação e aplique-os no array de `nomes` para ordenar as pessoas por idade!
24. **Condição "Any" e "All":** Num array booleano (ex: `a = np.array([True, False, True])`), a função `.any()` retorna True se pelo menos UM for True, e `.all()` só se TODOS forem. Crie um array de números aleatórios e responda de forma elegante: "Existem números negativos no array?" (retorna Booleano único).
25. **Lendo Arquivos Txt Crús:** O numpy tem um leitor nativo muito rápido para logs numéricos pesados antes mesmo do Pandas existir. Crie um arquivo txt simples com 5 números, um embaixo do outro. Leia usando `np.loadtxt('dados.txt')`.
26. **Manipulação Condicional de Matriz 2D:** Numa imagem de pixels preta e branca (Matriz 10x10 aleatória de valores entre 0 e 255), crie uma borda branca artificial em torno dela substituindo as linhas 0 e 9, e colunas 0 e 9 pelo valor absoluto 255.
27. **Média Móvel (Slicing avançado ou Convolve):** Dado um array de preço de ações ao longo de 10 dias. Calcule o array de "Média Móvel Simples de 3 dias". O array resultante terá tamanho $N-2$. (Tente fatiando ou estude `np.convolve`).
28. **Matemática Vetorial 3D:** NumPy não lida só com 2D (Tabelas). Crie um array 3D com formato (2, 3, 4) — representando 2 blocos, contendo cada bloco 3 linhas e 4 colunas. Preencha com números aleatórios. Como você calcularia a soma total de apenas o *primeiro bloco*?
29. **Valores Not-a-Number (NaN):** Em dados reais faltam dados. Crie `a = np.array([1.0, 2.0, np.nan, 4.0])`. Tente dar um `a.mean()`. Ele vai retornar `nan`. Pesquise qual é a função mágica do NumPy equivalente ao `mean()` mas que *ignora* matematicamente os buracos negros do `nan`.
30. **Cálculo de Distância Euclidiana Vetorizada:** Você tem um ponto alvo `P = [5, 5]` e um array com milhares de coordenadas de clientes `C = [[1, 2], [5, 4], [8, 9], ...]`. Usando pura álgebra do NumPy (Sem loops e sem importar `scipy`), calcule a distância exata entre TODOS os milhares de clientes e o ponto alvo `P` de uma única vez. (Fórmula da distância $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$).
