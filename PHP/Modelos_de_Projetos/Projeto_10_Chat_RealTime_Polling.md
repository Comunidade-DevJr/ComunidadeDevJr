# Projeto 10: Chat Web com Long Polling

Este projeto demonstrará como simular uma experiência em tempo real (Real-Time) em páginas web utilizando PHP e JavaScript simples sem depender de WebSockets, implementando a técnica de **Long Polling** (onde o servidor PHP segura a requisição aberta até que haja novas mensagens no banco de dados).

## Requisitos Core

### 1. Banco de Dados Leve (SQLite)
Tabela `mensagens` (SQLite):
-   `id` (INTEGER PRIMARY KEY), `usuario` (VARCHAR), `mensagem` (TEXT), `criado_em` (DATETIME), `timestamp_segundos` (INTEGER).

### 2. Painel Web de Chat (HTML + JavaScript)
-   Crie uma tela de entrada simples que solicita ao usuário que defina um apelido (nickname) e salve na sessão.
-   Uma tela de chat contendo:
    -   Uma caixa de histórico de mensagens (`div` com rolagem vertical).
    -   Um formulário com campo de texto e botão "Enviar" que dispara a mensagem via AJAX (Fetch API) sem recarregar a página.
-   **JavaScript Long Polling:**
    Crie um loop no JavaScript que chama um script backend `/ouvir.php?ultimo_id=X`. O script backend só responde quando receber uma nova mensagem maior que o ID X. Assim que o JavaScript receber a resposta do backend, ele atualiza a caixa de chat e faz uma nova requisição imediatamente, mantendo o canal ativo.

### 3. Backend Assíncrono com Delay no PHP (`ouvir.php`)
O script `ouvir.php` deve:
-   Receber o `ultimo_id` via GET.
-   Entrar em um loop controlado pelo PHP utilizando `sleep(1)` ou `usleep(500000)`.
-   A cada iteração do loop, pesquisar no banco se há novas mensagens cadastradas com ID maior que o recebido.
-   Se houver, retorna imediatamente as mensagens em formato JSON e encerra o script.
-   Se não houver, continua o loop até atingir um limite de segurança (ex: 20 segundos) para evitar que o servidor HTTP estoure o limite de tempo da requisição (Timeout). Se atingir os 20 segundos sem mensagens, retorna um JSON vazio e o cliente inicia um novo ciclo de espera.

---

## Exemplo do Loop de Long Polling no PHP
```php
$ultimo_id = isset($_GET['ultimo_id']) ? (int)$_GET['ultimo_id'] : 0;
$inicio = time();

while (true) {
    // Busca novas mensagens no banco
    $stmt = $pdo->prepare("SELECT * FROM mensagens WHERE id > :id ORDER BY id ASC");
    $stmt->execute(['id' => $ultimo_id]);
    $mensagens = $stmt->fetchAll(PDO::FETCH_ASSOC);

    if (!empty($mensagens)) {
        echo json_encode($mensagens);
        exit;
    }

    // Se já passou 20 segundos, responde vazio para o cliente tentar novamente
    if (time() - $inicio >= 20) {
        echo json_encode([]);
        exit;
    }

    // Aguarda meio segundo antes de checar novamente no banco
    usleep(500000); 
}
```
