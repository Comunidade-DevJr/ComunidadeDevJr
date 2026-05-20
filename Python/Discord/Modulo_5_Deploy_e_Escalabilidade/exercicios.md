# Módulo 5: Deploy, Escalabilidade e Boas Práticas - Exercícios

O último passo na vida de um bot não é codá-lo, mas mantê-lo online, seguro e rápido. Aqui vamos prepará-lo para hospedar o projeto de forma profissional.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Remoção de Hardcodes, uso de DotEnv, e logging básico.

1. **Adeus Token no Código:** Remova o Token do bot de qualquer parte do código em texto puro. Crie um arquivo `.env` para guardá-lo e use a biblioteca `python-dotenv` para carregá-lo no `os.getenv()`.
2. **IDs sensíveis no .env:** Faça a mesma coisa para IDs de Guilds de desenvolvimento, credenciais de Banco de Dados ou senhas de APIs.
3. **Módulo de Logging Básico:** Remova todos os `print()` triviais e implemente a biblioteca nativa `logging` do Python para exibir informações no console (com data e formato).
4. **Arquivo de Logs:** Configure seu logger para não só mostrar na tela, mas salvar tudo o que acontece (nível INFO e ERROR) em um arquivo de texto `discord.log`.
5. **Rotacionamento de Logs:** Melhore a salvaguarda de logs usando `RotatingFileHandler`. Faça com que o arquivo de log seja renomeado e guardado num zip quando chegar a 5MB, para evitar que fique gigantesco num servidor.
6. **.gitignore:** Crie o arquivo `.gitignore`. Garanta que ele tenha, pelo menos, pastas `__pycache__`, seu ambiente virtual `venv`, seus bancos `.sqlite` e seu arquivo `.env` ignorados caso decida subir pro GitHub.
7. **Arquitetura Resiliente (Reconexão):** Adicione logs ao evento `on_disconnect` e `on_resumed` para entender quantas vezes seu bot cai ou sofre variação de internet na hospedagem, provando que ele sabe voltar sozinho.
8. **Catch All Global em Produção:** Garanta que todos os erros disparem para um canal fechado de administração no seu servidor usando Webhooks do Discord, para não encher a DM ou o chat geral de lixo técnico, através do evento `on_command_error` (e o de app_commands).
9. **Ping Simples via Task:** Para certificar que o bot não congele em sistemas linux muito antigos, crie uma thread (ou task) de heartbeat muito suave que apenas confira se o Client está com `is_closed() == False`.
10. **Requirements.txt:** Extraia todas as dependências do seu projeto usando `pip freeze > requirements.txt`, preparando-o para migração.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Preparação para containers, PM2/SystemD, e CI básico.

11. **Criando o Dockerfile:** Crie o arquivo `Dockerfile` do seu bot usando a imagem base `python:3.10-slim`. Instale o `requirements.txt` e execute o `main.py`.
12. **Docker Compose:** Crie um `docker-compose.yml`. Além do serviço do bot em si, inclua um serviço para rodar o banco de dados PostgreSQL. Conecte os dois pela rede do docker.
13. **Volumes no Docker:** Como o Docker perde dados ao reiniciar (caso use SQLite ou logs de arquivo), aplique Docker Volumes no docker-compose para salvar persistentemente o `dados.db` do bot fora do container.
14. **Hospedagem com PM2 (Alternativa ao Docker):** Na sua VPS (ou máquina Linux WSL local), instale o Node/PM2 e inicie o bot Python utilizando um comando PM2, ativando reinicialização automática (`--watch` ou por falha).
15. **Hospedagem via Systemd (Linux Nativo):** Crie um arquivo `meubot.service` para rodar seu bot nativamente no Ubuntu/Linux sem Docker ou PM2, apenas usando os serviços do sistema operacional.
16. **GitHub Actions (Linting):** Crie um fluxo de CI (Integração Contínua) em `.github/workflows/`. O Github deve testar seu código com o `flake8` ou `black` toda vez que você fizer `git push`.
17. **Testes Unitários (Pytest):** Separe alguma função solta (ex: lógica de cálculo de XP ou conversor de moedas) para fora das Cogs. Crie um arquivo `test_logic.py` e use a biblioteca `pytest` para rodar testes sobre a lógica antes do bot ligar.
18. **Status Personalizado em Produção:** Crie uma lógica que puxa do Banco de Dados um "Status do Dia" configurável e, quando o bot recarrega após um crash noturno, ele retome esse status ao invés de começar com um status genérico.
19. **Cache de Imagens/Links:** Você está baixando muitas fotos da internet (Módulo 4). Mude sua arquitetura de Cogs para que imagens baixadas fiquem salvas temporariamente (`/tmp` ou pasta local) por 2 horas, evitando excessos de rate-limit.
20. **Isolando Ambientes:** Crie um código para gerenciar o ambiente de desenvolvimento. O bot deve saber quando está rodando no seu PC (`ENV=dev`) e quando está rodando na VPS (`ENV=prod`). No `dev`, ele não envia mensagens a servidores reais, ou envia com aviso de "[Teste]".

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Sharding, Microserviços (IPC) e CI/CD Completo.

