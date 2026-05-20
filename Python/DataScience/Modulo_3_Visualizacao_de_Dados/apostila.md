# Apostila Módulo 3: Visualização de Dados (DataViz)

Você não entregará um Pandas DataFrame cheio de números num painel de gestão para diretores ou para a sociedade. Seu trabalho final muitas vezes é transformar o resultado estatístico numa imagem visual de fácil absorção. É aqui que usamos bibliotecas gráficas.

---

## 1. O Alavanco Primitivo: Matplotlib

A `matplotlib` é a biblioteca mais antiga de visualização em Python. Muitas outras bibliotecas modernas são construídas em cima dela.
`pip install matplotlib`

Nós geralmente importamos a camada `pyplot` usando o apelido `plt`.

### 1.1 Gráficos Lineares (Tendências)
Ideal para ver progressão (ex: Crescimento do Bitcoin ao longo de 12 meses).
```python
import matplotlib.pyplot as plt
import pandas as pd

# Arrays ou Séries do Pandas
meses = ['Jan', 'Fev', 'Mar', 'Abr', 'Mai']
vendas = [100, 130, 90, 150, 200]

# 1. Plotagem (X, Y)
plt.plot(meses, vendas, color='green', marker='o', linestyle='dashed')

# 2. Configurações textuais
plt.title("Evolução de Vendas de 2026")
plt.xlabel("Meses")
plt.ylabel("Quantidades Vendidas")

# 3. Exibir o gráfico (no Jupyter não é estritamente obrigatório, mas é boa prática)
plt.show()
```

### 1.2 O Gráfico de Barras (Comparação)
```python
marcas = ['Ford', 'VW', 'Fiat']
carros_vendidos = [2000, 4000, 3500]

# plt.bar(X, Y)
plt.bar(marcas, carros_vendidos, color=['blue', 'gray', 'red'])
plt.title("Venda de Montadoras")
plt.show()
```

---

## 2. A Arte Moderna: Seaborn

Enquanto o Matplotlib te obriga a configurar as coisas no braço (e costuma ser meio feio por padrão), a biblioteca `Seaborn` foi criada especificamente para Ciência de Dados: ela entende DataFrames nativamente e tem um estilo visual maravilhoso por padrão.

`pip install seaborn`

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Carrega um dataset de gorjetas padrão embutido no seaborn como exemplo
df_tips = sns.load_dataset('tips') 

# Define um estilo fundo cinza com grid branco (Fica profissional)
sns.set_theme(style="darkgrid")
```

### 2.1 Gráfico de Dispersão (Scatter Plot) com Matriz
O *Scatterplot* avalia como dois números se comportam um em relação ao outro. Ex: "Uma conta maior no restaurante gera uma gorjeta maior?".
```python
# Mapeamos as colunas e avisamos de onde vem os dados (data=)
sns.scatterplot(x="total_bill", y="tip", data=df_tips, hue="sex") 

# 'hue' é a grande mágica do seaborn. Ele colore os pontos baseado noutra coluna (no caso, separou os pagadores Homens das Mulheres usando cor!)
plt.show()
```

### 2.2 Gráfico de Distribuição / Histograma (Histogram)
Mostra como os dados se espalham. Qual foi o preço da conta mais normal que as pessoas pagaram? E as aberrações?
```python
sns.histplot(data=df_tips, x="total_bill", kde=True) 
# kde=True cria uma "linha curva" mostrando o volume da distribuição além dos bloquinhos.
plt.show()
```

### 2.3 Boxplot (A Caixa da Verdade Estatística)
O Boxplot é temido por leigos, mas amado por estaticistas. A caixa do meio mostra onde estão os 50% dos dados "normais" da população. A linha do meio da caixa é a Mediana (o exato valor do meio). Os pontinhos que ficam muito fora da caixa representam os **Outliers** (Anomalias, erros de digitação do sistema ou eventos isolados absurdos).

```python
sns.boxplot(x="day", y="total_bill", data=df_tips)
plt.title("Média de Gastos Separada por Dia da Semana")
plt.show()
```

### 2.4 Heatmap (Mapa de Calor de Correlação)
A matriz de correlação nos diz, numa nota de -1 a +1, o quanto uma coluna depende da outra. Um mapa de calor pinta isso visualmente!

```python
import numpy as np

# Apenas as colunas numéricas podem ser correlacionadas
df_numeric = df_tips.select_dtypes(include=[np.number])

# Gera a matriz matemática de correlação do Pandas
correlacao = df_numeric.corr()

# Joga a matriz de correlação no Heatmap do Seaborn
sns.heatmap(correlacao, annot=True, cmap="coolwarm")
plt.title("Força de Ligação entre Variáveis")
plt.show()
```

## Resumo e Plotly (Avançado)
1. Use **Matplotlib** para customizações difíceis e gráficos rápidos em arrays do Numpy.
2. Use **Seaborn** para explorar um DataFrame com visualizações estatísticas (Histograma, Boxplot).
3. Estude a biblioteca externa **`Plotly`** depois. Ela não renderiza imagens estáticas, mas blocos JavaScript interativos que você arrasta o mouse, clica para ocultar legendas, dá zoom in. É a biblioteca preferida para quem usa `Streamlit` para criar Dashboards Web na Ciência de Dados.
