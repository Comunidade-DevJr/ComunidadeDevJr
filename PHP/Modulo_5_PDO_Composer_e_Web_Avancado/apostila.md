# Apostila Módulo 5: Persistência com PDO, Composer e PHP Moderno

Chegamos ao último módulo da nossa trilha de PHP Puro! Aqui aprenderemos a conectar nossas aplicações de forma profissional a bancos de dados usando PDO, a estruturar o gerenciamento de dependências com o Composer e a estruturar retornos em APIs no formato JSON.

---

## 1. Persistência de Dados com PDO

O **PDO (PHP Data Objects)** é uma extensão nativa que fornece uma interface consistente para acessar múltiplos bancos de dados (MySQL, PostgreSQL, SQLite, etc.).

### 1.1 Conectando ao Banco de Dados (SQLite ou MySQL)
```php
<?php
declare(strict_types=1);

try {
    // Conexão com SQLite local
    $pdo = new PDO("sqlite:banco.sqlite");
    
    // Configura o PDO para disparar exceções em caso de erros
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    echo "Conexão realizada com sucesso!\n";
} catch (PDOException $e) {
    echo "Falha na conexão: " . $e->getMessage() . "\n";
}
```

### 1.2 Prepared Statements contra SQL Injection
**NUNCA** concatene variáveis diretamente em strings SQL. Ataques de SQL Injection acontecem quando dados enviados pelo usuário alteram o comportamento lógico das queries.
Utilize sempre Prepared Statements:
```php
<?php
// Exemplo de Inserção de Dados Segura
$nome = "Teclado Mecânico";
$preco = 250.00;

// 1. Prepara a query com placeholders (:nome e :preco)
$stmt = $pdo->prepare("INSERT INTO produtos (nome, preco) VALUES (:nome, :preco)");

// 2. Executa a query vinculando os parâmetros
$stmt->execute([
    "nome" => $nome,
    "preco" => $preco
]);
```

### 1.3 Consultando Registros (Select)
```php
<?php
$stmt = $pdo->prepare("SELECT * FROM produtos WHERE preco > :preco");
$stmt->execute(["preco" => 100.00]);

// Recupera todos os registros em formato de array associativo
$produtos = $stmt->fetchAll(PDO::FETCH_ASSOC);

foreach ($produtos as $produto) {
    echo "Produto: {$produto['nome']} - R$ {$produto['preco']}\n";
}
```

---

## 2. Composer e Autoload PSR-4

O **Composer** é o gerenciador de pacotes do PHP. Com ele, você pode instalar pacotes externos feitos por outros desenvolvedores (como bibliotecas de envio de e-mail, geradores de PDF, etc.) e automatizar o carregamento de classes no seu próprio projeto sem precisar de infinitos comandos `require`.

### 2.1 Inicializando o Composer
No diretório do seu projeto, execute no terminal:
```bash
composer init
```
Isso gerará o arquivo `composer.json`.

### 2.2 Configurando Autoload PSR-4
Configure o `composer.json` para carregar as classes de forma automática a partir dos Namespaces:
```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```
Após editar o arquivo, execute no terminal para atualizar o gerador de arquivos:
```bash
composer dump-autoload
```
Agora, no seu arquivo de entrada (ex: `index.php`), você só precisa fazer um require:
```php
<?php
require_once __DIR__ . "/vendor/autoload.php";
```

---

## 3. Construção de APIs REST com JSON

O PHP puro é excelente para construir APIs leves. Para retornar dados JSON e cabeçalhos HTTP corretos:

```php
<?php
header("Content-Type: application/json; charset=UTF-8");
header("Access-Control-Allow-Origin: *"); // Permite requisições de outros domínios (CORS)

$dados = [
    "status" => "sucesso",
    "mensagem" => "API funcionando de forma correta!",
    "data" => [
        ["id" => 1, "nome" => "PHP Moderno"],
        ["id" => 2, "nome" => "Composer Autoload"]
    ]
];

// Converte o array PHP em uma string JSON formatada
echo json_encode($dados);
```
Se a rota não for encontrada ou a requisição for incorreta, envie o código HTTP correto usando a função `http_response_code()`:
```php
<?php
http_response_code(404);
echo json_encode(["erro" => "Rota não encontrada"]);
```
