# Apostila Módulo 4: Programação Orientada a Objetos (POO) no PHP

A Programação Orientada a Objetos é o paradigma principal utilizado para estruturar aplicações empresariais e frameworks no mercado de trabalho de PHP (como Laravel e Symfony).

---

## 1. Classes, Atributos e Métodos

Uma **Classe** funciona como uma "planta" ou molde. Um **Objeto** é uma instância física gerada a partir desse molde.

```php
<?php
declare(strict_types=1);

class Carro {
    // Atributos (características)
    public string $marca;
    public string $modelo;

    // Construtor (método executado ao criar o objeto)
    public function __construct(string $marca, string $modelo) {
        $this->marca = $marca;
        $this->modelo = $modelo;
    }

    // Método (comportamento)
    public function acelerar(): string {
        return "O {$this->modelo} está acelerando! Vrum!\n";
    }
}

// Instanciando o objeto
$meuCarro = new Carro("Toyota", "Corolla");
echo $meuCarro->acelerar();
```

---

## 2. Constructor Property Promotion (PHP 8.0+)

O PHP 8 introduziu o **Constructor Property Promotion**, uma sintaxe muito mais limpa que permite definir e inicializar atributos diretamente nos argumentos do construtor:

```php
<?php
// Sintaxe moderna do PHP 8:
class Usuario {
    public function __construct(
        public string $nome,
        public string $email,
        private string $senha
    ) {}
    // Os atributos $nome, $email e $senha são gerados e populados automaticamente!
}
```

---

## 3. Visibilidade (Encapsulamento)

Os modificadores de acesso controlam quem pode ler ou alterar os atributos e métodos de uma classe:
-   **`public`:** Pode ser acessado por qualquer parte do código (fora e dentro da classe).
-   **`private`:** Pode ser acessado **apenas** por métodos declarados dentro da própria classe.
-   **`protected`:** Pode ser acessado por métodos da própria classe e por classes filhas (herança).

Para expor dados protegidos/privados com segurança, usamos os métodos **Getters** e **Setters**:
```php
<?php
class ContaBancaria {
    private float $saldo = 0.0;

    // Getter (permite apenas a leitura do saldo)
    public function getSaldo(): float {
        return $this->saldo;
    }

    // Setter (permite alterar o saldo com validações prévias)
    public function depositar(float $valor): void {
        if ($valor > 0) {
            $this->saldo += $valor;
        }
    }
}
```

---

## 4. Herança e Namespaces

### 4.1 Herança
Herança permite criar uma nova classe que herda os atributos e métodos de outra classe (reutilização de código), estendendo seu comportamento.
```php
<?php
class Animal {
    public function __construct(public string $nome) {}

    public function emitirSom(): string {
        return "Som genérico.\n";
    }
}

// Cachorro herda de Animal
class Cachorro extends Animal {
    // Sobrescrita de Método (Polimorfismo)
    public function emitirSom(): string {
        return "Au Au!\n";
    }
}

$dog = new Cachorro("Rex");
echo $dog->emitirSom(); // Au Au!
```

### 4.2 Namespaces
Namespaces funcionam como "pastas virtuais" para o código, organizando classes e evitando colisões de nomes (caso duas classes possuam o mesmo nome em arquivos diferentes).
```php
<?php
namespace App\Modelos;

class Produto {
    // Código da classe...
}
```
Para usar essa classe em outro arquivo:
```php
<?php
use App\Modelos\Produto;

$prod = new Produto();
```
