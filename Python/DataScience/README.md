# Modelo de Estudos: Python para Data Science e Machine Learning

Bem-vindo ao mundo dos Dados. Diferente do desenvolvimento de Software, onde seu objetivo é construir "sistemas que funcionam", na Ciência de Dados seu objetivo é **responder a perguntas complexas** e **prever o futuro** usando matemática, estatística e código.

## Objetivo
Este guia foi projetado para levar você do zero em manipulação de dados até a construção do seu primeiro modelo de Inteligência Artificial capaz de fazer previsões precisas baseadas em históricos numéricos e categóricos.

---

## O Ambiente de Trabalho (Jupyter)
Na Ciência de Dados, quase não usamos arquivos `.py` comuns rodando no terminal. Nós usamos os **Jupyter Notebooks** (`.ipynb`). Eles permitem que você rode o código "em blocos" (células), vendo os gráficos e tabelas surgirem na tela logo abaixo de onde você digitou.
Recomendamos fortemente o uso do [Google Colab](https://colab.research.google.com/) ou a instalação da extensão Jupyter no VS Code.

---

## Estrutura do Curso

O curso é dividido em **5 Módulos**. O nível de abstração aumenta a cada módulo, até chegarmos no Machine Learning puro.

### 1. Módulo 1: Fundamentos de Dados e Numpy
A base de toda a inteligência artificial moderna não é uma lista do Python, mas sim **Arrays Numéricos**.
* O problema das Listas nativas do Python (Lentidão).
* Criação de Ndarrays com a biblioteca `numpy`.
* Operações vetorizadas (Broadcasting) para fazer cálculos absurdamente rápidos.
* Filtros Booleanos avançados e Álgebra Linear básica.

### 2. Módulo 2: Manipulação de Dados com Pandas
Sabe o Microsoft Excel? O Pandas é o Excel com esteróides rodando na velocidade da luz.
* `DataFrames` (Tabelas 2D) e `Series` (Colunas 1D).
* Lendo CSVs gigantes com `pd.read_csv`.
* Seleções assustadoramente precisas com `.loc` e `.iloc`.
* Limpeza de Dados: Tratando valores nulos (`NaN`) que quebram os algoritmos.
* O poder do agrupamento: `groupby` e tabelas dinâmicas.

### 3. Módulo 3: Visualização de Dados (DataViz)
Seu chefe não lê linhas de código. Ele lê gráficos.
* A base gráfica do Python com `Matplotlib` (`plt.plot`, `plt.bar`).
* Tornando tudo maravilhoso e estatístico de forma rápida com `Seaborn`.
* Heatmaps (Mapas de calor) para descobrir correlações.
* Gráficos interativos (onde o mouse passa por cima) com `Plotly`.

### 4. Módulo 4: Análise Estatística e Feature Engineering
A parte mais subestimada e vital do processo: Entender os dados e prepará-los. Se você passar lixo para a Inteligência Artificial, ela preverá lixo.
* Estatística Descritiva: Média, Mediana, Variância e Desvio Padrão.
* Entendendo Quartis, Boxplots e como remover Outliers (valores anormais).
* Correlação (Como a idade influencia no salário? Como chuva influencia em acidentes?).
* Engenharia de Features (Transformando colunas de texto em números mágicos - Encoders).

### 5. Módulo 5: Machine Learning Clássico (Scikit-Learn)
A inteligência artificial entra no jogo. Usaremos os dados limpos para prever o que ainda não aconteceu.
* Aprendizado Supervisionado vs Não-Supervisionado.
* Regressão Linear (Prevendo números, ex: Valor de uma casa).
* Classificação (Prevendo categorias, ex: O tumor é benigno ou maligno? KNN e Árvores de Decisão).
* Separando o dado para prova: `train_test_split`.
* Avaliação: Acurácia, Erro Quadrático Médio e Matriz de Confusão.

---

## Projetos Finais
Dentro de `Modelos_de_Projetos` você tem escopos incríveis para turbinar seu portfólio no GitHub ou Kaggle. O caminho dos dados exige muita matemática básica, mas os pacotes do Python resolvem quase tudo para você. Aproveite a jornada!
