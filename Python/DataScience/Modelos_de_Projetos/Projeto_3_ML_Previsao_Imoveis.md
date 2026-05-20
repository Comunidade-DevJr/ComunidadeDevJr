# Projeto 3: O Precificador Inteligente (Machine Learning de Regressão)

A imobiliária chegou para você e disse: "Nós temos uma planilha com 10 mil apartamentos que vendemos nos últimos anos. Agora, toda vez que um apartamento novo entra no catálogo, o corretor demora 2 horas tentando adivinhar quanto ele vale. Faça um robô chutar o preço por ele."

## Requisitos Core

### 1. Dados e Engenharia (Feature Engineering)
- Baixe um dataset público de Preços de Casas (como o California Housing ou Boston Housing).
- Aplique o tratamento de nulos (`SimpleImputer` ou `fillna`).
- Você encontrará colunas numéricas (Quartos) e texto (Bairro). Você precisará passar o `OneHotEncoder` (ou Dummies) nas de texto.
- Opcional: Padronize as colunas numéricas com o `StandardScaler` para ajudar o algoritmo Linear.

### 2. A Separação Sagrada
Isole a coluna que queremos adivinhar (O Alvo/Target `Y`) = Preço.
Todo o restante das colunas (Quartos, Bairro, Metragem) viram a base de estudo (A Matriz `X`).
Quebre 80% pra Treino e 20% pra Teste usando o `train_test_split`.

### 3. Modelagem Preditiva (Fit)
Importe a `LinearRegression` e o `RandomForestRegressor`.
Treine AMBOS os modelos usando a mesma base de treino. Vamos colocar a estatística clássica para brigar com as árvores de decisão modernas.

### 4. A Prova Final (Predict e R2)
- Faça ambos os modelos chutarem o preço na base de testes (`predict`).
- Use o `r2_score` do sklearn para ver qual das duas IAs acertou mais (chegou mais perto do 1.0).
- Avalie também a métrica MAE (Mean Absolute Error). Se o MAE deu R$15.000, significa que em média, sua IA chuta os preços errando por 15 mil a mais ou a menos. (Isso é aceitável pro mercado imobiliário?).

---
## Dicas
- Cuidado com o Overfitting (O modelo parece perfeito no Treino mas é um lixo no Teste). Árvores de decisão adoram decorar dados. Tente limitar a profundidade máxima das árvores do Random Forest (`max_depth=5`) e veja se a performance fora da base de treino melhora ou estabiliza.
