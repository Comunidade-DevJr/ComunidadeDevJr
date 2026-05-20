# Módulo 1: Fundamentos - Exercícios

Neste módulo os exercícios são executados diretamente no terminal do seu computador (CMD, PowerShell ou bash).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar input, print e cálculos matemáticos básicos.

1. **Hello World Personalizado:** Peça o nome do usuário (`input()`) e imprima "Olá, [nome]!".
2. **Soma Simples:** Peça dois números ao usuário, converta-os para `int` e imprima a soma deles.
3. **Dobro e Triplo:** Peça um número e imprima o seu dobro e o seu triplo.
4. **Calculadora de Média:** Peça as notas de 3 provas de um aluno e calcule a média aritmética.
5. **Conversor de Medidas:** Leia uma distância em metros e imprima os valores equivalentes em centímetros e milímetros.
6. **Tabuada Simples:** Peça um número inteiro. Imprima na tela a tabuada matemática (multiplicação de 1 a 10) desse número. *Dica: faça no braço, linha por linha (ex: `print(f"{num} x 1 = {num*1}")`).*
7. **Conversor de Moedas:** Peça quanto dinheiro uma pessoa tem na carteira em Reais (R$) e imprima quantos Dólares (US$) ela pode comprar (Considere 1 US$ = R$ 5,00).
8. **Pintando a Parede:** Peça a largura e a altura de uma parede em metros. Calcule a sua área e a quantidade de tinta necessária para pintá-la, sabendo que cada litro de tinta pinta uma área de 2m².
9. **Cálculo de Desconto:** Peça o preço de um produto. Calcule e mostre seu novo preço, com 5% de desconto.
10. **Aumento Salarial:** Peça o salário de um funcionário. Mostre o seu novo salário com 15% de aumento.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Misturar manipulação de strings (texto) com f-strings e lógicas de conversão (`float`, `len()`).

11. **Analisador de Textos:** Crie um programa que leia o nome completo de uma pessoa e mostre: 
    - O nome com todas as letras maiúsculas.
    - O nome com todas as letras minúsculas.
    - Quantas letras ao todo (sem considerar espaços).
    - *Dica: use os métodos `.upper()`, `.lower()`, `.replace()`, `.strip()`.*
12. **Separador de Dígitos:** Peça um número de 0 a 9999 e o armazene como string. Imprima na tela separadamente a unidade, dezena, centena e milhar (Lendo as posições dos caracteres da string, ou usando matemática - divisão e resto).
13. **Santo ou Não?** Crie um programa que leia o nome de uma cidade e diga "True" ou "False" se ela começa com a palavra "Santo". *Dica: você pode fatiar a string `cidade[:5]` e comparar, ou ver se tem a palavra*.
14. **Encontrador de A's:** Peça uma frase e imprima: Quantas vezes aparece a letra "A" e em que posição ela aparece a primeira vez. *Dica: use `.count()` e `.find()`.*
15. **Primeiro e Último Nome:** Peça o nome completo. Divida o nome e mostre separadamente o primeiro e o último nome (Para isso, você precisará dar um pequeno salto e aprender usar o método `.split()`).
16. **Calculadora de Aluguel de Carro:** Peça a quantidade de dias que um carro foi alugado e a quantidade de Km rodados. Calcule o preço a pagar (R$60/dia e R$0.15/Km rodado).
17. **Divisão de Conta:** Peça o valor da conta de um restaurante e o número de pessoas na mesa. Adicione 10% de gorjeta e imprima quanto cada pessoa deve pagar.
18. **Trocador de Caracteres:** Leia uma string. Troque todas as ocorrências da primeira letra pela string '$', exceto a própria primeira letra. Ex: `python pycharm` -> `python $ycharm`.
19. **Conversor de Temperatura:** Peça uma temperatura em graus Celsius e converta para Fahrenheit (`F = C * 1.8 + 32`).
20. **Formatador de CPF:** Peça 11 números (string) de um CPF (apenas números). Imprima o CPF formatado no padrão `XXX.XXX.XXX-XX`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercícios puramente matemáticos e lógicos que exigem domínio absoluto de operadores (`//`, `%`, `**`) sem depender de estruturas de controle.

21. **Caixa Eletrônico (Sem Loops):** Peça um valor inteiro para saque. Sabendo que o caixa possui notas de 50, 20 e 10 reais, calcule e imprima a menor quantidade de notas possível que compõe esse valor. Use divisão inteira (`//`) e resto (`%`). Assuma que o valor sempre será múltiplo de 10.
22. **Inversor de Número (Aritmético):** Peça um número inteiro de **exatamente** 3 dígitos (ex: 123). Sem converter para string de jeito nenhum, calcule e imprima o número invertido (321) usando operações de divisão inteira e módulo.
23. **Tempo em Segundos:** Peça uma duração total em segundos. Imprima isso convertido em horas, minutos e segundos restantes (ex: 3665 segundos = 1h, 1m, 5s).
24. **Raízes da Equação 2º Grau:** Peça os coeficientes $a$, $b$ e $c$ de uma equação do tipo $ax^2 + bx + c = 0$. Calcule o Delta e em seguida as duas raízes usando apenas fórmulas aritméticas (Dica: raiz quadrada no Python é o mesmo que elevar à potência de `0.5`, ou seja, `numero ** 0.5`).
25. **Distância entre Dois Pontos:** Peça as coordenadas ($x_1$, $y_1$) e ($x_2$, $y_2$) de dois pontos num plano cartesiano e calcule a distância geométrica entre eles.
26. **Permutações Possíveis:** Peça um número $n$ (total de itens). Sabendo a fórmula matemática simplificada de combinação (simplifique a lógica ou estude-a online), calcule um valor apenas operando números.
27. **Validador Lógico Genérico:** Peça três números, A, B e C. Sem usar IFs, faça o programa imprimir True apenas se: A for maior que B, E C for par, E (A+B) não for negativo. (Uma longa expressão Booleana usando `and`/`or`/`not`).
28. **Arredondamento Personalizado:** O Python possui funções de arredondar, mas tente fazer na mão: peça um número float. Se a parte decimal dele for menor que 0.5, arredonde para baixo; se for maior ou igual, arredonde para cima, usando apenas adição e "casting" de tipos.
29. **Calculadora de Tinta (Sobras):** Lembra do exercício 8? Melhore-o. As tintas agora vêm em latas de 18L (R$80) ou galões de 3.6L (R$25). Sem usar o comando "if", calcule como comprar apenas Latas de 18L e imprima o preço total e quantidade (Dica: arredonde pra cima matematicamente somando o quase-limite antes de dividir).
30. **Desafio do Operador Bitwise:** Pesquise sobre operadores *Bitwise* (`&`, `|`, `^`, `<<`, `>>`). Peça um número. Aplique um "Shift Left" de 1 casa (`numero << 1`). O que aconteceu com o número matematicamente falando? Imprima a resposta junto com o novo valor.
