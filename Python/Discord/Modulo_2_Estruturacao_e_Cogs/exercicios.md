# Módulo 2: Estruturação e Cogs - Exercícios

Neste módulo, o foco é a organização do código (POO e Cogs) e a migração/criação de *Slash Commands* (comandos de barra `/`), além do tratamento de erros.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Entender como criar e carregar Cogs e criar comandos de barra muito simples.

1. **Minha Primeira Cog:** Crie uma Cog básica chamada `Geral`. Mova os comandos `!ping` e `!diga` do arquivo principal para dentro desta Cog.
2. **Carregamento Dinâmico:** No arquivo principal (main), faça um loop na pasta `cogs/` e carregue todos os arquivos `.py` automaticamente usando `bot.load_extension()`.
3. **Olá Slash:** Crie o seu primeiro Slash Command `/ola` usando `@app_commands.command()`. Ele deve simplesmente responder de forma efêmera (visível apenas para o usuário) com "Olá!".
4. **Slash Calculadora:** Crie um Slash Command `/somar` com dois argumentos obrigatórios do tipo inteiro. Responda com a soma deles.
5. **Comandos de Grupo (Cog):** Crie uma Cog chamada `Matematica` e coloque os comandos de cálculo dentro dela. Teste o recarregamento (reload) da Cog.
6. **Descrições:** Adicione descrições detalhadas tanto para o comando Slash quanto para os seus parâmetros no comando `/somar` usando `app_commands.describe`.
7. **Opções (Choices):** Crie um comando Slash `/escolher_cor`. Um dos argumentos deve ser do tipo `Choice`, onde o usuário só pode escolher entre "Vermelho", "Verde" ou "Azul". O bot responde com a cor escolhida.
8. **Argumentos Opcionais:** Crie um comando Slash `/perfil [usuario]`. Se o usuário fornecer um membro do servidor, mostre o nome daquele membro. Se não fornecer (argumento opcional), mostre o nome de quem executou o comando.
9. **Log de Cog Carregada:** No método `Cog.setup` ou no `__init__` da Cog, faça com que um `print()` avise no terminal "Cog [Nome] foi carregada com sucesso".
10. **Comando de Recarga (Owner):** Crie um comando de prefixo `!reload [nome_da_cog]` no arquivo principal que recarrega uma extensão específica. Verifique se quem rodou o comando é o dono do bot usando `@commands.is_owner()`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Explorar permissões, tratamento de erros e integração do Slash Command com a API.

11. **Permissões de Slash:** Crie um Slash Command `/banir_fake` que apenas usuários com a permissão de `ban_members` possam visualizar e usar (use `default_permissions`). (O comando só precisa dizer "Usuário banido", não precisa banir de verdade ainda).
12. **Tratamento de Erro (Missing Permissions):** Crie um evento global `on_command_error` (para comandos de prefixo). Se um usuário tentar usar um comando sem ter permissão (`MissingPermissions`), o bot deve responder "Você não tem permissão para isso!".
13. **Tratamento de Erro (Command On Cooldown):** Adicione um *Cooldown* (tempo de recarga) de 30 segundos no comando `!ping`. Usando o `on_command_error`, avise ao usuário quantos segundos faltam se ele tentar usar antes do tempo.
14. **Comando Híbrido:** Usando `commands.hybrid_command`, crie um comando `ajuda` que funciona tanto como `!ajuda` quanto como `/ajuda` simultaneamente, compartilhando o mesmo código.
15. **Listeners na Cog:** Crie um listener (`@commands.Cog.listener()`) para o evento `on_member_join` dentro de uma Cog de "Boas Vindas" e faça-o enviar um log em um canal de texto específico.
16. **Validação de Tipos no Slash:** Crie um comando Slash `/mutar_tempo [usuario] [minutos]`. O campo `minutos` deve usar os atributos `min_value=1` e `max_value=1440` (1 dia) para impedir que o usuário insira valores absurdos via interface do Discord.
17. **Autocomplete (Básico):** Crie um Slash Command `/cidade`. Implemente a função de *autocomplete* que sugere "São Paulo", "Rio de Janeiro" ou "Belo Horizonte" conforme a pessoa digita.
18. **Subcomandos Slash:** Crie um grupo de Slash Commands `/config` usando `app_commands.Group`. Dentro dele, crie os subcomandos `/config canal` e `/config cargo`.
19. **Tratamento de Erro Local (Cog):** Em vez do erro global, crie um método especial `cog_command_error` dentro de uma Cog de Administração. Trate o erro `MissingRequiredArgument` especificamente para os comandos dessa Cog.
20. **Context Menu (Message):** Crie um Comando de Contexto (aqueles que aparecem clicando com o botão direito numa mensagem). O comando chamará "Contar Caracteres" e deve enviar efemeramente a quantidade de caracteres da mensagem clicada.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Sistemas modulares complexos, Transformers para conversões customizadas, e sincronização refinada.

21. **Context Menu (User):** Crie um Comando de Contexto de Usuário (botão direito no perfil) chamado "Criar Ticket". O bot criará um canal de texto privado entre ele e o usuário clicado.
22. **Transformers (Conversão customizada):** Crie um *Transformer* para Slash Commands que pegue uma string de cor (ex: "FF0000") e a converta diretamente num objeto `discord.Color`. Use no comando `/embed_cor [cor]`.
23. **Autocomplete Dinâmico:** Melhore o `/cidade`. O autocomplete deve agora sugerir itens baseados em uma lista que pode crescer durante a execução (ex: você pode adicionar cidades com um comando `!add_cidade` e o autocomplete passará a sugerir as novas).
24. **Global Error Handler para App Commands:** Erros de Slash Commands (`app_commands`) são tratados de forma diferente dos comandos de prefixo. Implemente `tree.on_error` para capturar `app_commands.CommandOnCooldown` e alertar o usuário apropriadamente.
25. **Sincronização Específica:** O comando de sincronização de Slash Commands (`tree.sync()`) global pode demorar horas. Crie um comando de prefixo `!sync_guild` que sincroniza a árvore de comandos apenas no servidor atual instantaneamente.
26. **Base Cog Customizada:** Crie uma classe `MyBaseCog` que herda de `commands.Cog`. Nela, defina um logger padrão e um contador de quantos comandos daquela Cog foram usados. Faça suas Cogs herdarem de `MyBaseCog` e mostre as estatísticas.
27. **Checagem Global (Check):** Crie uma função de *check* global para a `tree` inteira. Nenhum Slash Command deve funcionar se não estiver em um canal de bot (verificado comparando o nome ou ID do canal), a menos que o usuário seja administrador.
28. **Injeção de Dependências em Cogs:** Passe uma conexão falsa com banco de dados (ex: uma classe `Database()`) para a inicialização do Bot e a repasse para o `__init__` das Cogs, permitindo que as Cogs acessem `self.bot.db`.
29. **Cooldown Dinâmico:** Faça um cooldown em um Slash Command usando a sintaxe dinâmica. Usuários normais têm 60 segundos de cooldown, mas usuários com o cargo "VIP" não têm cooldown algum.
30. **Autoload com Watchdog:** Usando a biblioteca `watchdog`, crie uma task no bot que monitora a pasta de `cogs/`. Se você modificar e salvar um arquivo `.py` de uma Cog, o bot faz o `reload` dela automaticamente sem precisar digitar comandos.