21. **Implementando Sharding Simples:** Usando `commands.AutoShardedBot` em vez de `commands.Bot`, simule como o bot deve agir se estiver em mais de 2.000 servidores e verifique no log quantos Shards foram abertos.
22. **Log de Sharding:** Imprima logs e status para cada vez que um Shard desconectar ou reconectar (eventos `on_shard_ready`, `on_shard_disconnect`, `on_shard_resumed`).
23. **Divisão de Memória entre Shards:** Se você usa variáveis globais (dicionários soltos de cache), em Sharding elas causarão problemas (concorrência). Mude todo seu cache local para uso restrito a Redis e teste se ambos os Shards do bot acessam os mesmos valores no Redis.
24. **Sistema de IPC Avançado:** Crie um processo Python inteiramente separado que aja como um "Dashboard API", enquanto o Bot vive noutro. Use uma ponte IPC (`discord.ext.ipc`) ou filas ZeroMQ para um enviar ordens ou dados ao outro.
25. **Graceful Shutdown:** Capture sinais de terminação do sistema operacional (SIGTERM, Ctrl+C). Antes do bot desligar brutalmente, faça com que ele finalize qualquer conexão do banco de dados aberta e escreva no Log "Desligamento seguro concluído" antes da morte real do processo.
26. **GitHub Actions (CI/CD Deploy):** Evolua o exercício de actions. Ao fazer push para a branch `main`, sua Action do Github conecta no seu servidor VPS via SSH, puxa os arquivos (`git pull`), desliga o bot velho, liga o bot novo ou roda as novas migrations do banco e alerta no Discord sobre o Deploy concluído.
27. **Alembic e Migrations de BD:** Você atualizou a tabela de `usuários` do PostgreSQL adicionando `idade`. Em vez de dar `DROP TABLE` e quebrar tudo, use a ferramenta `Alembic` para gerar o arquivo de migração (ALTER TABLE) e aplicar isso automaticamente no ambiente de produção.
28. **Sistema de Manutenção Dinâmica:** Crie um flag no banco de dados e no cache (Redis) "Maintenance_Mode". Enquanto ativo, qualquer usuário (exceto Admins/Devs) que invocar um comando receberá imediatamente a View do erro customizado "Estamos em manutenção e voltaremos em breve", impedindo todo processamento extra.
29. **Monitoramento Prometheus/Grafana:** Exporte métricas da quantidade de mensagens processadas por segundo, ping, quantidade de guildas em um endpoint `/metrics`. Ligue isso a um container do Prometheus+Grafana para ter um painel visual lindo de monitoramento da saúde técnica da infraestrutura.
30. **Escalando o Banco de Dados com Connection Pooling:** Seu bot cresceu muito. Mude a engine de conexão do `asyncpg` ou `SQLAlchemy` para usar um Pooling robusto de conexões (ex: máximo de 50 conexões simultâneas), garantindo que picos de usuários num mesmo segundo não derrubem a database do bot.
