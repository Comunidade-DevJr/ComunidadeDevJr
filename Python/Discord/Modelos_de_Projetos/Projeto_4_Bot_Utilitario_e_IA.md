# Projeto 4: O Assistente Pessoal (APIs e Inteligência Artificial)

Um projeto onde o bot foca puramente em consumo de conteúdo externo, puxando o conhecimento do **Módulo 4**. O Discord será apenas a "interface" ou "tela", o coração deste bot estará nas conexões de rede que ele fará usando `aiohttp`.

## Funcionalidades Core (Requisitos)

### 1. Sistema de Notícias e Clima em Tempo Real
- **Comando `/clima [cidade]`:** Faz uma requisição na API da OpenWeatherMap e monta um Embed estilizado contendo a temperatura atual, a sensação térmica, a umidade e a foto/emoji correspondente ao estado do céu (chuva, sol, neve).
- **Comando `/noticias [assunto]`:** Faz uma requisição à NewsAPI e retorna as 3 principais manchetes sobre o assunto escolhido (com links).

### 2. Tradutor Universal (Context Menu)
- Em vez de um comando digitado, o usuário clica com o botão direito numa mensagem escrita em idioma estrangeiro -> `Apps` -> `Traduzir para PT-BR`.
- O bot extrai o texto da mensagem, envia para a API do Google Translate (ou DeepL) via `aiohttp`, pega a resposta traduzida e envia efemeramente (só o usuário que pediu vê) de volta ao chat.

### 3. Integração Inteligente com ChatGPT (OpenAI / Gemini)
- Crie uma Cog específica de Inteligência Artificial.
- **Modo Chat:** No canal chamado `#falar-com-o-bot`, se alguém mencionar o bot (`@Bot`) e enviar uma mensagem, o bot não precisa de comando. Ele escuta o evento `on_message`, entende a citação, extrai a dúvida e envia para a API do ChatGPT (ou usa Ollama, localmente).
- **Atenção:** Mande ao bot do Discord enviar um `async with channel.typing():` (simula o bot escrevendo) enquanto a resposta da API está sendo processada, pois a IA costuma demorar a responder.

### 4. Geração Visual (DALL-E)
- Comando `/desenhar [prompt]`.
- O usuário diz o que quer ver (ex: "um gato astronauta no espaço neon").
- O bot envia a requisição de geração de imagem. Enquanto a foto é gerada (15 a 30 segundos), responda ao discord com "🎨 `Pintando o quadro...`".
- Ao voltar o arquivo gerado (a URL), baixe ou crie um Embed passando a URL para apresentar ao usuário.

---

## Dicas de Implementação

1. **Senhas Criptografadas:** Como este projeto usa diversas chaves de APIs privadas (OpenWeather, OpenAI), aplique urgentemente a lógica do `.env` do Módulo 5.
2. **Excedendo os 3 Segundos:** Como a IA e o DALL-E demoram para processar e responder, não se esqueça de usar `await interaction.response.defer()` na primeiríssima linha do Slash Command, para dar tempo ao bot sem causar um erro de timeout.
3. **Limites de Gastos:** Se a API for paga, controle no banco de dados local quantas vezes cada pessoa usou o ChatGPT hoje para não estourar o seu cartão de crédito! (Ex: Max 5 respostas por usuário por dia).
