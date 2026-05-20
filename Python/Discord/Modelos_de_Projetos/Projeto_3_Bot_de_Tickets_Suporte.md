# Projeto 3: HelpDesk (Bot de Suporte e Tickets)

O sistema de Tickets é um dos bots mais procurados para servidores de lojas e comunidades grandes. Ele coloca à prova a interatividade, o armazenamento temporal e as respostas em UI do **Módulo 3 e 4**.

## Funcionalidades Core (Requisitos)

### 1. Painel de Atendimento (View Persistente)
- O dono do servidor usará o comando `/painel_ticket`. O bot enviará uma mensagem num canal (ex: `#suporte`) contendo um Embed bonito e um Botão azul "Abrir Chamado".
- **Desafio:** Como o painel fica lá para sempre, esse Botão precisa ser de uma **View Persistente**, ou seja, mesmo que o seu bot reinicie por conta de atualizações, quando alguém clicar nele no dia seguinte, ele ainda funcionará (requer passar o argumento `custom_id` na criação do botão e adicionar a view no setup_hook).

### 2. Formulário de Triagem (Modal)
- Ao clicar no botão "Abrir Chamado", o bot abre um **Modal** para o usuário perguntando: "Qual o seu problema?" (Assunto) e "Detalhes do problema" (Descrição).
- O usuário preenche e envia.

### 3. Criação de Canais Dinâmicos
- Assim que o Modal é enviado, o bot cria um canal de texto privado no servidor chamado `ticket-nomedousuario`.
- As permissões desse novo canal (`discord.PermissionOverwrite`) devem ser configuradas para que apenas o Bot, o Usuário e o Cargo "Suporte" possam ler e digitar nele. A *everyone* (resto do server) não enxerga o canal.

### 4. Controle Dentro do Ticket
- Na primeira mensagem desse novo canal secreto, o bot marca o usuário, repassa os dados do formulário e insere novos botões: "🔒 Fechar Ticket" e "📝 Assumir Ticket" (apenas staff pode clicar).
- Se clicar em "Fechar", o bot pergunta "Tem certeza?" (um novo Embed com Sim/Não).
- Se "Sim", o bot retira a permissão do usuário ver o canal (simulando fechamento).

### 5. Transcript e Encerramento
- Uma vez que o Staff decidiu que acabou, o canal deve ser deletado.
- Mas antes de deletar, o bot usa a biblioteca `chat_exporter` (ou gera manualmente um arquivo HTML/TXT) gravando todo o histórico de mensagens trocadas naquele canal.
- O bot envia esse arquivo de histórico na DM do usuário para que ele tenha o registro, avisa a Staff num canal de logs privado, e por fim apaga o canal `ticket-nomedousuario`.

---

## Dicas de Implementação

1. Salve o "ID do usuário" e o "ID do Canal de Ticket" num Banco de Dados para que o bot saiba quem é o dono daquele ticket em caso de problemas.
2. Limite a 1 ticket por pessoa. Quando ele tentar clicar no painel de novo, faça um SELECT no banco e avise "Você já possui um ticket aberto em <#ID_DO_CANAL>".
