# Apostila Módulo 1: Fundamentos do PHP

Bem-vindo ao PHP! O PHP é uma linguagem multiparadigma, interpretada no servidor e extremamente veloz. Ela nasceu para a Web, mas também roda perfeitamente na linha de comando (CLI).

---

## 1. O Básico (Saídas e Entradas)

### 1.1 Exibindo Dados
No PHP, usamos a palavra-chave `echo` para imprimir dados na tela. Para exibir informações detalhadas sobre variáveis (especialmente arrays e objetos), usamos `print_r()` ou `var_dump()`.
```php
<?php
// Imprime um texto simples
echo "Olá, Mundo!\n";

// Imprime vários valores
echo "PHP", " é", " sensacional!\n";
```

### 1.2 Recebendo Dados (CLI)
Quando executamos scripts PHP no terminal, podemos receber dados digitados pelo usuário com a função `readline()`:
```php
<?php
echo "Digite seu nome: ";
$nome = readline();

echo "Olá, " . $nome . "! Seja bem-vindo.\n";
```

### 1.3 Concatenação e Interpolação de Strings
No PHP, existem duas formas principais de juntar textos e variáveis:
-   **Concatenação (ponto `.`):** Une strings e variáveis de forma explícita.
-   **Interpolação (aspas duplas `"`):** As variáveis dentro do texto são convertidas em seus valores automaticamente. *Atenção: aspas simples `'` não interpolam variáveis.*
```php
<?php
$idade = 18;

// Usando concatenação
echo "Eu tenho " . $idade . " anos.\n";

// Usando interpolação (aspas duplas)
echo "Eu tenho {$idade} anos.\n";
```

---

## 2. Variáveis e Tipagem Dinâmica (com Strict Types)

No PHP, todas as variáveis começam com o caractere cifrão `$`. O PHP possui tipagem dinâmica (descobre o tipo do dado sozinho), mas suporta tipagem estrita (strict types) para evitar bugs.

### 2.1 Tipos Primitivos de Dados
```php
<?php
$inteiro = 42;          // int
$float = 3.14;          // float (decimal usa ponto)
$texto = "Dev Jr";      // string
$booleano = true;       // bool (true ou false)
```

### 2.2 Ativando a Tipagem Estrita
No topo de arquivos PHP, podemos declarar que queremos que o PHP force tipos rígidos. Se tentarmos passar um dado de tipo incorreto para uma função, ele gerará um erro fatal instantaneamente:
```php
<?php
declare(strict_types=1);
```

### 2.3 Conversão de Tipos (Casting)
```php
<?php
$entrada = "10"; // string
$numero = (int)$entrada; // converte para int (10)
$float = (float)$entrada; // converte para float (10.0)
```

---

## 3. Operadores

### 3.1 Operadores Aritméticos
```php
<?php
$soma = 5 + 2;             // 7
$subtracao = 5 - 2;        // 3
$multiplicacao = 5 * 2;    // 10
$divisao = 5 / 2;          // 2.5
$divisao_inteira = intdiv(5, 2); // 2 (ignora a decimal)
$resto = 5 % 2;            // 1 (módulo)
$exponenciacao = 5 ** 2;   // 25
```

### 3.3 Operadores Relacionais (Comparações)
```php
<?php
$a = 5;
$b = "5";

var_dump($a == $b);  // Igualdade de valor: true
var_dump($a === $b); // Igualdade estrita (valor e tipo): false
var_dump($a != $b);  // Diferente: false
var_dump($a !== $b); // Diferente estrito: true
```

### 3.4 Operadores Lógicos
```php
<?php
$condicao = (10 > 5) && (3 == 3); // AND (verdadeiro se ambos forem true)
$condicao_ou = (10 > 20) || (5 == 5); // OR (verdadeiro se pelo menos um for true)
$inversao = !(5 > 10); // NOT (inverte o booleano: vira true)
```
