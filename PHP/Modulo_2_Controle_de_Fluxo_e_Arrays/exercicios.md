# Módulo 2: Controle de Fluxo e Arrays - Exercícios

Todos os exercícios devem ser executados no terminal (`php nome_do_script.php`) ou usando servidores web locais.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar estruturas condicionais simples (`if`/`else`), laços de repetição básicos e arrays indexados.

1.  **Par ou Ímpar:** Leia um número inteiro do terminal. Verifique se ele é par ou ímpar e exiba a mensagem correspondente.
2.  **Aprovado ou Reprovado:** Leia duas notas escolares de um aluno. Calcule a média. Se a média for 7.0 ou superior, imprima "Aprovado", caso contrário, imprima "Reprovado".
3.  **Maior de Dois:** Leia dois números inteiros e exiba qual deles é o maior.
4.  **Radar de Velocidade:** Leia a velocidade de um carro. Se ultrapassar 80 km/h, exiba uma mensagem dizendo que ele foi multado e o valor da multa (R$ 5,00 por cada km acima do limite).
5.  **Lista de Compras:** Crie um array indexado com 5 itens de mercado. Imprima o terceiro item do array.
6.  **Loop Contagem:** Escreva um programa que imprima na tela os números de 1 a 20 utilizando um loop `for`.
7.  **Loop Regressivo:** Escreva um programa que imprima de 10 até 1 na tela em ordem decrescente utilizando um loop `while`.
8.  **Soma de Ímpares:** Calcule e exiba a soma de todos os números ímpares entre 1 e 50 utilizando um loop.
9.  **Busca em Array:** Crie um array contendo nomes de frutas. Peça para o usuário digitar uma fruta. Use `in_array` para verificar se a fruta está na lista e imprima o status.
10. **Aumento Condicional:** Leia o salário de um funcionário. Se for maior que R$ 1.500,00, calcule um aumento de 10%. Se for menor ou igual, calcule 15%. Exiba o novo salário.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Integrar loops aninhados, arrays associativos, iteração com `foreach` e a expressão `match`.

11. **Calculadora com Match:** Leia dois números e um caractere de operação matemática (`+`, `-`, `*`, `/`). Utilize a expressão `match` para calcular e imprimir o resultado.
12. **Classificação de Notas:** Leia uma nota de 0 a 10. Use `match` para exibir a classificação: 0 a 4.9 ("Insuficiente"), 5 a 6.9 ("Regular"), 7 a 8.9 ("Bom") e 9 a 10 ("Excelente").
13. **Ficha de Usuário:** Crie um array associativo contendo dados de um usuário (nome, idade, cidade, profissão). Use um loop `foreach` para imprimir as informações no formato: `Chave: Valor`.
14. **Média de Array Associativo:** Crie um array associativo contendo o nome e o preço de 5 produtos de tecnologia. Calcule a média aritmética dos preços de todos os produtos.
15. **Filtro de Idade:** Crie um array contendo nomes de pessoas e suas respectivas idades. Use um loop para imprimir apenas os nomes de pessoas que possuem 18 anos ou mais.
16. **Busca por Chave:** Crie um dicionário de contatos (nome => telefone). Peça um nome ao usuário. Verifique se o nome existe no array associativo (usando `array_key_exists`) e imprima o telefone correspondente ou "Contato não encontrado".
17. **Conversor de Meses:** Peça um número de 1 a 12. Use `match` para exibir o nome do mês correspondente em português.
18. **Remover Duplicatas:** Crie um array indexado com números repetidos. Use a função `array_unique` para remover os duplicados e imprima o array limpo na tela.
19. **Fatorial:** Leia um número inteiro do terminal e calcule o seu fatorial usando um loop `for`.
20. **Lista Invertida:** Crie um array com 10 números inteiros aleatórios. Inverta a ordem dos elementos do array sem usar a função pronta `array_reverse` (crie a lógica de inversão com loops).

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercícios complexos envolvendo lógica matricial, ordenação e manipulação avançada de arrays associativos e multidimensionais.

21. **Sequência de Fibonacci:** Leia um número inteiro N e imprima os N primeiros termos da sequência de Fibonacci salvando-os em um array indexado.
22. **Boletim Escolar Multidimensional:** Crie um array multidimensional contendo informações de alunos. Cada aluno deve ser um array associativo com as chaves: `nome` e `notas` (um array de 3 floats). Percorra o array, calcule a média de cada aluno e exiba se ele foi aprovado (média >= 7.0) ou não.
23. **Ordenação Manual de Array:** Crie um array com 10 números inteiros bagunçados. Sem utilizar funções nativas de ordenação do PHP (como `sort`, `asort`, etc.), ordene o array de forma crescente utilizando o algoritmo Bubble Sort ou Selection Sort em PHP.
24. **Transposição de Matriz:** Crie uma matriz $3\times3$ representada por um array multidimensional no PHP. Escreva uma lógica que calcule a matriz transposta (linhas viram colunas) e exiba na tela de forma legível.
25. **Frequência de Caracteres:** Leia uma frase longa do usuário. Conte a frequência de aparição de cada letra individualmente (desconsiderando espaços) e salve os resultados em um array associativo em que a chave é a letra e o valor é a contagem. Exiba a letra mais frequente.
26. **Fusão de Listas (Merge):** Crie dois arrays de números previamente ordenados. Escreva um algoritmo de mesclagem que combine ambos em um terceiro array que também termine ordenado, sem usar a função `sort` ou `array_merge`.
27. **Carrinho de Compras (Array):** Crie um array multidimensional representando itens em um carrinho de compras. Cada item possui: `nome`, `preco_unitario` e `quantidade`. Calcule o valor total do carrinho e filtre os produtos cuja quantidade seja maior que 2.
28. **Validador de CPF (Algoritmo):** Peça 11 números de CPF. Desenvolva o algoritmo matemático completo de validação dos dois dígitos verificadores do CPF utilizando loops, operações matemáticas de resto de divisão e arrays.
29. **Jogo da Velha (Tabuleiro):** Crie um array multidimensional $3\times3$ representando um tabuleiro de jogo da velha. Popule algumas posições com "X" e "O". Crie uma lógica condicional no PHP que verifique se há um vencedor (linha, coluna ou diagonal completa) e imprima o tabuleiro formatado no terminal.
30. **Agrupamento de Dados:** Crie um array de pessoas em que cada uma tem `nome` e `cidade`. Crie um script que agrupe essas pessoas por cidade, de modo que o resultado final seja um array associativo em que a chave é o nome da cidade e o valor é um array com os nomes das pessoas que residem nela.
