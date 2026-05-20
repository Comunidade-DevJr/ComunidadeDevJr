# Apostila Módulo 4: LINQ e C# Moderno

Neste módulo, você aprenderá as ferramentas mais expressivas do C#: o **LINQ (Language Integrated Query)** para consultas de dados declarativas, expressões lambda e recursos da sintaxe moderna do C# (como records, pattern matching avançado e nullability).

---

## 1. Delegados e Expressões Lambda

### 1.1 O que são Delegados (Delegates)?
Um delegado é um tipo que representa referências a métodos com uma lista de parâmetros e tipo de retorno específicos. O .NET possui delegados prontos na biblioteca padrão:
- `Action<T>`: Um método que recebe parâmetros mas **não retorna valor** (retorna `void`).
- `Func<T, TResult>`: Um método que recebe parâmetros e **retorna um valor** do tipo `TResult`.

### 1.2 Expressões Lambda (`=>`)
Expressões lambda são métodos anônimos de sintaxe curta que podem ser usados para criar delegados ou árvores de expressão.
```csharp
// Action que recebe uma string e escreve no console
Action<string> exibirMsg = mensagem => Console.WriteLine(mensagem);
exibirMsg("Olá via Action!");

// Func que recebe um inteiro e retorna o seu quadrado
Func<int, int> calcularQuadrado = x => x * x;
int resultado = calcularQuadrado(5); // 25
```

---

## 2. LINQ (Language Integrated Query)

O LINQ permite consultar coleções na memória (como listas e arrays) de maneira declarativa, muito parecida com consultas SQL. Existem duas sintaxes: a sintaxe de consulta (Query Syntax) e a sintaxe de método (Method Syntax - mais popular).

```csharp
var numeros = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// 2.1 Filtrar com Where (Números pares)
var pares = numeros.Where(n => n % 2 == 0); // Vira { 2, 4, 6, 8, 10 }

// 2.2 Transformar com Select (Multiplicar por 10)
var multiplicados = numeros.Select(n => n * 10); // Vira { 10, 20, 30, ... }

// 2.3 Ordenar com OrderBy
var ordenados = numeros.OrderByDescending(n => n);

// 2.4 Buscar Primeiro Elemento com FirstOrDefault
int primeiroParMaiorQue5 = numeros.FirstOrDefault(n => n % 2 == 0 && n > 5); // 6

// 2.5 Converter para Lista Física com ToList()
List<int> listaFinal = numeros.Where(n => n > 5).ToList();
```

---

## 3. C# Moderno (C# 9.0 a 12.0+)

### 3.1 Records (`record`)
Records são classes com comportamento voltado à **imutabilidade** e comparação por valor (e não por referência de memória). São perfeitos para DTOs (Data Transfer Objects).

```csharp
// Declaração de record posicional em uma única linha
public record FuncionarioDto(string Nome, string Cargo, decimal Salario);

// Instanciamento
var func1 = new FuncionarioDto("Ana", "Dev", 5000);
var func2 = new FuncionarioDto("Ana", "Dev", 5000);

// Comparação por valor (retorna true, pois os dados internos são iguais)
bool saoIguais = (func1 == func2); 

// Criando cópia com alteração de propriedade usando a palavra "with"
var funcPromovido = func1 with { Cargo = "Dev Pleno", Salario = 7000 };
```

### 3.2 Pattern Matching Avançado
Permite testar e extrair dados de estruturas de forma fluida.
```csharp
public record Pedido(decimal Valor, bool EClientePremium);

decimal CalcularDesconto(Pedido pedido) => pedido switch
{
    // Verifica propriedades específicas do objeto
    { EClientePremium: true, Valor: >= 100M } => pedido.Valor * 0.2M, // 20%
    { EClientePremium: true } => pedido.Valor * 0.1M,                 // 10%
    { Valor: >= 200M } => pedido.Valor * 0.05M,                       // 5%
    _ => 0M
};
```

### 3.3 Nullable Reference Types
Por padrão no C# moderno, o compilador avisa se você tentar atribuir `null` a tipos de referência comuns para evitar o erro clássico de `NullReferenceException`. Para declarar que uma variável pode conter nulo, use o caractere `?`.

```csharp
string nomeObrigatorio = "Dev Jr"; // Não pode ser nula
// nomeObrigatorio = null; -> Gera aviso (warning) do compilador

string? nomeOpcional = null; // Permitido!
```
