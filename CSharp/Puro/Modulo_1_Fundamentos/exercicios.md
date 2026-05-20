# Módulo 1: Fundamentos - Exercícios

Todos os exercícios devem ser desenvolvidos em C# e executados utilizando o terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar leitura e escrita em console, tipos primitivos e aritmética básica.

1. **Mensagem de Boas-Vindas**: Leia o primeiro nome do usuário e exiba uma mensagem formatada: `"Olá, [nome]! Seja bem-vindo ao mundo do C#."`.
2. **Soma Simples**: Leia dois números inteiros digitados pelo usuário, converta-os usando `int.Parse` ou `Convert.ToInt32` e exiba a soma aritmética deles.
3. **Dobro, Triplo e Raiz**: Leia um número real (`double`) e mostre na tela o seu dobro, o seu triplo e a sua raiz quadrada (Dica: pesquise sobre a classe estática `System.Math`).
4. **Calculadora de Média**: Peça ao usuário que digite quatro notas bimestrais (valores decimais), calcule a média aritmética simples e exiba o resultado formatado.
5. **Conversor de Metros**: Leia um valor em metros e converta para centímetros e milímetros, exibindo todas as medidas no terminal.
6. **Tabuada Estática**: Leia um número inteiro do usuário e mostre a sua tabuada de multiplicação de 1 a 10 de forma estática (linha por linha, sem usar laços de repetição).
7. **Conversão Cambial**: Peça um valor monetário em Reais (R$) e converta para Dólares (US$). Considere a cotação fixa de 1 Dólar = R$ 5,15. Formate a saída como moeda.
8. **Pintando a Parede**: Peça a largura e a altura de uma parede em metros. Calcule a área total e a quantidade necessária de tinta para pintá-la, sabendo que cada litro de tinta cobre exatamente 2 metros quadrados.
9. **Desconto de Black Friday**: Leia o preço cheio de um produto e mostre o valor final aplicando um desconto fixo de 15%.
10. **Aumento Salarial**: Leia o salário bruto de um funcionário e exiba o novo salário acrescido de 8,5% de aumento.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Combinar concatenações complexas, manipulação de textos e strings, conversão de tipos explícita (casting) e operadores lógicos.

11. **Análise de Texto**: Leia o nome completo do usuário. Exiba:
    - O nome com todas as letras maiúsculas.
    - O nome com todas as letras minúsculas.
    - O total de caracteres na string (sem contar espaços).
12. **Quebrando Inteiros**: Peça um número inteiro de 4 dígitos. Imprima no console o dígito do milhar, da centena, da dezena e da unidade de forma isolada, acessando os caracteres da string.
13. **Verificador de Sobrenome**: Leia um nome completo. Verifique se o nome possui o sobrenome "Silva" (desconsidere letras maiúsculas ou minúsculas). Retorne `true` ou `false`.
14. **Substituição de Caracteres**: Peça uma frase do usuário. Substitua todas as vogais 'a', 'e', 'i', 'o', 'u' (tanto minúsculas quanto maiúsculas) pelo caractere especial `*` e exiba o resultado.
15. **Primeiro e Último Nome**: Peça o nome completo de um usuário. Separe-o usando o método `Split` de strings e exiba isoladamente o primeiro e o último nome do usuário.
16. **Custo de Viagem**: Leia a distância em quilômetros de uma viagem e o consumo médio de combustível do carro em km/L. Leia também o preço do litro do combustível. Calcule e exiba o custo total da viagem em reais.
17. **Divisão de Despesas**: Leia o valor total de uma conta de restaurante e a quantidade de pessoas que irão rachar o valor. Adicione 12% da taxa de serviço ao valor total e mostre quanto cada indivíduo pagará, formatado com 2 casas decimais.
18. **Criptografia Simples (Leet Speak)**: Leia uma palavra do usuário e substitua: a letra 'a' por '4', a letra 'e' por '3', a letra 'i' por '1' e a letra 'o' por '0'.
19. **Conversor de Escala Termométrica**: Leia uma temperatura informada em graus Celsius e a converta para graus Fahrenheit (`F = C * 1.8 + 32`) e Kelvin (`K = C + 273.15`).
20. **Formatador de Telefone**: Leia uma string de 11 dígitos contendo apenas números de celular. Exiba a string formatada no padrão nacional: `(XX) XXXXX-XXXX`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercitar lógicas matemáticas, conversões de bases e operadores aritméticos/lógicos de forma combinada e complexa, sem utilizar estruturas condicionais (`if/else`) para forçar o raciocínio puramente computacional.

21. **Saque de Caixa Eletrônico**: Crie um simulador de saque de caixa eletrônico. O usuário informa o valor inteiro a ser sacado (múltiplo de 10). Sem usar `if`, determine a menor quantidade de notas de R$ 100, R$ 50, R$ 20 e R$ 10 necessárias para pagar o saque, usando apenas operadores de divisão (`/`) e resto da divisão (`%`).
22. **Inverter Número de 3 Dígitos**: Leia um número inteiro de 3 dígitos (ex: `382`). Utilizando exclusivamente operadores aritméticos matemáticas (divisão inteira e resto da divisão), inverta o número para exibir `283`, sem fazer qualquer manipulação ou conversão de strings.
23. **Formatador de Tempo**: Leia um número inteiro correspondente a um tempo em segundos. Calcule e exiba essa duração formatada em horas, minutos e segundos restantes (ex: `4000` segundos = `01h 06m 40s`), usando apenas divisões e restos de divisão.
24. **Cálculo de Distância Euclidiana**: Peça ao usuário as coordenadas cartesianas $(x_1, y_1)$ e $(x_2, y_2)$ de dois pontos. Calcule a distância geométrica entre eles utilizando a fórmula de distância euclidiana.
25. **Simulação de Empréstimo**: Leia o valor de um empréstimo solicitado, a taxa de juros mensais (%) e o tempo total de pagamento em meses. Calcule o valor da parcela mensal usando a fórmula de parcelamento com juros compostos e o montante final pago.
26. **Área do Triângulo (Fórmula de Heron)**: Leia as dimensões dos três lados ($a, b, c$) de um triângulo. Calcule a área total do triângulo usando a fórmula de Heron, que utiliza o semiperímetro.
27. **Validador Lógico Complexo**: Leia três valores inteiros: A, B e C. Escreva uma única expressão booleana (que imprima `true` ou `false`) que avalie se: A é maior do que B, E C é um número par, E a soma de A + B é menor do que 100.
28. **Arredondamento Personalizado**: Peça um número float. Sem usar funções utilitárias como `Math.Round`, `Math.Floor` ou `Math.Ceiling`, crie uma lógica matemática que converta o valor para inteiro, arredondando para baixo se a parte fracionária for menor do que `0.5`, e para cima caso seja igual ou superior.
29. **Calculadora de Latas (Upgrade)**: Leia o tamanho da área a ser pintada em m². Sabendo que 1 litro de tinta pinta 6 metros quadrados e a tinta é vendida em latas de 18 litros que custam R$ 80,00 cada. Sem usar `if`, determine quantas latas fechadas de tinta o usuário precisará comprar e o valor financeiro total.
30. **Deslocamento de Bits (Bitwise Shift)**: Leia um número inteiro do usuário. Execute um operador de deslocamento de bits para a esquerda (`<<`) em 2 bits. Imprima o valor final, indicando qual operação aritmética matemática equivalente foi realizada de forma implícita.
