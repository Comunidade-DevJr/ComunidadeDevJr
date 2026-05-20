# Projeto 2: Encurtador de URLs (Web Dinâmico com SQLite)

Este projeto consiste em construir uma aplicação web clássica: um encurtador de links. O usuário insere uma URL longa e o sistema gera um código curto (ex: `localhost:8000/r?c=abc12`). Quando alguém acessa o link curto, o sistema redireciona o usuário para o destino correto.

## Requisitos Core

### 1. Interface Web Simples
Crie uma página em HTML (`index.php`) contendo:
-   Um formulário com um campo de texto para colar a URL longa.
-   Mensagem de erro caso a URL inserida seja inválida (use a função `filter_var($url, FILTER_VALIDATE_URL)`).
-   Exibição do link encurtado gerado de forma destacada para que o usuário possa copiar.

### 2. Banco de Dados SQLite
Utilize o SQLite para persistência simples (sem precisar instalar servidores como MySQL).
-   Crie uma tabela `urls` com os campos: `id` (INTEGER PRIMARY KEY), `codigo_curto` (VARCHAR, único), `url_original` (TEXT) e `criado_em` (DATETIME).
-   Utilize a extensão `PDO` do PHP para conectar e executar as queries.

### 3. Mecanismo de Encurtamento e Redirecionamento
-   **Geração de Código:** Ao receber a URL, gere uma string aleatória de 5 ou 6 caracteres (utilizando funções como `substr(md5(uniqid()), 0, 6)` ou gerando caracteres aleatórios de um alfabeto definido).
-   **Redirecionamento:** Crie um script de destino (ex: `redirect.php` ou tratando parâmetros na própria `index.php` como `?c=codigo`). O script busca o código curto no banco. Se encontrar, faz o redirecionamento HTTP com:
    ```php
    header("Location: " . $url_original);
    exit;
    ```
    Se não encontrar, exibe uma página de erro 404 personalizada.

---

## Dicas de Implementação
-   **Instanciação do SQLite com PDO:**
    ```php
    $pdo = new PDO('sqlite:banco.sqlite');
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    // Criação de tabela caso não exista
    $pdo->exec("CREATE TABLE IF NOT EXISTS urls (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        codigo_curto TEXT UNIQUE,
        url_original TEXT,
        criado_em DATETIME DEFAULT CURRENT_TIMESTAMP
    )");
    ```
-   **Prepared Statements:** Sempre utilize Prepared Statements no PDO para evitar ataques de SQL Injection na busca e inserção de dados.
