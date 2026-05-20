# Módulo 3: Interatividade e Banco de Dados - Exercícios

A interatividade se dá através de UI Components (Botões, Menus, Modais). O armazenamento de informações (Banco de Dados) traz persistência, base para qualquer sistema de economia ou level.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Introdução a botões, JSON simples, e conexões básicas SQLite.

1. **Meu Primeiro Botão:** Crie um comando `/clique` que envia uma mensagem com um botão "Clique-me". Quando clicado, o botão deve responder efemeramente: "Você clicou no botão!".
2. **Botões Link:** Adicione um botão a um comando `/redes` que seja do estilo `Link`. Ao clicar, ele deve abrir a URL do seu GitHub, Discord ou YouTube.
3. **Persistência em JSON (Leitura):** Crie um arquivo `config.json` com chaves de configuração. O comando `/ler_config` deve ler o arquivo JSON e exibir os valores no chat.
4. **Persistência em JSON (Escrita):** Crie um comando `/definir_canal` que salva o ID do canal atual no `config.json`. Ao enviar uma mensagem de boas-vindas, leia de onde enviar a partir do JSON.
5. **Conexão SQLite:** Crie um script ou comando `!setup_db` que conecta a um banco `dados.db` usando `sqlite3` e cria a tabela `usuarios` com colunas `id` (inteiro) e `pontos` (inteiro).
6. **Inserção SQLite:** Crie um comando `/registrar`. Ele deve inserir o ID do usuário que executou na tabela `usuarios` com 100 pontos iniciais. Se já existir, avise "Você já está registrado".
7. **Consulta SQLite:** Crie um comando `/perfil` que consulta o banco `dados.db`. Se o usuário existir, mostre os pontos dele. Se não, mostre "Usuário não registrado".
8. **Atualização SQLite:** Crie um comando `/trabalhar`. Ele deve dar aleatoriamente entre 10 e 50 pontos ao usuário, atualizando (UPDATE) a linha dele no banco de dados.
9. **Desabilitando Botões:** Modifique o "Meu Primeiro Botão". Assim que alguém clicar nele pela primeira vez, a função (callback) deve desabilitar (disabled=True) o botão e editar a mensagem original.
10. **Apresentando Tasks:** Usando `tasks.loop(seconds=10)` de `discord.ext.tasks`, crie um contador de terminal que printe "Bot rodando..." a cada 10 segundos. Inicie a task no `on_ready`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Uso de Select Menus, Modals e lógicas CRUD completas no banco.

11. **Select Menu Simples:** Crie um comando `/suporte`. Ele envia um menu suspenso (Select Menu) com 3 opções (Dúvida, Denúncia, Sugestão). Quando escolhido, o bot envia qual foi a escolha.
12. **Modals (Formulários):** Crie um botão "Enviar Sugestão". Quando clicado, deve abrir um `Modal` (pop-up de formulário) com um campo de texto longo. Quando o modal for submetido, envie o texto num canal de logs.
13. **Sistema CRUD - Criar e Ler (Read):** Expanda a tabela `usuarios` com uma coluna `cargo`. Crie um comando `/leaderboard` que liste os top 5 usuários com mais pontos puxando via SQLite com `ORDER BY pontos DESC`.
14. **Transferência de Moedas:** Crie `/pagar [usuario] [quantia]`. Verifique no banco se o autor tem dinheiro suficiente. Se tiver, tire da conta dele e adicione na do destinatário (transação SQLite segura).
15. **Botões Persistentes:** Crie uma View persistente. Ou seja, um botão de "Verificar Cargo" que, mesmo se o bot for reiniciado, o botão ainda funcione se alguém clicar em uma mensagem antiga.
16. **Loja Simples:** Usando um Select Menu, liste 3 itens para comprar. Quando o usuário seleciona o item, verifique se ele tem saldo no SQLite. Se tiver, reduza o saldo e conceda o benefício (ex: um cargo específico).
17. **Paginação com Botões:** Crie uma lista com 15 regras (ou textos curtos). Quando o comando `/regras` é rodado, ele exibe as regras 1 a 5, com botões "Anterior" e "Próximo" para navegar pelas demais.
18. **Status Dinâmico (Task):** Crie uma task com `@tasks.loop(minutes=5)`. A task deve alternar o "Jogando..." do bot (ex: "Ajudando 500 membros", "Use /ajuda", etc) usando `bot.change_presence`.
19. **Sistema de Nível (XP por Mensagem):** No evento `on_message`, a cada mensagem enviada, o usuário ganha de 1 a 5 XP. Se ele atingir 100 de XP, zere o XP, suba o nível dele (salvo no SQLite) e envie uma mensagem "Parabéns por subir de nível!".
20. **Cooldown no SQLite:** Crie um comando de `/recompensa_diaria`. Use uma coluna de timestamp/data no banco para verificar se o usuário já resgatou o prêmio no dia de hoje, e não dependa do cache do bot.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Views complexas atreladas a banco de dados e ORMs (SQLAlchemy / Motor).

21. **Sistema de Ticket Profissional:** Usando botões, crie um painel. Ao clicar, gere um Modal para o usuário dar um título. Após preencher, crie um canal de texto privado. Toda interação (fechar, reabrir) deve ser controlada por botões enviados nesse novo canal. Salve o log do ticket no banco.
22. **Introdução a ORMs:** Substitua a biblioteca `sqlite3` padrão por `SQLAlchemy`. Recrie a conexão, defina um Model (Classe) `User` e refaça a função do `/perfil` usando consultas via objetos.
23. **Paginação do Leaderboard (View Complexa):** O comando `/leaderboard` agora pode ter dezenas de usuários. Combine uma busca do banco de dados dividida em *chunks* (lotes) de 10 usuários com botões "⬅️" e "➡️" para navegar pelas páginas da tabela.
24. **Sistema de Inventário:** Crie uma nova tabela `inventarios` com chaves estrangeiras (`user_id`, `item_id`). Quando o usuário usar `/inventario`, envie um embed com tudo o que ele tem comprado.
25. **Task de Decaimento/Eventos Temporários:** Crie uma task que roda de 1 em 1 hora. Ela deve olhar para o banco de dados e dar uma punição de "10 pontos perdidos" para todos os usuários que não enviam mensagem há mais de 7 dias (use colunas de last_activity).
26. **Role Menu com Selects Dinâmicos:** Crie um comando `/painel_cargos` de admin. Ele lê do banco de dados quais cargos estão disponíveis para pegar e popula um `SelectMenu`. Usuários usam o menu para obter o cargo.
27. **Jogo da Velha (Tic-Tac-Toe):** Crie um jogo completo de jogo da velha usando uma matriz 3x3 de Botões (View). Valide as vitórias, troque de jogador e, quando alguém ganhar, some no ranking via banco de dados.
28. **Moderação Automática e Logging:** Crie uma tabela de logs de warn (avisos). Ao usar `/warn [usuario] [motivo]`, insira o log. Se o usuário acumular 3 warns (contados pela tabela do banco), o bot muta ou bane ele automaticamente.
29. **Edição do Embed por Select Menu:** Faça um "Criador de Personagem" RPG. O usuário interage com diferentes Select Menus (Raça, Classe, Arma). Conforme as escolhas mudam, edite a mensagem (Embed original) refletindo o Status Final (Ataque, Defesa) do personagem.
30. **Cache Redis vs SQL:** (Teórico/Prático) Use um dicionário Python global para agir como Cache das pontuações para não fazer `SELECT` toda vez em comandos intensos de economia, e apenas sincronize o Cache com o Banco de Dados (SQLite/Postgres) a cada 5 minutos usando uma Task.
