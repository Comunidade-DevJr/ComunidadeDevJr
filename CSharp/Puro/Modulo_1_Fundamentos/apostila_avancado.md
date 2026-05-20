# 📕 Módulo 1 — Fundamentos do C# | Nível Avançado

> **Para quem é este nível?** Você domina os fundamentos e quer entender como o C# funciona internamente. Aqui exploramos performance, operações de baixo nível, formatação internacional e recursos especializados.

---

## 1. `Span<T>` — Manipulação de Strings Sem Alocação

`Span<T>` representa uma fatia contígua de memória sem copiar dados. Para strings, isso evita alocações no heap.

```csharp
using System;
using System.Buffers;

class SpanExemplos
{
    static void Main()
    {
        string texto = "2024-01-15T10:30:00";

        // Abordagem CLÁSSICA — aloca 3 novas strings no heap
        string[] partesTradicional = texto.Split('-');
        string ano = partesTradicional[0];   // nova alocação
        string mes = partesTradicional[1];   // nova alocação
        string dia = partesTradicional[2].Substring(0, 2); // nova alocação

        // Abordagem com Span<char> — ZERO alocações extras!
        ReadOnlySpan<char> span = texto.AsSpan();

        ReadOnlySpan<char> spanAno = span.Slice(0, 4);     // apenas uma "view"
        ReadOnlySpan<char> spanMes = span.Slice(5, 2);     // não copia nada!
        ReadOnlySpan<char> spanDia = span.Slice(8, 2);

        // Comparação sem alocação
        bool isJaneiro = spanMes.SequenceEqual("01");
        Console.WriteLine($"Mês é janeiro? {isJaneiro}");

        // Parse diretamente do Span (sem criar string intermediária)
        if (int.TryParse(spanAno, out int anoNum))
        {
            Console.WriteLine($"Ano: {anoNum}");
        }

        // Span em arrays — modificação in-place
        int[] numeros = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
        Span<int> spanNumeros = numeros.AsSpan();

        // Pegar apenas os 5 primeiros sem copiar
        Span<int> primeiros5 = spanNumeros.Slice(0, 5);
        primeiros5.Reverse(); // reverte IN-PLACE no array original!
        Console.WriteLine($"Array após Reverse dos 5 primeiros: [{string.Join(", ", numeros)}]");
        // Resultado: [5, 4, 3, 2, 1, 6, 7, 8, 9, 10]

        // MemoryExtensions.Split — split sem alocação (C# 8+)
        ReadOnlySpan<char> csv = "João,30,SP".AsSpan();
        foreach (Range range in csv.Split(','))
        {
            Console.WriteLine(csv[range].ToString());
        }
    }

    // Método que processa string sem alocação
    static bool IsValidDate(ReadOnlySpan<char> dateSpan)
    {
        if (dateSpan.Length < 8) return false;

        return int.TryParse(dateSpan.Slice(0, 4), out int ano)
            && int.TryParse(dateSpan.Slice(5, 2), out int mes)
            && int.TryParse(dateSpan.Slice(8, 2), out int dia)
            && mes >= 1 && mes <= 12
            && dia >= 1 && dia <= 31;
    }
}
```

---

## 2. `stackalloc` — Alocação na Pilha

`stackalloc` aloca memória na pilha (stack) em vez do heap. Mais rápido, sem GC overhead.

```csharp
using System;

class StackallocExemplo
{
    static void Main()
    {
        // Alocar buffer de 256 bytes na stack (não no heap!)
        // Isso é extremamente rápido e não precisa de GC
        Span<byte> buffer = stackalloc byte[256];
        buffer.Fill(0); // preenche com zeros

        // Uso prático: processamento de bytes sem alocação
        Span<char> charBuffer = stackalloc char[100];
        int charsWritten = 0;

        // Escrever dados no buffer de caracteres
        string prefixo = "ID-";
        prefixo.AsSpan().CopyTo(charBuffer.Slice(charsWritten));
        charsWritten += prefixo.Length;

        // Formatar número no buffer sem alocação
        if (42.TryFormat(charBuffer.Slice(charsWritten), out int numWritten))
        {
            charsWritten += numWritten;
        }

        // Criar string APENAS ao final (uma única alocação)
        string resultado = new string(charBuffer.Slice(0, charsWritten));
        Console.WriteLine($"Resultado: {resultado}"); // "ID-42"

        // Limite: stackalloc não pode ser muito grande (stack tem ~1MB)
        // Para grandes buffers, use ArrayPool<T>
        byte[] poolBuffer = ArrayPool<byte>.Shared.Rent(1024 * 1024); // 1MB do pool
        try
        {
            // Usar o buffer aqui...
            Console.WriteLine($"Buffer do pool: {poolBuffer.Length} bytes");
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(poolBuffer); // SEMPRE devolver ao pool!
        }
    }
}
```

