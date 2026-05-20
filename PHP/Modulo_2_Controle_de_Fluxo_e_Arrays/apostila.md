# Apostila Módulo 2: Controle de Fluxo e Arrays

Aprender a controlar o fluxo de execução e manipular coleções de dados é a chave para criar lógicas dinâmicas e inteligentes em PHP.

---

## 1. Estruturas Condicionais

### 1.1 Condicional `if` / `elseif` / `else`
Estrutura clássica de tomada de decisões baseada em condições booleanas:
```php
<?php
$idade = 17;

if ($idade >= 18) {
    echo "Maior de idade.\n";
} elseif ($idade === 17) {
    echo "Falta um ano para a maioridade.\n";
} else {
    echo "Menor de idade.\n";
}
```

### 1.2 O Moderno `match` (PHP 8.0+)
A expressão `match` é uma alternativa muito mais segura e limpa ao `switch`. Ela retorna um valor direto, faz comparação estrita (`===`) e não precisa de `break` para evitar que a execução continue no bloco de baixo.
```php
<?php
$status = 200;

$mensagem = match ($status) {
    200, 201 => "Sucesso",
    400 => "Requisição Inválida",
    404 => "Não Encontrado",
    default => "Erro Desconhecido"
};

echo $mensagem; // Sucesso
```

---

## 2. Laços de Repetição (Loops)

O PHP possui os loops tradicionais e o poderoso `foreach` para percorrer listas.

### 2.1 `for`, `while` e `do-while`
-   **`for`**: Utilizado quando sabemos previamente o número de repetições.
-   **`while`**: Repete o bloco enquanto a condição for verdadeira.
-   **`do-while`**: Executa o bloco de código pelo menos uma vez antes de checar a condição.
```php
<?php
// Exemplo de Loop For
for ($i = 0; $i < 5; $i++) {
    echo "Contagem: {$i}\n";
}
```

### 2.2 `foreach` (O Rei dos Loops no PHP)
O `foreach` é a forma mais simples e idiomática de iterar sobre arrays:
```php
<?php
$nomes = ["Maria", "João", "Pedro"];

// Iterando apenas os valores
foreach ($nomes as $nome) {
    echo "Nome: {$nome}\n";
}

// Iterando as chaves (índices) e valores
foreach ($nomes as $indice => $nome) {
    echo "Índice {$indice} possui o nome {$nome}\n";
}
```

---

## 3. Arrays em PHP

No PHP, os arrays são mapas ordenados. Um único tipo de array serve como lista indexada, tabela hash (chave-valor) e matriz multidimensional.

### 3.1 Arrays Indexados (Listas comuns)
```php
<?php
$frutas = ["Maçã", "Banana", "Uva"];
echo $frutas[1]; // Banana
```

### 3.2 Arrays Associativos (Dicionários/Chave-Valor)
```php
<?php
$usuario = [
    "nome" => "Carlos Silva",
    "idade" => 25,
    "email" => "carlos@email.com"
];

echo $usuario["nome"]; // Carlos Silva
```

### 3.3 Funções Essenciais de Arrays
O PHP possui centenas de funções nativas para trabalhar com arrays. As mais comuns incluem:
-   `count($array)`: Conta o número de elementos.
-   `in_array($valor, $array)`: Verifica se um valor existe no array.
-   `array_key_exists($chave, $array)`: Verifica se uma chave existe no array associativo.
-   `array_push($array, $valor)`: Adiciona um elemento no final do array.
-   `array_merge($arr1, $arr2)`: Mescla dois ou mais arrays.
-   `sort($array)`: Ordena um array de forma crescente.
```php
<?php
$numeros = [5, 2, 9];
sort($numeros);
print_r($numeros); // [2, 5, 9]
```
