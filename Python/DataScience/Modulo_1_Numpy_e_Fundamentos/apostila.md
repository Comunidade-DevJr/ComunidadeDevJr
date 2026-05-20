# Apostila Módulo 1: Fundamentos de Dados e Numpy

O Cientista de Dados trabalha essencialmente com matemática. O problema é que as listas normais do Python (`[1, 2, 3]`) foram feitas para guardar qualquer coisa (strings, números, objetos), e isso as torna lentas na memória do computador.

Se você tentar multiplicar uma lista de 10 milhões de números por 2 usando um loop `for` no Python puro, levará segundos. Na Ciência de Dados, 10 milhões de linhas é pouco. Precisamos de velocidade. É aí que entra o **NumPy** (Numerical Python).

---

## 1. O Padrão Ouro: NumPy Arrays (`ndarray`)

O NumPy cria um tipo especial de lista: O **Array**.
Diferente da lista normal, o array do numpy só pode guardar **um tipo** de dado de cada vez (geralmente números). Por causa disso, ele é gravado num bloco contíguo na memória do computador e é processado na linguagem C por trás dos panos.

### 1.1 Criando Arrays

No Jupyter Notebook, importamos a biblioteca usando um apelido clássico universal (`np`):

```python
import numpy as np

# A partir de uma lista normal
lista = [10, 20, 30, 40]
array_1d = np.array(lista)
print(array_1d) # [10 20 30 40] (Note que ele não tem vírgulas no print)

# Criando uma Matriz 2D (Linhas x Colunas)
matriz = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
print(matriz.shape) # (2, 3) -> 2 linhas e 3 colunas
```

### 1.2 Geradores Nativos Mágicos
Você raramente digitará matrizes numéricas na mão.

```python
# Array de 0 a 9
a = np.arange(10) # [0 1 2 3 4 5 6 7 8 9]

# Array de 10 a 50 pulando de 5 em 5
b = np.arange(10, 50, 5)

# Array com 50 números perfeitamente espaçados entre 0 e 1 (Útil para gráficos)
c = np.linspace(0, 1, 50)

# Matriz 3x3 cheia de zeros (Para inicializar redes neurais/bancos em branco)
zeros = np.zeros((3, 3))

# Matriz 3x3 cheia de uns
uns = np.ones((3, 3))
```

---

## 2. A Magia do Broadcasting (Vetorização)

No Python normal, se você quiser multiplicar todos os itens de uma lista por 2, você precisa fazer um loop: `[i*2 for i in lista]`.
No NumPy, você usa **Broadcasting**. Você opera o array inteiro de uma vez só!

```python
import numpy as np

precos_dolar = np.array([10, 20, 30])

# Multiplica TUDO de uma vez, instantaneamente, sem loop for!
precos_real = precos_dolar * 5.0 
print(precos_real) # [50. 100. 150.]

# Operando duas matrizes do mesmo tamanho (Element-wise)
peso = np.array([70, 80, 90])
altura = np.array([1.70, 1.80, 1.90])

# Calcula o IMC de todos ao mesmo tempo!
imc = peso / (altura ** 2)
```
Essa é a regra mais sagrada da Data Science: **Nunca use loops `for` a menos que seja estritamente inevitável.** O NumPy faz tudo vetorialmente.

---

## 3. Indexação e Boolean Masking (Filtros Avançados)

Como eu acho todos os salários maiores que 5000 num array de 1 milhão de funcionários?

```python
salarios = np.array([2000, 3500, 6000, 8000, 1500])

# 1. A Condição (Gera um array de Verdadeiros e Falsos)
mascara = salarios > 4000 
print(mascara) # [False False  True  True False]

# 2. Aplicando a máscara no array original (O Filtro Mágico)
salarios_altos = salarios[mascara]
print(salarios_altos) # [6000 8000]

# Forma direta (A que mais usamos):
print(salarios[salarios > 4000])

# Filtros múltiplos (Use '&' para AND e '|' para OR) - O uso de parenteses é obrigatório!
salarios_medios = salarios[(salarios > 2000) & (salarios < 7000)]
```

---

## 4. Estatística Básica com NumPy

O NumPy tem métodos imbutidos para tirar estatísticas imediatas de todo o conjunto de dados.

```python
vendas_diarias = np.array([100, 150, 200, 120, 300, 50])

print(vendas_diarias.sum())  # 920 (Soma total)
print(vendas_diarias.mean()) # 153.33 (Média)
print(vendas_diarias.max())  # 300 (Valor Máximo)
print(vendas_diarias.min())  # 50 (Valor Mínimo)

# Em qual posição (índice) ocorreu a venda máxima?
indice_max = vendas_diarias.argmax()
print(indice_max) # 4 (Que é o quinto elemento, o 300)
```

### Lidando com Matrizes (Eixos / Axes)
Numa tabela do Excel (Matriz 2D), você pode querer a média de cada Linha, ou a média de cada Coluna. O NumPy entende isso pelo argumento `axis`.

```python
notas_alunos = np.array([
    [7.0, 8.0], # Aluno 0: [Nota 1, Nota 2]
    [5.0, 6.0], # Aluno 1
    [9.0, 9.5]  # Aluno 2
])

# Media GERAL da sala toda
print(notas_alunos.mean()) # 7.41

# Media das Provas (Axis 0 "esmaga" as linhas, sobrando as colunas)
print(notas_alunos.mean(axis=0)) # [7.0, 7.83] -> A prova 2 teve média maior

# Média de cada Aluno (Axis 1 "esmaga" as colunas, sobrando as linhas)
print(notas_alunos.mean(axis=1)) # [7.5, 5.5, 9.25] -> Aluno 2 é o melhor
```

O NumPy é a fundação. As bibliotecas visuais (Matplotlib) e o nosso "Excel do Python" (Pandas) não existiriam se o NumPy não estivesse rodando por baixo deles suportando essa matemática veloz. Pratique muito no Jupyter!
