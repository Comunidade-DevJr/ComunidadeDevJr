# 📗 Módulo 1 — Fundamentos do C# | Nível Intermediário

> **Para quem é este nível?** Você já conhece os tipos básicos e operadores. Agora vamos dominar conversões de tipo, manipulação de strings, datas e recursos modernos do C#.

---

## 1. Conversões de Tipo

### 1.1 `Parse` — Converte string para tipo numérico

```csharp
using System;
using System.Globalization;

class Conversoes
{
    static void Main()
    {
        // Parse: converte string para o tipo desejado
        // ATENÇÃO: lança exceção se a string for inválida!
        int numero = int.Parse("42");
        double pi = double.Parse("3.14");
        bool ativo = bool.Parse("true");
        DateTime data = DateTime.Parse("2024-01-15");

        Console.WriteLine($"int: {numero}, double: {pi}, bool: {ativo}");
        Console.WriteLine($"Data: {data:dd/MM/yyyy}");

        // Parse com cultura específica (importante para decimais com vírgula)
        double valorBr = double.Parse("3,14", new CultureInfo("pt-BR"));
        double valorUs = double.Parse("3.14", CultureInfo.InvariantCulture);
        Console.WriteLine($"BR: {valorBr}, US: {valorUs}");
    }
}
```

### 1.2 `Convert` — Conversão mais flexível

```csharp
class UsandoConvert
{
    static void Main()
    {
        // Convert lida com null (retorna 0/false/""/"" em vez de lançar exceção)
        string valorNulo = null;
        int resultado = Convert.ToInt32(valorNulo); // retorna 0, não lança erro
        Console.WriteLine($"Convert null para int: {resultado}");

        // Convert entre tipos numéricos
        double d = 9.99;
        int i = Convert.ToInt32(d);    // arredonda para 10 (diferente de cast!)
        int j = (int)d;                // trunca para 9 (cast perde a parte decimal)
        Console.WriteLine($"Convert: {i}, Cast: {j}");

        // Conversão de bool para int e vice-versa
        bool ligado = true;
        int flag = Convert.ToInt32(ligado); // 1
        bool voltou = Convert.ToBoolean(1); // true
        Console.WriteLine($"bool→int: {flag}, int→bool: {voltou}");
    }
}
```

### 1.3 `TryParse` — Conversão Segura (Sem Exceções)

Este é o método preferido em aplicações reais, pois não lança exceção:

```csharp
class TryParseSeguro
{
    static void Main()
    {
        string[] entradas = { "42", "abc", "3.14", "", null, "100" };

        foreach (string entrada in entradas)
        {
            // TryParse retorna bool (sucesso?) e preenche a variável via out
            if (int.TryParse(entrada, out int numero))
            {
                Console.WriteLine($"✅ '{entrada}' → {numero}");
            }
            else
            {
                Console.WriteLine($"❌ '{entrada}' não é um int válido");
            }
        }

        // Uso prático: validar input do usuário
        Console.Write("\nDigite um número: ");
        string input = Console.ReadLine();

        if (int.TryParse(input, out int valor))
        {
            Console.WriteLine($"Você digitou o número {valor}");
            Console.WriteLine($"O dobro é {valor * 2}");
        }
        else
        {
            Console.WriteLine("Isso não é um número válido!");
        }
    }
}
```

---

## 2. Métodos de String

Strings em C# são **imutáveis** — toda operação cria uma nova string.

