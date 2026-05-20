# Módulo 2: Estruturas e Coleções - Exercícios

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Fixar o uso de `if/else`, loops de repetição (`for` / `while`) simples e a criação básica de Listas.

1. **Par ou Ímpar:** Peça um número inteiro e diga se ele é par ou ímpar (use o operador `%` e `if/else`).
2. **Acesso Negado:** Peça uma senha ao usuário. Se ele digitar "1234", mostre "Acesso Concedido", senão mostre "Acesso Negado".
3. **Maior de Três:** Peça três números distintos. Comparações lógicas devem determinar qual é o maior deles.
4. **Contagem Regressiva:** Usando um loop `for` e `range()`, imprima uma contagem regressiva de 10 até 1, e no final imprima "Fogo!". *(Pesquise sobre os argumentos do range).*
5. **Tabuada com Loop:** Refaça a tabuada do módulo anterior, mas agora use um loop `for` para gerar os múltiplos de 1 a 10 de forma inteligente.
6. **Soma dos Pares:** Crie um `for` que vá de 1 até 100. Some apenas os números que são pares e imprima o resultado final.
7. **Validador de Idade (While):** Peça a idade de uma pessoa. Se ela digitar um valor negativo ou maior que 150, diga "Idade Inválida" e use o `while` para pedir novamente até ela acertar.
8. **Criando sua Primeira Lista:** Peça ao usuário 5 nomes de filmes diferentes usando um loop `for` e vá adicionando num array (lista). No final, imprima a lista.
9. **Buscador na Lista:** Tenha uma lista pré-definida de 5 marcas de carro. Peça ao usuário para digitar uma marca. Se a marca estiver na lista (use o operador `in`), diga "Temos em estoque", senão "Não temos".
10. **Avaliador de Notas (Dicionário Básico):** Crie um dicionário com chave:nome e valor:nota de 3 alunos pré-definidos. Percorra o dicionário e para cada aluno diga se ele foi Aprovado (nota >= 7) ou Reprovado.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Operações complexas em listas (fatiamento, ordenação), algoritmos clássicos de loop e introdução a estruturas aninhadas.

11. **Fatiamento (Slicing):** Dada a lista `numeros = [10, 20, 30, 40, 50, 60, 70]`. Imprima apenas do 3º ao 5º item (30 a 50) usando notação de fatiamento `lista[a:b]`.
12. **Fibonacci Simples:** Peça ao usuário quantos termos da sequência de Fibonacci ele quer ver. Gere e imprima a sequência. (Ex de 5 termos: 0, 1, 1, 2, 3).
13. **Ordenação:** Crie uma lista com 10 números aleatórios soltos (ou digite-os). Use o método `.sort()` para ordená-los crescentemente e depois imprima-os em ordem decrescente (`.sort(reverse=True)` ou `[::-1]`).
14. **Boletim Complexo (Lista de Dicionários):** O programa lê em um loop `while True`: o nome e duas notas do aluno. Crie um dicionário para ele e adicione numa lista mestra. O loop para quando o usuário digitar "fim". No final, imprima uma tabela organizada de alunos e suas médias.
15. **Adivinhe o Número:** O computador "pensa" num número de 1 a 100 (`random.randint`). Você tem tentativas infinitas. Se você chutar alto, o programa diz "Menos". Se baixo, "Mais". Se acertar, diz quantas tentativas você precisou e o `while` encerra (`break`).
16. **Validador de E-mail Básico:** Leia um e-mail do usuário. Confirme se ele possui exatamente um "@", não termina com ponto e não possui espaços em branco. Use loops e condicionais, ou os métodos da string.
17. **Cifra de César:** Peça uma frase e um número (chave). Mova todas as letras dessa frase X posições para a frente no alfabeto. *Dica: as funções `ord()` e `chr()` transformam letras em números da tabela ASCII e vice-versa.*
18. **Cadastro de Trabalhador:** Crie um dicionário que leia o nome, ano de nascimento e carteira de trabalho. Calcule a idade baseada no ano. Se a carteira de trabalho for diferente de zero, leia também o ano de contratação e o salário, e calcule quantos anos faltam para a pessoa se aposentar (considere 35 anos de colaboração).
19. **Interseção de Listas:** Dadas duas listas de números A e B digitadas pelo usuário (separadas por vírgula no input), crie uma terceira lista apenas com os elementos que existem em ambas as listas, sem repetição. (Tente fazer com Loops e IFs, e depois refaça usando `Set` (Conjuntos) e a operação `&`).
20. **Caixa Registradora:** Um laço `while` lê o código e quantidade de um produto. Um Dicionário `estoque` contém `{codigo: [nome, preço, qtd_disponivel]}`. O programa deve checar se há estoque, subtrair do estoque, e ir somando no "Total a pagar". No fim, imprime o recibo completo e o novo estoque.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Matrizes (listas de listas), algoritmos teóricos de ordenação nativa sem métodos prontos e manipulação intrincada de memória.

