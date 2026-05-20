# Módulo 3: Visualização de Dados (DataViz) - Exercícios

Nestes exercícios usaremos as bibliotecas importadas da seguinte forma:
`import pandas as pd`, `import matplotlib.pyplot as plt` e `import seaborn as sns`.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Geração básica e direta de gráficos de base usando as ferramentas de "baixo nível" do Matplotlib.

1. **O Gráfico do Tempo (Lineplot):** Crie um array simples ou lista para o Eixo X (dias 1 a 10) e Y (temperatura). Utilize `plt.plot()` para gerar a linha e veja-a.
2. **Adicionando Clareza:** Aproveite o gráfico anterior e adicione os rótulos de eixo `plt.xlabel()`, `plt.ylabel()` e um título claro com `plt.title()`.
3. **Múltiplas Linhas:** Crie agora o eixo Y2 (temperatura da cidade B). Plote no mesmo gráfico as duas linhas. Mude a "cor" de uma delas e ative a `plt.legend()` passando uma lista de nomes ou utilizando a *label* na criação do plot.
4. **Gráfico de Barras Básico:** Você tem os dados (Maca=10, Pera=5, Uva=15). Use `plt.bar()` para representar visualmente qual fruta foi mais vendida.
5. **Gráfico de Dispersão (Matplotlib):** O `plt.scatter(x, y)` plota "pontinhos" soltos no quadro em vez de os ligar com linhas. Útil quando x e y não formam uma linha temporal (ex: idade x salário). Faça um scatterplot de arrays aleatórios.
6. **Gráfico de Pizza:** Usando `plt.pie()`, faça o clássico "Gráfico de Pizza". Pesquise como adicionar as porcentagens automáticas passando o atributo `autopct='%1.1f%%'`.
7. **Mudando os Marcadores:** Volte para o Gráfico de Linha (Lineplot). Em vez da linha ser sólida, utilize os atributos do plot `linestyle='--'` (tracejado) e `marker='o'` para destacar os pontos em que a temperatura foi lida de verdade.
8. **Subplots Básicos:** Colocar dois gráficos numa mesma "foto" um do lado do outro não é mágica, é `plt.subplots()`. Tente criar uma grade simples (1 linha, 2 colunas) e jogar o Gráfico de Barra na primeira parte e de Dispersão na segunda.
9. **Tamanho da Tela (Figure Size):** Gráficos criados sem passar o tamanho podem ficar esmagados. Configure toda vez antes de iniciar o plot principal a janela de renderização `plt.figure(figsize=(10, 6))` onde são valores LarguraxAltura em polegadas.
10. **Salvando as Fotos:** Em vez de dar apenas o `.show()` em uma tela virtual de Jupyter, salve o gráfico final fisicamente no seu computador num formato `.png` de alta resolução de imagem passando `plt.savefig("grafico1.png", dpi=300)`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Uso pesado da integração do Seaborn no Pandas, separação inteligente via HUE e exploração de distribuições numéricas.

11. **O Estilo de Fundo (Themes):** Use a magia de ativação global `sns.set_theme(style="whitegrid")`. Gere qualquer gráfico antigo seu usando plt após isso. Note como as linhas de fundo ficam "grudadas" em todas as gerações de gráficos daqui por diante.
12. **Scatterplot Moderno:** Crie um Dataframe aleatório (Tamanho de Casas vs Preço). Crie o gráfico de espalhamento com o `sns.scatterplot(data=df, x='...', y='...')` puro.
13. **A Magia do HUE (Cor Dinâmica):** Pegue o scatterplot de Casas. Mas agora adicione ao gráfico a informação de localização (Zona Norte, Zona Sul, etc). Você faria graficos separados? Não. Adicione `hue="Localizacao"` no código do Seaborn para que os pontos se colorem e uma legenda surja automaticamente no canto do gráfico.
14. **Barplot com Média Automática:** A magia do `sns.barplot` (diferente do matplotlib) é que se no Dataset tiver 5 preços para a mesma Categoria, ele não sobrepõe, e sim **tira a média**. Faça um barplot apontando x para Categorias Repetidas e Y para os Preços, observe a marquinha preta vertical (O Intervalo de Confiança do Erro).
15. **Countplot (O Favorito das Classificações):** Quando você tem 5.000 clientes e as categorias "Cancelou", "Não Cancelou", não precisa agrupar no Pandas com `.value_counts()` para gerar gráfico. Basta usar `sns.countplot(data=df, x='Cancelou')` e o Seaborn conta sozinho a barra para você.
16. **Histograma (Histplot):** Em vez de média, veja os dados inteiros. Faça o `sns.histplot` na Idade de passageiros (Pode carregar o dataset embutido usando `sns.load_dataset('titanic')`). Onde está concentrada a maior parte dos passageiros em anos?
17. **O Boxplot:** Em uma coluna de Salários muito irregular, use `sns.boxplot(x="Setor", y="Salarios", data=df)`. Interprete visualmente a caixa (quartil 1 a 3), a linha do meio (mediana de 50%) e note os pontinhos desgarrados acima dos "bigodes" do gráfico (Os famosos "Ganhando bem acima/abaixo do normal").
18. **Violinplot (Híbrido Elegante):** Execute a MESMA linha de código que fez no Boxplot, mas mude para `sns.violinplot(...)`. Em vez da caixa dura, este tenta mostrar com "curvas volumosas" qual o exato local que tem mais concentração de valores (onde o "violino" é mais "gordo").
19. **Rotação de Textos Eixo X:** Muitas vezes os "Nomes" do eixo inferior da barra esmagam um no outro e o texto fica ilegível. Use `plt.xticks(rotation=45)` ou 90 graus sempre, logo APÓS fazer o comando sns.
20. **Paletas de Cores:** O Seaborn possui cores lindas. No seu Barplot ou Countplot, passe a propriedade `palette="mako"`, ou `"viridis"`, ou `"Set2"`. Observe a transição de gradiente em vez das cores puras clássicas (azul/vermelho/verde).

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Facet grids multivariados, PairPlots, Heatmaps da matriz correlação Pandas e a porta de entrada aos painéis interativos.

