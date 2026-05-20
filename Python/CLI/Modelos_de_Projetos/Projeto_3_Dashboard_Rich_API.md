# Projeto 3: Cripto Board (Painel Rich consumindo API REST)

Uma prova real de "engenharia visual no terminal". O programa vai conectar a uma API de Criptomoedas aberta (Como CoinGecko), baixar o Top 10 e exibir num painel estático usando as tabelas do módulo `Rich`.

## Requisitos Core

### 1. Consumo JSON Assíncrono ou Síncrono
O script usará a biblioteca `requests` para bater no endpoint `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd` e buscará os preços de BTC, ETH, etc.

### 2. Painel Live com Rich
Você deve utilizar a classe `Live` da biblioteca `Rich`. O terminal não ficará criando novas linhas para baixo eternamente. A Tabela deve ser desenhada e "parar" na tela.

### 3. A Lógica de Atualização Contínua (Loop/Thread)
Você fará um `while True:` com o painel Live aberto.
A cada 10 segundos (`time.sleep(10)`), você executa um novo Request e substitui os valores e renderiza a Tabela de volta.
A Tabela deve conter: Posição, Nome, Preço Atual, e Alteração de 24h.

### 4. Estilização Condicional Avançada
Se a moeda tiver a 'Alteração de 24h' negativa (caiu), essa célula deve ser renderizada em Vermelho na tabela. Se estiver positiva, verde.

---
## Dicas
- O método de construir tabela do Rich permite limpar e remontar as colunas via instanciamento. Crie uma função chamada `gerar_tabela(dados_api)` que retorna o objeto Table construído com os novos dados puxados, e o Live Display chama essa função.
- Para sair de aplicações do tipo Live em terminais, deve-se avisar que o fechamento esperado é pelo famoso atalho do teclado do Linux `Ctrl + C` (Que no python aciona o erro amigável de interrupção). Trate a exceção `KeyboardInterrupt`.
