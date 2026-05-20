# 📗 Módulo 2 — Estruturas e Coleções | Nível Intermediário

> **Para quem é este nível?** Você já domina arrays, List e loops básicos. Agora vamos trabalhar com coleções aninhadas, LINQ básico, estruturas especializadas e boas práticas de iteração.

---

## 1. Arrays e Listas Aninhados

```csharp
using System;
using System.Collections.Generic;

class AninhadosExemplo
{
    static void Main()
    {
        // Array bidimensional (matriz 3x4)
        int[,] matriz = new int[3, 4];
        // Preencher com valores
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 4; j++)
                matriz[i, j] = i * 4 + j + 1;

        // Exibir a matriz
        Console.WriteLine("--- Matriz 3x4 ---");
        for (int i = 0; i < matriz.GetLength(0); i++) // GetLength(0) = linhas
        {
            for (int j = 0; j < matriz.GetLength(1); j++) // GetLength(1) = colunas
            {
                Console.Write($"{matriz[i, j],4}"); // alinhamento de 4 chars
            }
            Console.WriteLine();
        }

        // Array jagged (dentado) — arrays de arrays de tamanhos diferentes
        int[][] triangulo = new int[5][];
        for (int i = 0; i < 5; i++)
        {
            triangulo[i] = new int[i + 1]; // linha i tem i+1 elementos
            for (int j = 0; j <= i; j++)
                triangulo[i][j] = j + 1;
        }

        Console.WriteLine("\n--- Triângulo (jagged array) ---");
        foreach (int[] linha in triangulo)
        {
            Console.WriteLine(string.Join(" ", linha));
        }

        // List de Lists — coleção dinâmica aninhada
        List<List<string>> turmas = new List<List<string>>
        {
            new List<string> { "Ana", "Bruno", "Carlos" },    // Turma A
            new List<string> { "Diana", "Eduardo" },          // Turma B
            new List<string> { "Flávia", "Gabriel", "Hana", "Igor" } // Turma C
        };

        Console.WriteLine("\n--- Turmas ---");
        for (int i = 0; i < turmas.Count; i++)
        {
            Console.WriteLine($"Turma {(char)('A' + i)}: {string.Join(", ", turmas[i])}");
            Console.WriteLine($"  Total: {turmas[i].Count} alunos");
        }
    }
}
```

---

## 2. LINQ Básico em Coleções

