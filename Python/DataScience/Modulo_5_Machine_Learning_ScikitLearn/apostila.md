# Apostila Módulo 5: Machine Learning (Scikit-Learn)

A Inteligência Artificial "Clássica" e os Modelos de Árvore são os verdadeiros heróis das empresas. Antes de sonhar com Deep Learning e ChatGPT, a maioria esmagadora dos problemas do mundo real (Prever churn de assinantes, Preço de carros, Fraude bancária) são resolvidos através da biblioteca **Scikit-Learn (`sklearn`)**.

`pip install scikit-learn`

---

## 1. O Pipeline Básico do Machine Learning

Todo projeto de ML Supervisionado segue os mesmos 4 passos sagrados, independente do algoritmo complexo que você for usar:

1. **Separação (X e y):** Quem é a resposta que queremos descobrir?
2. **Train/Test Split:** Dividir os dados em Prova de Casa e Prova Final.
3. **Treinamento (Fit):** A máquina tenta achar o padrão oculto ligando X a y.
4. **Previsão e Avaliação (Predict & Metrics):** A máquina prevê os valores na "Prova Final" e a gente vê a nota que ela tirou.

---

## 2. Modelos de Regressão (Prevendo Números)
Usado quando você quer prever uma variável contínua (Preço de uma casa em Dólares, Quantidade de Carros Vendidos).

### Exemplo Completo: Regressão Linear

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# 1. Dados Prontos e Limpos
# Suponha que o df já tem Quartos, Metragem e o Preco
# X (Features/As pistas) = Todas as colunas, exceto a do Preço
X = df.drop(columns=["Preco"]) 
# y (Target/O alvo) = Apenas a coluna que quero prever
y = df["Preco"] 

# 2. Dividindo Treino e Teste
# Cortamos 20% das linhas (test_size=0.2) e escondemos da IA (Para ver se ela acerta o futuro depois)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 3. Treinamento da IA
modelo = LinearRegression()
modelo.fit(X_train, y_train) # A Mágica acontece aqui! O computador cria a equação.

# 4. Previsões no Ambiente de Teste
previsoes = modelo.predict(X_test) # Pede pro modelo "chutar" os preços dos 20% ocultos

# 5. Avaliando se ela foi bem
# R2: Acerto percentual da variância (1.0 = Perfeito. 0.8 = Bom)
print(f"Acerto do Modelo (R²): {r2_score(y_test, previsoes):.2f}") 

# Você pode usar a variável "modelo" para chutar preços de casas novas que acabaram de construir passando as colunas no .predict()!
```

---

## 3. Modelos de Classificação (Prevendo Categorias)
Usado quando a resposta é um grupo ou binário. (O cliente vai cancelar a assinatura da Netflix? `1 = Sim, 0 = Não`). (A imagem é um Gato ou Cachorro?).

### Exemplo Completo: Random Forest (Árvores de Decisão)
O Random Forest cria dezenas de árvores de fluxograma (Se a idade > 50 e se saldo > 1000 = Ele é Classe A). E junta a resposta de todas elas numa votação.

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

# Suponha X = Colunas de uso do Netflix, y = Churn (Cancelou ou não? 0 ou 1)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# 1. Instanciando e Treinando
clf = RandomForestClassifier(n_estimators=100) # Cria "100" árvores votando
clf.fit(X_train, y_train)

# 2. Testando e Avaliando
previsoes_cancelamentos = clf.predict(X_test)

# Acurácia (Porcentagem de acertos totais)
print(f"Acurácia: {accuracy_score(y_test, previsoes_cancelamentos):.2%}")
```

### A Matriz de Confusão (Entendendo o erro)
Acurácia engana. Se 99% dos clientes nunca cancelam, e a IA chuta cegamente que NUNCA ninguém cancela, ela tem 99% de acurácia, mas é uma IA inútil.
A Matriz de Confusão te diz o que aconteceu:
- **Verdadeiro Positivo (TP):** Cancelou e a IA previu que ia cancelar (ACERTO!).
- **Verdadeiro Negativo (TN):** Ficou e a IA previu que ficaria.
- **Falso Positivo (FP):** Ficou, mas a IA disse que ia cancelar (Você perdeu dinheiro ligando oferecendo promoção pra um cara fiel).
- **Falso Negativo (FN):** Cancelou, e a IA disse que ele ia ficar (O pior cenário, ele fugiu silenciosamente).

```python
import seaborn as sns
import matplotlib.pyplot as plt

matriz = confusion_matrix(y_test, previsoes_cancelamentos)
sns.heatmap(matriz, annot=True, cmap="Blues", fmt='g')
plt.ylabel("Realidade")
plt.xlabel("Chute da Inteligência Artificial")
plt.show()
```

## Resumo e O Que Vem a Seguir
O Scikit-Learn tem a mesma sintaxe `.fit()` e `.predict()` para literalmente centenas de algoritmos mundiais diferentes (Regressão Logística, SVM, KNN, XGBoost). Você só precisa decorar o fluxo, o resto o Python abstrai.

O final da sua jornada é colocar esse modelo `.fit()` em produção. Como? Salve-o como um arquivo no PC (`joblib.dump(modelo)`). No seu outro script do Servidor (Web ou Bot), carregue-o e conecte-o ao banco de dados para cuspir os `.predict()` em tempo real enquanto os clientes navegam pelo aplicativo! Vá para os Projetos Finais e solidifique tudo!
