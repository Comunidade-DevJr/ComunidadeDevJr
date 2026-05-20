# Módulo 3: Funções, Tratamento de Erros e Modularização - Exercícios

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Sintaxe de `def`, separar inputs da lógica de cálculos (`return`) e importar bibliotecas nativas.

1. **Minha Primeira Função:** Crie uma função `mostrar_linha()` que simplesmente imprima uma linha cheia de hifens `-------------------------`. Chame ela 3 vezes no seu código principal.
2. **Função Olá Personalizado:** Crie uma função que aceite um parâmetro `nome` e imprima "Bem-vindo, {nome}!".
3. **Calculadora com Return:** Crie uma função `somar(a, b)` que não faça *prints*, apenas `return` da soma. No seu `main`, peça dois inputs ao usuário, chame a função passando as variáveis e guarde o resultado em outra variável para então fazer o print.
4. **Verificador de Par/Ímpar:** Crie uma função `eh_par(num)` que retorne o Booleano `True` se o número for par e `False` se for ímpar. 
5. **Maior Elemento:** Crie uma função `encontrar_maior(lista)` que receba uma lista de números inteiros e retorne o maior valor. (Você pode usar a função nativa `max()`, mas o desafio é fazer no braço com um loop).
6. **Módulo Aleatório:** Faça o `import random` e crie um programa de rolar um dado D20. Toda vez que você rodar o script, ele deve printar um número entre 1 e 20.
7. **Importação Específica:** Importe apenas a função `sleep` do módulo nativo `time` (`from time import ...`). Faça o programa printar "Iniciando...", esperar 3 segundos e printar "Fim!".
8. **Validador Simples (Try/Except):** Crie um script que peça um número inteiro. Coloque isso dentro de um `try`. Se o usuário digitar texto, o `except ValueError` deve tratar sem fechar o programa com erro, e pedir pra ele reiniciar.
9. **Gerador de Lista de 1 a N:** Crie uma função `gerar_lista(n)` que retorne uma lista de números de 1 até o limite passado `n`. 
10. **Tamanho do Nome:** Faça uma função `tamanho_nome(texto)` que retorne quantos caracteres tem no nome informado, ignorando todos os espaços em branco no começo ou meio do nome.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Uso de parâmetros padrão/opicionais, tuplas de retorno, `*args`, `**kwargs`, e uso avançado do `try..except..else..finally`.

11. **Parâmetros Padrão:** Crie uma função `saudacao(nome, periodo="Manhã")`. Se o usuário chamar a função só com o nome, por padrão deve printar "Bom dia, [nome]". Se ele enviar "Tarde" como argumento, o print muda.
12. **Validador de Idade em Loop Seguro:** Dentro de um `while True`, faça um `try..except ValueError` para ler a idade do usuário. Se não der erro (bloco `else`), dê `break` e mostre a idade.
13. **Calculadora Infinita (*Args):** Crie a função `multiplicar_todos(*numeros)`. Ela deve receber qualquer quantidade de números que você enviar (ex: `multiplicar_todos(2, 5)` ou `multiplicar_todos(1, 2, 3, 4, 5)`) e retornar a multiplicação sequencial de todos eles.
14. **Retorno Múltiplo:** No Python, uma função pode retornar mais de uma coisa ao mesmo tempo. Crie `analisar_string(texto)`. Ela deve contar quantas vogais e quantas consoantes o texto tem e retornar os dois números (`return vogais, consoantes`). O programa principal captura em `v, c = analisar_string("Python")`.
15. **Divisão Segura:** Crie uma função `dividir(a, b)`. Use `try` para o bloco da divisão. Trate `ZeroDivisionError` e `TypeError`. Adicione um `finally` que printa "Divisão finalizada".
16. **Dicionário via **Kwargs:** Crie uma função `salvar_usuario(**dados)`. A função recebe atributos dinâmicos e imprime no terminal no formato "Chave: Valor". O usuário poderá chamá-la assim: `salvar_usuario(nome="Carlos", cpf="123", vip=True)`.
17. **Cálculo Fatorial Recursivo:** (Opcional, exige estudo). Crie a função `fatorial(n)` que chama **a ela mesma** (`fatorial(n-1)`) até encontrar o caso base `1` e retornar o resultado completo. 
18. **Módulo Personalizado (Arquivos):** Crie um arquivo `conversor.py` contendo as funções `celsius_para_fahrenheit` e `fahrenheit_para_celsius`. No arquivo principal `main.py`, importe o módulo e use as duas funções.
19. **Embaralhando Frases:** Usando o módulo nativo `random`, crie uma função que receba uma frase e retorne a mesma frase com a ordem das palavras totalmente embaralhada (embaralhe a lista criada com `split()` e junte com `join()`).
20. **Função Lambda (Anônima):** Crie uma variável que guarde uma pequena função "descartável" (Lambda) que calcula o dobro do valor: `dobro = lambda x: x * 2`. No main, chame `print(dobro(10))`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Arquitetura de CLI sólida, map/filter/reduce com lambdas, fechamento (closures) e documentação de funções.

