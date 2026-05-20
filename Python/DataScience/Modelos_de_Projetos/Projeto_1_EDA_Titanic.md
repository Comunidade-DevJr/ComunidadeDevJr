# Projeto 1: Análise Exploratória do Titanic (O Rito de Passagem)

Todo Cientista de Dados começa por aqui. O Dataset do Titanic contém informações reais dos passageiros e se eles sobreviveram ou não. Seu objetivo não é prever nada ainda, mas usar Pandas e Seaborn para extrair os "Insights" ocultos nas planilhas e responder por que certas pessoas morreram.

## Requisitos Core

### 1. O Dataset
Baixe o arquivo CSV oficial `titanic.csv` do Kaggle ou carregue direto pelo Seaborn (`sns.load_dataset('titanic')`). O trabalho será inteiramente conduzido dentro de um Jupyter Notebook (`.ipynb`).

### 2. A Limpeza Sanguinária (Data Cleaning)
A coluna de Idades (`age`) tem buracos enormes. A coluna de Cabines (`deck`) é praticamente toda `NaN`.
- Descubra a porcentagem de nulos em cada coluna usando `df.isnull().mean() * 100`.
- Se uma coluna tiver mais de 50% de dados nulos, drope-a inteira.
- Preencha os nulos da idade com a Média global.

### 3. Respondendo com Gráficos (DataViz)
Você deve gerar os seguintes gráficos e escrever abaixo de cada um a sua "Conclusão de Analista":
1. **Histograma de Idade:** Qual era o perfil de idade geral das pessoas no barco? Tinha muita criança?
2. **Countplot de Sobrevivência (HUE = Gênero):** O filme estava certo? Mulheres e crianças primeiro? Quantos homens vs quantas mulheres sobreviveram?
3. **Barplot de Sobrevivência (Classe Social):** Pessoas ricas (1ª classe) tiveram prioridade nos botes salva-vidas em relação às pessoas pobres (3ª classe)?
4. **Boxplot da Idade vs Sobrevivência:** Pessoas mais velhas sobreviveram mais ou menos que as mais novas?

---
## Dicas
- No Jupyter, crie células "Markdown" em vez de código. Escreva textos como se estivesse apresentando um relatório oficial para uma empresa de seguros navais.
- Uma Análise Exploratória (EDA) perfeita não tem gráficos coloridos desnecessariamente. Tem os gráficos corretos respondendo perguntas de negócio precisas.
