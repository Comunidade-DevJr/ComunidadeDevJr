# Módulo 3 — POO Avançada | Nível Intermediário

> **Comunidade DevJr** · C# do Zero ao Profissional  
> Pré-requisito: Módulo 3 – Iniciante (Classes, Herança, Encapsulamento)

---

## Sumário

1. [Interfaces — Sintaxe e Implementação](#1-interfaces--sintaxe-e-implementação)
2. [Implementação Explícita de Interface](#2-implementação-explícita-de-interface)
3. [Implementação Múltipla de Interfaces](#3-implementação-múltipla-de-interfaces)
4. [Classes Abstratas vs Interfaces](#4-classes-abstratas-vs-interfaces)
5. [Polimorfismo com `List<Animal>`](#5-polimorfismo-com-listanimal)
6. [`sealed class` — Bloqueando a Herança](#6-sealed-class--bloqueando-a-herança)
7. [`partial class` — Dividindo em Arquivos](#7-partial-class--dividindo-em-arquivos)
8. [Extension Methods para `string` e `IEnumerable`](#8-extension-methods-para-string-e-ienumerable)
9. [`IComparable<T>` — Ordenação Customizada](#9-icomparablet--ordenação-customizada)
10. [`IComparer<T>` — Comparador Separado](#10-icomparert--comparador-separado)

---

## 1. Interfaces — Sintaxe e Implementação

Uma **interface** define um contrato: ela lista **o que** uma classe deve fazer, mas não **como** fazer. A partir do C# 8, interfaces podem ter membros com implementação padrão (*default interface members*), mas o uso principal ainda é definir contratos.

```csharp
// ✅ Declaração de interface
public interface IAnimal
{
    // Propriedades (apenas assinatura)
    string Nome { get; }
    int    Idade { get; set; }

    // Métodos (sem corpo)
    void   EmitirSom();
    string Descrever();

    // Método com implementação padrão (C# 8+)
    void Respirar() => Console.WriteLine($"{Nome} está respirando...");
}

// ✅ Classe implementando a interface
public class Cachorro : IAnimal
{
    public string Nome  { get; }
    public int    Idade { get; set; }

    public Cachorro(string nome, int idade)
    {
        Nome  = nome;
        Idade = idade;
    }

    public void   EmitirSom()  => Console.WriteLine($"{Nome}: Au au!");
    public string Descrever()  => $"Cachorro | Nome: {Nome} | Idade: {Idade} anos";
}

// ✅ Programa principal
var dog = new Cachorro("Rex", 3);
dog.EmitirSom();            // Rex: Au au!
dog.Respirar();             // Rex está respirando...  (método padrão da interface)
Console.WriteLine(dog.Descrever()); // Cachorro | Nome: Rex | Idade: 3 anos
```

> **Regra de ouro:** A classe que implementa uma interface é obrigada a fornecer corpo para todos os membros que **não** possuem implementação padrão.

---

## 2. Implementação Explícita de Interface

Quando duas interfaces têm membros com o mesmo nome, ou quando você não quer expor um método diretamente no tipo, use a **implementação explícita**.

```csharp
public interface IImprimivel
{
    void Imprimir();
}

public interface IExportavel
{
    void Imprimir(); // mesmo nome, semântica diferente
}

public class Relatorio : IImprimivel, IExportavel
{
    public string Titulo { get; set; } = "Relatório de Vendas";

    // Implementação explícita — só acessível via interface
    void IImprimivel.Imprimir()
    {
        Console.WriteLine($"[IMPRESSORA] {Titulo}");
    }

    void IExportavel.Imprimir()
    {
        Console.WriteLine($"[PDF/EXPORT] {Titulo}");
    }
}

// Como usar:
var rel = new Relatorio();

// rel.Imprimir(); ← ERRO de compilação! Não acessível diretamente.

IImprimivel imprimivel = rel;
imprimivel.Imprimir();  // [IMPRESSORA] Relatório de Vendas

IExportavel exportavel = rel;
exportavel.Imprimir();  // [PDF/EXPORT] Relatório de Vendas
```

---

## 3. Implementação Múltipla de Interfaces

C# não tem herança múltipla de **classes**, mas permite implementar **quantas interfaces quiser**.

```csharp
public interface IAutenticavel
{
    bool Autenticar(string senha);
}

public interface ILogavel
{
    void RegistrarLog(string mensagem);
}

public interface INotificavel
{
    void EnviarNotificacao(string destino, string mensagem);
}

// Classe implementa 3 interfaces ao mesmo tempo
public class UsuarioAdmin : IAutenticavel, ILogavel, INotificavel
{
    private readonly string _senhaHash;
    private readonly List<string> _logs = new();

    public string Nome { get; }

    public UsuarioAdmin(string nome, string senha)
    {
        Nome      = nome;
        _senhaHash = senha.GetHashCode().ToString(); // simplificado
    }

    public bool Autenticar(string senha)
    {
        bool ok = _senhaHash == senha.GetHashCode().ToString();
        RegistrarLog(ok ? "Login bem-sucedido" : "Falha de login");
        return ok;
    }

    public void RegistrarLog(string mensagem)
    {
        var entrada = $"[{DateTime.Now:HH:mm:ss}] {Nome}: {mensagem}";
        _logs.Add(entrada);
        Console.WriteLine(entrada);
    }

    public void EnviarNotificacao(string destino, string mensagem)
    {
        RegistrarLog($"Notificação enviada para {destino}: {mensagem}");
        Console.WriteLine($"📧 Para: {destino} → {mensagem}");
    }

    public IReadOnlyList<string> ObterLogs() => _logs.AsReadOnly();
}

// Uso polimórfico por interface
static void ProcessarAutenticacao(IAutenticavel entidade, string senha)
{
    bool resultado = entidade.Autenticar(senha);
    Console.WriteLine(resultado ? "✅ Acesso permitido" : "❌ Acesso negado");
}

var admin = new UsuarioAdmin("Sérgio", "minhasenha123");
ProcessarAutenticacao(admin, "minhasenha123"); // ✅ Acesso permitido
ProcessarAutenticacao(admin, "senhaerrada");   // ❌ Acesso negado

admin.EnviarNotificacao("equipe@empresa.com", "Deploy realizado com sucesso!");
```

---

## 4. Classes Abstratas vs Interfaces

| Característica | `abstract class` | `interface` |
|---|---|---|
| Herança múltipla | ❌ Apenas uma | ✅ Ilimitadas |
| Construtores | ✅ Pode ter | ❌ Não pode |
| Campos (fields) | ✅ Pode ter | ❌ Não pode |
| Modificadores de acesso | ✅ Qualquer | ⚠️ `public` por padrão |
| Implementação padrão | ✅ Sim (métodos virtuais) | ⚠️ Sim (C# 8+, limitado) |
| Estado (dados) | ✅ Pode armazenar | ❌ Sem estado próprio |
| Quando usar | Compartilhar código base comum | Definir contrato/capacidade |

### Exemplo comparativo:

```csharp
// ---- CLASSE ABSTRATA ----
public abstract class Forma
{
    // Campo (estado compartilhado)
    protected string Cor = "Branco";

    // Construtor
    protected Forma(string cor) => Cor = cor;

    // Método abstrato — obriga as filhas a implementar
    public abstract double CalcularArea();

    // Método concreto — pode ser herdado/sobrescrito
    public virtual void Desenhar()
        => Console.WriteLine($"Desenhando {GetType().Name} na cor {Cor}");
}

public class Circulo : Forma
{
    private double _raio;

    public Circulo(double raio, string cor) : base(cor) => _raio = raio;

    public override double CalcularArea() => Math.PI * _raio * _raio;
}

public class Retangulo : Forma
{
    private double _largura, _altura;

    public Retangulo(double largura, double altura, string cor) : base(cor)
    {
        _largura = largura;
        _altura  = altura;
    }

    public override double CalcularArea() => _largura * _altura;
}

// ---- INTERFACE ----
public interface ISerializavel
{
    string Serializar();
    void   Deserializar(string dados);
}

// Circulo implementa AMBOS (herança + interface)
public class CirculoSerializavel : Circulo, ISerializavel
{
    public CirculoSerializavel(double raio) : base(raio, "Azul") { }

    public string Serializar()           => $"circulo:{GetHashCode()}";
    public void   Deserializar(string d)  => Console.WriteLine($"Restaurando: {d}");
}

// Teste
Forma[] formas = { new Circulo(5, "Vermelho"), new Retangulo(4, 6, "Verde") };
foreach (var f in formas)
{
    f.Desenhar();
    Console.WriteLine($"  Área: {f.CalcularArea():F2}");
}
```

**Regra prática:**
- Use **`abstract class`** quando as classes filhas **compartilham estado ou comportamento base**.
- Use **`interface`** quando você quer descrever **uma capacidade** que pode ser adicionada a qualquer classe.

---

## 5. Polimorfismo com `List<Animal>`

O polimorfismo permite tratar objetos de tipos diferentes de forma uniforme.

```csharp
public abstract class Animal
{
    public string Nome  { get; protected set; }
    public int    Idade { get; protected set; }

    protected Animal(string nome, int idade)
    {
        Nome  = nome;
        Idade = idade;
    }

    public abstract void EmitirSom();

    public virtual void Dormir()
        => Console.WriteLine($"{Nome} está dormindo... 💤");

    public override string ToString()
        => $"[{GetType().Name}] {Nome}, {Idade} ano(s)";
}

public class Cachorro : Animal
{
    public string Raca { get; }

    public Cachorro(string nome, int idade, string raca)
        : base(nome, idade) => Raca = raca;

    public override void EmitirSom() => Console.WriteLine($"{Nome}: Au au! 🐕");
    public override string ToString() => base.ToString() + $" | Raça: {Raca}";
}

public class Gato : Animal
{
    public bool EhCastrado { get; }

    public Gato(string nome, int idade, bool ehCastrado)
        : base(nome, idade) => EhCastrado = ehCastrado;

    public override void EmitirSom() => Console.WriteLine($"{Nome}: Miau! 🐈");
}

public class Papagaio : Animal
{
    private string _frase;

    public Papagaio(string nome, int idade, string frase)
        : base(nome, idade) => _frase = frase;

    public override void EmitirSom()
        => Console.WriteLine($"{Nome} diz: \"{_frase}\" 🦜");

    public override void Dormir()
        => Console.WriteLine($"{Nome} dorme empoleirado... 😴");
}

// ✅ Lista polimórfica
var animais = new List<Animal>
{
    new Cachorro("Rex",    3, "Labrador"),
    new Gato("Mimi",      5, true),
    new Papagaio("Loro",  2, "Quero biscoito!"),
    new Cachorro("Bolinha",1, "Poodle"),
    new Gato("Simba",     4, false),
};

Console.WriteLine("=== Fazenda Virtual ===\n");

// Polimorfismo: cada animal emite seu próprio som
foreach (var animal in animais)
{
    Console.WriteLine(animal);  // ToString() polimórfico
    animal.EmitirSom();          // EmitirSom() polimórfico
    animal.Dormir();             // Dormir() — Papagaio sobrescreve
    Console.WriteLine();
}

// Filtragem com 'is' e pattern matching
Console.WriteLine("=== Apenas Cachorros ===");
foreach (var animal in animais)
{
    if (animal is Cachorro cachorro)
        Console.WriteLine($"🐕 {cachorro.Nome} ({cachorro.Raca})");
}

// Contagem por tipo
int totalGatos = animais.Count(a => a is Gato);
Console.WriteLine($"\nTotal de gatos: {totalGatos}");
```

---

## 6. `sealed class` — Bloqueando a Herança

A palavra-chave `sealed` impede que uma classe seja herdada. Use quando a classe representa uma abstração **completa e final**.

```csharp
public class Veiculo
{
    public string Marca { get; init; } = "";
    public int    Ano   { get; init; }

    public virtual void Mover() => Console.WriteLine("Veículo se movendo...");
}

public class Carro : Veiculo
{
    public int NumeroPortas { get; init; }

    public override void Mover() => Console.WriteLine($"{Marca} acelerando 🚗");
}

// Ninguém pode herdar de CarroEsportivo
public sealed class CarroEsportivo : Carro
{
    public int Cavalos { get; init; }

    public override void Mover()
        => Console.WriteLine($"{Marca} em alta velocidade 🏎️ ({Cavalos} cv)");
}

// ERRO de compilação:
// public class SuperCarro : CarroEsportivo { } // ← não pode!

// sealed também funciona em métodos (bloqueia sobrescrita em subclasses)
public class Mamifero
{
    public virtual void Respirar() => Console.WriteLine("Respira...");
}

public class Humano : Mamifero
{
    // Bloqueia que classes filhas de Humano possam sobrescrever Respirar
    public sealed override void Respirar()
        => Console.WriteLine("Humano respira pelos pulmões 🫁");
}

// Teste
CarroEsportivo ferrari = new() { Marca = "Ferrari", Ano = 2024, Cavalos = 710 };
ferrari.Mover(); // Ferrari em alta velocidade 🏎️ (710 cv)

// Uso por referência da classe base (polimorfismo ainda funciona)
Veiculo v = ferrari;
v.Mover(); // Ferrari em alta velocidade 🏎️ (710 cv)
```

---

## 7. `partial class` — Dividindo em Arquivos

`partial class` permite dividir a definição de uma classe em múltiplos arquivos `.cs`. Muito usado por geradores de código (ex: Windows Forms, Source Generators).

```csharp
// ─── Arquivo: Produto.cs ───────────────────────────────────────
public partial class Produto
{
    // Dados principais
    public int    Id    { get; set; }
    public string Nome  { get; set; } = "";
    public decimal Preco { get; set; }

    public Produto(int id, string nome, decimal preco)
    {
        Id    = id;
        Nome  = nome;
        Preco = preco;
    }
}

// ─── Arquivo: Produto.Validacao.cs ────────────────────────────
public partial class Produto
{
    // Regras de validação separadas
    public bool EhValido()
        => !string.IsNullOrWhiteSpace(Nome) && Preco > 0 && Id > 0;

    public IEnumerable<string> ObterErros()
    {
        if (Id <= 0)                            yield return "Id deve ser positivo";
        if (string.IsNullOrWhiteSpace(Nome))    yield return "Nome é obrigatório";
        if (Preco <= 0)                         yield return "Preço deve ser positivo";
    }
}

// ─── Arquivo: Produto.Formatacao.cs ───────────────────────────
public partial class Produto
{
    // Formatação separada
    public string FormatarPreco()      => Preco.ToString("C2");
    public override string ToString()  => $"[{Id:D4}] {Nome} — {FormatarPreco()}";
}

// ─── Uso (qualquer arquivo) ────────────────────────────────────
var p1 = new Produto(1, "Teclado Mecânico", 299.90m);
Console.WriteLine(p1);                    // [0001] Teclado Mecânico — R$ 299,90
Console.WriteLine(p1.EhValido());         // True

var pInvalido = new Produto(0, "", -10m);
foreach (var erro in pInvalido.ObterErros())
    Console.WriteLine($"❌ {erro}");
// ❌ Id deve ser positivo
// ❌ Nome é obrigatório
// ❌ Preço deve ser positivo
```

> **Dica:** `partial` também funciona em `struct`, `interface` e `record`.

---

## 8. Extension Methods para `string` e `IEnumerable`

*Extension methods* adicionam métodos a tipos existentes **sem herança e sem modificar o original**. Devem estar em classes `static`.

```csharp
using System.Text;
using System.Text.RegularExpressions;

// ─── Extensões para string ─────────────────────────────────────
public static class StringExtensions
{
    /// <summary>Converte para TitleCase: "olá mundo" → "Olá Mundo"</summary>
    public static string ToTitleCase(this string texto)
    {
        if (string.IsNullOrWhiteSpace(texto)) return texto;
        return string.Join(' ',
            texto.Split(' ').Select(p =>
                p.Length == 0 ? p : char.ToUpper(p[0]) + p[1..].ToLower()));
    }

    /// <summary>Remove acentos: "ação" → "acao"</summary>
    public static string RemoverAcentos(this string texto)
    {
        var normalizado = texto.Normalize(NormalizationForm.FormD);
        var sb = new StringBuilder();
        foreach (var c in normalizado)
            if (System.Globalization.CharUnicodeInfo.GetUnicodeCategory(c)
                != System.Globalization.UnicodeCategory.NonSpacingMark)
                sb.Append(c);
        return sb.ToString().Normalize(NormalizationForm.FormC);
    }

    /// <summary>Verifica se é um e-mail válido (regex simples)</summary>
    public static bool EhEmailValido(this string texto)
        => Regex.IsMatch(texto, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");

    /// <summary>Trunca e adiciona "..." se exceder o limite</summary>
    public static string Truncar(this string texto, int limite)
        => texto.Length <= limite ? texto : texto[..limite] + "...";

    /// <summary>Conta palavras ignorando espaços extras</summary>
    public static int ContarPalavras(this string texto)
        => texto.Split(new[] {' ', '\t', '\n'}, StringSplitOptions.RemoveEmptyEntries).Length;
}

// ─── Extensões para IEnumerable<T> ────────────────────────────
public static class EnumerableExtensions
{
    /// <summary>Itera com índice: (item, índice)</summary>
    public static IEnumerable<(T Item, int Index)> ComIndice<T>(
        this IEnumerable<T> source)
        => source.Select((item, i) => (item, i));

    /// <summary>Divide em páginas (chunks)</summary>
    public static IEnumerable<IEnumerable<T>> EmPaginas<T>(
        this IEnumerable<T> source, int tamanhoPagina)
    {
        var lista = source.ToList();
        for (int i = 0; i < lista.Count; i += tamanhoPagina)
            yield return lista.Skip(i).Take(tamanhoPagina);
    }

    /// <summary>Remove nulos de qualquer coleção referenciável</summary>
    public static IEnumerable<T> SemNulos<T>(this IEnumerable<T?> source)
        where T : class
        => source.Where(x => x is not null).Select(x => x!);

    /// <summary>Formata como lista numerada</summary>
    public static string ParaListaNumerada<T>(this IEnumerable<T> source)
        => string.Join('\n', source.Select((item, i) => $"{i + 1}. {item}"));
}

// ─── Usando as extensões ───────────────────────────────────────
// Strings
string titulo = "bem vindo ao mundo csharp";
Console.WriteLine(titulo.ToTitleCase());          // Bem Vindo Ao Mundo Csharp
Console.WriteLine("e-mail: sérgio@teste.com".RemoverAcentos()); // e-mail: sergio@teste.com
Console.WriteLine("contato@devjr.com".EhEmailValido()); // True
Console.WriteLine("texto muito longo aqui".Truncar(10));  // texto muit...
Console.WriteLine("  olá   mundo cruel  ".ContarPalavras()); // 3

// IEnumerable
var produtos = new List<string> { "Mouse", "Teclado", "Monitor", "Headset", "Webcam" };

foreach (var (produto, i) in produtos.ComIndice())
    Console.WriteLine($"{i}: {produto}");

Console.WriteLine("\n=== Páginas de 2 ===");
foreach (var pagina in produtos.EmPaginas(2))
    Console.WriteLine(string.Join(", ", pagina));
// Mouse, Teclado
// Monitor, Headset
// Webcam

Console.WriteLine(produtos.ParaListaNumerada());
```

---

## 9. `IComparable<T>` — Ordenação Customizada

Implemente `IComparable<T>` quando quiser que o próprio objeto saiba como se comparar a outro do mesmo tipo. Isso permite usar `List<T>.Sort()` e `Array.Sort()` diretamente.

```csharp
public class Funcionario : IComparable<Funcionario>
{
    public string Nome     { get; init; }
    public string Cargo    { get; init; }
    public decimal Salario { get; init; }
    public int     AnosExp { get; init; }

    public Funcionario(string nome, string cargo, decimal salario, int anosExp)
    {
        Nome    = nome;
        Cargo   = cargo;
        Salario = salario;
        AnosExp = anosExp;
    }

    // Ordenação padrão: por salário decrescente, depois por nome
    public int CompareTo(Funcionario? outro)
    {
        if (outro is null) return 1; // nulo é menor que qualquer instância

        // Compara salários (decrescente: inverte a ordem)
        int compSalario = outro.Salario.CompareTo(this.Salario);
        if (compSalario != 0) return compSalario;

        // Desempate: nome crescente
        return string.Compare(this.Nome, outro.Nome, StringComparison.OrdinalIgnoreCase);
    }

    public override string ToString()
        => $"{Nome,-20} | {Cargo,-15} | {Salario,10:C2} | {AnosExp} anos";
}

// Teste
var equipe = new List<Funcionario>
{
    new("Carlos Souza",    "Dev Senior",  8500m,  6),
    new("Ana Lima",        "Dev Junior",  3200m,  1),
    new("Beatriz Alves",   "Tech Lead",  12000m,  8),
    new("Diego Santos",    "Dev Pleno",   5800m,  3),
    new("Amanda Costa",    "Dev Senior",  8500m,  5), // mesmo salário que Carlos
};

equipe.Sort(); // usa IComparable<Funcionario>

Console.WriteLine("=== Equipe por Salário (desc) ===");
Console.WriteLine($"{"Nome",-20} | {"Cargo",-15} | {"Salário",10} | Experiência");
Console.WriteLine(new string('-', 65));
foreach (var f in equipe)
    Console.WriteLine(f);

// Saída esperada:
// Beatriz Alves        | Tech Lead       |  R$ 12.000,00 | 8 anos
// Amanda Costa         | Dev Senior      |   R$ 8.500,00 | 5 anos  ← Amanda antes de Carlos (alfabético)
// Carlos Souza         | Dev Senior      |   R$ 8.500,00 | 6 anos
// Diego Santos         | Dev Pleno       |   R$ 5.800,00 | 3 anos
// Ana Lima             | Dev Junior      |   R$ 3.200,00 | 1 anos
```

---

## 10. `IComparer<T>` — Comparador Separado

Quando você precisa de **múltiplos critérios de ordenação** sem alterar a classe, use `IComparer<T>`. É o padrão Estratégia aplicado à comparação.

```csharp
// Comparador 1: por anos de experiência (crescente)
public class ComparadorPorExperiencia : IComparer<Funcionario>
{
    public int Compare(Funcionario? x, Funcionario? y)
    {
        if (x is null && y is null) return 0;
        if (x is null) return -1;
        if (y is null) return 1;
        return x.AnosExp.CompareTo(y.AnosExp);
    }
}

// Comparador 2: por cargo (ordem personalizada) depois por nome
public class ComparadorPorCargo : IComparer<Funcionario>
{
    private static readonly Dictionary<string, int> _ordem = new()
    {
        ["Tech Lead"]   = 1,
        ["Dev Senior"]  = 2,
        ["Dev Pleno"]   = 3,
        ["Dev Junior"]  = 4,
    };

    public int Compare(Funcionario? x, Funcionario? y)
    {
        if (x is null && y is null) return 0;
        if (x is null) return -1;
        if (y is null) return 1;

        int ox = _ordem.GetValueOrDefault(x.Cargo, 99);
        int oy = _ordem.GetValueOrDefault(y.Cargo, 99);

        int compCargo = ox.CompareTo(oy);
        return compCargo != 0
            ? compCargo
            : string.Compare(x.Nome, y.Nome, StringComparison.OrdinalIgnoreCase);
    }
}

// Comparador genérico com Comparison<T> (mais conciso, sem nova classe)
IComparer<Funcionario> porNome =
    Comparer<Funcionario>.Create((a, b) =>
        string.Compare(a.Nome, b.Nome, StringComparison.OrdinalIgnoreCase));

// Testes
var equipe2 = new List<Funcionario>
{
    new("Carlos Souza",  "Dev Senior",  8500m, 6),
    new("Ana Lima",      "Dev Junior",  3200m, 1),
    new("Beatriz Alves", "Tech Lead",  12000m, 8),
    new("Diego Santos",  "Dev Pleno",   5800m, 3),
};

Console.WriteLine("\n=== Por Experiência (crescente) ===");
equipe2.Sort(new ComparadorPorExperiencia());
equipe2.ForEach(Console.WriteLine);

Console.WriteLine("\n=== Por Cargo Hierárquico ===");
equipe2.Sort(new ComparadorPorCargo());
equipe2.ForEach(Console.WriteLine);

Console.WriteLine("\n=== Por Nome (A-Z) ===");
equipe2.Sort(porNome);
equipe2.ForEach(Console.WriteLine);

// Também funciona com LINQ
Console.WriteLine("\n=== LINQ + IComparer ===");
var ordenados = equipe2.Order(new ComparadorPorExperiencia());
foreach (var f in ordenados)
    Console.WriteLine(f);
```

---

## Resumo do Nível Intermediário

| Conceito | Palavra-chave | Quando usar |
|---|---|---|
| Contrato sem implementação | `interface` | Definir capacidades que múltiplas classes compartilham |
| Evitar ambiguidade | Implementação explícita | Duas interfaces com membros de mesmo nome |
| Comportamento base + herança | `abstract class` | Classes relacionadas que compartilham estado |
| Impedir herança | `sealed` | Classe completa e final, segurança e performance |
| Dividir arquivos | `partial` | Geração de código, separar responsabilidades |
| Adicionar métodos sem herança | Extension methods | Enriquecer tipos existentes ou de terceiros |
| Ordenação natural | `IComparable<T>` | Tipo sabe como se comparar (Sort padrão) |
| Múltiplos critérios | `IComparer<T>` | Estratégias de ordenação intercambiáveis |

---

> ⬅️ [Módulo 3 — Iniciante](../apostila_iniciante.md) &nbsp;|&nbsp; ➡️ [Módulo 3 — Avançado](./apostila_avancado.md)
