# Apostila Módulo 3: Interatividade (UI) e Banco de Dados

Neste módulo, saímos da era onde o bot apenas conversa usando texto e entramos na era das interfaces. O Discord permite que criemos Botões, Menus Suspensos (Select Menus) e Formulários em Pop-up (Modals). Depois disso, conectaremos o bot a um banco de dados para salvar pontuações, níveis e itens.

---

## 1. Views e Componentes de UI

Tudo no Discord que é interativo (exceto comandos nativos) fica agrupado dentro de algo chamado **`discord.ui.View`**. Uma View é literalmente um contêiner (como uma div no HTML) que guarda os componentes.

### 1.1 Criando seu Primeiro Botão

Para criar componentes interativos, nós usamos herança e classes.

```python
import discord
from discord.ext import commands

# 1. Definimos uma View que herda de discord.ui.View
class BotaoSimples(discord.ui.View):
    def __init__(self):
        super().__init__() # Importante inicializar a classe pai

    # 2. O decorador button cria o componente na view
    @discord.ui.button(label="Clique-me!", style=discord.ButtonStyle.green, emoji="✅")
    async def meu_botao_callback(self, interaction: discord.Interaction, button: discord.ui.Button):
        # O que acontece ao clicar no botão vem aqui
        await interaction.response.send_message("Você clicou no botão verde!", ephemeral=True)

# 3. Enviando a View em um comando
@app_commands.command(name="botao", description="Envia um botão")
async def enviar_botao(interaction: discord.Interaction):
    view = BotaoSimples()
    await interaction.response.send_message("Olha o botão abaixo:", view=view)
```

**Dica de Timeout:** Por padrão, as views expiram após 180 segundos. Se o usuário clicar depois disso, nada acontece. Para contornar, você pode inicializar a view com `super().__init__(timeout=None)`.

### 1.2 Menus Suspensos (Select Menus)

Menus são úteis para escolher cargos, itens de uma loja, etc.

```python
class MenuCores(discord.ui.View):
    # Select menus possuem min_values e max_values (quantas opções a pessoa pode escolher)
    @discord.ui.select(
        placeholder="Escolha sua cor favorita...",
        min_values=1,
        max_values=1,
        options=[
            discord.SelectOption(label="Vermelho", description="A cor da maçã"),
            discord.SelectOption(label="Azul", description="A cor do céu"),
            discord.SelectOption(label="Verde", description="A cor da grama")
        ]
    )
    async def select_callback(self, interaction: discord.Interaction, select: discord.ui.Select):
        # A escolha do usuário está em select.values[0]
        cor = select.values[0]
        await interaction.response.send_message(f"Você escolheu: {cor}!", ephemeral=True)
```

### 1.3 Formulários em Tela (Modals)

Os Modals são janelas de formulário que pulam na tela do usuário. Diferente das Views, **eles devem herdar de `discord.ui.Modal`** e não podem ser atrelados a uma mensagem pré-existente (precisam ser "respondidos" imediatamente a uma Interaction, como de um clique de botão ou slash command).

```python
class FormularioContato(discord.ui.Modal, title='Fale com a Staff'):
    # Campo curto
    nome = discord.ui.TextInput(
        label='Seu Nome',
        placeholder='Escreva seu nome aqui...',
    )

    # Campo longo (textarea)
    sugestao = discord.ui.TextInput(
        label='Sua Sugestão',
        style=discord.TextStyle.paragraph,
        placeholder='Escreva sua sugestão com detalhes...',
        required=True
    )

    async def on_submit(self, interaction: discord.Interaction):
        # O que fazer quando ele envia o formulário
        await interaction.response.send_message(
            f"Obrigado {self.nome.value}, recebemos sua sugestão: '{self.sugestao.value}'", 
            ephemeral=True
        )

# Para chamar o Modal num comando:
@app_commands.command(name="sugerir")
async def comando_sugerir(interaction: discord.Interaction):
    await interaction.response.send_modal(FormularioContato())
```

---

## 2. Banco de Dados (SQLite e Persistência)

Se você guardar o saldo/dinheiro de alguém numa variável Python (ex: um dicionário `saldos["Ze"] = 100`), quando você reiniciar seu bot, tudo será apagado. Precisamos de um Banco de Dados.

O Python vem nativamente com o `sqlite3`. Ele cria um arquivo `.db` local, sendo maravilhoso para iniciantes e bots de médio porte.

### 2.1 Criando a Conexão e Tabela