21. **Matriz de Correlação ao Calor (Heatmap):** Usando o `df.corr()` do Pandas que gera aquela tabela horrorosa. Passe o resultado dele no `sns.heatmap(correlacao, annot=True)`. Com `annot=True` você verá os números de correlação pintados na intensidade da cor das caixinhas.
22. **O Gráfico Total (PairPlot):** Em datasets médios limpos, essa linha é DEUS. Use `sns.pairplot(data=df, hue='CategoriaAlvo')`. O programa demorará, mas te devolverá uma matriz N por N comparando TODAS as suas colunas numéricas contra elas mesmas nos gráficos de scatter e linha diagonal no kernel distribution.
23. **FacetGrid (Separação por Telas):** Digamos que a variação de "HUE" que colore o gráfico por bolinhas não seja suficiente pois os pontos colidem. O `sns.FacetGrid` permite separar os gráficos em telas menores dependendo de uma coluna (Ex: "Feminino" no box à esquerda, "Masculino" no box à direita de vez). Pratique este formato modular.
24. **Gráfico de Séries Temporais Completo (Lineplot Avançado):** Usando o dataset do Seaborn "flights" (`sns.load_dataset('flights')`), o Lineplot tem a habilidade que se houverem vários anos na mesma categoria, a linha ganha uma "nuvem" sombreada de "área de incerteza/desvio padrão". Visualize.
25. **Lidando com Datas Curtas nos Axes (Matplotlib):** Se plotar Vendas nos últimos 3 anos, o eixo X fica terrível com tantas barras minúsculas (2025-05-02, 2025-05-03, ...). Pesquise e utilize a biblioteca embutida do Matplotlib chamada `mdates` (`matplotlib.dates`) para fixar que o eixo X mostre marcações visuais a cada *MÊS* e não a cada dia, sem alterar os dados.
26. **KDE Plot Múltiplo:** `sns.kdeplot()` tenta suprimir as "barras quadradas" brutas do histograma de distribuição e foca puramente na linha curva da normal. Aplique na variável Y de dados espalhados preenchendo o balão de ar passando `shade=True` ou `fill=True`.
27. **Introdução Interatividade Web com Plotly (Library Externa):** Instale (`pip install plotly`). O Matplotlib e Seaborn cospem uma "Foto". O `plotly.express as px` cospe um arquivo de web dinâmico. Puxando um df qualquer, crie o gráfico básico usando `px.scatter(df, x="A", y="B")` seguido de `.show()`. Passe o mouse em cima da bolinha no navegador. A Tooltip revela o que existe lá (ID do usuário, etc).
28. **Heatmap Interativo Plotly:** Recrie o mapa de correlações usando o Plotly com `px.imshow()`.
29. **Mapa Real com Plotly (Scatter Geo):** O Plotly pode usar GPS sem a dor de cabeça massiva do Folium ou bibliotecas geográficas C++. Se seu DataFrame tem uma coluna `latitude` e outra `longitude`, apenas usando `px.scatter_geo(df, lat="latitude", lon="longitude")` ele desenha os continentes num mapa mundi e plota a sua loja sobre o local. Teste e navegue.
30. **Projeto de Carga Visual:** Escreva um pequeno script Python que atua como um canivete suíço. Ele engole o argumento via CLI que é o `.csv` sujo da empresa. Ele roda o loop que você desenvolveu, limpa usando as regras numéricas de Nulos com a mágica dos módulos do Pandas, e plota os Histogramas base de todas as colunas numéricas salvando os blocos em `.png` dentro duma nova pasta chamada "relatorios". Uma automação completa de pré-EDA.
