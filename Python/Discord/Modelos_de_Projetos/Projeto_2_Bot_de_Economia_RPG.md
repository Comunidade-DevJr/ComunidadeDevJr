# Projeto 2: Reino Épico (Bot de Economia e Mini-RPG)

Um projeto divertido e complexo focado em Banco de Dados, Persistência e UI Components (Botões e Menus). Consolidará massivamente os conhecimentos do **Módulo 3**.

## Funcionalidades Core (Requisitos)

### 1. Sistema Bancário Completo
- **Comandos:** `/saldo`, `/pagar [usuario] [quantidade]`, `/depositar`, `/sacar`.
- **Lógica:** Cada usuário começa sem registro. Use o evento de execução de comando para registrá-lo automaticamente no banco ou crie um comando obrigatório `/iniciar_jornada`. O usuário tem dinheiro na "Carteira" e no "Banco".
- O comando de `/pagar` só usa o dinheiro da carteira e deve checar se a pessoa tem fundos suficientes.

### 2. Formas de Ganhar (e Perder) Dinheiro
- **`/trabalhar`:** Cooldown de 1 hora. Rende de 10 a 100 moedas na carteira.
- **`/mendigar`:** Cooldown de 10 minutos. Tem 50% de chance de ganhar de 1 a 10 moedas e 50% de chance de alguém rir da sua cara.
- **`/apostar [valor]`:** Jogo simples contra a máquina (ex: rolar 2 dados, se a soma for maior que 7, o jogador ganha o dobro, senão perde o valor apostado).

### 3. A Loja de Itens e Inventário (Select Menus)
- Crie um comando `/loja` que exiba Embeds paginados mostrando itens disponíveis para compra. Exemplo: "Espada de Madeira", "Poção de Vida", "Cargo VIP".
- Adicione um **Select Menu** embaixo do Embed para a pessoa escolher o item que quer comprar. Ao selecionar, subtraia o dinheiro do Banco/Carteira e insira o item na tabela `inventarios` do banco de dados atrelado ao usuário.
- Crie `/inventario` para a pessoa ver o que possui.

### 4. Ranking (Leaderboard Paginado)
- Comando `/top_ricos` que puxa do Banco de Dados as 10 pessoas com maior soma (Banco + Carteira).
- Se houverem muitos registros, utilize botões (⬅️ e ➡️) para o usuário navegar entre o TOP 10, TOP 20, etc.

---

## Dicas de Implementação

1. **Modelagem do Banco:** Você precisará de pelo menos duas tabelas. Uma `usuarios` (id, carteira, banco) e outra `inventario` (id, user_id, nome_item, quantidade).
2. **Integração Visual:** Use emojis customizados para a sua "Moeda".
3. **Condição de Corrida (Race Condition):** Se alguém spammar `/trabalhar` ou `/pagar` muito rápido, o banco pode gravar o saldo de forma errada. Use `cooldowns` nos Slash Commands ou travas lógicas no Python.