```csharp
class MetodosString
{
    static void Main()
    {
        string texto = "  Olá, Mundo!  ";

        // Trim — remove espaços do início e fim
        string limpo = texto.Trim();
        Console.WriteLine($"Original: '{texto}'");
        Console.WriteLine($"Trim:     '{limpo}'");

        // TrimStart / TrimEnd — remove de um lado só
        Console.WriteLine($"TrimStart: '{texto.TrimStart()}'");
        Console.WriteLine($"TrimEnd:   '{texto.TrimEnd()}'");

        // ToUpper / ToLower — maiúsculas / minúsculas
        Console.WriteLine($"Upper: '{limpo.ToUpper()}'");
        Console.WriteLine($"Lower: '{limpo.ToLower()}'");

        // Replace — substitui todas as ocorrências
        string substituido = limpo.Replace("Mundo", "C#");
        Console.WriteLine($"Replace: '{substituido}'");

        // Contains — verifica se contém uma substring
        bool contem = limpo.Contains("Olá");
        Console.WriteLine($"Contém 'Olá'? {contem}");

        // StartsWith / EndsWith
        Console.WriteLine($"Começa com 'Olá'? {limpo.StartsWith("Olá")}");
        Console.WriteLine($"Termina com '!'? {limpo.EndsWith("!")}");

        // Split — divide a string em um array
        string csv = "João,30,São Paulo,Desenvolvedor";
        string[] partes = csv.Split(',');
        Console.WriteLine($"\nSplit de CSV ({partes.Length} partes):");
        foreach (string parte in partes)
        {
            Console.WriteLine($"  → '{parte}'");
        }

        // IndexOf — posição da primeira ocorrência (-1 se não encontrar)
        int pos = limpo.IndexOf("Mundo");
        Console.WriteLine($"\nPosição de 'Mundo': {pos}");

        // Substring — extrai parte da string
        string sub = limpo.Substring(5, 5); // começa no índice 5, pega 5 chars
        Console.WriteLine($"Substring(5,5): '{sub}'");

        // Length — comprimento da string
        Console.WriteLine($"Comprimento: {limpo.Length}");

        // PadLeft / PadRight — adiciona espaços (útil para alinhar colunas)
        string nome = "Ana";
        Console.WriteLine($"|{nome.PadLeft(10)}|"); // alinha à direita
        Console.WriteLine($"|{nome.PadRight(10)}|"); // alinha à esquerda

        // string.Join — junta array de strings
        string[] nomes = { "Ana", "Bruno", "Carlos" };
        string resultado = string.Join(", ", nomes);
        Console.WriteLine($"Join: {resultado}");

        // string.IsNullOrEmpty / IsNullOrWhiteSpace
        Console.WriteLine($"IsNullOrEmpty(''): {string.IsNullOrEmpty("")}");       // true
        Console.WriteLine($"IsNullOrWhiteSpace('  '): {string.IsNullOrWhiteSpace("  ")}"); // true
    }
}
```

---

## 3. Interpolação de String Avançada

```csharp
class InterpolacaoAvancada
{
    static void Main()
    {
        decimal preco = 1234.567m;
        DateTime hoje = DateTime.Now;
        double percentual = 0.1523;
        int numero = 42;

        // Especificadores de formato
        Console.WriteLine($"Moeda:        {preco:C2}");      // R$ 1.234,57
        Console.WriteLine($"Fixo 2 dec:   {preco:F2}");      // 1234,57
        Console.WriteLine($"Científico:   {preco:E2}");      // 1,23E+003
        Console.WriteLine($"Porcentagem:  {percentual:P1}"); // 15,2%
        Console.WriteLine($"Inteiro:      {numero:D5}");     // 00042
        Console.WriteLine($"Hexadecimal:  {numero:X}");      // 2A

        // Formatos de data
        Console.WriteLine($"Data curta:   {hoje:d}");        // 20/01/2024
        Console.WriteLine($"Data longa:   {hoje:D}");        // sábado, 20 de janeiro de 2024
        Console.WriteLine($"Hora:         {hoje:t}");        // 14:35
        Console.WriteLine($"Data e hora:  {hoje:dd/MM/yyyy HH:mm}");

        // Alinhamento dentro da interpolação
        // {expressão,largura:formato}
        // Largura positiva = alinha à direita, negativa = à esquerda
        Console.WriteLine("\n--- Relatório ---");
        Console.WriteLine($"{"Produto",-20} {"Preço",10}");
        Console.WriteLine($"{"Notebook",-20} {2999.99m,10:C2}");
        Console.WriteLine($"{"Mouse",-20} {89.90m,10:C2}");
        Console.WriteLine($"{"Teclado",-20} {149.99m,10:C2}");
    }
}
```

