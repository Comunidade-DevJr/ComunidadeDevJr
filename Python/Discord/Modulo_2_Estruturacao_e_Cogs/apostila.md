# Apostila Módulo 2: Estruturação (POO e Cogs) e Slash Commands

À medida que o seu bot cresce, deixar todos os comandos dentro do arquivo `main.py` vai se tornar um pesadelo absoluto. O arquivo terá milhares de linhas, ficará impossível achar onde está um erro e o seu projeto parecerá muito amador.

A solução oficial para isso chama-se **Cogs** (Engrenagens). Elas permitem dividir seu bot em múltiplos arquivos. Além disso, aprenderemos a migrar do sistema antigo de prefixos (`!`) para os modernos comandos de barra do Discord, os **Slash Commands** (`/`).

---

## 1. Introdução Orientação a Objetos (POO) no Discord

O `discord.py` é massivamente baseado em Programação Orientada a Objetos. No Módulo 1 fizemos tudo de forma procedural. Ao usar Cogs, transformaremos nossos comandos em métodos de uma Classe.

### 1.1 Criando sua Primeira Cog

Na pasta raiz do seu projeto, crie uma pasta chamada `cogs`.
Dentro dela, crie um arquivo chamado `geral.py`.

```python
# cogs/geral.py
import discord
from discord.ext import commands

# 1. Uma Cog é uma Classe Python que herda de commands.Cog
class Geral(commands.Cog):
    def __init__(self, bot):
        # Todo objeto de Cog guarda a referência do bot principal
        self.bot = bot 

    # 2. Em vez de @bot.command(), usamos @commands.command()
    @commands.command()
    async def ping_cog(self, ctx): # Não se esqueça do 'self' como primeiro argumento em Classes!
        await ctx.send("Pong! Isso veio de uma Cog!")

    # 3. Em vez de @bot.event, usamos @commands.Cog.listener()
    @commands.Cog.listener()
    async def on_member_join(self, member):
        print(f"{member.name} entrou no servidor!")

# 4. Função obrigatória setup (O Bot usa essa função para carregar a classe)
async def setup(bot):
    await bot.add_cog(Geral(bot))
```

### 1.2 Carregando as Cogs no `main.py`

De volta ao seu `main.py`, precisamos mandar o bot carregar os arquivos dessa pasta.

```python
# main.py
import discord
from discord.ext import commands
import os

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix='!', intents=intents)

# Como o carregamento de cogs é assíncrono (await), fazemos isso no setup_hook
@bot.event
async def setup_hook():
    # Procura todos os arquivos na pasta cogs/
    for filename in os.listdir('./cogs'):
        if filename.endswith('.py'):
            # bot.load_extension carrega passando como modelo "pasta.arquivo" (sem o .py)
            await bot.load_extension(f'cogs.{filename[:-3]}')
            print(f"Cog {filename} carregada!")

@bot.event
async def on_ready():
    print(f'Logado como {bot.user.name}')

bot.run("SEU_TOKEN")
```

---

## 2. A Evolução: Slash Commands (App Commands)

O Discord hoje encoraja o uso de comandos de barra (Slash Commands). As vantagens são enormes:
- Interface nativa para os usuários preencherem argumentos (sem risco de esquecer algo).
- Auto-complete.
- Visibilidade garantida das opções.
- Validação automática de tipos (Se você pedir um número, o usuário não consegue digitar texto).

A biblioteca lida com isso através do módulo `app_commands`.

### 2.1 Criando um Slash Command em uma Cog

No `discord.py`, a árvore de comandos chama-se `CommandTree`. Ela precisa ser "Sincronizada" (sync) com a API do Discord para os comandos aparecerem para as pessoas.

Vamos criar um comando `/somar` numa Cog:

```python
# cogs/matematica.py
import discord
from discord.ext import commands
from discord import app_commands # Import necessário para Slash Commands

class Matematica(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    # 1. Decorador para Slash Command: app_commands.command()
    @app_commands.command(name="somar", description="Soma dois números mágicos")
    async def somar_slash(self, interaction: discord.Interaction, num1: int, num2: int):
        # 2. Não existe 'ctx' em Slash Commands. O parâmetro principal é o 'interaction'
        soma = num1 + num2
        
        # 3. Para responder, usamos interaction.response.send_message
        await interaction.response.send_message(f"A soma é **{soma}**!")
        
        # DICA: Se usar ephemeral=True, apenas quem enviou o comando verá a resposta!
        # await interaction.response.send_message("Secreto", ephemeral=True)

async def setup(bot):
    await bot.add_cog(Matematica(bot))
```