---

## 3. Código `unsafe` — Ponteiros em C#

```csharp
using System;

class CodigoUnsafe
{
    // Método unsafe requer /unsafe no compilador
    // Em .csproj: <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    static unsafe void Main()
    {
        // Ponteiros funcionam como em C/C++
        int valor = 42;
        int* ponteiro = &valor; // & = endereço de

        Console.WriteLine($"Valor: {valor}");
        Console.WriteLine($"Endereço: {(long)ponteiro:X16}");
        Console.WriteLine($"Via ponteiro: {*ponteiro}"); // * = desreferencia

        // Modificar via ponteiro
        *ponteiro = 100;
        Console.WriteLine($"Valor após modificação: {valor}"); // 100

        // Aritmética de ponteiros em arrays
        int[] array = { 10, 20, 30, 40, 50 };
        fixed (int* ptr = array) // 'fixed' pin o array no GC
        {
            for (int i = 0; i < array.Length; i++)
            {
                Console.Write($"{*(ptr + i)} "); // ptr+i navega pelo array
            }
            Console.WriteLine();
        }

        // Quando usar unsafe:
        // - Interop com código nativo (P/Invoke)
        // - Algoritmos de alta performance (ex: processamento de imagem)
        // - Acesso direto a estruturas de memória
        // CUIDADO: bypass total da segurança de tipos do C#!
    }

    // Exemplo de uso real: copiar memória eficientemente
    static unsafe void CopiarMemoria(byte* destino, byte* origem, int tamanho)
    {
        // Cópia em blocos de 8 bytes (64-bit) para máxima performance
        long* dest64 = (long*)destino;
        long* orig64 = (long*)origem;
        int blocos = tamanho / 8;

        for (int i = 0; i < blocos; i++)
        {
            dest64[i] = orig64[i];
        }

        // Copiar bytes restantes
        int resto = tamanho % 8;
        for (int i = tamanho - resto; i < tamanho; i++)
        {
            destino[i] = origem[i];
        }
    }
}
```

---

## 4. `Encoding` e `CultureInfo` para Formatação Internacional

```csharp
using System;
using System.Globalization;
using System.Text;

class Internacionalizacao
{
    static void Main()
    {
        // Encoding — codificação de caracteres
        string texto = "Olá, こんにちは, مرحبا, 你好";

        // UTF-8 (padrão web e arquivos modernos)
        byte[] bytesUtf8 = Encoding.UTF8.GetBytes(texto);
        Console.WriteLine($"UTF-8: {bytesUtf8.Length} bytes");

        // UTF-16 (padrão interno do .NET)
        byte[] bytesUtf16 = Encoding.Unicode.GetBytes(texto);
        Console.WriteLine($"UTF-16: {bytesUtf16.Length} bytes");

        // Converter entre encodings
        byte[] bytesLatin1 = Encoding.Latin1.GetBytes("Café");
        string textoRecuperado = Encoding.Latin1.GetString(bytesLatin1);
        Console.WriteLine($"Latin1: {textoRecuperado}");

        // CultureInfo — formatação por região
        decimal valor = 1234567.89m;

        // Formatos por cultura
        CultureInfo[] culturas = {
            new CultureInfo("pt-BR"),  // Brasil
            new CultureInfo("en-US"),  // EUA
            new CultureInfo("de-DE"),  // Alemanha
            new CultureInfo("ja-JP"),  // Japão
            new CultureInfo("fr-FR"),  // França
        };

        Console.WriteLine("\n--- Formatação de moeda por região ---");
        foreach (CultureInfo cultura in culturas)
        {
            string formatado = valor.ToString("C2", cultura);
            Console.WriteLine($"{cultura.Name,-6}: {formatado}");
        }

        // StringComparison — comparação correta de strings por cultura
        string s1 = "café";
        string s2 = "CAFÉ";

        // Case-insensitive respeitando cultura
        bool iguaisInvariant = string.Equals(s1, s2, StringComparison.OrdinalIgnoreCase);
        bool iguaisCurrentCulture = string.Equals(s1, s2, StringComparison.CurrentCultureIgnoreCase);
        Console.WriteLine($"\nOrdinalIgnoreCase: {iguaisInvariant}");
        Console.WriteLine($"CurrentCultureIgnoreCase: {iguaisCurrentCulture}");

        // Ordenação culturalmente correta
        string[] nomes = { "Érica", "Ana", "Carlos", "Àlvaro", "Bia" };
        Array.Sort(nomes, StringComparer.Create(new CultureInfo("pt-BR"), true));
        Console.WriteLine($"\nOrdenação PT-BR: {string.Join(", ", nomes)}");
    }
}
```

