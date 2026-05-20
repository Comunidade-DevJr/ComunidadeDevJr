# Apostila Avançada — Módulo 2: Estruturas e Coleções C#

> 🔴 **Nível Avançado** — Para quem domina arrays e listas e quer coleções de alta performance, coleções imutáveis e estruturas especializadas.

---

## 1. Coleções Imutáveis (`System.Collections.Immutable`)

Coleções imutáveis garantem que nenhuma thread consiga modificar a estrutura enquanto outras leem, eliminando race conditions.

```csharp
using System.Collections.Immutable;

// Criação — use o Builder para construção eficiente
var builder = ImmutableList.CreateBuilder<string>();
builder.Add("C#");
builder.Add(".NET");
builder.Add("Unity");

ImmutableList<string> linguagens = builder.ToImmutable();

// "Modificar" retorna uma NOVA lista — a original é inalterada
ImmutableList<string> comPHP = linguagens.Add("PHP");

Console.WriteLine(linguagens.Count); // 3 — original intacta
Console.WriteLine(comPHP.Count);     // 4

// ImmutableDictionary
var config = ImmutableDictionary<string, int>.Empty
    .Add("timeout", 30)
    .Add("maxRetries", 3)
    .SetItem("timeout", 60); // retorna novo dicionário com valor atualizado
```

**Quando usar:** estado compartilhado entre threads, snapshots de configuração, dados de domínio que não devem ser alterados.

---

## 2. `ReadOnlySpan<T>` em Arrays — Zero Alocação

`ReadOnlySpan<T>` permite fatiar arrays e strings sem copiar memória — excelente para parsers e protocolos.

```csharp
// Fatiar array sem alocar
int[] numeros = { 10, 20, 30, 40, 50, 60 };
ReadOnlySpan<int> fatia = numeros.AsSpan(1, 4); // [20, 30, 40, 50]

foreach (int n in fatia)
    Console.Write($"{n} ");
// Saída: 20 30 40 50

// Parsear CSV sem alocar strings intermediárias
ReadOnlySpan<char> linha = "João,30,SP".AsSpan();
int primeiraVirgula = linha.IndexOf(',');
ReadOnlySpan<char> nome = linha[..primeiraVirgula];
Console.WriteLine(nome.ToString()); // João

// Comparar sem alocar
bool eJoao = nome.SequenceEqual("João");
```

---

## 3. `ArrayPool<T>` — Reutilização de Arrays

Em loops de alta frequência, alocar arrays repetidamente pressiona o GC. `ArrayPool<T>` mantém um pool de arrays reutilizáveis.

```csharp
using System.Buffers;

// Alugar array do pool (pode ser maior que o pedido!)
int[] buffer = ArrayPool<int>.Shared.Rent(1024);

try
{
    // Usar apenas os primeiros N elementos
    Span<int> area = buffer.AsSpan(0, 1024);
    area.Fill(0); // zerar antes de usar

    for (int i = 0; i < area.Length; i++)
        area[i] = i * 2;

    Console.WriteLine($"Primeiro: {area[0]}, Último: {area[^1]}");
}
finally
{
    // SEMPRE devolver — clearArray:true limpa dados sensíveis
    ArrayPool<int>.Shared.Return(buffer, clearArray: true);
}
```

---

## 4. `LinkedList<T>` — Inserção O(1) no Meio

Arrays e `List<T>` são lentos para inserir no meio (O(n) shift). `LinkedList<T>` é O(1) se você tiver a referência do nó.

```csharp
var lista = new LinkedList<string>(new[] { "A", "C", "D" });

// Inserir "B" antes de "C" — O(1)
LinkedListNode<string>? nodeC = lista.Find("C");
lista.AddBefore(nodeC!, "B");

Console.WriteLine(string.Join(" → ", lista)); // A → B → C → D

// Remover sem busca — O(1) se tiver o nó
LinkedListNode<string>? nodeA = lista.First;
lista.Remove(nodeA!);
Console.WriteLine(string.Join(" → ", lista)); // B → C → D
```

**Quando usar:** filas de comandos, histórico de desfazer/refazer (undo/redo), LRU cache.

---

## 5. `HashSet<T>` e `SortedSet<T>` para Unicidade

