# Apostila Módulo 1: Fundamentos de Bots no Discord

Bem-vindo ao primeiro passo da sua jornada para se tornar um mestre em desenvolvimento de Bots para Discord! Nesta apostila, abordaremos desde o zero absoluto: como a plataforma Discord enxerga um bot, como configurar o ambiente, até a codificação dos seus primeiros comandos.

---

## 1. O Portal do Desenvolvedor (Developer Portal)

Antes de escrever qualquer linha de código, você precisa registrar o seu bot no Discord.

1. Acesse o [Discord Developer Portal](https://discord.com/developers/applications).
2. Clique em **"New Application"**, dê um nome criativo (esse será o nome do Bot por padrão) e aceite os termos.
3. No menu lateral, acesse **"Bot"** e clique em **"Reset Token"**.
   - **O que é o Token?** É a "senha" do seu bot. Qualquer pessoa com esse token pode controlar seu bot, ler mensagens e até deletar canais do seu servidor. **NUNCA** compartilhe seu token, nem o coloque em repositórios públicos como o GitHub.

### 1.1 Configurando Intents (Intenções)
Na mesma aba "Bot", role um pouco para baixo até **"Privileged Gateway Intents"**.
O Discord protege a privacidade dos usuários. Se o seu bot precisa ler o que as pessoas digitam ou saber quando alguém entra no servidor, você deve ativar:
- **Presence Intent:** Para saber status (online, ocupado) dos membros.
- **Server Members Intent:** Para o evento `on_member_join` funcionar (saber quando alguém entra/sai) e para iterar sobre a lista de membros do servidor.
- **Message Content Intent:** **MUITO IMPORTANTE!** Se não ativar isso, o seu bot verá o conteúdo das mensagens das pessoas como vazio (`""`). Ative para que comandos baseados em texto/prefixo funcionem.

### 1.2 Convidando o Bot para o Servidor
1. Acesse a aba **"OAuth2" -> "URL Generator"**.
2. Em *Scopes*, marque **`bot`**. (Se quiser usar Slash Commands no futuro, marque também `applications.commands`).
3. Em *Bot Permissions*, escolha as permissões que ele precisa (para estudos, marcar **Administrator** facilita, mas em produção, dê apenas as permissões necessárias).
4. Copie a URL gerada no final da página, cole no navegador e adicione o bot ao seu servidor de testes!

---

## 2. Preparando o Ambiente Python

### 2.1 Ambiente Virtual (Virtualenv)
Boas práticas dizem que não devemos instalar pacotes Python de forma global no computador para não misturar projetos.

Abra o terminal na pasta do seu projeto e digite:
```bash
# Cria o ambiente virtual chamado "venv"
python -m venv venv

# Ativando no Windows:
venv\Scripts\activate

# Ativando no Linux/Mac:
source venv/bin/activate
```
Você saberá que funcionou se o terminal mostrar `(venv)` no começo da linha.

### 2.2 Instalando a Biblioteca
Usaremos o `discord.py` oficial:
```bash
pip install discord.py
```

---

## 3. O "Hello World" dos Bots (Primeiro Código)

Crie um arquivo chamado `main.py` e escreva:

```python
import discord
from discord.ext import commands

# 1. Configurando os Intents (aqueles que ativamos no site)
intents = discord.Intents.default()
intents.message_content = True # Permite ler as mensagens

# 2. Criando o objeto do bot
# command_prefix define o que vem antes do comando (ex: !ping, ?ping)
bot = commands.Bot(command_prefix='!', intents=intents)

# 3. O Evento on_ready (Quando o bot terminar de ligar)
@bot.event
async def on_ready():
    print(f'Logado com sucesso como {bot.user.name}')
    print(f'ID do Bot: {bot.user.id}')
    print('------')

# 4. Rodando o bot
TOKEN = "COLE_SEU_TOKEN_AQUI_ENTRE_AS_ASPAS" # Lembre-se: não compartilhe isso
bot.run(TOKEN)
```

Execute o arquivo rodando `python main.py` no terminal. Se aparecer "Logado com sucesso", seu bot está vivo!

---

## 4. O Sistema de Eventos (`@bot.event`)

O `discord.py` é uma biblioteca *Assíncrona* (Event-Driven). Ou seja, o código fica em silêncio esperando coisas acontecerem no Discord (alguém mandar mensagem, alguém entrar, um canal ser criado). Quando o evento acontece, ele dispara uma função.

Por isso usamos `async def`. O `async` permite que o bot atenda centenas de comandos ao mesmo tempo sem travar.

### Exemplo de Evento: Lendo mensagens
```python
@bot.event
async def on_message(message):
    # Evita que o bot responda a ele mesmo num loop infinito
    if message.author == bot.user:
        return

    # Se a pessoa digitar "bom dia"
    if message.content.lower() == "bom dia":
        await message.channel.send(f"Bom dia, {message.author.name}!")
    
    # IMPORTANTE: Se você criar o evento on_message, ele bloqueia os comandos (!).
    # Você PRECISA adicionar a linha abaixo no final do evento.
    await bot.process_commands(message)
```

---

## 5. Criando Comandos (`@bot.command()`)

Ao invés de verificar if/else dentro do `on_message` (o que deixaria o código gigante e confuso), a biblioteca tem um sistema de comandos usando decoradores.

```python
@bot.command()
async def ping(ctx):
    # O "ctx" (Contexto) tem TODAS as informações de quem mandou, onde mandou, etc.
    # O bot responderá no mesmo canal que a pessoa mandou o comando.
    await ctx.send("Pong!")

# Comando com argumentos (parâmetros)
@bot.command()
async def somar(ctx, num1: int, num2: int):
    resultado = num1 + num2
    await ctx.send(f"A soma de {num1} e {num2} é **{resultado}**.")
```

**O que é o `ctx`?**
- `ctx.author`: O usuário que enviou o comando (Objeto Member/User).
- `ctx.channel`: O canal onde foi enviado.
- `ctx.guild`: O servidor onde foi enviado.
- `ctx.message`: A mensagem exata do comando enviado.

### Passando múltiplas palavras para um argumento
Se você criar `async def diga(ctx, texto: str):` e o usuário digitar `!diga Olá mundo`, a variável `texto` só vai pegar o "Olá", porque o espaço separa os argumentos.
Para pegar tudo após o comando, usamos `*`:

```python
@bot.command()
async def diga(ctx, *, texto: str):
    await ctx.send(texto)
```

---

## 6. Deixando Bonito: Trabalhando com Embeds

Mensagens de texto puras são chatas. O Discord permite o envio de **Embeds**, aquelas mensagens estruturadas com borda colorida, título, rodapé, etc.

```python
import datetime

@bot.command()
async def info(ctx):
    # 1. Cria a base do Embed
    meu_embed = discord.Embed(
        title="Informações do Servidor",
        description="Este é um embed de exemplo lindão!",
        color=discord.Color.blue(), # Pode usar hexadecimal: 0x00FF00
        timestamp=datetime.datetime.now() # Adiciona a hora no rodapé
    )
    
    # 2. Adiciona campos extras (Fields)
    meu_embed.add_field(name="Dono do Servidor", value=ctx.guild.owner.mention, inline=False)
    meu_embed.add_field(name="Total de Membros", value=ctx.guild.member_count, inline=True)
    meu_embed.add_field(name="Seu Nome", value=ctx.author.name, inline=True)
    
    # 3. Adiciona Thumbnail (imagem no canto superior direito)
    meu_embed.set_thumbnail(url=ctx.guild.icon.url)
    
    # 4. Adiciona Rodapé
    meu_embed.set_footer(text=f"Solicitado por {ctx.author.name}", icon_url=ctx.author.avatar.url)
    
    # 5. Envia o Embed! (Atenção ao parâmetro embed=)
    await ctx.send(embed=meu_embed)
```

---

## Resumo e Próximos Passos
Neste módulo você aprendeu:
1. Como criar a conta do bot e adicioná-lo.
2. Ativar Intents essenciais.
3. Ligar o bot através do `bot.run()`.
4. Diferença entre Eventos (`@bot.event`) e Comandos (`@bot.command()`).
5. A importância do `ctx` e a magia do `await` (funções assíncronas).
6. Criação de Mensagens Embed.

Agora, dirija-se ao arquivo de **Exercícios do Módulo 1** e tente resolver o máximo que conseguir sem olhar as respostas! Prática é o segredo. Quando estiver confortável, avance para o Módulo 2 para aprendermos sobre *Slash Commands* e *Cogs*.
