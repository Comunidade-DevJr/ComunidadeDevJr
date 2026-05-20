# Projeto 6: API RESTful de Catálogo de Jogos

Neste projeto, você aprenderá a construir uma API RESTful nativa sem o uso de frameworks, utilizando rotas com correspondência padrão de requisição e respostas estruturadas em JSON. Você usará o Composer para gerenciar o autoload de classes e simulará uma proteção simples por chave de API (`API-Key`).

## Requisitos Core

### 1. Estrutura do Projeto com Composer
Inicie o projeto criando um arquivo `composer.json` e configure o autoload padrão `PSR-4` para a pasta `src/`:
```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```
Todas as classes do seu projeto (Controllers, Models, Database) devem ficar na pasta `src/` usando o namespace `App`.

### 2. Banco de Dados e CRUD
Tabela `jogos` (SQLite ou MySQL): `id`, `titulo`, `genero`, `plataforma`, `ano_lancamento`.
Construa endpoints para as seguintes operações:
-   `GET /jogos` (Lista todos os jogos - suporta filtro opcional por `?genero=Acao`).
-   `GET /jogos/{id}` (Busca detalhes de um jogo).
-   `POST /jogos` (Cria um novo jogo - recebe dados em formato JSON no corpo da requisição).
-   `PUT /jogos/{id}` (Atualiza os dados de um jogo existente).
-   `DELETE /jogos/{id}` (Remove um jogo do catálogo).

### 3. Roteador Customizado e Cabeçalhos HTTP
No arquivo público do projeto (`index.php`), intercepte as requisições, analise a URL (`$_SERVER['REQUEST_URI']`) e o método HTTP (`$_SERVER['REQUEST_METHOD']`).
-   Retorne sempre os cabeçalhos apropriados para APIs:
    ```php
    header("Content-Type: application/json; charset=UTF-8");
    ```
-   Envie os códigos de status HTTP corretos: `200 OK` para consultas, `201 Created` para inserções, `404 Not Found` para rotas inválidas e `401 Unauthorized` se a autenticação falhar.

### 4. Proteção por API Key
Os métodos de escrita (`POST`, `PUT`, `DELETE`) devem verificar se o cliente enviou o cabeçalho HTTP `X-API-Key` contendo um token definido no servidor (ex: `chave_secreta_123`). Caso contrário, deve barrar a requisição imediatamente retornando código HTTP `401`.

---

## Dicas de Implementação
-   Para capturar o corpo da requisição JSON em um script PHP, utilize:
    ```php
    $dados = json_decode(file_get_contents('php://input'), true);
    ```
-   Para retornar dados JSON:
    ```php
    echo json_encode(['status' => 'sucesso', 'data' => $resultado]);
    ```
