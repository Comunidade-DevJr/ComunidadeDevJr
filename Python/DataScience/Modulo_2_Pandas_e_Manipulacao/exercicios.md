# Módulo 2: Manipulação de Dados com Pandas - Exercícios

Para todos os exercícios assumimos a inicialização: `import pandas as pd`

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Criação, exploração básica (head, info, describe) e filtros simples.

1. **Minha Primeira Series:** Crie uma lista com suas 3 comidas favoritas. Converta para uma `pd.Series` e altere o índice manualmente para `['Café da Manhã', 'Almoço', 'Janta']`.
2. **DF de Dicionário:** Crie um DataFrame a partir de um dicionário chamado `alunos` contendo as chaves 'Nome', 'Idade' e 'Nota' (com 5 registros fictícios).
3. **Explorando o DF:** Crie ou pegue o dataframe acima. Utilize e imprima a saída dos comandos `.head()`, `.tail()`, `.shape` e `.info()`.
4. **Isolando Colunas:** A partir de um DataFrame de vendas, crie uma nova variável extraindo apenas as colunas 'Produto' e 'Preço' (passando uma lista de colunas `df[['A', 'B']]`).
5. **Filtro Igualitário:** Pegue um dataframe com vários nomes e cidades. Filtre e retorne as linhas APENAS de onde a "Cidade" for "São Paulo".
6. **Média na Coluna:** Ache a Média (`.mean()`), o Máximo (`.max()`) e a Soma (`.sum()`) apenas da coluna "Preço" do seu dataframe.
7. **Ordenação Clássica:** Ordene o seu DataFrame de alunos pela coluna "Nota" do maior para o menor. Dica: use o método `.sort_values()`.
8. **Estatísticas Rápidas:** O método `.describe()` é ouro. Rode-o sobre seu DataFrame e observe como ele entrega sozinho a contagem, os quartis (25%, 50%, 75%), max e min de todas as colunas numéricas de uma vez.
9. **Operação Matemática em Colunas:** Você tem uma coluna de Salários. Crie uma nova coluna no DataFrame chamada 'Bonus' que seja o 'Salario' multiplicado por 0.10.
10. **Acessando Valores Únicos:** Dada uma grande coluna de "Estados", extraia uma lista apenas com as siglas de estado únicas presentes lá (Dica: `.unique()`). Descubra também quantas vezes cada um aparece (`.value_counts()`).

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Limpeza pesada (`dropna`/`fillna`), Loc vs Iloc, e Agrupamentos.

11. **Filtros Múltiplos AND/OR:** Em um dataframe de Empregados, filtre e imprima todos que trabalham no "TI" E tenham Salario superior a 5000. Dica: `( ) & ( )`.
12. **Busca Cirúrgica com `.loc`:** Encontre o Nome do funcionário que possui o ID exato número 45. Selecione usando `.loc[condicao, 'Nome']`.
13. **Fatiamento Físico `.iloc`:** Diferente da busca de banco de dados, o `iloc` atua na indexação pura da memória. Puxe apenas as linhas de 10 a 20 e colunas de 1 a 3.
14. **Identificando Lixo (NaN):** Crie um pequeno dataframe preenchido com dados normais e alguns "np.nan" (importando o numpy). Use `.isnull().sum()` para verificar onde está o problema.
15. **Preenchendo Buracos (Fillna Média):** O salário de 10 pessoas está zerado (`NaN`). Não as delete! Substitua o `NaN` de todas elas pela média salarial da empresa (`fillna()`).
16. **Preenchendo Buracos 2 (Fillna Moda):** Na coluna "Gênero", alguns ficaram vazios. Como é uma coluna de texto, média não existe. Preencha os nulos com o valor que mais aparece usando a função de Moda (`.mode()[0]`).
17. **O Poderoso Groupby:** Dado um dataframe com "Pais", "Cidade" e "Vendas_USD". Agrupe usando `.groupby('Pais')` e descubra o `.sum()` apenas da coluna "Vendas_USD".
18. **Drop e Renomeio:** Remova a coluna "Email" que não será usada na análise (use `.drop(columns=[...])`). E renomeie a coluna "Vendas_USD" para "Vendas" (use `.rename(columns={})`).
19. **Criando Segmentos (Binning / Cut):** Você tem idades de 0 a 100 espalhadas. Use o poderoso método `pd.cut(df['Idade'], bins=[0, 18, 60, 100], labels=['Jovem', 'Adulto', 'Idoso'])` para gerar categorias automaticamente numa nova coluna!
20. **Tabela Dinâmica:** O `groupby` é bom, mas o método `.pivot_table()` recria o clássico do Excel. Geração cruzada: defina `index='Cidade'`, `columns='Produto'`, `values='Vendas'` e função de agregação `sum`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Merge de múltiplas tabelas, Apply com funções customizadas, Séries Temporais (Datas).

