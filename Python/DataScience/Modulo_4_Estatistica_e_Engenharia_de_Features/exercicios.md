# Módulo 4: Análise Estatística e Engenharia de Features - Exercícios

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Matemática básica do Pandas e lidar com categorias textuais manualmente.

1. **A Verdade dos Quartis:** Crie um array do Numpy com valores de `10 a 100` e dois "outliers": `5` e `500`. Jogue isso num DataFrame Pandas. Use o método `df.describe()`. Verifique o valor do 50% (mediana) em relação à média (mean).
2. **Correlação Visual Básica:** Pegue o dataset `tips` (gorjetas) do Seaborn. Calcule a correlação de Pearson de todo o DataFrame com `.corr()` e verifique puramente na tabela qual foi a correlação numérica entre a conta (`total_bill`) e a gorjeta (`tip`).
3. **Map Básico (Ordinal Encoder):** Você tem uma coluna "Nivel_Ensino" com `['Medio', 'Superior', 'Pos', 'Medio']`. Crie um dicionário mapeando os pesos em inteiros `0, 1 e 2` e aplique no DataFrame criando uma nova coluna.
4. **Variáveis Dummy (pd.get_dummies):** Crie um dataframe com a coluna `UF` contendo `['SP', 'RJ', 'MG', 'SP']`. Use a função `pd.get_dummies()` e converta a coluna texto naquelas colunas binárias cheias de Falses e Trues.
5. **Dummies Inteiros:** O método acima por padrão devolve Booleanos em versões novas do Pandas. Pesquise e passe o atributo `dtype=int` na função do Pandas para que a tabela fique preenchida com o clássico `0` e `1`.
6. **Binning de Preços:** Você tem preços: `[10, 50, 100, 150, 200]`. Queremos simplificar para a IA e dizer se é "Barato, Médio ou Caro". Use o `pd.cut()` aprendidos antes para agrupar as faixas, convertendo dados contínuos em categorias.
7. **Limpeza de Símbolos Rápida:** As features às vezes vêm sujas. Você tem a coluna de preço `["R$ 50,00", "R$ 100,50"]`. Usando substituição de string nativa do pandas `df['col'].str.replace()`, arranque o "R$ " e o ".", troque a "," por ".", e coverta o resultado final usando `.astype(float)`.
8. **Encontrando Outliers no Braço:** Dado um array `[10, 12, 14, 15, 12, 10, 999, 13]`. Escreva um laço `for` rápido que imprima "Alerta" se o valor absoluto for muito distante da média global.
9. **Distribuição Assimétrica (Skewness):** Plote um histograma dos salários num dataset. Se o "sino" do gráfico estiver com a cauda muito esticada para a direita, dizemos que a distribuição está distorcida (Skewed). Use o método `df['Salario'].skew()` para descobrir o nível de distorção numérica.
10. **Matriz de Confusão Mágica (Heatmap):** Em vez de tentar ler os números de correlação a olho nu, jogue o `.corr()` dentro do `sns.heatmap(..., annot=True)`. Fica explícito onde estão as maiores conexões de features do seu sistema.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Uso puro do Scikit-Learn (Pré-Processamento) para limpar a matemática pesada (MinMaxScaler e LabelEncoder).

11. **O Scikit-Learn:** Instale a biblioteca mais famosa de ML `pip install scikit-learn`. Importe o módulo `from sklearn.preprocessing import LabelEncoder`. Ele automatiza o que você fez na mão no Exercício 3. Instancie `le = LabelEncoder()` e use `le.fit_transform(df['Categorias'])`.
12. **O Problema do LabelEncoder:** Quando você passa "Maçã, Uva, Banana" no Label Encoder, ele bota 0, 1 e 2. O Algoritmo de ML pode achar que Uva vale mais que Maçã (pois 2 > 0). Entenda o risco disso em modelos lineares (Dica: Use Dummies nestes casos).
13. **Padronização em Massa (StandardScaler):** Você tem Idades (20 a 80) e Salários (1.000 a 20.000). Importe `StandardScaler`, instancie `scaler = StandardScaler()` e passe o dataframe com as duas colunas no `scaler.fit_transform()`. Verifique como os números foram "esmagados" para perto do zero, mantendo a proporção de distâncias.
14. **Normalização Min-Max (MinMaxScaler):** Diferente do Standard que deixa a média em zero, o `MinMaxScaler` comprime os dados exatos para caber na escala de `[0.0 a 1.0]`. Teste este na coluna de Salários. É o mais usado em modelos de Redes Neurais (Deep Learning).
15. **Engenharia Combinada (Feature Crosses):** A IA às vezes é burra e não cruza dados sozinha de forma eficaz. Você tem a feature `Area_m2` e a feature `Salas`. Crie uma nova Feature matemática `df['Area_por_Sala'] = df['Area_m2'] / df['Salas']`. Isso entrega uma nova pista incrível pro Algoritmo descobrir os preços.
16. **Transformação Logarítmica:** Quando os salários estão absurdamente distorcidos para a direita no histograma (muitos pobres e 1 mega milionário), a melhor forma de acalmar essa escala e voltar pro "sino" natural é aplicando o logaritmo matemático: `df['Salario_Log'] = np.log1p(df['Salario'])`. Compare os histogramas do antes e depois.
17. **Lidando com Datas Complexas:** Uma IA de Vendas de Supermercado precisa saber se as vendas aumentam. Mas a Data "2026-12-25" é inútil pra ela. Aplique Engenharia de Feature pesada extraindo do datetime: `Dia_Da_Semana` (0-6), `Fim_De_Semana` (Booleano 0/1) e `Trimestre` (Quarter). Você acabou de criar 3 colunas riquíssimas baseadas numa única data.
18. **A Regra do 1.5 IQR:** Lembra da regra teórica do Intervalo Interquartil? Programe a exclusão. Crie as variáveis para `Q1` (`.quantile(0.25)`), `Q3`, calcule a distância do `IQR`, defina os dois Limites superior e inferior, e corte todas as linhas fora desse Range do seu Dataframe de treinamento.
19. **Imputação Inteligente com GroupBy:** O Titanic possui idades vazias (`NaN`). Em vez de preencher tudo com a Média da Idade global do navio, agrupe pelo "Gênero" ou "Classe do Bilhete". Se faltar a idade de um passageiro da 1º Classe, ele recebe a Média das Idades da 1ª classe usando a função `df.groupby('Classe')['Idade'].transform('mean')`. Preencha a idade original faltante (`fillna`) com essa média calculada.
20. **Isolando as Features Correlacionadas:** Se duas features (colunas X1 e X2) tem Correlação 0.99 (ex: "Meses de Contrato" e "Dias de Contrato"), elas dizem EXATAMENTE a mesma coisa pra Inteligência Artificial. Isso é um peso morto e gera *Overfitting*. Descubra colunas altamente correlacionadas entre si e dê um `.drop()` numa delas.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Feature Importance e o desafio real da conversão de tipos em larga escala na indústria usando Pipelines.

