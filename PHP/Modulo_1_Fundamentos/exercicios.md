# Módulo 1: Fundamentos - Exercícios

Neste módulo, todos os exercícios devem ser criados e executados via linha de comando no terminal (`php nome_do_arquivo.php`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar leitura (`readline`), escrita (`echo`) e operações aritméticas simples.

1.  **Hello World Personalizado:** Leia o nome do usuário (`readline`) e imprima "Olá, [nome]!".
2.  **Soma de Inteiros:** Leia dois números inteiros, faça a conversão explícita para `(int)` e imprima a soma deles.
3.  **Dobro e Metade:** Leia um número e imprima na tela o seu dobro e a sua metade.
4.  **Média de Notas:** Leia três notas escolares (floats) e imprima a média aritmética simples delas.
5.  **Conversor de Distância:** Leia uma medida em metros e a converta para centímetros e milímetros.
6.  **Tabuada Simples:** Peça um número inteiro e imprima a sua tabuada de multiplicação de 1 a 10 (linha por linha, sem usar loops).
7.  **Conversor de Dólar:** Leia um valor em Reais (R$) e imprima quantos Dólares (US$) o usuário pode comprar. Considere a cotação fixa de US$ 1.00 = R$ 5.00.
8.  **Cálculo de Área de Parede:** Leia a largura e a altura de uma parede em metros. Calcule a sua área em metros quadrados e a quantidade de tinta necessária para pintá-la, sabendo que cada litro de tinta pinta 2 metros quadrados.
9.  **Desconto de Loja:** Leia o preço original de um produto e exiba o novo valor com 7% de desconto.
10. **Ajuste Salarial:** Leia o salário atual de um colaborador e mostre o novo valor com 12% de aumento.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Misturar manipulação básica de strings com formatação numérica e lógicas de conversão.

11. **Analisador de Nome Completo:** Leia o nome completo de uma pessoa e exiba:
    - O nome em letras maiúsculas (Dica: pesquise sobre a função multibyte `mb_strtoupper`).
    - O nome em letras minúsculas (`mb_strtolower`).
    - Quantas letras o nome tem (excluindo os espaços).
12. **Separador de Dígitos:** Leia um número inteiro entre 100 e 999 como string. Imprima separadamente a centena, a dezena e a unidade desse número acessando as posições da string.
13. **Verificador de Prefixo:** Leia o nome de um estado do Brasil. Verifique se ele começa com a palavra "Rio". Imprima `1` ou `true` caso sim, e vazio/`false` caso contrário.
14. **Contador de Letras:** Leia uma frase curta do usuário. Imprima quantas vezes a letra "e" (ou "E") aparece na frase, e em qual índice ela aparece pela primeira vez (Dica: pesquise por `mb_substr_count` e `strpos`).
15. **Primeiro e Último Nome:** Leia o nome completo de uma pessoa. Converta a string em um array de palavras utilizando a função `explode` e exiba separadamente o primeiro e o último nome do usuário.
16. **Cálculo de Aluguel:** Peça a quantidade de dias que um carro foi alugado e a quantidade de quilômetros rodados. Calcule o preço total, sabendo que a diária custa R$ 80,00 e cada quilômetro custa R$ 0,20.
17. **Divisão de Conta:** Leia o valor total de uma conta de bar e a quantidade de pessoas para dividir. Adicione 10% da taxa de serviço no valor final e exiba quanto cada pessoa pagará, formatando com duas casas decimais (`number_format`).
18. **Criptografia de Caractere:** Leia uma palavra. Substitua todas as ocorrências da primeira letra pelo caractere `#`, exceto a primeira letra propriamente dita (ex: `arara` -> `ar#r#`).
19. **Conversor de Temperatura:** Leia uma temperatura em graus Fahrenheit e converta para Celsius (`C = (F - 32) / 1.8`).
20. **Formatador de CPF Simples:** Leia uma string contendo apenas 11 números de um CPF. Imprima o CPF formatado no padrão `XXX.XXX.XXX-XX`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desafios matemáticos e lógicos resolvidos puramente com operadores lógicos e aritméticos, sem utilizar condicionais (`if`/`else`).

21. **Caixa Eletrônico CLI:** Leia um valor inteiro de saque (múltiplo de 10). Calcule a menor quantidade de notas de R$ 50, R$ 20 e R$ 10 necessária para compor o valor. Use apenas operadores aritméticos de divisão inteira (`intdiv`) e resto (`%`).
22. **Inversor Numérico:** Leia um número inteiro positivo de exatamente 3 dígitos (ex: 789). Sem usar nenhuma função de string, use apenas operadores aritméticos para obter e exibir o número invertido (987).
23. **Conversor de Segundos:** Leia uma quantidade total de segundos. Converta e imprima o valor dividido em horas, minutos e segundos restantes (ex: 3665 segundos = 1h 1m 5s).
24. **Fórmula de Bhaskara:** Peça os coeficientes $a$, $b$ e $c$ de uma equação de segundo grau. Calcule o Delta e em seguida as duas raízes possíveis utilizando operadores matemáticos e a função de raiz quadrada do PHP (`sqrt()`).
25. **Distância Cartesiana:** Leia as coordenadas $x_1, y_1$ e $x_2, y_2$ de dois pontos em um plano cartesiano. Calcule e exiba a distância euclidiana entre eles.
26. **Juros Compostos:** Leia um capital inicial, uma taxa de juros mensal (%) e um período em meses. Calcule e exiba o montante final acumulado usando a fórmula de juros compostos com exponenciação.
27. **Validador Lógico Sem Condicional:** Peça três números inteiros: A, B e C. Escreva uma única expressão booleana que retorne `true` (ou `1`) apenas se A for maior que B, E C for um número ímpar, E a soma de A + B for positiva.
28. **Arredondamento Manual:** Leia um número float. Sem usar funções prontas como `round`, `ceil` ou `floor`, elabore uma lógica matemática que converta para inteiro arredondando para baixo se a decimal for menor que 0.5 e para cima se for maior ou igual.
29. **Calculadora de Latas de Tinta:** Leia a área a ser pintada. Cada lata de 18L custa R$ 80 e pinta 100m². Sem utilizar o comando `if`, calcule quantas latas inteiras de tinta o usuário deve comprar para pintar toda a parede (mesmo que sobre tinta) e o preço final.
30. **Operadores Bitwise:** Pesquise sobre operadores bitwise em PHP. Leia um número inteiro do usuário. Execute um deslocamento de bits para a esquerda em 1 bit (`$numero << 1`). Imprima o resultado e explique a operação matemática implícita.
