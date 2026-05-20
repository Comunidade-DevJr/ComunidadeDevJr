# Projeto 2: The Scraper (Extrator de Manchetes de Notícias)

Um utilitário de terminal para raspar a página inicial de um portal de notícias (ex: G1, UOL ou TechTudo) e exibir as 5 principais manchetes e seus links diretamente na tela, sem abrir o navegador, salvando isso em um arquivo para histórico.

## Requisitos Core

### 1. Biblioteca BeautifulSoup e Requests
Seu script fará um `requests.get()` na URL do portal de notícias selecionado.
Em seguida, ele jogará o HTML enorme para o parser do `BeautifulSoup(html, 'html.parser')`.

### 2. A Coleta Analítica (Filtro)
Inspecione a página web do portal pelo seu navegador (F12). Identifique qual a classe da `<div>` ou `<h2>` que guarda a manchete (Ex: `class_="post-title"`).
Faça o python iterar e capturar todas as tags de título extraindo apenas o `.text` delas e o `href` do link e ignorando anúncios.

### 3. Exibição via CLI e Exportação CSV
- Exiba as manchetes encontradas formatadas no terminal.
- Crie a opção de exportar o resumo lido. Se o usuário rodar:
`python scraper.py --site techtudo --exportar`
O script finaliza suas operações escrevendo um arquivo `noticias_hoje.csv` com as colunas (Data, Titulo, Link).

### 4. Tratamento Fino de Erros (Resiliência)
Sempre trate o fato de que a página web pode ter mudado o nome da *class*, que seu IP pode ser bloqueado temporariamente, ou que a internet falhou. Nunca deixe o BeautifulSoup printar os monstruosos "AttributeErrors" na cara do usuário. Apanhe a exceção e printe "Erro: a estrutura do site foi alterada".

---
## Dicas
- Como os sites de notícias possuem proteção contra "Robôs", quando for fazer o seu `requests.get`, passe um cabeçalho (Header) mascarando o seu bot como se ele fosse um navegador Chrome de verdade:
`headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)'}`
