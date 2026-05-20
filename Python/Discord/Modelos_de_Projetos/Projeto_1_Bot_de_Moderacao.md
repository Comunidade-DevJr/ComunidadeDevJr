# Projeto 1: Guardião do Servidor (Bot de Moderação e Segurança)

Este é o clássico bot de "Anti-Raid" e moderação. Todo grande servidor precisa de um. Este projeto consolidará seus conhecimentos do **Módulo 1 e 2**, focando muito em permissões, leitura de eventos silenciosos e tratamento de erros.

## Funcionalidades Core (Requisitos)

### 1. Sistema de "Warns" (Avisos) com Banco de Dados
- **Comandos:** `/warn [usuario] [motivo]`, `/unwarn [usuario] [id_do_warn]`, `/ver_warns [usuario]`.
- **Lógica:** Salvar no banco de dados (SQLite/PostgreSQL) quem deu o warn, quem recebeu, a data e o motivo.
- **Automação:** Se o usuário atingir 3 warns, o bot deve aplicar um `Mute` (cargo de silenciado) por 1 hora. Se atingir 5, o bot expulsa (Kick) o usuário automaticamente.

### 2. Filtro de Palavras Proibidas (Anti-Toxicidade)
- O bot deve ouvir ativamente as mensagens enviadas (`on_message`).
- Você deve ter uma lista de palavras "proibidas".
- Se um usuário enviar uma palavra da lista, o bot apaga a mensagem instantaneamente, avisa o usuário por DM e envia um log para a sala de *staff*.

### 3. Log de Auditoria Detalhado (Ghost Tracking)
Crie um canal de "Log de Segurança". O bot deve reportar lá, de forma bonita (via Embeds):
- Mensagens apagadas (`on_message_delete`): Quem mandou, canal, conteúdo apagado.
- Mensagens editadas (`on_message_edit`): Mensagem antes vs Mensagem depois.
- Pessoas que saíram do servidor (`on_member_remove`): Data de entrada vs Data de saída (tempo de permanência).

### 4. Sistema de Verificação (Captcha via UI)
- Quando alguém entra no servidor (`on_member_join`), o bot não dá acesso a nada.
- O usuário deve ir num canal específico e clicar num Botão ("Me Verificar").
- Ao clicar, o bot envia uma imagem distorcida (Captcha) gerada via API ou via biblioteca `Pillow` Python, e um botão extra "Responder". 
- O botão abre um Modal onde o usuário digita o texto da imagem. Se acertar, ganha o cargo de "Membro Verificado".

---

## Dicas de Implementação

1. **Permissões Fortes:** Use `@app_commands.default_permissions` exaustivamente. Nenhum usuário comum deve sequer enxergar o comando de `/warn`.
2. **Cogs:** Divida em `cogs/moderation.py`, `cogs/logs.py` e `cogs/verification.py`.
3. **Hierarchy Check:** Antes de mutar ou expulsar alguém via comando, o bot precisa conferir se o "Cargo do Alvo" é maior ou mais importante que o "Cargo do Staff" executando o comando, para evitar motins. O discord tem um método `membro.top_role > alvo.top_role` para isso.
