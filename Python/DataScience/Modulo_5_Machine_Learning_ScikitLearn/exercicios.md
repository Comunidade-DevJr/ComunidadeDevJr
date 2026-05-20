# Módulo 5: Machine Learning Clássico e Scikit-Learn - Exercícios

Neste módulo utilizaremos o pacote oficial `scikit-learn` (vulgo `sklearn`). Lembre-se do fluxo sagrado de 4 passos.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Compreender a mecânica do Fit e Predict, separação de dados e algoritmos base da biblioteca.

1. **Importação Básica:** Crie um script ou notebook. Importe com sucesso as funções `train_test_split`, `LinearRegression` e `mean_squared_error` oriundos de sub-módulos do `sklearn`.
2. **Definição de X e y:** Você tem um DataFrame minúsculo inventado (Idade e Peso). Separe matematicamente: Faça com que a variável `X` guarde a Idade (com formato bidimensional, DataFrame) e a variável `y` guarde a coluna Peso.
3. **O Fatiamento Aleatório:** Passe as duas variáveis criadas no exercício anterior para dentro da função `train_test_split`. Configure `test_size=0.2`. Imprima o `shape` de `X_train` e `X_test` para provar visualmente que o computador cortou 80% pra estudo e 20% pra prova.
4. **Treinamento Linear:** Instancie o `modelo = LinearRegression()`. Rode o comando `modelo.fit(X_train, y_train)`. Imprima a mensagem "A IA estudou com sucesso!".
5. **O Primeiro Chute:** Usando o modelo treinado acima, rode `previsoes = modelo.predict(X_test)`. Imprima esse array que são os números/pesos que o computador acreditou serem os certos baseados no aprendizado da Idade.
6. **O Coeficiente e Intercepto (Matemática Pura):** A regressão linear cria a equação de reta de ensino médio $Y = aX + b$. O scikit guardou o $a$ e $b$ aprendidos dentro do objeto. Printe `modelo.coef_` e `modelo.intercept_` para ver qual foi o peso multiplicador achado pela IA.
7. **Avaliação Direta (Score R²):** Use a função rápida do scikit `modelo.score(X_test, y_test)`. Ele roda as previsões por baixo dos panos e compara imediatamente. Ele devolve uma porcentagem. Se estiver perto de 1.0 (100%), o modelo está genial.
8. **Algoritmo KNN (Classificação):** Substitua Regressão por Classificadores (quando a resposta é texto/categoria e não valor continuo). Instancie o modelo `KNeighborsClassifier` e treine com um novo X e y de dados aleatórios categorizados.
9. **Métricas de Classificação:** Em modelos de classes não se usa "Erro numérico", usa-se Acurácia. Faça o import de `accuracy_score` e teste suas previsões de categorias do KNN.
10. **Avisos de Sobre-Ajuste (Overfitting):** Faça o score do modelo de Classificação usando APENAS os dados de Treinamento (`modelo.score(X_train, y_train)`). Note como a pontuação dá altíssima (perto dos 100%). O modelo colou na prova? Entenda por que nós precisamos obrigatoriamente do `X_test` oculto para evitar ilusões.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Otimização (Tuning) de Hiperparâmetros, Árvores de Decisão e Cross-Validation robusta.

11. **A Árvore de Decisão:** Modelos baseados em "If" não sofrem tanto com distorções nas escalas como a regressão linear. Importe o `DecisionTreeClassifier`. Treine o modelo com dados.
12. **A Profundidade da Raiz (Max Depth):** Se você deixar a árvore estudar até o fim, ela vira um pesadelo sobre-ajustado (ela decora todos os alunos do curso mas erra na vida real). No instante de instanciar o modelo passe o argumento restritivo de hiperparâmetro `DecisionTreeClassifier(max_depth=3)`.
13. **Visualizando a Mente da Máquina:** Use a função mágica visual do Sklearn `from sklearn.tree import plot_tree`. Jogue sua árvore treinada lá dentro usando Matplotlib em conjunto. Veja o Fluxograma literal (If A > B) que a máquina aprendeu sozinha ser a melhor rota de escolha possível.
14. **Matriz de Confusão Analítica:** Avalie as categorias num plot via Seaborn ou com `ConfusionMatrixDisplay` do módulo metrics. Verifique a tela gerada em quadrados. O eixo diagonal central (Superior Esquerdo -> Inferior Direito) é onde mora a sua felicidade (seus acertos totais no treino).
15. **Random Forest (A Floresta):** A Árvore sozinha costuma estar errada em dados mistos do mundo real. O `RandomForestClassifier` junta o voto de 100 pequenas árvores. Instancie e crie este modelo, definindo `n_estimators=100`. Treine e veja se a Acurácia subiu em relação à arvore única anterior!
16. **Importância dos Dados (Feature Importance):** O Random Forest tem uma das funções mais valiosas da Indústria Data Science. Depois do fit, ele te diz qual "coluna do Excel" era inútil e qual foi decisiva pro chute final. Imprima em forma de gráfico de barras a propriedade `modelo.feature_importances_` cruzada com `X.columns`.
17. **O Problema da Imutabilidade dos Nulos:** Crie uma célula de código no meio do notebook e injete no seu dataframe limpo de treino alguns `np.nan`. Tente forçar o `modelo.fit()`. Assista a IA quebrar e te dar um Erro. Responda o Por que IAs clássicas odeiam furos na planilha.
18. **Regressão Logística é Classificação:** O nome engana. A `LogisticRegression` solta probabilidades de $0$ a $1$. Ela é ideal para classificar predição de Falência Bancária ou Churn. Importe do linear_models, e rode o Fit num y puramente Binário (0 = Não cancelou, 1 = Cancelou).
19. **Validação Cruzada (Cross-Validation Básica):** Em vez de jogar fora 20% do dado pra Teste uma vez só, nós cortamos o dataset em 5 "pizzas" virtuais. A máquina treina 4 e testa a 5, depois roda de novo e treina outras 4. Importe e use a função `cross_val_score(modelo, X, y, cv=5)`. Isso garante que sua pontuação de acurácia não foi "Sorte".
20. **GridSearchCV (O Canivete Automático):** A Árvore Forest precisa de `max_depth` (3, 5, 10?) ou qual `n_estimators` (50, 100, 200?). Em vez de chutar qual a melhor calibragem de motor pro seu algoritmo, jogue uma lista num Dicionário e passe tudo pro `GridSearchCV`. Ele treinará o modelo múltiplas vezes sozinho até cuspir a combinação matematicamente impecável via o atributo mágico `grid.best_params_`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Algoritmos complexos (XGBoost / SVM), Métricas focadas em Negócios (Recall/Precision), Agrupamento não Supervisionado e Serialização de Deploy.