### 2.2 Diferenças Críticas: Interaction vs Ctx

No sistema antigo: `await ctx.send()`
No sistema novo: `await interaction.response.send_message()`

Se um processo for demorar mais de 3 segundos para responder (ex: buscar numa API), o comando do Discord dirá "A interação falhou". Para evitar isso, você deve fazer o bot "pensar":
```python
# Manda um estado de "O Bot está pensando..." para dar mais de 3 segundos
await interaction.response.defer()

# ... seu código demorado aqui ... (ex: time.sleep(5) simulado)

# Quando terminar, em vez de response.send_message (que só pode ser usado 1 vez), você usa followup
await interaction.followup.send("Processo longo concluído!")
```

### 2.3 Sincronizando a Árvore (O Grande Segredo)
Diferente dos comandos de prefixo, Slash Commands precisam ser registrados no Discord. Adicione isso ao seu `main.py` no `setup_hook`:

```python
@bot.event
async def setup_hook():
    for filename in os.listdir('./cogs'):
        if filename.endswith('.py'):
            await bot.load_extension(f'cogs.{filename[:-3]}')
    
    # Sincroniza os slash commands com o Discord
    # ATENÇÃO: Sync global pode demorar até 1 hora para o Discord atualizar. 
    # Para testes rápidos na hora de codar, você pode sincronizar para um servidor específico.
    synced = await bot.tree.sync()
    print(f"Sincronizados {len(synced)} comandos slash.")
```

---

## 3. Tratamento de Erros e Permissões

Seus comandos não viverão no mundo ideal. As pessoas vão usar sem permissão, vão botar letras onde deveria ir número, etc.

### 3.1 Permissões em Slash Commands
Para proibir que membros normais usem comandos administrativos:

```python
@app_commands.command(name="banir_fake", description="Bane um fake")
# Apenas membros que possuam a permissão de banir membros verão este comando
@app_commands.default_permissions(ban_members=True)
async def banir(self, interaction: discord.Interaction, membro: discord.Member):
    await interaction.response.send_message(f"{membro.name} foi expulso espiritualmente.")
```

### 3.2 O Error Handler Global
Podemos interceptar os erros para que o terminal não fique vermelho à toa, e o usuário receba um aviso bonitinho:

```python
# Isso vai no main.py (para comandos app_commands / Slash)
@bot.tree.error
async def on_app_command_error(interaction: discord.Interaction, error: app_commands.AppCommandError):
    if isinstance(error, app_commands.MissingPermissions):
        await interaction.response.send_message("Você não tem poder para fazer isso!", ephemeral=True)
    elif isinstance(error, app_commands.CommandOnCooldown):
        await interaction.response.send_message(f"Espera aí, apressado! Faltam {error.retry_after:.2f}s.", ephemeral=True)
    else:
        # Erro genérico
        await interaction.response.send_message("Putz, deu algum erro no sistema.", ephemeral=True)
        print(f"Erro no comando: {error}")
```

### 3.3 Colocando Cooldowns (Limites)
Para impedir spam (ex: usar um comando `/work` para ganhar moedas muitas vezes):

```python
from discord.app_commands import checks

@app_commands.command(name="trabalhar", description="Ganha um trocado")
# 1 uso a cada 60 segundos por usuário
@checks.cooldown(1, 60.0, key=lambda i: i.user.id)
async def trabalhar(self, interaction: discord.Interaction):
    await interaction.response.send_message("Você trabalhou muito e ganhou $100!")
```

---

## Resumo do Módulo
1. Cogs são vitais para organizar o código em arquivos separados por contexto (Ex: `economia.py`, `moderação.py`, `musica.py`).
2. Mudar de `@bot.command` para `app_commands.command` torna seu bot moderno (Slash Commands).
3. O contexto mudou: saímos de `ctx` e entramos na era poderosa do `interaction`.
4. Slash commands precisam do `bot.tree.sync()`.
5. Error Handlers e Permissões garantem que o bot não quebre e protegem os recursos do servidor.

Prepare-se para botar a mão na massa na seção de exercícios deste módulo! A transição para Cogs pode parecer burocrática no começo, mas vai salvar a sua vida e sanidade mais para frente.