LINQ (Language-Integrated Query) permite consultar coleções com expressões declarativas.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class LinqBasico
{
    record Produto(string Nome, string Categoria, decimal Preco, int Estoque);

    static void Main()
    {
        List<Produto> produtos = new()
        {
            new("Notebook", "Eletrônicos", 3500m, 10),
            new("Mouse",    "Eletrônicos",  150m, 50),
            new("Mesa",     "Móveis",       800m,  5),
            new("Cadeira",  "Móveis",       600m, 15),
            new("Teclado",  "Eletrônicos",  250m, 30),
            new("Monitor",  "Eletrônicos", 1200m,  8),
            new("Estante",  "Móveis",       450m,  3),
        };

        // Where — filtrar elementos
        var eletronicos = produtos.Where(p => p.Categoria == "Eletrônicos");
        Console.WriteLine("--- Eletrônicos ---");
        foreach (var p in eletronicos)
            Console.WriteLine($"  {p.Nome}: {p.Preco:C2}");

        // Select — projeção/transformação
        var nomes = produtos.Select(p => p.Nome.ToUpper());
        Console.WriteLine($"\nTodos os produtos: {string.Join(", ", nomes)}");

        // OrderBy / OrderByDescending — ordenação
        var porPreco = produtos.OrderBy(p => p.Preco);
        Console.WriteLine("\n--- Ordenados por preço (crescente) ---");
        foreach (var p in porPreco)
            Console.WriteLine($"  {p.Nome,-12}: {p.Preco,10:C2}");

        // FirstOrDefault — primeiro elemento que satisfaz condição (null se não houver)
        var maisBarato = produtos.OrderBy(p => p.Preco).FirstOrDefault();
        Console.WriteLine($"\nMais barato: {maisBarato?.Nome} ({maisBarato?.Preco:C2})");

        // LastOrDefault — último elemento
        var maisCaro = produtos.OrderBy(p => p.Preco).LastOrDefault();
        Console.WriteLine($"Mais caro: {maisCaro?.Nome} ({maisCaro?.Preco:C2})");

        // Count, Sum, Min, Max, Average
        Console.WriteLine($"\nTotal de produtos: {produtos.Count()}");
        Console.WriteLine($"Preço total: {produtos.Sum(p => p.Preco):C2}");
        Console.WriteLine($"Menor preço: {produtos.Min(p => p.Preco):C2}");
        Console.WriteLine($"Maior preço: {produtos.Max(p => p.Preco):C2}");
        Console.WriteLine($"Preço médio: {produtos.Average(p => p.Preco):C2}");

        // GroupBy — agrupar por categoria
        var porCategoria = produtos.GroupBy(p => p.Categoria);
        Console.WriteLine("\n--- Por categoria ---");
        foreach (var grupo in porCategoria)
        {
            Console.WriteLine($"{grupo.Key}:");
            Console.WriteLine($"  Itens: {grupo.Count()}");
            Console.WriteLine($"  Total: {grupo.Sum(p => p.Preco):C2}");
        }

        // Encadeamento (chaining) de operadores LINQ
        var resultado = produtos
            .Where(p => p.Estoque > 5)
            .OrderBy(p => p.Categoria)
            .ThenBy(p => p.Preco)
            .Select(p => $"{p.Categoria} | {p.Nome}: {p.Preco:C2}");

        Console.WriteLine("\n--- Disponíveis (estoque > 5) ---");
        foreach (var linha in resultado)
            Console.WriteLine($"  {linha}");
    }
}
```

---

## 3. `Queue<T>` — Fila (FIFO)

```csharp
using System;
using System.Collections.Generic;

class FilaExemplo
{
    static void Main()
    {
        // Queue — First In, First Out (primeiro a entrar, primeiro a sair)
        // Como uma fila de banco: quem chegou primeiro sai primeiro
        Queue<string> filaBanco = new Queue<string>();

        // Enqueue — adiciona ao FINAL da fila
        filaBanco.Enqueue("João");
        filaBanco.Enqueue("Maria");
        filaBanco.Enqueue("Pedro");
        filaBanco.Enqueue("Ana");

        Console.WriteLine($"Pessoas na fila: {filaBanco.Count}");
        Console.WriteLine($"Próximo a ser atendido: {filaBanco.Peek()}"); // vê sem remover

        Console.WriteLine("\n--- Atendendo clientes ---");
        while (filaBanco.Count > 0)
        {
            // Dequeue — remove e retorna o elemento do INÍCIO
            string cliente = filaBanco.Dequeue();
            Console.WriteLine($"Atendendo: {cliente}");
            Console.WriteLine($"Fila restante: {filaBanco.Count}");
        }

        // Caso de uso: processamento de mensagens/eventos em ordem
        Queue<string> mensagens = new Queue<string>();
        mensagens.Enqueue("Evento: UserCreated");
        mensagens.Enqueue("Evento: EmailSent");
        mensagens.Enqueue("Evento: OrderPlaced");

        Console.WriteLine("\n--- Processando eventos ---");
        while (mensagens.Count > 0)
        {
            string evento = mensagens.Dequeue();
            Console.WriteLine($"Processando: {evento}");
        }
    }
}
```

---

## 4. `Stack<T>` — Pilha (LIFO)

```csharp
using System;
using System.Collections.Generic;

