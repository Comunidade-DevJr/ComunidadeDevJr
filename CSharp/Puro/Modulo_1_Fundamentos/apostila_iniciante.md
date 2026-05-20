# 📘 Módulo 1 — Fundamentos do C# | Nível Iniciante

> **Para quem é este nível?** Para quem está começando do zero. Sem pré-requisitos. Vamos aprender os blocos básicos da linguagem C# passo a passo.

---

## 1. Seu Primeiro Programa em C#

Todo programa C# começa com um ponto de entrada. O método `Main` é onde a execução começa.

```csharp
// Programa mínimo em C#
// Toda instrução termina com ponto e vírgula (;)
using System; // Importa o namespace System para usar Console

class Program
{
    static void Main(string[] args)
    {
        // Console.WriteLine imprime uma linha no terminal e pula para a próxima
        Console.WriteLine("Olá, Mundo!");

        // Console.Write imprime sem pular linha
        Console.Write("Digite seu nome: ");

        // Console.ReadLine lê o que o usuário digitar e retorna como string
        string nome = Console.ReadLine();

        // Podemos combinar texto com variáveis usando +
        Console.WriteLine("Bem-vindo, " + nome + "!");

        // Ou usar interpolação de string (mais moderno e legível)
        Console.WriteLine($"Bem-vindo de novo, {nome}!");
    }
}
```

---

## 2. Tipos Primitivos

C# é uma linguagem **fortemente tipada**: toda variável precisa ter um tipo declarado.

```csharp
class TiposPrimitivos
{
    static void Main()
    {
        // int — número inteiro (sem decimais), de -2 bilhões a +2 bilhões
        int idade = 25;
        int temperatura = -10; // pode ser negativo
        Console.WriteLine($"Idade: {idade}, Temperatura: {temperatura}°C");

        // double — número com casas decimais (64 bits, precisão ~15 dígitos)
        double altura = 1.75;
        double pi = 3.14159265358979;
        Console.WriteLine($"Altura: {altura}m, PI: {pi}");

        // decimal — número decimal de alta precisão (ideal para dinheiro!)
        // Note o sufixo 'm' — obrigatório para literais decimal
        decimal preco = 19.99m;
        decimal saldo = 1_000_000.50m; // underscores tornam números grandes legíveis
        Console.WriteLine($"Preço: {preco}, Saldo: {saldo}");

        // string — sequência de caracteres (texto)
        // Sempre entre aspas duplas
        string nome = "Maria";
        string sobrenome = "Silva";
        string nomeCompleto = nome + " " + sobrenome; // concatenação
        Console.WriteLine($"Nome completo: {nomeCompleto}");

        // bool — verdadeiro ou falso (true/false)
        bool estaLogado = true;
        bool temPermissao = false;
        Console.WriteLine($"Logado: {estaLogado}, Permissão: {temPermissao}");

        // char — um único caractere, entre aspas SIMPLES
        char inicial = 'M';
        char simbolo = '@';
        Console.WriteLine($"Inicial: {inicial}, Símbolo: {simbolo}");

        // long — inteiro maior que int (para números muito grandes)
        long populacaoMundial = 8_000_000_000L; // sufixo L = long
        Console.WriteLine($"População: {populacaoMundial}");

        // float — decimal menor que double (32 bits, precisão ~7 dígitos)
        // sufixo f obrigatório
        float percentual = 3.14f;
        Console.WriteLine($"Percentual: {percentual}");

        // byte — número inteiro de 0 a 255
        byte cor = 255; // valor máximo de uma cor RGB
        Console.WriteLine($"Componente de cor: {cor}");
    }
}
```

### Tabela Rápida de Tipos

| Tipo      | Tamanho | Exemplo de Valor       | Uso Típico              |
|-----------|---------|------------------------|-------------------------|
| `int`     | 32 bits | `42`, `-10`            | Contadores, idades      |
| `long`    | 64 bits | `8_000_000_000L`       | IDs grandes, timestamps |
| `double`  | 64 bits | `3.14`                 | Cálculos científicos    |
| `decimal` | 128 bits| `19.99m`               | Dinheiro, finanças      |
| `float`   | 32 bits | `3.14f`                | Gráficos, jogos         |
| `string`  | variável| `"Olá"`                | Texto em geral          |
| `bool`    | 1 bit   | `true`, `false`        | Condições               |
| `char`    | 16 bits | `'A'`                  | Caractere único         |
| `byte`    | 8 bits  | `255`                  | Cores RGB, dados brutos |

