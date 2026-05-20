# Apostila Módulo 3: Funções, Tratamento de Erros e Modularização

Neste módulo, aprenderemos a organizar nosso código em blocos reutilizáveis (funções), a modularizar nosso código importando arquivos externos e a lidar com o caos e erros de forma profissional usando blocos `try/catch`.

---

## 1. Funções no PHP

Funções agrupam códigos específicos que realizam tarefas e podem ser chamados a qualquer momento.

### 1.1 Declaração Básica com Tipos
No PHP moderno, devemos declarar os tipos de dados dos parâmetros e o tipo de retorno da função.
```php
<?php
declare(strict_types=1);

// Função que recebe dois inteiros e retorna um inteiro
function somar(int $a, int $b): int {
    return $a + $b;
}

echo somar(10, 20); // 30
```

### 1.2 Parâmetros com Valores Padrão (Default)
Podemos definir valores padrão para os parâmetros da função, caso o usuário não os envie:
```php
<?php
function saudar(string $nome, string $saudacao = "Olá"): string {
    return "{$saudacao}, {$nome}!\n";
}

echo saudar("Maria"); // Olá, Maria!
echo saudar("João", "Bem-vindo"); // Bem-vindo, João!
```

### 1.3 Passagem por Referência (`&`)
Por padrão, o PHP passa argumentos por valor (cria uma cópia do valor na memória). Para alterar o valor de uma variável diretamente na função, usamos o operador de referência `&`:
```php
<?php
function dobrar(int &$numero): void {
    $numero = $numero * 2;
}

$valor = 10;
dobrar($valor);
echo $valor; // 20 (alterou a variável original)
```

---

## 2. Escopo de Variáveis

O escopo de uma variável define onde ela pode ser lida ou alterada.
-   **Local:** Variáveis criadas dentro de uma função existem apenas lá dentro.
-   **Global:** Variáveis criadas fora das funções. Para acessá-las dentro de uma função, precisamos da palavra-chave `global` ou usar a superglobal `$GLOBALS`.
-   **Estático (`static`):** Variáveis locais em funções que não perdem seu valor quando a função termina de rodar.
```php
<?php
$contador = 0;

function incrementar(): void {
    global $contador; // permite acessar a variável global
    $contador++;
}
```

---

## 3. Modularização (Inclusão de Arquivos)

Para organizar projetos grandes, dividimos o código em vários arquivos e os importamos usando quatro funções nativas:
-   `include "arquivo.php"`: Importa o arquivo. Se o arquivo não existir, exibe um aviso (Warning) e o script continua rodando.
-   `require "arquivo.php"`: Importa o arquivo. Se o arquivo não existir, gera um erro fatal (Fatal Error) e para a execução na hora.
-   `include_once` e `require_once`: Fazem o mesmo que os anteriores, mas impedem que o mesmo arquivo seja importado duas vezes no mesmo fluxo.

*Recomendação:* Use `require_once` para arquivos fundamentais como configurações de banco de dados e arquivos de classes.

---

## 4. Tratamento de Erros e Exceções

Para evitar que o sistema quebre completamente com erros e problemas inesperados, usamos a estrutura `try`, `catch` e `finally`.

```php
<?php
function dividir(int $a, int $b): float {
    if ($b === 0) {
        throw new Exception("Não é possível dividir por zero!");
    }
    return $a / $b;
}

try {
    echo dividir(10, 0);
} catch (Exception $e) {
    // Trata o erro de forma amigável
    echo "Erro detectado: " . $e->getMessage() . "\n";
} finally {
    echo "Operação finalizada.\n";
}
```
Exceções ajudam a lidar com falhas de conexões com banco de dados, arquivos ausentes ou entradas inválidas sem parar o servidor.
