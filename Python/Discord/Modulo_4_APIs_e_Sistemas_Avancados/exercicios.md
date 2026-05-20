# Módulo 4: APIs Externas e Sistemas Avançados - Exercícios

Neste módulo, conectaremos o bot à internet usando requisições assíncronas (HTTP) e trabalharemos com arquivos de mídia.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Consumo simples de dados e manipulação de arquivos com `aiohttp`.

1. **Aiohttp GET (Fato sobre gatos):** Crie um comando `/catfact`. Use `aiohttp` para fazer uma requisição na API (https://catfact.ninja/fact) e retorne o fato traduzido no chat.
2. **Clima Simples:** Crie `/clima [cidade]`. Busque os dados em uma API pública (ex: OpenWeatherMap, exige key) e retorne a temperatura da cidade.
3. **Consumidor de Imagens API:** Crie `/cachorro`. Faça um request para a Dog API (https://dog.ceo/api/breeds/image/random) e envie a imagem no chat usando o Embed (via `set_image(url=...)`).
4. **Enviando Arquivos Locais:** Crie um comando `/regras_pdf` que simplesmente lê um arquivo PDF do seu computador/servidor (`discord.File`) e envia no chat.
5. **Lendo Arquivos (Uploads):** Crie um comando `/analisar`. O usuário deve anexar um arquivo `.txt` na mensagem original. O bot faz o download do anexo, lê o texto e responde quantas palavras ele tem.
6. **Piadas em Embeds:** Crie um comando `/piada` consumindo uma API de piadas (ex: JokeAPI). Coloque a configuração da piada no título do Embed e a 'punchline' num campo com *spoiler* (`||texto||`).
7. **Conversor de Moedas API:** Crie um comando `/cotacao [moeda_base] [moeda_alvo] [valor]`. Consuma uma API pública de cotação monetária e retorne o resultado da conversão.
8. **Gerador de Avatar em Texto:** Utilize a API de Avatares UI (ex: `https://ui-avatars.com/api/?name=Nome`). Crie `/avatar_texto [nome]` e faça o bot enviar a imagem gerada.
9. **GitHub Info:** Crie `/github [username]`. Busque o usuário na API do Github e retorne a foto do perfil, nome completo, biografia e quantos repositórios públicos ele tem.
10. **Lidar com Erros de API:** Pegue o comando de Piada ou Clima e envolva o request HTTP com `try...except`. Trate situações em que a API está fora do ar (ex: Timeout ou status `500`) enviando um erro amigável.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Autenticação em APIs, manipulação de imagens usando bibliotecas (ex: Pillow), webhooks.

11. **Manipulação de Imagem (Pillow):** Crie `/meme [texto]`. O bot baixa uma imagem base em branco, usa a biblioteca Python `Pillow` (PIL) para escrever o texto fornecido pelo usuário no meio da imagem, e a envia no chat.
12. **Música Básica (Join e Play):** Crie os comandos `/join` e `/play [URL/Busca]`. Use bibliotecas como `Wavelink` ou implemente o `discord.FFmpegPCMAudio` para tocar vídeos/áudios simples no canal de voz. *Nota: não faça download dos arquivos de forma desnecessária*.
13. **Música Básica (Fila):** Usando o exercício anterior, crie uma fila em memória para não tocar várias músicas ao mesmo tempo, tocando a próxima quando a anterior acabar.
14. **Geração de QR Code:** Crie `/qrcode [url]`. Usando a biblioteca python `qrcode` ou via API externa, gere a imagem do QR code da URL fornecida e envie no discord.
15. **Consumo de API GraphQL:** Algumas APIs como a da AniList usam GraphQL em vez de REST. Crie um comando `/anime [nome]` que faz uma requisição POST passando a query em GraphQL para a AniList e retorna as informações do anime.
16. **Postagem no Webhook:** Não use o bot para enviar a mensagem, use um Webhook do Discord. Crie um script onde o bot recebe o comando `/webhook_say [texto]` e dispara aquele texto em um webhook configurado via código.
17. **Criação de Gráficos:** Crie `/grafico [valores_separados_por_virgula]`. Usando `matplotlib`, gere um gráfico de barras simples, salve em buffer de memória (`io.BytesIO`) e envie o gráfico no Discord sem salvar um arquivo real no disco.
18. **Monitor de Twitch/YouTube (Polling):** Crie uma task (`tasks.loop(minutes=2)`) que faz uma requisição na API da Twitch (exigirá Client ID) para verificar se seu streamer favorito está online. Se sim, e apenas uma vez, envie no Discord.
19. **Tradutor com Googletrans/DeepL:** Integre uma API de tradução. Ao reagir a uma mensagem com uma bandeira do país (ex: 🇺🇸), faça o bot ler a mensagem, traduzir e enviar no chat privado do usuário.
20. **Reconhecimento de OCR (Texto na Imagem):** Crie `/ler_imagem`. O bot pega o anexo do usuário, envia para uma API de OCR Pública (como OCR.space) e retorna o texto contido na imagem.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Integração com IAs generativas, Painel Web embutido (FastAPI/Flask) no bot.

21. **ChatBot OpenAI / Gemini:** Integre seu bot com a API do ChatGPT ou Google Gemini. Crie um canal no seu servidor chamado `#falar-com-o-bot`. Qualquer mensagem enviada ali, o bot lerá o histórico recente, enviará à API de IA e responderá naturalmente.
22. **Geração de Imagens IA:** Crie um comando `/desenhe [prompt]`. Use a API da OpenAI (DALL-E) ou Stable Diffusion. Informe o usuário sobre a geração (estado de "loading" ou barra de progresso) enquanto faz a requisição demorada, e então entregue o resultado.
23. **API e Bot Simultâneos (Dashboard Web):** Usando `FastAPI` ou `Flask` com um laço assíncrono comum. Faça o bot do Discord ser executado junto com uma API Web na mesma porta. Crie uma rota web `http://localhost:8000/info` que retorne, em JSON, quantos servidores o bot está.
24. **Sistema de OAuth2 do Discord (Site):** Expanda o Dashboard Web para suportar login com Discord (`Discord OAuth2`). Identifique quem logou e só deixe ele acessar configurações no painel se ele for administrador no servidor em comum com o bot.
25. **Painel Controlando o Bot:** Através do site Web (Dashboard), crie um botão "Mandar aviso". Quando clicado, a rota API diz ao objeto do bot `bot.get_channel(X).send("Aviso Web")` para agir diretamente no Discord.
26. **Manipulação de Áudio (Gravação/Reconhecimento de Voz):** Crie uma funcionalidade que o bot entra no canal de voz, grava (listen) áudio curto de quem está falando e utiliza uma API de Speech-to-Text (como Whisper da OpenAI) para transcrever a frase no chat de texto. (Pode exigir usar branch experimentais de áudio da biblioteca).
27. **Integração com Mercado Livre / Stripe:** Crie um fluxo real de compra `/vip`. O bot gera um link de pagamento ou QR Code Pix via API de parceiros, aguarda o Webhook (via sua API em FastAPI criada no ex.23) avisar que a transação foi aprovada, e no mesmo segundo, dá o cargo VIP para o usuário no discord automaticamente.
28. **Rastreamento de Encomendas dos Correios:** Crie uma task onde usuários adicionam códigos de rastreio (`/rastrear [codigo]`). O bot rastreia na API e manda DM avisando apenas quando o status do pacote mudar.
29. **Edição Complexa de Vídeo (MoviePy):** Crie um comando `/grito`. O usuário manda um anexo de áudio e o bot usa `MoviePy` ou `FFmpeg` puro para juntar um meme de vídeo base mudo com o áudio gravado e envia o resultado renderizado.
30. **Agendamento Cron-Like Avancado:** Substitua o `tasks.loop` por bibliotecas de agendamento tipo `APScheduler`. Permita que o usuário agende um aviso usando linguagem natural. Ex: `/lembrete amanhã às 15:00 reunião`. (Dica: utilize `dateparser` para entender o tempo).