21. **Sistema de Banco Completo (Modular):** Crie três arquivos: `main.py`, `operacoes.py` (sacar, depositar) e `utilidades.py` (menu visual e limpar tela usando `os.system('cls' if os.name == 'nt' else 'clear')`). Crie um programa interativo integrando esses três arquivos.
22. **Validador Completo com Raise:** Crie `cadastrar_idade(idade)`. Dentro dela, use `if idade < 0: raise ValueError("A idade não pode ser negativa")`. O programa principal deve capturar esse erro específico. Isso ensina você a "levantar" seus próprios erros e não apenas tratá-los.
23. **Filtro Avançado (Filter + Lambda):** Dada uma lista de 50 números aleatórios, use a função embutida `filter()` em conjunto com uma função anônima `lambda` para retornar uma nova lista apenas com os números ímpares que sejam maiores que 20.
24. **Docstrings Profissionais:** Escolha qualquer função complexa que você fez nos exercícios passados e adicione uma *Docstring* oficial (`""" Texto """` abaixo do `def`). Explique o que a função faz, documente cada parâmetro (`:param n:`) e o que ela retorna (`:return:`).
25. **Executando Shell Commands:** Importe o módulo `subprocess` e faça o python executar o comando de sistema operacional `ping 8.8.8.8`. Mostre a saída do ping direto no terminal.
26. **Decorador Básico de Timer:** (Introdução para o Mód 5). Crie uma função que retorna função (Decorador). O decorador `@cronometro` deve calcular e imprimir quanto tempo (`import time`) levou para a função decorada rodar.
27. **Map + Lambda para Alteração de Estruturas:** Você tem uma lista de Dicionários de funcionários `[{'nome': 'A', 'salario': 1000}]`. Use a função nativa `map()` com `lambda` para aumentar o salário de todos em 10% numa só batida.
28. **Exceção Customizada:** Crie uma Classe (sim, no Python os Erros são Classes) chamada `SaldoInsuficienteError` que herde de `Exception`. Use-a na sua função de saque.
29. **Type Hinting no Talento:** O Python tem "dicas" de tipo. Refaça a função de `analisar_string`. Adicione dicas: `def analisar(texto: str) -> tuple[int, int]:`. Isso não impede erros em tempo de execução, mas força seu VS Code/PyCharm a ajudar muito no autocomplete.
30. **Empacotamento e Desempacotamento de Listas:** Crie a função `desenhar_grafico(x, y, z)`. Na hora de chamar a função, você tem os dados em `coords = [10, 20, 30]`. Envie a lista *desempacotada* adicionando um asterisco (`desenhar_grafico(*coords)`), para o python colocar cada número num lugar mágico.
