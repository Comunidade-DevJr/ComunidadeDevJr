# Módulo 1: Fundamentos - Exercícios

Este módulo foca na configuração inicial, criação do bot, eventos básicos, comandos de prefixo e uso de Embeds.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Entender o básico de como um bot inicia e responde.

1. **Hello World:** Crie um bot que, ao iniciar (evento `on_ready`), exiba no terminal do seu computador a mensagem "Bot logado como [Nome do Bot]".
2. **Ping Pong Simples:** Crie um comando de prefixo `!ping` que faz o bot responder "Pong!" no canal.
3. **Repetidor:** Crie um comando `!diga [texto]` onde o bot apaga a mensagem original do usuário e repete exatamente o que ele escreveu.
4. **Calculadora Básica (Soma):** Crie um comando `!somar [num1] [num2]` que responda com o resultado da soma de dois números passados pelo usuário.
5. **Apresentação:** Crie um comando `!sobre` que envia um texto simples explicando quem é o bot e quando ele foi criado.
6. **Avatar:** Crie um comando `!avatar` que envia o link (URL) da foto de perfil do próprio usuário que digitou o comando.
7. **Reação Automática:** Faça com que o bot adicione um emoji específico (ex: 👍) em toda mensagem que contiver a palavra "bot".
8. **Cara ou Coroa:** Crie um comando `!moeda` que responda aleatoriamente "Cara" ou "Coroa" (use a biblioteca `random`).
9. **Dado Simples:** Crie um comando `!dado` que retorna um número aleatório de 1 a 6.
10. **Resposta Direta:** Crie um comando `!dm` onde o bot envia "Olá, esta é uma mensagem privada!" diretamente na DM (Direct Message) de quem executou o comando.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Melhorar a apresentação (Embeds), manipular objetos do Discord (Membros, Canais) e validar inputs básicos.

11. **Embed de Boas Vindas:** Usando o evento `on_member_join` (exige ativação do Intent respectivo), faça o bot enviar um Embed bonitinho no canal de entrada cumprimentando o usuário.
12. **Info do Usuário (Embed):** Crie um comando `!userinfo [membro]` que retorna um Embed contendo o nome, data de criação da conta e data em que entrou no servidor do usuário mencionado. Se ninguém for mencionado, mostre as infos de quem chamou o comando.
13. **Limpador de Chat:** Crie um comando `!limpar [quantidade]` que deleta mensagens recentes do canal. *Dica: use `channel.purge()`*.
14. **Enquete Simples:** Crie um comando `!enquete [pergunta]` que envia um Embed com a pergunta e adiciona automaticamente as reações de 👍 e 👎 na mensagem.
15. **Gerador de Senhas:** Crie um comando `!senha [tamanho]` que gera uma string aleatória de caracteres. Valide para que o tamanho não seja menor que 4 ou maior que 32.
16. **Informações do Servidor:** Crie um comando `!serverinfo` que retorna um Embed com o nome do servidor, dono, quantidade de membros e ícone do servidor.
17. **Citação (Quote):** Crie um comando `!quote [ID da Mensagem]` que busca a mensagem pelo ID no mesmo canal e a envia novamente formatada dentro de um Embed.
18. **Aviso (Announce):** Crie um comando `!aviso [canal] [mensagem]`. O bot enviará o conteúdo no canal especificado na forma de Embed, como se fosse um comunicado oficial.
19. **Sistema de Sugestão:** Crie um comando `!sugerir [ideia]`. O bot envia a sugestão num canal específico de sugestões (ID fixo no código) e os usuários podem votar nela com emojis.
20. **Detector de Links:** Faça com que o bot escute todas as mensagens. Se alguém enviar um link contendo "http", o bot deve enviar um alerta no canal avisando "Cuidado com links suspeitos!".

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Dominar a conversão avançada de argumentos em comandos de prefixo e lidar com erros locais específicos deste módulo.

21. **Sorteio Avançado:** Crie um comando `!sorteio [tempo_em_segundos] [premio]`. O bot envia uma mensagem de sorteio. Após o tempo acabar, ele escolhe aleatoriamente uma pessoa que reagiu à mensagem e a anuncia como vencedora.
22. **Calculadora Completa (Args flexíveis):** Modifique o comando de calculadora para aceitar operações variáveis. Ex: `!calc 5 + 5`, `!calc 10 * 2`, usando processamento seguro ou match-case, validando divisão por zero.
23. **Sniper (Mensagens Apagadas):** Use o evento `on_message_delete` para salvar a última mensagem apagada num canal. Crie um comando `!snipe` que mostra num Embed a última mensagem deletada, quem enviou e quando.
24. **Sistema de Cargo por Reação (Simples):** Crie um comando `!cargos`. O bot posta uma mensagem com reações específicas. Use `on_raw_reaction_add` e `on_raw_reaction_remove` para dar ou tirar cargos (IDs fixos no código) baseados no emoji reagido.
25. **Filtro de Palavrões Avançado:** Crie uma lista de "palavras proibidas". O bot deve apagar mensagens que contenham as palavras e enviar uma notificação na DM do usuário informando o motivo.
26. **Busca de Avatar Dinâmica:** Melhore o comando `!avatar`. Ele deve aceitar a menção a um usuário, o ID numérico do usuário, ou o nome/apelido exato, e retornar o avatar com a maior resolução possível dentro de um Embed estilizado.
27. **Comando de Tradução Fictício (String parsing):** Crie `!traduzir [de] [para] [texto]`. O bot não vai traduzir de verdade (ainda), mas deve extrair os 3 argumentos corretamente e exibir: "Traduzindo de [de] para [para]: [texto]". O desafio é separar o idioma do texto, mesmo se o texto contiver múltiplas palavras.
28. **Logs Simples de Edição:** Use `on_message_edit(before, after)`. Toda vez que uma mensagem for editada, se o conteúdo antes e depois for diferente, envie um log em um canal de administração contendo o autor, a mensagem antiga e a nova.
29. **Travamento de Canal (Lockdown):** Crie um comando `!lock`. Ele deve alterar as permissões atuais do canal em que foi executado para impedir que a role `@everyone` possa enviar mensagens (`send_messages=False`). Crie o `!unlock` para reverter.
30. **Roleta Russa (Kick temporário):** Crie um comando `!roleta`. Há 1/6 de chance de o bot expulsar (kick) o usuário do servidor com a razão "Perdeu na Roleta Russa". Nas outras 5/6, ele diz "Você sobreviveu!". *Dica: certifique-se de que o bot tenha permissão e teste num servidor seguro.*
