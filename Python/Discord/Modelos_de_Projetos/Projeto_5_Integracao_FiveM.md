# Projeto 5: O Prefeito da Cidade (Integração Discord x FiveM - vRPex / Creative)

Servidores de Roleplay de GTA V (FiveM) dependem pesadamente do Discord para comunicação e administração. Este projeto visa criar um bot robusto que conecta seu servidor do Discord **diretamente ao Banco de Dados MySQL** do seu servidor FiveM (rodando nas bases vRPex ou Creative).

Este projeto testará a fundo seus conhecimentos em Bancos de Dados remotos e segurança, além de utilizar muito a biblioteca `aiomysql` ou conexão via ORMs.

## Funcionalidades Core (Requisitos)

### 1. Sistema de Whitelist (Liberação Automática)
- **O Desafio:** Quando um membro passa na entrevista, um staff usa um comando no Discord e o jogador é imediatamente liberado para conectar na cidade.
- **Implementação:** Crie o comando `/wl [id_passaporte]`. O bot deve fazer um `UPDATE` no Banco de Dados do servidor:
  - **Na base vRPex:** Geralmente altera a coluna `whitelisted` para `1` na tabela `vrp_users`.
  - **Na base Creative:** Pode envolver alterar a coluna `whitelist` para `1` na tabela `accounts` ou `summerz_accounts`.
- Após a liberação, o bot responde no chat, e (opcionalmente) envia uma DM para o usuário aprovado avisando: "Sua passagem foi comprada, bom voo!".

### 2. Consulta de Cidadão (Ficha Criminal/Bancária)
- O comando `/consultar [passaporte]` busca na DB e retorna um Embed com:
  - Nome e Sobrenome do personagem (em vRPex fica em `vrp_user_identities`, em Creative costuma ficar em `characters`).
  - Dinheiro no banco e na carteira.
  - Multas pendentes e histórico de prisões.
  - Veículos possuídos pela pessoa na garagem.
- Proteção: Este comando deve ser bloqueado com rigor (`@app_commands.default_permissions`) para ser acessível apenas para Policiais (PM/Civil) ou Staffs.

### 3. Venda e Setagem de VIPs Automática
- Um dos maiores gargalos de donos de servidores é setar VIPs. O bot pode automatizar isso.
- O comando `/setvip [passaporte] [pacote] [dias]` deve inserir o benefício na DB.
- **Na base vRPex:** O VIP geralmente é atrelado a um Cargo/Grupo, então você salva nos *datables* em `vrp_user_data` (o que requer que o bot saiba ler formato JSON/LUA table) ou numa tabela própria do script de VIP.
- **Na base Creative:** Pode ser tão simples quanto atualizar uma tabela chamada `vips` com a data de término (ex: timestamp + `dias`).
- O bot também precisa dar ao jogador o "Cargo de VIP" no próprio servidor do Discord usando `member.add_roles()`.

### 4. Bater Ponto (Controle de Facções e Corporações)
- Crie comandos de `/ponto_bater` e `/ponto_sair` para PMs e paramédicos (EMS).
- Salve numa tabela local (SQLite) ou na DB principal o momento exato do registro (`datetime`).
- No fim da semana, os comandantes rodam `/ponto_resumo [passaporte]` e o bot mostra quantas horas totais de serviço aquele membro cumpriu, facilitando o pagamento dos salários.

### 5. Sincronização de Banimentos e "Wipe"
- **Desbanimento (Unban):** Comando `/unban [passaporte]`. O bot deleta a linha do jogador na tabela de `vrp_user_banned` (vRP) ou altera a flag de banimento para `0` no banco de dados.
- **Aviso de Morte Completa (CK):** Quando um personagem for deletado (Character Kill), o administrador pode usar `/ck [passaporte]`, e o bot não só apaga os veículos e itens na DB, mas remove todas as tags (cargos de facção) que aquela pessoa possuía no Discord.

---

## Dicas Críticas de Implementação

1. **Uso de Conexões Assíncronas (aiomysql):** O FiveM roda com Bancos MySQL/MariaDB. Você **não deve** usar bibliotecas síncronas (`mysql.connector` ou `pymysql`) soltas. Para um bot Discord Python, use o **`aiomysql`**. Ele funciona como aiohttp e não trava o bot durante o SELECT.
2. **IPs Externos (Bind Address):** Se o seu Bot for hospedado num lugar (ex: Heroku) e o seu banco do FiveM num VPS na OVH, você precisará liberar a porta `3306` do MySQL do FiveM (no `bind-address` e no Firewall) para o IP do seu bot poder acessar de fora. Se bot e banco rodarem na mesma máquina, basta usar `localhost`.
3. **Escutando o FiveM (Webhooks vs RCON):**
   - Para o bot "fazer" coisas no FiveM: Modifique a DB. (Mas saiba que algumas coisas precisam que o jogador relogue para fazer efeito).
   - Para o FiveM "fazer" coisas no Discord: A melhor prática não é o bot ficar perguntando pra DB o tempo todo, mas sim o código `.lua` do seu FiveM enviar um **Webhook HTTP** para o Discord toda vez que algo importante acontecer (ex: quando um carro for explodido ou um policial matar um suspeito).
