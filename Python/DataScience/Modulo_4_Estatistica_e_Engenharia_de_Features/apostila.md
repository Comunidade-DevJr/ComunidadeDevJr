# Apostila Módulo 4: Análise Estatística e Engenharia de Features

Você sabe abrir um arquivo (Pandas) e sabe desenhar um gráfico (Seaborn). Mas o que você está procurando? A Análise Exploratória de Dados (EDA) usa a estatística para descobrir se os dados são confiáveis. A Engenharia de Features pega esses dados crus e os "mastiga" para que a Inteligência Artificial consiga engolir no Módulo 5.

---

## 1. Estatística Descritiva (O Básico)

Antes de prever o futuro, entenda o presente. O método `df.describe()` do Pandas te dá um raio-x matemático das colunas numéricas:

1. **Média (Mean):** A soma de tudo dividida pela quantidade. (Cuidado, ela é muito influenciada por valores extremos).
2. **Mediana (50%):** O valor exato que corta seus dados no meio. Se o salário médio da sua empresa é R$10.000, mas a mediana é R$2.000, significa que o chefe ganha R$1 Milhão sozinho e puxou a média pra cima, mas as pessoas normais ganham R$2.000.
3. **Desvio Padrão (std):** O quão "espalhados" estão os dados em relação à média. Um desvio padrão baixo significa que os salários de todo mundo são parecidos. Um desvio alto significa que há extrema desigualdade.

---

## 2. A Caçada aos Outliers

Outliers são valores discrepantes. Alguém digitou que a idade do paciente é 400 anos no sistema. Se você colocar isso na IA, ela vai aprender errado.

### 2.1 Identificando com o Boxplot (Visualmente)
```python
import seaborn as sns
sns.boxplot(x=df["Idade"])
# Tudo que for "bolinha" isolada além da linha dos bigodes da caixa é um Outlier.
```

### 2.2 Tratando matematicamente (Método IQR - Intervalo Interquartil)
Como eu apago esses dados anormais do meu Pandas DataFrame?
```python
# 1. Acha o quartil 25% e 75%
Q1 = df["Idade"].quantile(0.25)
Q3 = df["Idade"].quantile(0.75)

# 2. Calcula a "Largura da Caixa"
IQR = Q3 - Q1

# 3. Define os limites inferior e superior toleráveis (Regra de Ouro da Estatística)
limite_inferior = Q1 - 1.5 * IQR
limite_superior = Q3 + 1.5 * IQR

# 4. Filtra o DataFrame (Manter apenas quem está dentro do limite normal)
df_limpo = df[(df["Idade"] >= limite_inferior) & (df["Idade"] <= limite_superior)]
```

---

## 3. Correlação de Pearson (-1 a 1)

Será que casas maiores (Metros Quadrados) têm Preços maiores? Sim. Eles estão **positivamente correlacionados**.
Será que carros mais pesados (Kg) fazem mais Quilômetros por Litro? Não. Quanto mais peso, menos km/l. Eles estão **negativamente correlacionados**.

```python
# Traz uma tabela de correlações
matriz_corr = df.corr()

# Lê-se assim:
# Próximo de 1.0: Correlação Forte Positiva (Quando A sobe, B sobe)
# Próximo de -1.0: Correlação Forte Negativa (Quando A sobe, B cai)
# Próximo de 0.0: Nenhuma Correlação (Uma coisa não tem nada a ver com a outra)
```

---

## 4. Engenharia de Features (Feature Engineering)

Modelos de Inteligência Artificial **não sabem ler texto**. Se você tem uma coluna "Cor_do_Carro" com as linhas ['Azul', 'Vermelho', 'Azul'], a IA vai travar. Você precisa converter texto em números.

### 4.1 Categorias Simples (Label Encoding)
Transforma "Baixo, Médio, Alto" em `0, 1, 2`. Útil apenas quando existe uma ordem/hierarquia na palavra.
```python
# Substituição manual simples usando map do pandas
df["Tamanho"] = df["Tamanho"].map({"Baixo": 0, "Médio": 1, "Alto": 2})
```

### 4.2 O Padrão Ouro (One-Hot Encoding / Dummies)
Se não há ordem (ex: Cores. Vermelho não vale "mais" que Azul), nós criamos colunas falsas (Dummies) contendo apenas 0 e 1.

O Pandas faz isso nativamente:
```python
# Transforma 1 coluna de Cor em 3 colunas (Cor_Azul, Cor_Verde, Cor_Vermelho)
df_tratado = pd.get_dummies(df, columns=["Cor_do_Carro"])
# Se o carro for azul, a coluna Cor_Azul recebe 1 e as outras recebem 0.
```

### 4.3 Padronização Numérica (StandardScaler)
A IA aprende usando matemática de distâncias. Se você tem uma coluna "Idade" (vai de 0 a 100) e uma coluna "Salário" (vai de 1.000 a 1.000.000), a IA vai dar muito mais importância pro salário só porque o número é gigante, arruinando a IA.

**Solução:** Padronizar tudo! O `StandardScaler` (da biblioteca de ML scikit-learn) esmaga todas as colunas numéricas, deixando a média de todas elas em 0 e as proporções entre -3 e +3.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
# O modelo aprende os limites da coluna e aplica a padronização
df["Salario_Padronizado"] = scaler.fit_transform(df[["Salario"]])
```

Neste ponto, o seu DataFrame é apenas uma gigantesca matriz numérica com dados padronizados, sem nulos e sem anomalias. Ele está pronto para ser injetado no cérebro da máquina no Módulo 5.