---

## 3. A Palavra-chave `var`

`var` deixa o compilador inferir o tipo automaticamente. O tipo ainda é definido em tempo de compilação!

```csharp
class ExemploVar
{
    static void Main()
    {
        // var descobre o tipo pelo valor atribuído
        var nome = "João";        // compilador infere: string
        var idade = 30;           // compilador infere: int
        var preco = 9.99m;        // compilador infere: decimal
        var ativo = true;         // compilador infere: bool

        // var é IDÊNTICO a declarar o tipo explicitamente
        // Não é um tipo dinâmico — o tipo não pode mudar depois!
        // nome = 42; // ERRO! nome é string, não pode receber int

        Console.WriteLine($"Nome: {nome}, Tipo: {nome.GetType().Name}");
        Console.WriteLine($"Idade: {idade}, Tipo: {idade.GetType().Name}");
        Console.WriteLine($"Preço: {preco}, Tipo: {preco.GetType().Name}");
    }
}
```

---

## 4. Operadores Aritméticos

```csharp
class Aritmetica
{
    static void Main()
    {
        int a = 10;
        int b = 3;

        // Operações básicas
        Console.WriteLine($"{a} + {b} = {a + b}");   // 13 (adição)
        Console.WriteLine($"{a} - {b} = {a - b}");   // 7  (subtração)
        Console.WriteLine($"{a} * {b} = {a * b}");   // 30 (multiplicação)
        Console.WriteLine($"{a} / {b} = {a / b}");   // 3  (divisão inteira! descarta resto)
        Console.WriteLine($"{a} % {b} = {a % b}");   // 1  (módulo = resto da divisão)

        // Divisão com double preserva as casas decimais
        double x = 10.0;
        double y = 3.0;
        Console.WriteLine($"{x} / {y} = {x / y}");  // 3.333...

        // Operadores de incremento e decremento
        int contador = 5;
        contador++;            // equivale a: contador = contador + 1
        Console.WriteLine(contador); // 6

        contador--;            // equivale a: contador = contador - 1
        Console.WriteLine(contador); // 5

        // Operadores compostos de atribuição
        int valor = 10;
        valor += 5;  // valor = valor + 5  → 15
        valor -= 3;  // valor = valor - 3  → 12
        valor *= 2;  // valor = valor * 2  → 24
        valor /= 4;  // valor = valor / 4  → 6
        valor %= 4;  // valor = valor % 4  → 2
        Console.WriteLine($"Resultado final: {valor}"); // 2

        // Precedência: multiplicação e divisão antes de soma e subtração
        int resultado = 2 + 3 * 4; // = 2 + 12 = 14 (não 20!)
        Console.WriteLine($"2 + 3 * 4 = {resultado}");

        // Use parênteses para forçar a ordem desejada
        resultado = (2 + 3) * 4; // = 5 * 4 = 20
        Console.WriteLine($"(2 + 3) * 4 = {resultado}");
    }
}
```

---

## 5. Operadores Relacionais (Comparação)

Os operadores relacionais sempre retornam `true` ou `false`.

```csharp
class Comparacao
{
    static void Main()
    {
        int a = 10;
        int b = 20;

        // == igual a         != diferente de
        // >  maior que       <  menor que
        // >= maior ou igual  <= menor ou igual

        Console.WriteLine($"{a} == {b}: {a == b}");  // false
        Console.WriteLine($"{a} != {b}: {a != b}");  // true
        Console.WriteLine($"{a} >  {b}: {a > b}");   // false
        Console.WriteLine($"{a} <  {b}: {a < b}");   // true
        Console.WriteLine($"{a} >= {b}: {a >= b}");  // false
        Console.WriteLine($"{a} <= {b}: {a <= b}");  // true

        // Comparação de strings: use == (compara conteúdo, não referência)
        string s1 = "ola";
        string s2 = "ola";
        Console.WriteLine($"s1 == s2: {s1 == s2}"); // true

        // Cuidado com maiúsculas/minúsculas!
        string s3 = "OLA";
        Console.WriteLine($"s1 == s3: {s1 == s3}"); // false — case-sensitive!
    }
}
```

---

## 6. Operadores Lógicos

Combinam expressões booleanas.