---

## 5. Switch Expression vs Operador Ternário

```csharp
using System;

class SwitchExpressoes
{
    static void Main()
    {
        // Operador ternário clássico
        int nota = 75;
        string conceito = nota >= 90 ? "A" : nota >= 80 ? "B" : nota >= 70 ? "C" : "F";
        Console.WriteLine($"Ternário aninhado: {conceito}"); // C

        // ❌ Problema: ternários aninhados ficam difíceis de ler
        // ✅ Solução: switch expression (C# 8+)
        string conceitoSwitch = nota switch
        {
            >= 90 => "A",
            >= 80 => "B",
            >= 70 => "C",
            >= 60 => "D",
            _     => "F" // _ é o caso padrão (wildcard)
        };
        Console.WriteLine($"Switch expression: {conceitoSwitch}"); // C

        // Switch expression com tuple patterns
        (bool eAdmin, bool eLogado) usuario = (false, true);
        string acesso = usuario switch
        {
            (true,  true)  => "Admin logado — acesso total",
            (false, true)  => "Usuário logado — acesso limitado",
            (_,     false) => "Não logado — sem acesso",
        };
        Console.WriteLine($"\nAcesso: {acesso}");

        // Switch expression com property patterns
        var produto = new { Nome = "Notebook", Preco = 3500m, Estoque = 0 };
        string status = produto switch
        {
            { Estoque: 0 }             => "Sem estoque",
            { Preco: > 1000, Estoque: > 0 } => "Premium — disponível",
            { Preco: <= 1000, Estoque: > 0 } => "Econômico — disponível",
            _                          => "Status desconhecido"
        };
        Console.WriteLine($"Status do produto: {status}");

        // Switch com when guard (C# 9+)
        int[] valores = { -5, 0, 3, 15, 100 };
        foreach (int v in valores)
        {
            string descricao = v switch
            {
                < 0                 => "Negativo",
                0                   => "Zero",
                > 0 and < 10        => "Pequeno positivo",
                >= 10 and <= 99     => "Médio",
                _                   => "Grande (100+)"
            };
            Console.WriteLine($"  {v,4}: {descricao}");
        }
    }
}
```

---

## 6. `BigInteger` — Números Arbitrariamente Grandes

```csharp
using System;
using System.Numerics;

class BigIntegerExemplo
{
    static void Main()
    {
        // BigInteger — sem limite de tamanho, mas mais lento que int/long
        BigInteger fatorial50 = Fatorial(50);
        Console.WriteLine($"50! = {fatorial50}");
        // 30414093201713378043612608166979581188299763898377856000000000000

        // RSA usa números muito grandes (1024+ bits)
        BigInteger numeroGrande = BigInteger.Pow(2, 256); // 2^256
        Console.WriteLine($"\n2^256 = {numeroGrande}");
        Console.WriteLine($"Dígitos: {numeroGrande.ToString().Length}");

        // Operações aritméticas funcionam igual a int
        BigInteger a = new BigInteger(long.MaxValue); // 9,223,372,036,854,775,807
        BigInteger b = a * a; // estoura long, mas BigInteger aguenta!
        Console.WriteLine($"\nlong.MaxValue^2 = {b}");
    }

    static BigInteger Fatorial(int n)
    {
        BigInteger resultado = 1;
        for (int i = 2; i <= n; i++)
        {
            resultado *= i;
        }
        return resultado;
    }
}
```

---

## 7. `checked` / `unchecked` — Controle de Overflow