21. **Concatenar Arquivos:** Se você tem `vendas_jan.csv` e `vendas_fev.csv`, o formato é o mesmo. Carregue-os para df1 e df2. Use `pd.concat([df1, df2])` para colocar os dados de fevereiro logo abaixo dos de janeiro num grande tabelão.
22. **O Join Perfeito (Merge Inner vs Left):** Você tem `df_clientes(id_cliente, nome)` e `df_compras(id_compra, id_cliente, valor)`. Faça um `pd.merge()` trazendo o nome do cliente para a tabela de compras. Cuidado para não deixar cair os registros sem nome.
23. **Transformações com Apply (Mágica Oculta):** Às vezes `+` ou `*` não ajudam. Você tem uma coluna de 'Texto Livre'. Crie uma função em python `limpar_texto(txt)` usando Regex ou Replace. Aplique no Pandas de uma vez usando `df['Texto_Livre'].apply(limpar_texto)`.
24. **Séries Temporais (Datetime):** Você recebeu um csv e a coluna 'Data' é lida como String (texto plano). Converta a coluna para um tipo Data Inteligente: `pd.to_datetime(df['Data'])`.
25. **Extração Temporal:** Agora que sua coluna é de fato 'Data', extraia apenas o "Ano" numa coluna nova usando o acessor mágico `.dt.year` na coluna, e depois extraia apenas o "Dia da Semana" na outra coluna usando `.dt.day_name()`.
26. **Agrupamento Temporal Múltiplo:** Agrupe os dados de vendas combinando o Ano Extraído no exercício acima E o Mês, descobrindo o faturamento consolidado de cada Mês/Ano (ex: Janeiro de 2025 vs Janeiro de 2026).
27. **Merge de Incompatíveis:** Uma tabela de Cadastro tem a coluna `cpf` em texto ("123456"). A Tabela de Bancos tem a coluna `doc` em inteiro (123456). Antes de dar o Merge, você PRECISA converter os tipos da coluna para que casem `df['cpf'] = df['cpf'].astype(int)`. Pratique a conversão de tipos inteiros usando `.astype()`.
28. **Janelas Deslizantes (Rolling Windows):** Lembra do exercício de Média Móvel na mão do Numpy? O pandas tem de graça. Calcule a média móvel de 7 dias na coluna de preços usando `df['Preco'].rolling(window=7).mean()`.
29. **Encontrando Duplicatas Ocultas:** Aplique o método `.duplicated()` para identificar quem se cadastrou na loja duas vezes. Depois apague os registros clone usando `.drop_duplicates(subset=['email'])` mantendo apenas a primeira aparição de cada.
30. **Carga e Dump Total:** Leia um arquivo `csv` grande no Pandas, aplique todas as técnicas acima (Crie colunas, formate moedas e exclua nulls). Ao finalizar seu pipeline de limpeza, esporte sua nova tabela linda para um NOVO arquivo `df_limpo.to_csv('limpo.csv', index=False)`. Você acabou de se tornar um Engenheiro de Dados iniciante!