Geralmente criamos a tabela assim que o bot liga:

```python
import sqlite3

# Ao conectar, se o arquivo não existir, ele é criado
db = sqlite3.connect("meu_bot.db")
cursor = db.cursor()

# Cria a tabela de usuários com ID e Pontos
cursor.execute('''
    CREATE TABLE IF NOT EXISTS usuarios (
        user_id INTEGER PRIMARY KEY,
        pontos INTEGER DEFAULT 0
    )
''')
db.commit() # Sempre dê commit após INSERT, UPDATE ou CREATE!
```

### 2.2 Inserindo e Lendo Dados (O CRUD Básico)

Aqui está um exemplo de um comando de **economia** misturando Slash Commands com o Banco.

```python
@app_commands.command(name="registrar", description="Inicie sua conta bancária")
async def registrar(self, interaction: discord.Interaction):
    user_id = interaction.user.id
    
    # 1. READ: Verifica se o usuário já existe
    cursor.execute("SELECT * FROM usuarios WHERE user_id = ?", (user_id,))
    if cursor.fetchone():
        await interaction.response.send_message("Você já tem uma conta!", ephemeral=True)
        return
        
    # 2. CREATE: Adiciona o usuário com saldo inicial de 500
    cursor.execute("INSERT INTO usuarios (user_id, pontos) VALUES (?, ?)", (user_id, 500))
    db.commit()
    
    await interaction.response.send_message("Conta criada com 500 pontos iniciais!")


@app_commands.command(name="trabalhar", description="Ganhe pontos")
async def trabalhar(self, interaction: discord.Interaction):
    user_id = interaction.user.id
    ganho = 50
    
    # 3. UPDATE: Pega os pontos atuais e soma
    cursor.execute("SELECT pontos FROM usuarios WHERE user_id = ?", (user_id,))
    resultado = cursor.fetchone()
    
    if resultado is None:
        await interaction.response.send_message("Você precisa usar /registrar primeiro.", ephemeral=True)
        return
        
    pontos_atuais = resultado[0]
    novos_pontos = pontos_atuais + ganho
    
    cursor.execute("UPDATE usuarios SET pontos = ? WHERE user_id = ?", (novos_pontos, user_id))
    db.commit()
    
    await interaction.response.send_message(f"Você trabalhou e ganhou {ganho} pts! Novo Saldo: {novos_pontos}")
```

### 2.3 Evoluções do Banco (ORMs e Async)

Quando o bot crescer, o SQLite pode bloquear (travar) quando múltiplos comandos acessarem o disco simultaneamente. Nesses casos, estude:
1. **aiosqlite**: Biblioteca assíncrona (usa `await db.execute()`) que evita o congelamento do bot durante a escrita no SQLite.
2. **PostgreSQL + SQLAlchemy ou asyncpg**: Bancos robustos profissionais. O ORM (Object Relational Mapping) transforma SQL pesado em código Python limpo (ex: `User.update(saldo=10)`).

---

## 3. Tarefas de Segundo Plano (Tasks)

O bot não vive só de quem manda mensagem. Ele tem pulso. Para executar coisas repetidamente (ex: trocar o status de "Jogando X" para "Jogando Y" a cada 5 minutos), usamos `tasks.loop`.

```python
from discord.ext import tasks

class BackgroundTasks(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        self.minha_task_loop.start() # Inicia o loop quando a Cog carregar

    # Executa a cada 5 minutos
    @tasks.loop(minutes=5)
    async def minha_task_loop(self):
        print("Rodou a task de segundo plano!")
        # Ex: Mudar o status do bot
        await self.bot.change_presence(activity=discord.Game(name="Ajudando pessoas"))

    # Espera o bot estar pronto antes da primeira execução da task
    @minha_task_loop.before_loop
    async def before_minha_task(self):
        await self.bot.wait_until_ready()
```

## Resumo do Módulo
Neste módulo unimos as pontas de um bot profissional:
1. Interface moderna usando Botões e Selects (`discord.ui.View`).
2. Captação de dados grandes através de formulários Modal.
3. Salvamos os dados de forma persistente criando um banco SQL.
4. Adicionamos "vida" ao bot com tarefas em Background (`tasks.loop`).

Vá agora aos **Exercícios do Módulo 3** para aplicar a lógica de Economia conectando os Modals com a inserção de Banco de Dados. Esse é o coração da maioria dos bots de RPG ou Comunidade hoje em dia.