```csharp
class Logica
{
    static void Main()
    {
        bool chovendo = true;
        bool temGuarda = false;

        // && (AND — E): ambos precisam ser true
        bool precisaMolhar = chovendo && !temGuarda;
        Console.WriteLine($"Vai se molhar? {precisaMolhar}"); // true

        // || (OR — OU): pelo menos um precisa ser true
        bool podeSair = !chovendo || temGuarda;
        Console.WriteLine($"Pode sair sem se molhar? {podeSair}"); // false

        // ! (NOT — NÃO): inverte o valor
        Console.WriteLine($"Não está chovendo? {!chovendo}"); // false

        // Exemplo prático com condições compostas
        int idade = 20;
        bool temCarteira = true;

        // Pode dirigir? precisa ter 18+ E ter carteira
        bool podeDirigir = idade >= 18 && temCarteira;
        Console.WriteLine($"Pode dirigir? {podeDirigir}"); // true

        // Curto-circuito: && para na primeira expressão false
        // || para na primeira expressão true
        // Isso é eficiente e evita erros (ex: checar null antes de acessar objeto)
        string texto = null;
        bool temConteudo = texto != null && texto.Length > 0;
        Console.WriteLine($"Tem conteúdo? {temConteudo}"); // false (sem NullReferenceException!)
    }
}
```

---

## 7. Estrutura `if` / `else`

```csharp
class Condicional
{
    static void Main()
    {
        Console.Write("Digite sua idade: ");
        // int.Parse converte a string lida para inteiro
        int idade = int.Parse(Console.ReadLine());

        // if simples
        if (idade >= 18)
        {
            Console.WriteLine("Você é maior de idade.");
        }

        // if / else
        if (idade >= 18)
        {
            Console.WriteLine("Acesso liberado!");
        }
        else
        {
            Console.WriteLine("Acesso negado. Menor de idade.");
        }

        // if / else if / else — múltiplas condições
        if (idade < 12)
        {
            Console.WriteLine("Criança");
        }
        else if (idade < 18)
        {
            Console.WriteLine("Adolescente");
        }
        else if (idade < 60)
        {
            Console.WriteLine("Adulto");
        }
        else
        {
            Console.WriteLine("Idoso");
        }
    }
}
```

---

## 8. Exercício Prático Completo

Vamos juntar tudo que aprendemos num mini-sistema de calculadora:

```csharp
using System;

class Calculadora
{
    static void Main()
    {
        Console.WriteLine("=== Calculadora Básica ===\n");

        Console.Write("Digite o primeiro número: ");
        double num1 = double.Parse(Console.ReadLine());

        Console.Write("Digite o operador (+, -, *, /): ");
        string operador = Console.ReadLine();

        Console.Write("Digite o segundo número: ");
        double num2 = double.Parse(Console.ReadLine());

        double resultado;
        bool operacaoValida = true;

        if (operador == "+")
        {
            resultado = num1 + num2;
        }
        else if (operador == "-")
        {
            resultado = num1 - num2;
        }
        else if (operador == "*")
        {
            resultado = num1 * num2;
        }
        else if (operador == "/")
        {
            if (num2 == 0)
            {
                Console.WriteLine("Erro: Divisão por zero não é permitida!");
                return; // sai do método Main
            }
            resultado = num1 / num2;
        }
        else
        {
            Console.WriteLine($"Operador '{operador}' não reconhecido.");
            operacaoValida = false;
            resultado = 0;
        }

        if (operacaoValida)
        {
            // :F2 formata com 2 casas decimais
            Console.WriteLine($"\n{num1} {operador} {num2} = {resultado:F2}");
        }
    }
}
```

---

## 📝 Resumo do Nível Iniciante

| Conceito               | O que você aprendeu                              |
|------------------------|--------------------------------------------------|
| `Console.WriteLine`    | Exibir texto no terminal                        |
| `Console.ReadLine`     | Ler entrada do usuário                          |
| Tipos primitivos       | int, double, decimal, string, bool, char        |
| `var`                  | Inferência de tipo pelo compilador              |
| Operadores aritméticos | +, -, *, /, %, ++, --                           |
| Operadores relacionais | ==, !=, >, <, >=, <=                            |
| Operadores lógicos     | &&, \|\|, !                                     |
| `if` / `else`          | Tomar decisões no código                        |

> **Próximo passo:** [Nível Intermediário](./apostila_intermediario.md) — Conversões de tipo, métodos de string, DateTime e muito mais!
