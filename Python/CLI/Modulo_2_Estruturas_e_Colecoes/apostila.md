# Apostila Módulo 2: Controle de Fluxo e Estruturas de Dados

Se no Módulo 1 o Python era apenas uma calculadora inteligente, agora daremos inteligência e memória a ele. Ensinaremos o programa a "tomar decisões", "repetir tarefas" e "guardar dezenas de coisas numa única variável".

---

## 1. Condicionais (If, Elif, Else)

O comando `if` (se) testa uma condição lógica. Se for verdadeira (True), o bloco de código "dentro" do if (indentado/com tab) é executado.

```python
idade = int(input("Digite sua idade: "))

# A indentação (tab) diz ao Python o que está dentro do IF
if idade >= 18:
    print("Você é maior de idade!")
    print("Pode entrar na festa.")
    
elif idade == 17:
    print("Falta apenas 1 ano para você entrar na festa!")

else:
    print("Você é menor de idade.")
    print("Vá para casa.")

# Este print não tem tabulação, então está FORA do if e sempre executa
print("Programa encerrado.")
```

---

## 2. Laços de Repetição (Loops)

### 2.1 O Laço `while` (Enquanto)
O `while` repete um bloco de código *enquanto* uma condição for verdadeira. Se ela nunca virar falsa, você terá um "Loop Infinito".

```python
contador = 0
while contador < 3:
    print(f"O contador vale {contador}")
    contador = contador + 1  # Pode ser escrito como: contador += 1

# O while também é muito usado para menus interativos infinitos
while True:
    comando = input("Digite 'sair' para parar: ")
    if comando == 'sair':
        break  # O break 'quebra' e sai do loop imediatamente
```

### 2.2 O Laço `for` (Para cada)
O `for` no Python é usado para "iterar" (percorrer) itens em uma coleção (uma palavra, uma lista, um conjunto de números).

```python
# Percorrendo a palavra letra por letra
for letra in "Python":
    print(letra)

# A função range() gera números para o FOR percorrer
# range(inicio, parada, pulo) -> parada não é inclusa
for numero in range(1, 5):
    print(numero) # Imprime 1, 2, 3, 4
```

---

## 3. Estruturas de Dados (Coleções)

Guardar notas de alunos usando `nota1 = 8`, `nota2 = 9`, `nota3 = 10` é péssimo. Se você tiver 500 notas, vai criar 500 variáveis? Para isso existem as Coleções.

### 3.1 Listas (`list` = `[]`)
Listas guardam vários valores em uma ordem específica. Elas são **mutáveis** (você pode adicionar, remover ou alterar o conteúdo).

```python
# Criando uma lista mista
carrinho = ["Maçã", "Banana", "Uva"]

# Acessando itens pelo Índice (Lembre-se, contagem começa no ZERO)
print(carrinho[0]) # "Maçã"
print(carrinho[-1]) # "Uva" (O índice -1 pega sempre o último)

# Adicionando itens (no final da lista)
carrinho.append("Laranja")

# Inserindo em um índice específico
carrinho.insert(1, "Morango")

# Removendo itens
carrinho.remove("Banana") # Remove pelo nome
removido = carrinho.pop() # Remove e devolve o último item (Laranja)

# Iterando sobre uma lista
for fruta in carrinho:
    print(f"Eu vou comprar {fruta}")
```

### 3.2 Tuplas (`tuple` = `()`)
Tuplas são como listas, mas são **imutáveis**. Depois de criadas, não podem ser alteradas (não tem append nem remove). São usadas para coisas fixas (ex: Dias da semana, meses do ano).

```python
meses = ("Jan", "Fev", "Mar")
print(meses[0]) # Funciona
# meses[0] = "Janeiro" -> Vai dar ERRO!
```

### 3.3 Dicionários (`dict` = `{}`)
Provavelmente a estrutura mais poderosa do Python. Em vez de acessar itens por um número (índice 0, 1), acessamos por uma **Chave** (Key) que nós mesmos definimos.

```python
# Mapeando Chave -> Valor
aluno = {
    "nome": "João",
    "idade": 20,
    "aprovado": True
}

# Acessando dados
print(aluno["nome"]) # "João"

# Adicionando nova chave ou alterando existente
aluno["curso"] = "Python"
aluno["idade"] = 21

# Iterando um dicionário
for chave, valor in aluno.items():
    print(f"{chave.upper()} -> {valor}")
```

### 3.4 Conjuntos (`set` = `{}`)
Igual à teoria dos conjuntos da matemática. Não possuem ordem e **não aceitam itens repetidos**. Eles usam as chaves `{}`, mas não tem o esquema de `chave: valor` do dicionário.

```python
numeros = {1, 2, 2, 3, 3, 3}
print(numeros) # Imprime apenas {1, 2, 3}

# Ótimo para remover cópias rápidas de uma lista
lista_com_copias = ["A", "B", "A", "C"]
lista_limpa = list(set(lista_com_copias)) # Vira ["A", "B", "C"]
```

---

## 4. List Comprehension (Açúcar Sintático)
O Python permite criar e filtrar listas em uma única linha elegante.

```python
# Quero uma lista com o quadrado dos números de 0 a 9
# Jeito tradicional:
quadrados = []
for i in range(10):
    quadrados.append(i ** 2)

# Jeito List Comprehension (Veloz e Direto):
quadrados_lc = [i ** 2 for i in range(10)]

# Filtrando só os pares (i % 2 == 0):
pares = [i for i in range(10) if i % 2 == 0]
```

Estas são as pedras fundamentais do Python. Domine-as bem nos exercícios a seguir. Acredite, todo sistema complexo que você vai construir na vida será apenas uma grande manipulação de listas e dicionários.
