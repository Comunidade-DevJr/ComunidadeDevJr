# Módulo 2: Controle de Fluxo e Coleções - Exercícios

Todos os exercícios devem ser desenvolvidos em C# e executados utilizando o terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar condicionais básicas, estruturas de repetição e vetores simples.

1. **Par ou Ímpar**: Leia um número inteiro do console e informe se ele é par ou ímpar.
2. **Maior de Dois**: Leia dois números e imprima qual deles é o maior.
3. **Validador de Nota**: Leia uma nota escolar de 0.0 a 10.0. Se for maior ou igual a 7.0, exiba "Aprovado". Se estiver entre 5.0 e 6.9, exiba "Recuperação". Se for menor que 5.0, exiba "Reprovado".
4. **Contagem Regressiva**: Use um loop `while` ou `for` para imprimir uma contagem regressiva de 10 a 1 no terminal, finalizando com a mensagem "Fogo!".
5. **Números Pares**: Imprima todos os números pares entre 1 e 50 usando o laço `for`.
6. **Soma com While**: Leia números inteiros do teclado repetidamente. O loop deve terminar apenas quando o usuário digitar o número `0`. No final, exiba a soma de todos os números digitados.
7. **Maior Valor do Array**: Crie um array estático de inteiros de tamanho 5. Peça para o usuário preencher os 5 valores. No final, exiba qual é o maior número contido no array.
8. **Lista de Nomes**: Crie uma lista dinâmica (`List<string>`). Adicione 3 nomes nela via digitação do usuário e use um laço `foreach` para imprimir todos com a saudação `"Olá, [nome]"`.
9. **Expressão Switch de Dias**: Leia um número inteiro de 1 a 7 e exiba o dia da semana correspondente (1 = Domingo, 2 = Segunda, etc.) utilizando uma expressão `switch` moderna do C#.
10. **Tabuada Dinâmica**: Peça um número inteiro ao usuário e exiba a tabuada dele de 1 a 10 utilizando um loop `for`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Combinar múltiplos laços de repetição, listas dinâmicas, validações lógicas e busca em vetores/dicionários.

11. **Média de Notas Dinâmica**: Peça ao usuário a quantidade de alunos em uma sala. Crie um array desse tamanho, leia as notas de cada um e, ao final, calcule e exiba a média geral da sala.
12. **Busca na Lista**: Leia uma lista de 5 frutas digitadas pelo usuário. Em seguida, peça para ele buscar o nome de uma fruta. O programa deve exibir se a fruta foi encontrada ou não na lista.
13. **Inversor de Array**: Crie um array de 10 elementos. Preencha-o sequencialmente e escreva um código que inverta a ordem dos elementos do array sem usar o método `Array.Reverse()`.
14. **Cadastro Simples de Contatos**: Crie um Dicionário (`Dictionary<string, string>`) onde a chave é o nome de um contato e o valor é o telefone dele. Permita que o usuário insira 3 contatos e, depois, digite o nome de um contato para obter o telefone dele.
15. **Menu Interativo**: Crie um menu no terminal que fique em loop até que a opção de saída seja escolhida:
    - `1 - Adicionar Nome na Lista`
    - `2 - Remover Nome da Lista`
    - `3 - Listar Nomes`
    - `4 - Sair`
16. **Verificador de Primalidade**: Leia um número inteiro e diga se ele é um número primo (divisível apenas por 1 e por ele mesmo).
17. **Fatorial de um Número**: Peça um número inteiro positivo ao usuário e calcule o seu fatorial (ex: $5! = 5 \times 4 \times 3 \times 2 \times 1 = 120$).
18. **Filtragem de Array**: Crie um array de 10 números inteiros. Crie uma lista chamada `pares` e outra chamada `impares`. Copie os números do array para as respectivas listas e exiba-as.
19. **Contagem de Vogais**: Leia uma string e conte quantas vogais ('a', 'e', 'i', 'o', 'u') aparecem no texto, usando um laço `foreach` e analisando caractere por caractere.
20. **Conversão de Status de Pedido**: Crie um dicionário que mapeia códigos numéricos de status (1 = "Pendente", 2 = "Pago", 3 = "Enviado", 4 = "Entregue"). Leia o código digitado pelo usuário e exiba o status correspondente. Se o código não existir, informe "Status Inválido".

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Resolver problemas complexos de lógica combinando múltiplas estruturas de repetição, matrizes e algoritmos de ordenação ou manipulação de coleções.

21. **Ordenação Bolha (Bubble Sort)**: Leia 8 números reais informados pelo usuário e armazene-os em um array. Sem usar `Array.Sort()`, escreva o algoritmo Bubble Sort para ordenar o array de forma crescente e imprima o resultado.
22. **Multiplicação de Matrizes**: Crie duas matrizes bidimensionais 2x2 de inteiros. Peça para o usuário digitar os valores de ambas. Execute a multiplicação de matrizes matemática e exiba a matriz resultante no console.
23. **Validador de Senhas**: Peça para o usuário criar uma senha. A senha deve cumprir regras de segurança: mínimo de 8 caracteres, pelo menos 1 letra maiúscula, 1 minúscula e 1 caractere especial (ex: `@`, `#`, `!`). O programa deve validar em loop até que o usuário crie uma senha válida.
24. **Remoção de Duplicatas**: Leia 10 números inteiros e insira-os em uma lista. Desenvolva um algoritmo que remova todos os elementos duplicados da lista, mantendo apenas a primeira ocorrência de cada número, sem utilizar o LINQ (`Distinct()`).
25. **Fila de Atendimento**: Crie um simulador de fila de banco usando uma estrutura de fila (`Queue<string>`). Dê ao usuário opções de: `1 - Adicionar Cliente à Fila`, `2 - Atender Cliente (remover)`, `3 - Mostrar Fila`, `4 - Sair`.
26. **Sequência de Fibonacci**: Peça um número inteiro $N$ ao usuário. Imprima no terminal os primeiros $N$ números da sequência de Fibonacci (onde cada número é a soma dos dois anteriores: 0, 1, 1, 2, 3, 5, 8...).
27. **Jogo de Adivinhação**: O computador escolhe um número aleatório de 1 a 100. O usuário tem exatamente 7 tentativas para adivinhar. A cada palpite, o computador deve indicar se o número correto é maior ou menor.
28. **Histograma de Letras**: Leia uma frase longa do usuário. Crie um dicionário para contar a frequência de cada letra (desconsidere espaços e pontuações). Imprima um gráfico de barras simples no terminal (ex: `A: *****`).
29. **Rotacionar Vetor**: Crie um array de 6 inteiros. Leia um número $K$ e faça com que o array seja rotacionado à direita $K$ vezes (ex: array `{1, 2, 3, 4, 5, 6}` rotacionado $K=2$ vezes vira `{5, 6, 1, 2, 3, 4}`).
30. **Matriz Caracol (Espiral)**: Peça um número inteiro $N$. Gere e imprima uma matriz bidimensional $N \times N$ preenchida com números sequenciais de $1$ a $N^2$ organizados em formato espiral (caracol), começando do canto superior esquerdo e girando para dentro.
