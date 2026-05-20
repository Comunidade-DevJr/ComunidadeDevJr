# Projeto 2: Dashboard Interativo de Vendas com Streamlit

Gráficos do Matplotlib no Jupyter são estáticos e mortos. O mercado corporativo exige painéis vivos. O `Streamlit` converte código Python puro numa página web dinâmica e bonita instantaneamente.

## Requisitos Core

### 1. A Biblioteca Streamlit
Instale `pip install streamlit`. O seu código não vai ficar num Jupyter Notebook, mas sim num script `.py` normal (ex: `dashboard.py`).
Para ver o site rodando, você usa o terminal: `streamlit run dashboard.py`.

### 2. O Banco de Dados Fake
Gere um CSV (ou crie um Pandas DataFrame manual) simulando um ano de vendas de uma Loja Eletrônica. 
Colunas: `Data, Produto, Vendedor, Cidade, Receita, Quantidade`.

### 3. Estrutura Web (Layout)
- Coloque um Título estiloso usando `st.title()`.
- Crie um Painel Lateral de Filtros usando `st.sidebar`.
- Na lateral, crie um Dropdown (Selectbox) para o usuário escolher o `Vendedor`, ou selecione 'Todos'.

### 4. A Reatividade Mágica
- O seu script vai ler o arquivo com o Pandas e armazenar em memória.
- Se o usuário selecionar um Vendedor específico no painel lateral, o seu Pandas aplicará um `loc` mascarado no DataFrame, reduzindo os dados SÓ para aquele vendedor.
- Abaixo disso, desenhe um Gráfico de Linha de Receita temporal (`st.line_chart()`) que se atualiza e mexe sozinho assim que o usuário clica na barra lateral.

---
## Dicas
- O Streamlit entende Matplotlib e Plotly nativamente. Se quiser gráficos altamente interativos (onde o usuário passa o mouse para ver os valores numéricos), importe o `plotly.express as px`, crie a figura `fig` e chame `st.plotly_chart(fig)`.
- Use as "Métricas" (`st.metric()`) lá no topo do site para exibir os indicadores-chave brutos (KPIs): Faturamento Total, e Total de Itens Vendidos, e faça elas subirem ou descerem com os filtros do painel lateral.
