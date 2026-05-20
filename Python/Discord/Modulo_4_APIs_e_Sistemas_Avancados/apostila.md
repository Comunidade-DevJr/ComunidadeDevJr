# Apostila Módulo 4: APIs Externas e Sistemas Avançados

Até agora, nosso bot tem sido como um "prisioneiro" isolado no servidor, acessando apenas os dados dos próprios usuários e do banco de dados local. Neste módulo, quebraremos essa parede. Ensinaremos seu bot a navegar pela internet, buscar informações ao vivo (clima, imagens, ChatGPT) e exibir isso no Discord.

---

## 1. Introdução a Requisições Assíncronas (`aiohttp`)

No Python puro, você costuma usar a biblioteca `requests` para baixar dados da internet.
**Atenção:** Em bots do Discord, NUNCA use a biblioteca `requests` comum. Ela é "síncrona" (bloqueante). Se a API demorar 5 segundos para responder o clima de uma cidade, seu bot inteiro (para todos os servidores) ficará travado em silêncio absoluto durante 5 segundos.

Para bots, usamos requisições assíncronas com o `aiohttp`.

### 1.1 Buscando um Fato Aleatório (Requisição GET simples)

Vamos acessar uma API pública (que não exige senha) para puxar um dado: a URL `https://catfact.ninja/fact`. Ela nos devolve um JSON: `{"fact": "Gatos dormem muito", "length": 18}`.

```python
import discord
from discord.ext import commands
import aiohttp # pip install aiohttp

@app_commands.command(name="fato", description="Descubra um fato aleatório sobre gatos")
async def buscar_fato(interaction: discord.Interaction):
    # Como a requisição de internet demora, pedimos para o bot "pensar"
    await interaction.response.defer()

    url = "https://catfact.ninja/fact"

    # Criando a sessão HTTP asíncrona
    async with aiohttp.ClientSession() as session:
        # Fazendo o GET na URL
        async with session.get(url) as response:
            # Conferindo se o servidor devolveu erro ou sucesso (HTTP 200 = OK)
            if response.status == 200:
                # Transforma a resposta (texto) num Dicionário Python
                data = await response.json()
                
                # Acessa a chave "fact" do JSON da API
                fato = data.get("fact") 
                
                await interaction.followup.send(f"🐱 Você sabia? {fato}")
            else:
                await interaction.followup.send("Erro na API, não consegui buscar o fato.")
```

### 1.2 APIs com Chave de Autenticação (Headers)

Muitas APIs (como OpenAI, Clima, Spotify) cobram ou protegem seus dados. Você precisa passar uma `API_KEY` nos cabeçalhos (`headers`).

```python
# Exemplo genérico consumindo OpenAI
headers = {
    "Authorization": "Bearer SUA_CHAVE_AQUI",
    "Content-Type": "application/json"
}

payload = {
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Me conte uma piada nerd"}]
}

async with session.post("https://api.openai.com/v1/chat/completions", headers=headers, json=payload) as resp:
    dados = await resp.json()
    resposta_bot = dados['choices'][0]['message']['content']
```

---

## 2. Manipulando Imagens e Arquivos de Mídia

Bots não vivem só de texto. E se quisermos gerar um "meme" ou mandar uma imagem com os status do personagem RPG?

### 2.1 Enviando Imagens Físicas
Se você tem uma imagem `foto.jpg` na sua máquina:

```python
@app_commands.command(name="enviar_foto")
async def envia_foto(interaction: discord.Interaction):
    # Transforma o arquivo em um objeto que o Discord entende
    arquivo = discord.File("caminho/para/sua/foto.jpg", filename="imagem_legal.jpg")
    
    # Você pode mandar direto ou atrelado a um Embed
    embed = discord.Embed(title="Olha só essa imagem!")
    embed.set_image(url="attachment://imagem_legal.jpg") # Pega do anexo
    
    await interaction.response.send_message(embed=embed, file=arquivo)
```

### 2.2 Lendo Anexos do Usuário (Arquivos recebidos)

O que acontece se o usuário mandar uma imagem e o bot precisar ler?

```python
@app_commands.command(name="ver_anexo")
async def ver_anexo(interaction: discord.Interaction, arquivo: discord.Attachment):
    # O arquivo é do tipo Attachment.
    if arquivo.filename.endswith(('.png', '.jpg', '.jpeg')):
        await interaction.response.send_message(f"Obrigado pela imagem linda! Tem tamanho de {arquivo.size} bytes.")
        # Você pode baixá-lo (salvar no disco do seu PC/servidor):
        # await arquivo.save(f"./uploads/{arquivo.filename}")
    else:
        await interaction.response.send_message("Isso não parece ser uma imagem!")
```

### 2.3 Editando Imagens "Em Memória" com Pillow

Baixar arquivos pro disco o tempo todo vai lotar seu servidor. Usamos a biblioteca Python `Pillow` (PIL) e a biblioteca nativa `io` para fazer a edição em "memória ram" e descartar imediatamente.

```python
# pip install Pillow
from PIL import Image, ImageDraw, ImageFont
import io

@app_commands.command(name="meme")
async def fazer_meme(interaction: discord.Interaction, texto: str):
    await interaction.response.defer()
    
    # 1. Abre uma imagem base (O fundo do meme) existente no seu PC
    img = Image.open("base_meme.png")
    draw = ImageDraw.Draw(img)
    
    # 2. Prepara a fonte (você deve baixar e ter um arquivo .ttf na pasta)
    font = ImageFont.truetype("arial.ttf", 40)
    
    # 3. Escreve no meio da foto
    draw.text((100, 100), texto, fill="white", font=font)
    
    # 4. Magia: Salva na memória RAM (BytesIO) em vez do HD!
    buffer = io.BytesIO()
    img.save(buffer, format="PNG")
    buffer.seek(0) # Volta o "ponteiro" da memória pro início para o discord ler
    
    arquivo_discord = discord.File(fp=buffer, filename="meme_pronto.png")
    
    await interaction.followup.send(file=arquivo_discord)
```

---

## 3. Webhooks: O Atalho Silencioso

Webhooks são URLs secretas de canais do Discord. Elas permitem que você envie mensagens naquele canal sem que o bot esteja no servidor, ou sem precisar fazer login complexo com Tokens. É super útil se você tem um site e quer que ele dispare avisos no servidor.

```python
# Enviando mensagem via webhook com aiohttp
webhook_url = "https://discord.com/api/webhooks/SEU_ID/SEU_TOKEN_DO_WEBHOOK"

async with aiohttp.ClientSession() as session:
    # A estrutura visual é a mesma de um bot enviando mensagem
    payload = {
        "content": "Aviso Urgente do Sistema da Web!",
        "username": "Alarme do Site"
    }
    await session.post(webhook_url, json=payload)
```

## Resumo do Módulo
1. **aiohttp** é rei. Esqueça requisições síncronas bloqueantes.
2. Ler a documentação da API alvo é fundamental (ela vai dizer se precisa de chave, qual rota usar).
3. `discord.File` serve para subir arquivos. Lembre de usar "attachment://nome" quando for plugar em Embeds.
4. Operações intensas (download, IAs) requerem que você responda com o `await interaction.response.defer()` antes.

Agora você tem poder infinito para acessar IAs, converter áudio e gerar imagens nos exercícios do Módulo 4!
