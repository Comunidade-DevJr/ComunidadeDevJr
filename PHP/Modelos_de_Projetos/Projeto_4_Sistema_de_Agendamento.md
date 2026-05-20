# Projeto 4: Sistema de Agendamento (Reserva de Horários)

Este projeto foca na validação lógica e tratamento de concorrência. Você criará um sistema de agendamento de horários (ideal para salão de beleza, barbearia ou consultórios) onde os clientes escolhem uma data e hora e o sistema valida se aquele horário já não está reservado.

## Requisitos Core

### 1. Banco de Dados
Tabelas necessárias (MySQL ou SQLite):
-   `servicos`: `id` (PK), `nome` (VARCHAR), `duracao_minutos` (INT, ex: 30, 60), `preco` (DECIMAL).
-   `agendamentos`: `id` (PK), `cliente_nome` (VARCHAR), `cliente_email` (VARCHAR), `servico_id` (FK), `data_hora` (DATETIME).

### 2. Fluxo do Cliente
-   O cliente acessa a página, escolhe o serviço e escolhe a data e hora desejadas através de um formulário.
-   **Validação de Conflito de Horário (Muito Importante):**
    Antes de inserir o agendamento no banco de dados, o PHP deve verificar se já existe um agendamento cujo intervalo de tempo se sobreponha ao novo agendamento.
    *Fórmula de colisão:* Se o novo agendamento começa no horário $T_1$ e termina no $T_2$ (baseado na duração do serviço escolhido), o sistema não deve permitir o cadastro caso exista outro agendamento que inicie ou termine nesse intervalo.

### 3. Painel do Administrador
-   Uma página simples para o dono do estabelecimento ver a agenda do dia selecionado.
-   Exibir os agendamentos ordenados por hora em formato de linha do tempo ou tabela.
-   Possibilidade de cancelar/remover um agendamento.

---

## Lógica de Validação de Concorrência
Para validar se um horário está livre no banco de dados, considere a hora de início solicitada pelo cliente e calcule a hora de término (somando a duração do serviço).
No SQL, você pode realizar uma busca para ver se existem registros conflitantes:

```php
// Exemplo de query para verificar conflitos:
$sql = "SELECT COUNT(*) FROM agendamentos 
        WHERE (data_hora < :data_hora_fim AND ADDTIME(data_hora, SEC_TO_TIME(duracao_segundos)) > :data_hora_inicio)";
```
Se o banco for SQLite, você precisará tratar as datas como timestamps (números inteiros correspondentes aos segundos) na linguagem do PHP para facilitar as comparações lógicas.