21. **O OneHotEncoder do Sklearn:** Diferente do `pd.get_dummies()`, em Machine Learning real nós devemos usar o `OneHotEncoder` do Sklearn, pois ele "lembra" a conversão para aplicá-la em dados futuros de teste. Pesquise como usar o `OneHotEncoder` básico e transformá-lo num array pro seu dataset.
22. **Textura de Dados Multicategoria:** Se uma coluna tem a cor e tamanho juntos: "Vermelho_G, Azul_P". Faça Engenharia de Feature partindo a coluna pelo separador `_` no Pandas e originando duas colunas limpíssimas.
23. **Balanceamento de Dados Fictício (Introdução):** Você quer prever Fraude. 99% das linhas do seu dataset não são Fraude, 1% é. Se passar pra IA, ela simplesmente chutará que todo mundo é "Não Fraude" e acertará 99%. Filtre e crie um Dataframe artificial isolando apenas as linhas da Classe Minoritária e crie cópias (`pd.concat`) para o modelo poder estudar as fraudes.
24. **Imputador Automatizado do Sklearn:** Para lidar com os "NaN" na hora de colocar o código no servidor, não usamos pandas fillna soltos. Usamos a classe `SimpleImputer(strategy='median')` da Sklearn. Estude e aplique um `.fit_transform()` numa coluna cheia de buracos nulos.
25. **O Problema da Causalidade vs Correlação:** Responda conceitualmente. Você viu que no verão as Vendas de Sorvete (A) sobem 300%. E os Afogamentos na Praia (B) sobem 250%. A Correlação no Pandas é de 0.90! A causa do Afogamento é a venda de Sorvete? O que é a variável oculta (Cofounding)?
26. **K-Bins Discretizer:** Similar ao `.cut()` do Pandas, mas focado na máquina. Transforma a idade inteira continua numa "Caixa/Faixa Numérica Categórica", de modo que a IA enxergue blocos populacionais robustos. Teste o `KBinsDiscretizer` em uma coluna contínua.
27. **Pipelines de Preparação (A Arte do Deploy):** Quando for criar o modelo final de IA, em vez de aplicar Imputer, Scaler e Encoder soltos no código, o Sklearn possui a classe mágica `Pipeline()`. Agrupe suas etapas de DataPrep dentro de um Pipeline em série. Quando chegar dado novo, ele passa por toda a esteira sozinho.
28. **Construindo Text Features Simples:** Em NLP (Linguagem Natural), como prever se um Tweet é ódio ou não? A IA precisa de números. O Feature Engineering mínimo é contar palavras. Usando `CountVectorizer` do Sklearn, pegue 3 textos curtos numa lista e transforme isso numa Matriz gigante onde a coluna é a Palavra e a linha diz se aparece (1) ou (0).
29. **Lidando com a Explosão de Dummies (Cardinalidade):** Você tem uma coluna "CEP". São 30.000 CEPs diferentes. Se fizer Dummies/OneHot, seu modelo ganhará 30.000 colunas extras e explodirá a RAM. Como agir? Reduza a complexidade (Engenharia): Agrupe os CEPs pelo primeiro ou segundo dígito (Região do país) antes de codificar.
30. **Criação do Feature Store Local:** Tudo o que você limpou e "Feature-Enjenierou" não deve ser perdido na memória RAM. Salve o DataFrame perfeitamente esmagado, numérico e higienizado num formato binário (muito mais rápido que CSV e mais moderno) chamado Parquet (`df.to_parquet('features_prontas.parquet')`). Isso será lido pelo seu bot do Módulo 5 em fração de segundo.