---

## 4. DateTime — Trabalhando com Datas

```csharp
class TrabalhandoComDatas
{
    static void Main()
    {
        // Criando datas
        DateTime agora = DateTime.Now;          // data e hora local atual
        DateTime hoje = DateTime.Today;         // apenas a data de hoje (hora = 00:00)
        DateTime utcAgora = DateTime.UtcNow;    // hora UTC (internacional)
        DateTime dataEspecifica = new DateTime(2024, 1, 15, 10, 30, 0); // ano, mês, dia, h, min, s

        Console.WriteLine($"Agora:    {agora:dd/MM/yyyy HH:mm:ss}");
        Console.WriteLine($"Hoje:     {hoje:dd/MM/yyyy}");
        Console.WriteLine($"UTC:      {utcAgora:dd/MM/yyyy HH:mm:ss}");
        Console.WriteLine($"Especif.: {dataEspecifica:dd/MM/yyyy HH:mm}");

        // Propriedades de DateTime
        Console.WriteLine($"\nAno: {agora.Year}, Mês: {agora.Month}, Dia: {agora.Day}");
        Console.WriteLine($"Hora: {agora.Hour}, Min: {agora.Minute}, Seg: {agora.Second}");
        Console.WriteLine($"Dia da semana: {agora.DayOfWeek}");
        Console.WriteLine($"Dia do ano: {agora.DayOfYear}");

        // Operações com datas usando AddXxx()
        DateTime amanha = hoje.AddDays(1);
        DateTime semanaPassada = hoje.AddDays(-7);
        DateTime proximoMes = hoje.AddMonths(1);
        DateTime anoQueVem = hoje.AddYears(1);

        Console.WriteLine($"\nAmanhã: {amanha:dd/MM/yyyy}");
        Console.WriteLine($"Semana passada: {semanaPassada:dd/MM/yyyy}");

        // Diferença entre datas com TimeSpan
        DateTime nascimento = new DateTime(1990, 5, 15);
        TimeSpan diferenca = hoje - nascimento;
        int idadeAproximada = (int)(diferenca.TotalDays / 365.25);
        Console.WriteLine($"\nDias vividos: {diferenca.Days}");
        Console.WriteLine($"Idade aproximada: {idadeAproximada} anos");

        // Comparação de datas
        Console.WriteLine($"\n{dataEspecifica} está no passado? {dataEspecifica < agora}");

        // Parse de string para DateTime
        DateTime dataParsed = DateTime.Parse("2024-03-25");
        Console.WriteLine($"Data parseada: {dataParsed:dd/MM/yyyy}");

        // TryParse — mais seguro
        if (DateTime.TryParse("25/12/2024", out DateTime natal))
        {
            Console.WriteLine($"Natal: {natal:dd/MM/yyyy}");
        }
    }
}
```

---

## 5. Nullable Types e Operador Null-Coalescing

```csharp
class NullableTypes
{
    static void Main()
    {
        // Tipos de valor (int, double, bool, DateTime) não podem ser null por padrão
        // Para permitir null, adicione '?' ao tipo
        int? idadeNullable = null;
        double? salarioNullable = null;
        DateTime? dataContratacaoNullable = null;

        Console.WriteLine($"Idade é null? {idadeNullable == null}");       // true
        Console.WriteLine($"Idade tem valor? {idadeNullable.HasValue}");  // false

        idadeNullable = 25;
        Console.WriteLine($"Idade tem valor? {idadeNullable.HasValue}");  // true
        Console.WriteLine($"Valor da idade: {idadeNullable.Value}");      // 25

        // Operador null-coalescing (??) — valor padrão quando null
        int idadeFinal = idadeNullable ?? 0;         // se null, usa 0
        double salario = salarioNullable ?? 1412.00; // salário mínimo padrão

        Console.WriteLine($"\nIdade final: {idadeFinal}");
        Console.WriteLine($"Salário: {salario:C2}");

        // Operador ??= — atribui se a variável for null
        string mensagem = null;
        mensagem ??= "Sem mensagem"; // atribui "Sem mensagem" pois mensagem é null
        Console.WriteLine($"Mensagem: {mensagem}");

        mensagem ??= "Outra mensagem"; // NÃO atribui pois mensagem já tem valor
        Console.WriteLine($"Mensagem: {mensagem}"); // ainda "Sem mensagem"

        // Operador null-conditional (?.) — acesso seguro a membros
        string nome = null;
        int? comprimento = nome?.Length; // não lança exceção, retorna null
        Console.WriteLine($"\nComprimento de null: {comprimento}"); // null exibido como ""

        string nomeValido = "Carlos";
        int? comp2 = nomeValido?.Length;
        Console.WriteLine($"Comprimento de '{nomeValido}': {comp2}"); // 6

        // Encadeamento de null-conditional
        // Acessa propriedades em cadeia sem NullReferenceException
        string resultado = nome?.Trim()?.ToUpper() ?? "Nome não informado";
        Console.WriteLine($"\nResultado: {resultado}");
    }
}
```