class PilhaExemplo
{
    static void Main()
    {
        // Stack — Last In, First Out (último a entrar, primeiro a sair)
        // Como uma pilha de pratos: você pega o de cima primeiro
        Stack<string> historico = new Stack<string>();

        // Push — empilha (adiciona no TOPO)
        historico.Push("Página inicial");
        historico.Push("Sobre nós");
        historico.Push("Produtos");
        historico.Push("Produto X");

        Console.WriteLine($"Página atual: {historico.Peek()}"); // vê o topo sem remover
        Console.WriteLine($"Total no histórico: {historico.Count}");

        Console.WriteLine("\n--- Voltando páginas ---");
        while (historico.Count > 0)
        {
            // Pop — desempilha (remove e retorna o TOPO)
            string pagina = historico.Pop();
            Console.WriteLine($"Saindo de: {pagina}");
            if (historico.Count > 0)
                Console.WriteLine($"Voltando para: {historico.Peek()}");
        }

        // Caso de uso: Desfazer (Undo) em editores de texto
        Stack<string> estadosTexto = new Stack<string>();
        string texto = "";

        void EscreverTexto(string adicao)
        {
            estadosTexto.Push(texto); // salva estado anterior
            texto += adicao;
            Console.WriteLine($"Texto: '{texto}'");
        }

        void Desfazer()
        {
            if (estadosTexto.Count > 0)
            {
                texto = estadosTexto.Pop(); // restaura estado anterior
                Console.WriteLine($"Desfeito. Texto: '{texto}'");
            }
        }

        Console.WriteLine("\n--- Editor com Undo ---");
        EscreverTexto("Olá");
        EscreverTexto(", ");
        EscreverTexto("Mundo");
        EscreverTexto("!");
        Desfazer();
        Desfazer();
    }
}
```

---

## 5. `SortedList<K,V>` e `SortedDictionary<K,V>`

```csharp
using System;
using System.Collections.Generic;

class ListasOrdenadas
{
    static void Main()
    {
        // SortedList — mantém as chaves SEMPRE ordenadas
        SortedList<int, string> ranking = new SortedList<int, string>();

        ranking.Add(3, "Bronze");
        ranking.Add(1, "Ouro");
        ranking.Add(2, "Prata");

        Console.WriteLine("--- Ranking ordenado por posição ---");
        foreach (var par in ranking) // itera na ordem das chaves (1, 2, 3)
        {
            Console.WriteLine($"  {par.Key}º: {par.Value}");
        }

        // Acesso por índice (diferente de Dictionary!)
        Console.WriteLine($"\nPrimeiro lugar: {ranking.Values[0]}");
        Console.WriteLine($"Todas as medalhas: {string.Join(", ", ranking.Values)}");

        // Caso de uso: Placar de jogo com pontuação
        SortedList<string, int> jogadores = new SortedList<string, int>();
        jogadores.Add("Ana", 1500);
        jogadores.Add("Carlos", 2200);
        jogadores.Add("Bruno", 1800);

        Console.WriteLine("\n--- Placar (ordenado por nome) ---");
        foreach (var j in jogadores)
            Console.WriteLine($"  {j.Key}: {j.Value} pts");
    }
}
```

---

## 6. `break`, `continue` e por que evitar `goto`

```csharp
using System;

