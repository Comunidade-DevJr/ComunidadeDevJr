# Apostila Módulo 1: Fundamentos de Python

Bem-vindo ao Python! Python é uma linguagem interpretada, de alto nível, tipada dinamicamente e com uma sintaxe focada em clareza. Não há chaves `{}` para abrir e fechar blocos; nós usamos a **indentação** (espaços/tab).

---

## 1. O Básico (I/O e Variáveis)

### 1.1 `print()` e `input()`
Para falar com o usuário, usamos `print()`. Para ouvir o usuário, usamos `input()`.
```python
# Mandando mensagem pro terminal
print("Olá, Mundo!")

# Recebendo dado (TUDO o que vem do input() chega como string/texto)
nome = input("Digite seu nome: ")
print("Prazer em te conhecer, " + nome)
```

### 1.2 Formatação de Strings (f-strings)
O jeito mais moderno de misturar texto com variáveis no Python:
```python
idade = 20
# Colocamos um 'f' minúsculo antes das aspas e usamos chaves para variáveis
print(f"Meu nome é {nome} e tenho {idade} anos.")
```

### 1.3 Variáveis e Tipagem Dinâmica
No Python, você não precisa avisar que uma variável é do tipo inteiro. Ele descobre sozinho.
```python
a = 10        # int (Inteiro)
b = 3.14      # float (Número com casa decimal, usa-se PONTO, não vírgula)
c = "Texto"   # str (String / Texto)
d = True      # bool (Booleano: True ou False, sempre com inicial maiúscula)

# O comando type() descobre qual o tipo da variável
print(type(a)) # <class 'int'>
```

---

## 2. Operações e Casting

### 2.1 Conversão de Tipos (Casting)
Lembra que o `input()` retorna texto? Se quiser somar idades, você tem que converter o texto em número.
```python
entrada = input("Digite sua idade: ") # Se digitar 10, o Python entende "10"
idade = int(entrada)                  # Converte "10" para o número 10
ano_que_vem = idade + 1
```

### 2.2 Operadores Aritméticos
```python
soma = 10 + 2       # 12
subtracao = 10 - 2  # 8
multiplicacao = 10 * 2 # 20
divisao = 10 / 3    # 3.3333333333333335 (Sempre retorna float)
divisao_inteira = 10 // 3 # 3 (Descarta a casa decimal)
resto = 10 % 3      # 1 (Resto da divisão, ótimo para descobrir se número é par)
potencia = 10 ** 2  # 100
```

### 2.3 Operadores Relacionais (Comparações)
Comparações sempre retornam `True` ou `False`.
```python
print(5 == 5) # Igual a (True)
print(5 != 5) # Diferente de (False)
print(5 > 3)  # Maior que (True)
print(5 >= 5) # Maior ou igual a (True)
```

### 2.4 Operadores Lógicos
Juntam várias comparações.
- **and**: Retorna True se TODAS as condições forem verdadeiras.
- **or**: Retorna True se PELO MENOS UMA condição for verdadeira.
- **not**: Inverte o resultado (Se era True, vira False).

```python
dinheiro = 50
idade = 18

# AND
pode_entrar = (idade >= 18) and (dinheiro >= 20) # True e True = True

# OR
tem_carro = True
tem_moto = False
pode_dirigir = tem_carro or tem_moto # True ou False = True

# NOT
chovendo = False
print(not chovendo) # True
```

---

## 3. Manipulação Básica de Strings
No Python, textos (strings) funcionam como listas de caracteres.

```python
texto = "  Python é Incrível  "

# Tudo minúsculo
print(texto.lower()) # "  python é incrível  "

# Tudo maiúsculo
print(texto.upper()) # "  PYTHON É INCRÍVEL  "

# Remover espaços do começo e do fim
print(texto.strip()) # "Python é Incrível"

# Substituir palavras
print(texto.replace("Incrível", "Fantástico"))

# Descobrir o tamanho da string
tamanho = len(texto)
print(tamanho) # Conta as letras + espaços
```

Com este básico em mãos, avance para a lista de Exercícios do Módulo 1. A sintaxe simples do Python permitirá que você foque 100% na lógica.
