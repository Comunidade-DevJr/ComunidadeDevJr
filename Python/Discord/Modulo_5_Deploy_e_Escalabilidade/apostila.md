# Apostila Módulo 5: Deploy, Escalabilidade e Boas Práticas

Seu bot está pronto. Ele tem banco de dados, menus, imagens. Mas e agora? Vai deixar o terminal do seu Windows aberto pra sempre? Claro que não. É hora de fazer o **Deploy** (colocar em produção), na nuvem (VPS), com segurança e estabilidade.

---

## 1. Segurança em Primeiro Lugar (`.env` e Logs)

**NUNCA** suba seu `TOKEN` para o GitHub ou deixe exposto no código. Se hackers roubarem seu Token, eles podem enviar spam ou apagar seu servidor através do seu próprio bot.

### 1.1 Usando Python DotEnv

Instale o módulo: `pip install python-dotenv`

Crie um arquivo literalmente chamado `.env` (sem nome antes do ponto) na mesma pasta do seu `main.py` e adicione o Token:
```env
# Arquivo .env
BOT_TOKEN=OTA1MjM1.... (Seu token aqui)
API_CLIMA_KEY=12345abcd
```

No `main.py`, carregamos essas variáveis como se fossem locais do sistema:
```python
import os
from dotenv import load_dotenv

# Carrega o arquivo .env
load_dotenv()

# Pega o token
TOKEN = os.getenv("BOT_TOKEN")

bot.run(TOKEN)
```

### 1.2 Módulo de Logging Oficial

Em produção, se der erro às 3 da manhã, você não estará olhando a tela. Precisamos salvar isso num arquivo de log.

Esqueça o `print()`. Use a biblioteca nativa `logging`:

```python
import logging
from logging.handlers import RotatingFileHandler

# Configurando o logger do discord.py
logger = logging.getLogger('discord')
logger.setLevel(logging.INFO)

# Configura para escrever num arquivo discord.log. Máx 5MB, guardando até 3 backups
handler = RotatingFileHandler(filename='discord.log', encoding='utf-8', maxBytes=5 * 1024 * 1024, backupCount=3)
dt_fmt = '%Y-%m-%d %H:%M:%S'
formatter = logging.Formatter('[{asctime}] [{levelname:<8}] {name}: {message}', dt_fmt, style='{')
handler.setFormatter(formatter)
logger.addHandler(handler)
```

---

## 2. Conteinerização: O Jeito Moderno (Docker)

Mandar um `.zip` do seu bot pra uma máquina gringa e ficar dando `pip install` rezando pra não dar conflito de versão do Python é sofrível. O **Docker** embala seu bot, suas dependências e o próprio sistema operacional linux numa caixinha portátil.

### 2.1 Criando o `Dockerfile`

Crie um arquivo sem extensão chamado `Dockerfile`:
```dockerfile
# Puxa a imagem oficial leve do Python
FROM python:3.10-slim

# Cria uma pasta no container
WORKDIR /app

# Copia as dependências primeiro (otimização de cache)
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copia o resto do código
COPY . .

# Comando final ao ligar o container
CMD ["python", "main.py"]
```

### 2.2 Subindo o Bot
No terminal:
1. Construa a imagem: `docker build -t meu_bot_img .`
2. Rode o container: `docker run -d --name meu_bot_container meu_bot_img`

Pronto, seu bot está rodando e isolado do resto do sistema operacional!

---

## 3. Sharding (Para bots gigantes)

Quando seu bot atingir 2.000 servidores, o Discord o desligará imediatamente, a menos que você faça o *Sharding*.
Sharding significa dividir a conexão do seu bot em várias partes (Shards). O Shard 0 cuida dos servidores X a Y. O Shard 1 cuida de W a Z. Tudo sob o mesmo código.

A biblioteca já faz o trabalho sujo por você, basta alterar o `commands.Bot`:

```python
# Em vez de commands.Bot, você usa AutoShardedBot
bot = commands.AutoShardedBot(command_prefix='!', intents=intents)

# O bot abrirá automaticamente a quantidade necessária de Shards recomendada pelo Discord.

@bot.event
async def on_shard_ready(shard_id):
    print(f"Shard {shard_id} conectou e está pronto!")
```

### Problemas do Sharding e Escalabilidade

1. **Memória Compartilhada:** Se você usa variáveis Python normais para guardar dados (`cache_cargos = {}`), o Shard 0 não terá acesso aos dados salvos pelo Shard 1, porque eles rodam em "fios" separados. Você será **obrigado** a usar um banco de memória centralizado externo, como o **Redis**, para agir de ponte.
2. **Rate Limits:** O Discord impõe limites globais em quantas requisições HTTP você pode fazer por segundo. Se um Shard fizer muitas requisições (ex: renomeando canais), ele pode causar Rate Limit em **todos** os Shards simultaneamente.

## Resumo e O Mestre do Discord

Chegamos ao fim da parte técnica. Um verdadeiro Mestre de Bots de Discord não é aquele que sabe de cor todos os métodos da biblioteca, e sim aquele que sabe:

1. **Ler a documentação:** (A [docs do discord.py](https://discordpy.readthedocs.io/en/stable/) será sua bíblia).
2. **Escrever código resiliente:** Usar try...except onde deve, criar Error Handlers globais e logs.
3. **Pensar no usuário:** Se vai demorar, envie `defer()`. Use botões e seleções para evitar que o usuário digite texto livre que precise de validação chata.
4. **Isolar Desenvolvimento e Produção:** Ter o bot oficial (Produção) que roda na VPS, e o bot beta (Token diferente) rodando no seu PC para testar coisas novas sem quebrar a diversão da galera.

Avance para a pasta de **Exercícios do Módulo 5** para simular como você montaria essas caixas e prepararia o bot para um milhão de usuários. A comunidade precisa de bons desenvolvedores, e agora, você é um deles!