21. **Matrix (Lista 2D):** Crie uma matriz 3x3 preenchida com valores lidos pelo teclado. Ao final, mostre a matriz formatada na tela e a soma dos valores da Terceira Coluna.
22. **Bubble Sort Manual:** Dada uma lista de 10 números desordenados. **NÃO use** o método `.sort()`. Implemente a ordenação Bubble Sort na mão (Um `for` dentro de um `for`, trocando os números de lugar `A, B = B, A` se o primeiro for maior que o segundo).
23. **Palíndromo Avançado:** Receba uma frase inteira. Limpe todos os espaços e pontuações e converta para minúsculo. Usando fatiamento de string, verifique se a frase é lida de trás para frente do mesmo modo que de frente para trás.
24. **Filtro Avançado com List Comprehension:** Dada uma lista de dicionários contendo informações de funcionários `[{"nome": "A", "salario": 2000, "departamento": "TI"}, ...]`. Usando UMA ÚNICA linha de código com `List Comprehension`, crie uma nova lista apenas com o *nome* dos funcionários da "TI" que ganham mais que R$3000.
25. **Gerador de Senha Forte:** O programa pede o tamanho da senha. Utilizando as bibliotecas nativas de `string` e `random`, gere uma senha garantindo que ela contenha *pelo menos* 1 letra maiúscula, 1 minúscula, 1 número e 1 caractere especial.
26. **Jogo da Forca:** Crie a base do clássico jogo. O programa tem uma palavra secreta e exibe "____" na tela. O usuário tenta uma letra. O programa percorre a string secreta. Se achar a letra, substitui no painel visual. O usuário tem 6 vidas, contabilize e mostre as partes da forca de forma simples no print.
27. **Frequência de Caracteres (Dicionário Dinâmico):** Receba um texto longo. O programa deve criar um dicionário vazio. Iterar pelo texto caractere por caractere. Se o caractere já existe no dicionário, soma 1. Se não, é criado com valor 1. Ao fim, imprima a letra mais utilizada.
28. **Agrupamento por Inicial (Dicionários com Listas):** Dada uma lista grande de nomes próprios aleatórios. Crie um programa que agrupe-os automaticamente em um Dicionário onde a chave é a Inicial (ex: 'A') e o valor é a Lista de nomes que começam com 'A'.
29. **Identificador de Números Primos Extremos:** Leia um número gigante. Desenvolva o algoritmo mais rápido possível usando `for` e `while` para dizer se ele é primo ou não (Dica: não precisa testar divisões até o próprio número, basta ir até a raiz quadrada dele `n ** 0.5`).
30. **Carrinho de Compras Interativo (CRUD Local Completo):** Crie um sistema completo em terminal com o Menu `[1] Add, [2] Remover, [3] Ver Carrinho, [4] Atualizar Quantidade, [5] Checkout`. Tudo rodando num `while True`. Se ele fechar o programa, ele perde os dados (isso será resolvido com banco de dados nos próximos módulos). Trate o cenário do usuário digitar lixo no menu (apenas print, sem usar Exceções/Errors nativos).