class ControleLoop
{
    static void Main()
    {
        // break — sai imediatamente do loop
        Console.WriteLine("--- Procurando o número 5 ---");
        for (int i = 0; i < 10; i++)
        {
            if (i == 5)
            {
                Console.WriteLine($"Encontrei o 5! Saindo do loop.");
                break; // para o loop imediatamente
            }
            Console.Write($"{i} ");
        }
        Console.WriteLine();

        // continue — pula para a próxima iteração
        Console.WriteLine("\n--- Apenas números ímpares ---");
        for (int i = 0; i < 10; i++)
        {
            if (i % 2 == 0) continue; // pula números pares
            Console.Write($"{i} ");
        }
        Console.WriteLine();

        // break em while — útil para sair de loops "infinitos" com condição interna
        Console.WriteLine("\n--- Loop com break ---");
        int contador = 0;
        while (true) // loop "infinito"
        {
            if (contador >= 5) break; // condição de saída interna
            Console.Write($"{contador} ");
            contador++;
        }
        Console.WriteLine();

        // ⚠️ goto — evite usar! Dificulta leitura e manutenção do código
        // O único uso aceitável é sair de loops aninhados em código crítico de performance
        Console.WriteLine("\n--- goto (use com moderação!) ---");
        for (int i = 0; i < 3; i++)
        {
            for (int j = 0; j < 3; j++)
            {
                if (i == 1 && j == 1)
                    goto sairDosLoops; // sai de AMBOS os loops de uma vez
                Console.Write($"({i},{j}) ");
            }
        }
        sairDosLoops:
        Console.WriteLine("Saiu dos loops com goto");

        // ✅ Alternativa ao goto: usar variável de controle
        bool parar = false;
        for (int i = 0; i < 3 && !parar; i++)
        {
            for (int j = 0; j < 3 && !parar; j++)
            {
                if (i == 1 && j == 1) parar = true;
                else Console.Write($"({i},{j}) ");
            }
        }
        Console.WriteLine("Saiu com variável de controle");
    }
}
```

---

## 7. Comparação `for` vs `foreach` — Performance

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;

class ForVsForeach
{
    static void Main()
    {
        const int tamanho = 10_000_000;
        int[] array = new int[tamanho];
        List<int> lista = new List<int>(tamanho);

        for (int i = 0; i < tamanho; i++)
        {
            array[i] = i;
            lista.Add(i);
        }

        long soma;
        Stopwatch sw = new Stopwatch();

        // for com array — o mais rápido (acesso direto por índice)
        sw.Restart();
        soma = 0;
        for (int i = 0; i < array.Length; i++)
            soma += array[i];
        sw.Stop();
        Console.WriteLine($"for + array:   {sw.ElapsedMilliseconds}ms (soma={soma})");

        // foreach com array — quase igual ao for (compilador otimiza)
        sw.Restart();
        soma = 0;
        foreach (int n in array)
            soma += n;
        sw.Stop();
        Console.WriteLine($"foreach+array: {sw.ElapsedMilliseconds}ms (soma={soma})");

        // foreach com List — um pouco mais lento (overhead do enumerador)
        sw.Restart();
        soma = 0;
        foreach (int n in lista)
            soma += n;
        sw.Stop();
        Console.WriteLine($"foreach+List:  {sw.ElapsedMilliseconds}ms (soma={soma})");

        // for com List — mais rápido que foreach para List
        sw.Restart();
        soma = 0;
        for (int i = 0; i < lista.Count; i++)
            soma += lista[i];
        sw.Stop();
        Console.WriteLine($"for + List:    {sw.ElapsedMilliseconds}ms (soma={soma})");

        // Conclusão: use foreach por legibilidade;
        // otimize para for + array apenas em hot paths identificados por profiler
    }
}
```

---

## 📝 Resumo do Nível Intermediário

| Conceito              | O que você aprendeu                                      |
|-----------------------|----------------------------------------------------------|
| Arrays 2D / jagged    | Matrizes, arrays de arrays com tamanhos variáveis       |
| LINQ básico           | Where, Select, OrderBy, GroupBy, FirstOrDefault, Sum    |
| `Queue<T>`            | FIFO — processamento em ordem de chegada               |
| `Stack<T>`            | LIFO — histórico, undo/redo                            |
| `SortedList<K,V>`     | Dicionário com chaves sempre ordenadas                  |
| `break` / `continue`  | Controle de fluxo dentro de loops                      |
| `goto`                | Existe, mas deve ser evitado (use variáveis de controle)|
| `for` vs `foreach`    | foreach é mais legível; for é ligeiramente mais rápido  |

> **Próximo passo:** [Nível Avançado](./apostila_avancado.md) — Coleções imutáveis, ArrayPool, HashSet, PriorityQueue e benchmarks!