21. **O Algoritmo Campeão do Kaggle (XGBoost):** Este não vem no sklearn por padrão, baixe via pip `xgboost`. Importe a classe do classificador dele e perceba que é o mesmo Pipeline sagrado de Fit/Predict. Entenda como o "Gradient Boosting" corrige o erro da árvore anterior de forma focada e brutal.
22. **Máquinas de Vetores de Suporte (SVM):** Um algoritmo matematicamente avançado para classificar em altas dimensões cortando os planos separadores dos dados. Use a classe nativa do sklearn `SVC` com o parâmetro `kernel='linear'` e observe seu custo e tempo alto de processamento no CPU ao chamar `.fit()`.
23. **Métricas de Dinheiro (Precision vs Recall):** Acurácia esconde verdades. E se seu modelo chuta Fraude?
    - `Precision`: De 10 vezes que a IA berrou "É Fraude!", em 9 ela acertou.
    - `Recall`: Mas das 100 fraudes reais ocultas que tavam ocorrendo pela costa do sistema, a IA só alertou 10, deixando 90 bandidos fugirem sem alarme. Calcule usando `classification_report` e avalie se o limiar do seu caso de negócio exige focar em Recall ou Precision.
24. **A Curva ROC (AUC):** Usando matplotlib, plote a área sob a curva (ROC-AUC) do seu modelo treinado usando a função preditiva especial de probabilidades `modelo.predict_proba(X_test)`. Mostre graficamente até que ponto se o limite mudar ele começa a chutar falsos positivos em excesso.
25. **Unsupervised Machine Learning (K-Means Básico):** O seu chefe chega e fala "Separe a base inteira num target Y de 'Bom pagador' e 'Mal Pagador'". Você chora, porque a planilha não tem rótulo na coluna Y de ninguém! Bem-vindo à Clusterização não-supervisionada (A máquina vai tentar separar a galera). Importe `KMeans(n_clusters=3)` do módulo clusters e veja ela dar nomes novos a blocos aglomerados ao rodar o `fit`.
26. **Cotovelo de Ouro (Elbow Method):** Você disse KMeans(3), achando que a massa de clientes da loja devia ser separada em 3 blocos. Como saber se o banco na verdade devia ter sido separado em "5 perfis de clientes"? Desenvolva a função visual do "Método do Cotovelo" (Inertia do KMeans no Y) e plote o declínio de erro para achar a quebra na curva linear.
27. **Redução de Dimensionalidade (PCA):** O Modelo Random Forest está demorando 40 minutos porque a planilha tem 800 colunas (após aquele maldito OneHotEncoding explodir). Reduza o espaço dimensional numérico da planilha extraindo a pura essência dos números usando o algoritmo da pesada do Sklearn `PCA(n_components=10)`. Substitua seu X de 800 colunas pelo `X_pca` transformado e jogue no Fit() do modelo de predição e veja-o treinar em meros 2 segundos!
28. **Salvando a Mente do Monstro (Deploy Básico Parte 1):** Seu modelo XGBoost treinou 3 horas e a Acurácia chegou a incríveis 95%. Salve e congele a matriz de decisão neural treinada para seu disco rígido! Use a biblioteca padrão maravilhosa nativa do Python `joblib` ou `pickle` com o comando de salvar objeto binário num arquivo final customizado e levinho "meu_cerebro_xgboost.pkl".
29. **Lendo a Máquina e Fazendo Pipeline Real (Deploy Pt 2):** Abra um script Python ou VS Code cru na pasta. Importe as bibliotecas. Use `joblib.load()` para plugar de volta o arquivo cérebro do exercício anterior. Agora crie um `X_novo` com os dados falsos dum vizinho seu recém formatados como DataFrame Pandas `[['10m', 'ZonaSul', '4Quartos']]`. Mande aquele antigo modelo passar o poderoso `.predict(X_novo)` nele, e imprima a previsão da vida real em um milissegundo de inferência matemática!
30. **Projeto de Integração de Arquitetura com WebAPI (FastAPI):** Envolva o arquivo `main.py` de deploy que recarrega seu Pickle da aula 29 dentro das tags de roteamento e Endpoints da API assíncrona Web super famosa Python (`FastAPI`). Se alguém consumir seu script rodando no host via JSON via postman, enviando os dados do cadastro no site, eles recebem na volta em tempo real no JSON o `Predict` oficial predizendo a ação de lucro para injetar no App iOS e Android deles. Você acaba de criar o backend inteiro de Dados da empresa.