```csharp
// HashSet: unicidade em O(1) amortizado
var ids = new HashSet<int> { 1, 2, 3 };
ids.Add(2); // ignorado silenciosamente
ids.Add(4);
Console.WriteLine(ids.Count); // 4, não 5

// Operações de conjunto
var setA = new HashSet<int> { 1, 2, 3, 4 };
var setB = new HashSet<int> { 3, 4, 5, 6 };

var intersecao = new HashSet<int>(setA);
intersecao.IntersectWith(setB); // {3, 4}

var uniao = new HashSet<int>(setA);
uniao.UnionWith(setB); // {1,2,3,4,5,6}

// SortedSet: sempre ordenado, elementos únicos
var sorted = new SortedSet<int> { 5, 1, 3, 1, 2 };
Console.WriteLine(string.Join(", ", sorted)); // 1, 2, 3, 5
Console.WriteLine($"Min: {sorted.Min}, Max: {sorted.Max}");

// Range query eficiente
var entre2e4 = sorted.GetViewBetween(2, 4); // {2, 3}
```

---

## 6. `PriorityQueue<TElement, TPriority>` (.NET 6+)

Fila de prioridade nativa — indispensável para algoritmos como Dijkstra e A*.

```csharp
// Menor prioridade = processado primeiro (min-heap)
var fila = new PriorityQueue<string, int>();
fila.Enqueue("Urgente",  1);
fila.Enqueue("Normal",   5);
fila.Enqueue("Crítico",  0);
fila.Enqueue("Baixo",   10);

while (fila.Count > 0)
{
    string tarefa = fila.Dequeue();
    Console.WriteLine(tarefa);
}
// Saída: Crítico → Urgente → Normal → Baixo

// Pathfinding simplificado com PriorityQueue
record No(string Nome, int Custo);

var abertos = new PriorityQueue<No, int>();
abertos.Enqueue(new No("Origem", 0), 0);
abertos.Enqueue(new No("Vizinho A", 4), 4);
abertos.Enqueue(new No("Vizinho B", 2), 2);

var melhor = abertos.Dequeue(); // Vizinho B (custo 2)
```

---

## 7. Benchmarks de Coleções — Guia de Decisão

| Operação | Array | List<T> | LinkedList<T> | Dictionary<K,V> | HashSet<T> |
|---|---|---|---|---|---|
| Acesso por índice | O(1) ⚡ | O(1) ⚡ | O(n) | O(1) | — |
| Busca por valor | O(n) | O(n) | O(n) | O(1) | O(1) ⚡ |
| Inserir no início | O(n) | O(n) | O(1) ⚡ | — | — |
| Inserir no final | O(1)* | O(1)* | O(1) | — | — |
| Inserir no meio | O(n) | O(n) | O(1)** | — | — |
| Remover | O(n) | O(n) | O(1)** | O(1) | O(1) |
| Memória | mínima | +overhead | +ponteiros | +buckets | +buckets |

`*` amortizado | `**` com referência ao nó

---

## 8. Iteração Eficiente — `for` vs `foreach` vs LINQ

```csharp
var lista = Enumerable.Range(0, 1_000_000).ToList();

// ✅ Mais rápido: for com span
var span = System.Runtime.InteropServices.CollectionsMarshal.AsSpan(lista);
long somaSpan = 0;
for (int i = 0; i < span.Length; i++)
    somaSpan += span[i];

// ✅ Bom: for clássico
long somaFor = 0;
for (int i = 0; i < lista.Count; i++)
    somaFor += lista[i];

// ✅ Legível, performance ok: foreach
long somaForeach = lista.Sum(); // LINQ

// ⚠️ LINQ com Select+Where: cria enumeradores intermediários
// Use apenas quando legibilidade > performance crítica
```

---

## 9. `CollectionsMarshal` — Acesso Direto a Internos

```csharp
using System.Runtime.InteropServices;

var dict = new Dictionary<string, int>
{
    ["score"] = 100
};

// Obter referência direta ao VALUE — sem re-inserção
ref int score = ref CollectionsMarshal.GetValueRefOrNullRef(dict, "score");
if (!System.Runtime.CompilerServices.Unsafe.IsNullRef(ref score))
{
    score += 50; // modifica o dicionário in-place — sem hash lookup duplo!
}

Console.WriteLine(dict["score"]); // 150
```

---

## 10. Crie sua Própria Coleção com `IEnumerable<T>`

```csharp
public class InfiniteCounter : IEnumerable<int>
{
    private readonly int _inicio;
    private readonly int _passo;

    public InfiniteCounter(int inicio = 0, int passo = 1)
    {
        _inicio = inicio;
        _passo = passo;
    }

    public IEnumerator<int> GetEnumerator()
    {
        int atual = _inicio;
        while (true) // infinito — quem usa decide quando parar
        {
            yield return atual;
            atual += _passo;
        }
    }

    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
        => GetEnumerator();
}

// Uso: pegar os primeiros 5 múltiplos de 3
var multiplos = new InfiniteCounter(0, 3).Take(5);
Console.WriteLine(string.Join(", ", multiplos)); // 0, 3, 6, 9, 12
```