```csharp
using System;

class CheckedUnchecked
{
    static void Main()
    {
        // Por padrão, overflow em inteiros é SILENCIOSO (wraparound)
        int maxInt = int.MaxValue; // 2,147,483,647
        int overflow = maxInt + 1; // sem exceção! fica -2,147,483,648
        Console.WriteLine($"Overflow silencioso: {overflow}"); // -2147483648

        // 'checked' — habilita detecção de overflow (lança OverflowException)
        try
        {
            int seguro = checked(maxInt + 1); // lança OverflowException!
        }
        catch (OverflowException ex)
        {
            Console.WriteLine($"checked detectou overflow: {ex.Message}");
        }

        // Bloco checked — protege todo o bloco
        try
        {
            checked
            {
                int a = int.MaxValue;
                int b = a * 2; // lança OverflowException
                Console.WriteLine(b);
            }
        }
        catch (OverflowException)
        {
            Console.WriteLine("Overflow detectado no bloco checked");
        }

        // 'unchecked' — forçar comportamento sem verificação (padrão)
        // Útil quando você SABE que quer o wraparound (hash codes, criptografia)
        int hash = unchecked(maxInt + 1); // -2147483648 intencionalmente
        Console.WriteLine($"unchecked (wraparound intencional): {hash}");

        // Exemplo real: GetHashCode personalizado usa unchecked
        int h = unchecked(17 * 31 + "texto".GetHashCode());
        Console.WriteLine($"Hash combinado: {h}");
    }
}
```

---

## 8. Performance: Benchmark Comparativo

```csharp
using System;
using System.Diagnostics;
using System.Text;

class BenchmarkStrings
{
    static void Main()
    {
        const int iteracoes = 100_000;
        string base_str = "Hello";

        // ❌ Ruim: concatenação com + em loop — aloca N strings novas!
        var sw = Stopwatch.StartNew();
        string resultadoConcatenacao = "";
        for (int i = 0; i < iteracoes; i++)
        {
            resultadoConcatenacao += base_str; // PÉSSIMO para performance
        }
        sw.Stop();
        Console.WriteLine($"Concatenação (+): {sw.ElapsedMilliseconds}ms");

        // ✅ Bom: StringBuilder — usa buffer interno, muito mais eficiente
        sw.Restart();
        var sb = new StringBuilder(iteracoes * base_str.Length);
        for (int i = 0; i < iteracoes; i++)
        {
            sb.Append(base_str);
        }
        string resultadoSb = sb.ToString();
        sw.Stop();
        Console.WriteLine($"StringBuilder:   {sw.ElapsedMilliseconds}ms");

        // ✅ Ainda melhor: Span<char> com pré-alocação — ZERO alocações extras
        sw.Restart();
        int totalLength = iteracoes * base_str.Length;
        char[] buffer = new char[totalLength];
        Span<char> spanBuffer = buffer.AsSpan();
        ReadOnlySpan<char> baseSpan = base_str.AsSpan();
        for (int i = 0; i < iteracoes; i++)
        {
            baseSpan.CopyTo(spanBuffer.Slice(i * base_str.Length));
        }
        string resultadoSpan = new string(buffer); // única alocação
        sw.Stop();
        Console.WriteLine($"Span<char>:      {sw.ElapsedMilliseconds}ms");

        Console.WriteLine($"\nResultados têm mesmo tamanho? {resultadoConcatenacao.Length == resultadoSb.Length}");
    }
}
```

---

## 📝 Resumo do Nível Avançado

| Conceito              | Quando usar                                              |
|-----------------------|----------------------------------------------------------|
| `Span<T>`             | Processamento de texto/bytes sem alocação no heap       |
| `stackalloc`          | Buffers pequenos temporários — evitar pressão no GC     |
| `unsafe` + ponteiros  | Interop com código nativo, algoritmos ultra-rápidos     |
| `Encoding`            | Converter texto entre UTF-8, UTF-16, Latin1, etc.       |
| `CultureInfo`         | Formatação de números/datas por região                  |
| Switch expressions    | Substituir if/else e ternários aninhados complexos      |
| `BigInteger`          | Criptografia, fatoriais, números além do range de long  |
| `checked`/`unchecked` | Detectar overflow silencioso em operações críticas      |

> **Parabéns!** Você completou o Módulo 1. Veja o [índice do módulo](./apostila.md) para navegar para outros módulos.
