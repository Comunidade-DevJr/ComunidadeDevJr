# Apostila Módulo 2: Controle de Fluxo e Coleções

Neste módulo, você aprenderá a guiar a execução do seu programa C# usando estruturas condicionais e de repetição, além de organizar múltiplos dados na memória através de arrays e coleções dinâmicas genéricas.

---

## 1. Estruturas Condicionais

As condicionais permitem que o programa decida quais instruções executar com base em testes lógicos.

### 1.1 O Clássico `if-else`
```csharp
int idade = 18;

if (idade >= 18)
{
    Console.WriteLine("Você é maior de idade.");
}
else if (idade >= 16)
{
    Console.WriteLine("Você pode votar (opcional).");
}
else
{
    Console.WriteLine("Você é menor de idade.");
}
```

### 1.2 Estrutura `switch`
Útil para testar uma variável contra múltiplos valores constantes.
```csharp
string opcao = "LISTAR";

switch (opcao)
{
    case "ADICIONAR":
        Console.WriteLine("Adicionando item...");
        break;
    case "LISTAR":
        Console.WriteLine("Listando itens...");
        break;
    case "REMOVER":
        Console.WriteLine("Removendo item...");
        break;
    default:
        Console.WriteLine("Comando inválido.");
        break;
}
```

### 1.3 Expressões `switch` (C# Moderno)
No C# moderno, podemos usar o `switch` como uma expressão que retorna um valor diretamente. A sintaxe é muito mais limpa e usa o caractere `_` como padrão (equivalente ao `default`).
```csharp
int codigoStatus = 200;

string mensagem = codigoStatus switch
{
    200 => "Sucesso",
    404 => "Não Encontrado",
    500 => "Erro Interno no Servidor",
    _ => "Código Desconhecido"
};

Console.WriteLine($"Status: {mensagem}");
```

---

## 2. Laços de Repetição (Loops)

### 2.1 Loops `for` e `while`
- `for`: Usado quando sabemos previamente o número de repetições.
- `while`: Executa o bloco de código enquanto a condição lógica for verdadeira.
- `do-while`: Garante que o bloco de código seja executado pelo menos uma vez antes de validar a condição lógica.

```csharp
// Loop For
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine($"Contagem: {i}");
}

// Loop While
int contador = 5;
while (contador > 0)
{
    Console.WriteLine($"Decrementando: {contador}");
    contador--;
}

// Loop Do-While
int n = 0;
do
{
    Console.WriteLine("Executa uma vez.");
} while (n > 0);
```

### 2.2 O Loop `foreach`
O loop `foreach` é a forma padrão e mais segura em C# para iterar sobre os elementos de um array ou de qualquer coleção genérica. Ele evita erros de índice fora do limite (out of bounds).
```csharp
string[] nomes = { "Ana", "Carlos", "Beatriz" };

foreach (string nome in nomes)
{
    Console.WriteLine($"Olá, {nome}!");
}
```

---

## 3. Arrays e Coleções Genéricas (`System.Collections.Generic`)

### 3.1 Arrays (Vetores e Matrizes)
Arrays têm tamanho fixo definido no momento de sua criação.
```csharp
// Declaração de vetor de tamanho 5
int[] numeros = new int[5];
numeros[0] = 10;
numeros[1] = 20;

// Inicialização direta
double[] precos = { 10.90, 4.50, 99.90 };
```

### 3.2 Listas Genéricas (`List<T>`)
Diferente dos arrays, as listas genéricas crescem e diminuem dinamicamente na memória conforme itens são adicionados ou removidos.
```csharp
List<string> linguagens = new List<string>();

// Adicionar elementos
linguagens.Add("C#");
linguagens.Add("PHP");
linguagens.Add("Python");

// Remover elementos
linguagens.Remove("PHP");

// Verificar quantidade
int quantidade = linguagens.Count; // Retorna 2

// Acesso por índice
string primeira = linguagens[0]; // "C#"
```

### 3.3 Dicionários Genéricos (`Dictionary<TKey, TValue>`)
Estruturas de dados baseadas em chaves e valores. Permitem buscar elementos rapidamente informando a chave correspondente.
```csharp
Dictionary<string, string> siglasEstados = new Dictionary<string, string>();

siglasEstados.Add("SP", "São Paulo");
siglasEstados.Add("RJ", "Rio de Janeiro");

// Acessando um valor
string estado = siglasEstados["SP"]; // "São Paulo"

// Verificando existência de uma chave de forma segura
if (siglasEstados.ContainsKey("MG"))
{
    Console.WriteLine(siglasEstados["MG"]);
}
```
