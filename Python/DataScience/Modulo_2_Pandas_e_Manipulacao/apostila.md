# Apostila Módulo 2: O Poderoso Pandas

Se o NumPy é a máquina que faz os cálculos, o **Pandas** é a interface amigável (como uma planilha do Excel) onde visualizamos e organizamos nossos dados em Linhas e Colunas. Ele é universalmente a biblioteca mais importante na vida de um Cientista e Analista de Dados.

`pip install pandas`

---

## 1. Séries e DataFrames

### 1.1 Series (1D)
Uma Série é apenas uma coluna isolada do Excel. Diferente de uma lista do Python, ela tem um "Índice" de identificação do lado esquerdo.
```python
import pandas as pd

# Criando uma série a partir de uma lista
idades = pd.Series([20, 25, 30, 35])
print(idades)
''' Saída:
0    20
1    25
2    30
3    35
dtype: int64
'''
```

### 1.2 DataFrames (2D)
Um DataFrame é uma Tabela completa. É um conjunto de múltiplas Series juntas.
```python
dados = {
    "Nome": ["Ana", "Bruno", "Carlos"],
    "Idade": [20, 25, 30],
    "Cidade": ["SP", "RJ", "MG"]
}

# Criando um DataFrame a partir de um Dicionário
df = pd.DataFrame(dados)
print(df)
'''
     Nome  Idade Cidade
0     Ana     20     SP
1   Bruno     25     RJ
2  Carlos     30     MG
'''

# Visualizando as 5 primeiras linhas (útil para planilhas gigantes)
df.head() 

# Pegando apenas uma coluna inteira
print(df["Nome"])
```

---

## 2. Leitura de Arquivos Reais
O Pandas pode abrir arquivos que fariam o Excel travar o seu computador.
```python
# Lendo um arquivo CSV. Assumindo que a separação é vírgula (default).
# Se o seu arquivo for separado por ponto-e-vírgula, use sep=';'
df_vendas = pd.read_csv("vendas_loja.csv")

# Lendo de banco de dados SQL direto pra tabela (Requer criar conexão SQLite)
# df_sql = pd.read_sql("SELECT * FROM clientes", conn)

# Lendo do Excel
# df_excel = pd.read_excel("planilha.xlsx", sheet_name="Aba1")
```

---

## 3. Seleção e Filtros Extremos (`loc` e `iloc`)

Você tem 1 milhão de clientes. Como eu pego apenas os clientes de SP que tenham mais de 25 anos? O Pandas usa **Máscaras Booleanas** como o NumPy, mas de forma mais amigável.

```python
# Filtro Simples (Retorna outro DataFrame só com quem mora em SP)
df_sp = df[df["Cidade"] == "SP"]

# Filtro Duplo (Mesma regra do Numpy: Parênteses Obrigatórios e '&')
df_sp_velhos = df[(df["Cidade"] == "SP") & (df["Idade"] > 25)]
```

### A diferença entre loc e iloc
- **`.iloc[]` (Index Locator):** Busca pela *posição numérica* exata, ignorando os nomes reais das colunas/linhas.
- **`.loc[]` (Locator):** Busca pelo *nome* da linha ou coluna.

```python
# iloc[linha, coluna]
primeira_linha = df.iloc[0, :] # Pega todos os dados da linha índice 0
celula = df.iloc[1, 2] # Pega Linha 1, Coluna 2 ("RJ")

# loc[condicao, coluna_desejada]
# Quero o NOME de todo mundo que tem Idade > 20
nomes_adultos = df.loc[df["Idade"] > 20, "Nome"]
```

---

## 4. O Caos: Limpando Dados Sujos
No mundo real, as planilhas chegam destruídas. Faltam CPFs, salários estão vazios. A inteligência artificial não sabe lidar com o "Vazio" (NaN). Você precisa tratar.

```python
# Checando quantos valores NULOS existem por coluna
print(df.isnull().sum())

# Abordagem 1: Destruição (Apaga qualquer LINHA que tenha um valor nulo)
# Útil se você tiver milhões de dados e não vai sentir falta de 100 linhas sujas
df_limpo = df.dropna()

# Abordagem 2: Preenchimento (Fill)
# Substitui todos os 'vazios' da coluna Idade pela MÉDIA das outras idades
media = df["Idade"].mean()
df["Idade"] = df["Idade"].fillna(media)
```

---

## 5. Análise de Dados: GroupBy e Merge

### Groupby (Agrupamento / Tabela Dinâmica)
"Qual foi o total de vendas por Vendedor?"
Você não vai fazer loop. Você agrupa!

```python
# df.groupby("ColunaAgrupadora")["ColunaCalculada"].MetodoMatematico()
vendas_por_cidade = df.groupby("Cidade")["Vendas"].sum()

# Média de idade por Estado Civil
df.groupby("Estado_Civil")["Idade"].mean()
```

### Merge (PROCV / VLOOKUP do Pandas)
Você tem uma planilha com Vendas que tem "ID_Cliente" e não tem o nome. E outra com os Clientes (ID_Cliente, Nome). Como juntar?
```python
# Pega o DataFrame da Esquerda, junta com o da Direita, usando a coluna em comum
df_completo = pd.merge(df_vendas, df_clientes, on="ID_Cliente", how="inner")
```

Aprenda Pandas. Decore os métodos fundamentais. Se você for rápido usando `groupby`, `.loc` e `.merge`, nenhuma empresa de Data Science te rejeitará numa entrevista técnica para Júnior/Pleno. Pratique nos exercícios!