---

## 6. Exemplo Prático: Cadastro de Usuário com Validação

```csharp
using System;

class CadastroUsuario
{
    static void Main()
    {
        Console.WriteLine("=== Cadastro de Usuário ===\n");

        // Nome
        string nome;
        do
        {
            Console.Write("Nome completo: ");
            nome = Console.ReadLine()?.Trim();
        } while (string.IsNullOrWhiteSpace(nome));

        // Idade com validação
        int idade;
        Console.Write("Idade: ");
        while (!int.TryParse(Console.ReadLine(), out idade) || idade < 0 || idade > 150)
        {
            Console.Write("Idade inválida. Digite um número entre 0 e 150: ");
        }

        // Data de nascimento
        DateTime? dataNasc = null;
        Console.Write("Data de nascimento (dd/MM/yyyy) ou Enter para pular: ");
        string inputData = Console.ReadLine();
        if (!string.IsNullOrWhiteSpace(inputData))
        {
            if (DateTime.TryParseExact(inputData, "dd/MM/yyyy",
                System.Globalization.CultureInfo.InvariantCulture,
                System.Globalization.DateTimeStyles.None, out DateTime dn))
            {
                dataNasc = dn;
            }
        }

        // Exibir resumo
        Console.WriteLine("\n--- Resumo do Cadastro ---");
        Console.WriteLine($"Nome:      {nome.ToUpper()}");
        Console.WriteLine($"Idade:     {idade} anos");
        Console.WriteLine($"Nascimento:{(dataNasc.HasValue ? dataNasc.Value.ToString("dd/MM/yyyy") : "Não informado")}");
        Console.WriteLine($"Cadastro:  {DateTime.Now:dd/MM/yyyy HH:mm}");

        // Validação de faixa etária
        string faixa = idade switch
        {
            < 12 => "Criança",
            < 18 => "Adolescente",
            < 60 => "Adulto",
            _    => "Idoso"
        };
        Console.WriteLine($"Faixa:     {faixa}");
    }
}
```

---

## 📝 Resumo do Nível Intermediário

| Conceito             | O que você aprendeu                                       |
|----------------------|------------------------------------------------------------|
| `Parse`              | Converte string → tipo (lança exceção se inválido)         |
| `Convert`            | Conversão flexível, trata null                            |
| `TryParse`           | Conversão segura, retorna bool sem lançar exceção         |
| Métodos de string    | Trim, Replace, Split, Contains, Join, PadLeft, etc.       |
| Interpolação avançada| Formatos :C2, :F2, :P1, alinhamento com largura          |
| `DateTime`           | Criar, formatar, operar e comparar datas                  |
| Nullable types `?`   | Tipos de valor que podem ser null                         |
| Operador `??`        | Valor padrão quando null                                  |
| Operador `?.`        | Acesso seguro a membros de null                           |

> **Próximo passo:** [Nível Avançado](./apostila_avancado.md) — Span<T>, Encoding, BigInteger, performance e operações de baixo nível!
