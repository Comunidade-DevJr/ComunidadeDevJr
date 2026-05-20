# Apostila Módulo 3: Funções e Modularização

Até agora, escrevíamos scripts "de cima a baixo". Se precisássemos validar dois CPFs diferentes, tínhamos que copiar e colar o código de validação duas vezes. O Princípio DRY (Don't Repeat Yourself - Não se repita) diz que isso é um erro crasso.

A solução? **Funções** e **Módulos**.

---

## 1. Funções Bússolas (`def`)

Uma função é um bloco de código que só executa quando é "chamado". 

```python
# 1. Definindo a função com 'def'
def saudacao():
    print("Olá! Bem-vindo ao sistema.")

# 2. Chamando a função para executar
saudacao()
```

### 1.1 Parâmetros e Argumentos
As funções podem receber dados externos para trabalhar.
```python
# 'nome' e 'idade' são parâmetros esperados
def saudar_usuario(nome, idade):
    print(f"Olá {nome}, você tem {idade} anos.")

# "Ana" e 25 são os argumentos enviados
saudar_usuario("Ana", 25) 
```

### 1.2 O comando `return`
O `print` apenas joga o texto na tela. Se o programa principal precisar do "resultado" de uma função para fazer outra conta matemática, a função precisa **retornar** o valor.

```python
def somar_numeros(a, b):
    resultado = a + b
    return resultado # Envia de volta para quem chamou, e encerra a função

# O valor retornado (15) é guardado na variável
total = somar_numeros(10, 5) 
print(total * 2) # 30
```

### 1.3 `*args` e `**kwargs` (Parâmetros Infinitos)
E se eu quiser uma função `somar` que aceite 2, 10 ou 50 números ao mesmo tempo?
- `*args`: Agrupa parâmetros soltos num formato de **Tupla**.
- `**kwargs`: Agrupa parâmetros nomeados num formato de **Dicionário**.

```python
# O asterisco junta todos os números soltos na tupla 'numeros'
def somar_tudo(*numeros):
    total = 0
    for num in numeros:
        total += num
    return total

print(somar_tudo(1, 2, 3, 4, 5)) # 15

# Os dois asteriscos criam um dicionário chave-valor
def criar_perfil(**dados):
    for chave, valor in dados.items():
        print(f"{chave}: {valor}")

criar_perfil(nome="Carlos", cidade="SP", cargo="Dev")
```

---

## 2. Tratamento de Erros e Exceções

Seu usuário deveria digitar a idade (número), mas ele digitou "vinte". O Python tentará fazer `int("vinte")` e o programa vai quebrar, cuspindo um gigantesco e feio `ValueError` no terminal e fechando o script.

Para evitar que o programa morra e feche, nós "tentamos" executar o código perigoso.

```python
try:
    # Código perigoso
    idade = int(input("Idade: "))
    divisao = 100 / idade
    print(divisao)

except ValueError:
    # Se ele digitar texto em vez de número, cai aqui
    print("Por favor, digite apenas números inteiros!")

except ZeroDivisionError:
    # Se ele digitar 0 na idade, cai aqui
    print("Você não pode dividir números por zero.")

except Exception as erro:
    # Pega QUALQUER outro erro desconhecido (Use com cuidado)
    print(f"Ocorreu um erro bizarro: {erro}")

finally:
    # Cai aqui de qualquer jeito (Dando erro ou dando sucesso)
    # Muito usado para forçar fechamento de conexões com banco de dados
    print("Encerrando a verificação de idade.")
```

---

## 3. Modularização e Importações

Conforme o programa cresce, você não vai querer 5.000 linhas no `main.py`.

### 3.1 Criando seus Próprios Módulos
Crie um arquivo chamado `matematica.py`:
```python
# matematica.py
def somar(a, b):
    return a + b
```

Crie outro arquivo na mesma pasta chamado `main.py`:
```python
# main.py
import matematica

# Acessa a função usando modulo.funcao()
resultado = matematica.somar(5, 5)

# OU importar direto:
from matematica import somar
resultado = somar(5, 5)
```

### 3.2 Bibliotecas Embutidas (Standard Library)
O Python já vem com centenas de módulos prontos que "fazem mágica" para você. Basta importar.

```python
import random
# Gera número aleatório entre 1 e 10
sorteio = random.randint(1, 10) 

import datetime
# Pega a data e hora do exato momento
agora = datetime.datetime.now()
print(agora.year) # 2026

import os
# Executa um comando direto no terminal (ex: limpar a tela do Windows)
os.system('cls') 
```

**Uma dica de Ouro:**
Sempre que criar arquivos novos no python, **nunca** nomeie eles com os nomes da biblioteca padrão. Se você criar um arquivo chamado `random.py`, quando você der `import random` no seu projeto, o Python vai puxar o SEU arquivo vazio em vez do oficial e seu programa vai quebrar e você não vai entender o porquê.

Agora é hora de parar de escrever linguições no `main` e separar as lógicas isoladas na lista de exercícios!
