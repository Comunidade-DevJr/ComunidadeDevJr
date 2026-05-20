# 📘 Módulo 2 — Estruturas e Coleções | Nível Iniciante

> **Para quem é este nível?** Você já conhece variáveis e tipos básicos. Agora vamos aprender a trabalhar com múltiplos valores, repetição e as coleções mais usadas em C#.

---

## 1. Arrays — Listas de Tamanho Fixo

Um array armazena múltiplos valores do mesmo tipo em posições numeradas (índices começam em 0).

```csharp
using System;

class ArraysBasico
{
    static void Main()
    {
        // Declarar e inicializar um array de inteiros
        // O tamanho é fixo após a criação!
        int[] numeros = new int[5]; // cria array com 5 posições (todas zeradas)

        // Atribuir valores por índice (0 = primeira posição)
        numeros[0] = 10;
        numeros[1] = 20;
        numeros[2] = 30;
        numeros[3] = 40;
        numeros[4] = 50;

        Console.WriteLine($"Primeiro: {numeros[0]}"); // 10
        Console.WriteLine($"Último:   {numeros[4]}"); // 50
        Console.WriteLine($"Tamanho:  {numeros.Length}"); // 5

        // Inicialização direta com valores
        string[] frutas = { "Maçã", "Banana", "Laranja", "Uva", "Manga" };
        Console.WriteLine($"\nFrutas: {string.Join(", ", frutas)}");

        // Array de doubles
        double[] temperaturas = new double[] { 22.5, 25.3, 18.7, 30.1, 27.8 };

        // Encontrar menor e maior temperatura
        double minTemp = temperaturas[0];
        double maxTemp = temperaturas[0];
        foreach (double temp in temperaturas)
        {
            if (temp < minTemp) minTemp = temp;
            if (temp > maxTemp) maxTemp = temp;
        }
        Console.WriteLine($"\nMenor temperatura: {minTemp}°C");
        Console.WriteLine($"Maior temperatura: {maxTemp}°C");
    }
}
```

---

## 2. Loop `for` — Repetição com Controle Total

```csharp
class LoopFor
{
    static void Main()
    {
        // Estrutura do for: inicialização; condição; incremento
        for (int i = 0; i < 5; i++)
        {
            Console.WriteLine($"i = {i}");
        }
        // Imprime: 0, 1, 2, 3, 4

        // Percorrer array com for (acesso pelo índice)
        string[] nomes = { "Ana", "Bruno", "Carlos", "Diana" };
        Console.WriteLine("\n--- Nomes com for ---");
        for (int i = 0; i < nomes.Length; i++)
        {
            Console.WriteLine($"[{i}] {nomes[i]}");
        }

        // Contagem regressiva
        Console.WriteLine("\n--- Contagem regressiva ---");
        for (int i = 10; i >= 1; i--)
        {
            Console.Write($"{i} ");
        }
        Console.WriteLine("🚀");

        // Incremento diferente de 1
        Console.WriteLine("\n--- Números pares de 0 a 20 ---");
        for (int i = 0; i <= 20; i += 2)
        {
            Console.Write($"{i} ");
        }
        Console.WriteLine();

        // Tabuada com for aninhado
        Console.WriteLine("\n--- Tabuada de 1 a 3 ---");
        for (int i = 1; i <= 3; i++)
        {
            for (int j = 1; j <= 10; j++)
            {
                Console.WriteLine($"{i} x {j} = {i * j}");
            }
            Console.WriteLine();
        }
    }
}
```

---

## 3. Loop `foreach` — Percorrendo Coleções

```csharp
class LoopForeach
{
    static void Main()
    {
        // foreach é mais simples para percorrer coleções
        // (quando não precisamos do índice)
        string[] cores = { "Vermelho", "Verde", "Azul", "Amarelo" };

        Console.WriteLine("--- Cores com foreach ---");
        foreach (string cor in cores)
        {
            Console.WriteLine($"  • {cor}");
        }

        // Calcular soma e média
        int[] notas = { 85, 92, 78, 96, 70, 88 };
        int soma = 0;
        foreach (int nota in notas)
        {
            soma += nota; // soma += nota é o mesmo que soma = soma + nota
        }
        double media = (double)soma / notas.Length;
        Console.WriteLine($"\nNotas: {string.Join(", ", notas)}");
        Console.WriteLine($"Soma: {soma}");
        Console.WriteLine($"Média: {media:F1}");

        // Quando usar for vs foreach?
        // Use foreach quando: você só precisa LER os valores
        // Use for quando: precisa do índice, ou modificar os elementos
    }
}
```

---

## 4. `while` e `do-while`

```csharp
class WhileDoWhile
{
    static void Main()
    {
        // while — verifica ANTES de executar (pode não executar nenhuma vez)
        Console.WriteLine("--- Adivinhe o número ---");
        int secreto = 42;
        int tentativa = 0;
        int tentativas = 0;

        while (tentativa != secreto)
        {
            Console.Write($"Chute um número: ");
            tentativa = int.Parse(Console.ReadLine());
            tentativas++;

            if (tentativa < secreto)
                Console.WriteLine("Muito baixo!");
            else if (tentativa > secreto)
                Console.WriteLine("Muito alto!");
        }
        Console.WriteLine($"🎉 Acertou em {tentativas} tentativa(s)!");

        // do-while — executa PELO MENOS UMA VEZ antes de verificar
        Console.WriteLine("\n--- Menu ---");
        string opcao;
        do
        {
            Console.WriteLine("1. Opção A");
            Console.WriteLine("2. Opção B");
            Console.WriteLine("0. Sair");
            Console.Write("Escolha: ");
            opcao = Console.ReadLine();

            switch (opcao)
            {
                case "1": Console.WriteLine("Executando A..."); break;
                case "2": Console.WriteLine("Executando B..."); break;
                case "0": Console.WriteLine("Até logo!"); break;
                default:  Console.WriteLine("Opção inválida!"); break;
            }
        } while (opcao != "0"); // repete até o usuário escolher sair
    }
}
```

---

## 5. `List<T>` — Lista de Tamanho Dinâmico

Diferente de arrays, `List<T>` cresce e encolhe dinamicamente.

```csharp
using System;
using System.Collections.Generic;

class ListaBasico
{
    static void Main()
    {
        // Criar uma lista de strings
        List<string> compras = new List<string>();

        // Add — adiciona ao final
        compras.Add("Leite");
        compras.Add("Pão");
        compras.Add("Ovos");
        compras.Add("Manteiga");

        Console.WriteLine($"Itens na lista: {compras.Count}");
        Console.WriteLine($"Lista: {string.Join(", ", compras)}");

        // Acessar por índice (igual ao array)
        Console.WriteLine($"Primeiro: {compras[0]}");
        Console.WriteLine($"Último: {compras[compras.Count - 1]}");

        // Remove — remove pela primeira ocorrência do valor
        compras.Remove("Pão");
        Console.WriteLine($"\nApós remover Pão: {string.Join(", ", compras)}");

        // RemoveAt — remove pelo índice
        compras.RemoveAt(0); // remove o índice 0 (Leite)
        Console.WriteLine($"Após RemoveAt(0): {string.Join(", ", compras)}");

        // Contains — verifica se contém o item
        Console.WriteLine($"\nContém Ovos? {compras.Contains("Ovos")}");
        Console.WriteLine($"Contém Pão? {compras.Contains("Pão")}");

        // Insert — insere em posição específica
        compras.Insert(0, "Frutas"); // insere "Frutas" na posição 0
        Console.WriteLine($"Após Insert: {string.Join(", ", compras)}");

        // Inicialização com valores
        List<int> numeros = new List<int> { 5, 3, 8, 1, 9, 2, 7 };

        // Sort — ordena in-place
        numeros.Sort();
        Console.WriteLine($"\nNúmeros ordenados: {string.Join(", ", numeros)}");

        // Iterar com foreach
        Console.WriteLine("\n--- Lista de compras ---");
        foreach (string item in compras)
        {
            Console.WriteLine($"  ☐ {item}");
        }
    }
}
```

---

## 6. `switch` — Seleção Múltipla

```csharp
class SwitchBasico
{
    static void Main()
    {
        Console.Write("Digite o número do dia da semana (1-7): ");
        int dia = int.Parse(Console.ReadLine());

        string nomeDia;
        switch (dia)
        {
            case 1:
                nomeDia = "Segunda-feira";
                break; // OBRIGATÓRIO — sem break, ocorre "fall-through"
            case 2:
                nomeDia = "Terça-feira";
                break;
            case 3:
                nomeDia = "Quarta-feira";
                break;
            case 4:
                nomeDia = "Quinta-feira";
                break;
            case 5:
                nomeDia = "Sexta-feira";
                break;
            case 6:
                nomeDia = "Sábado";
                break;
            case 7:
                nomeDia = "Domingo";
                break;
            default: // executado quando nenhum case combina
                nomeDia = "Dia inválido";
                break;
        }

        Console.WriteLine($"Dia: {nomeDia}");

        // Switch com múltiplos valores no mesmo case
        bool ehFimDeSemana = dia switch
        {
            6 or 7 => true,
            _      => false
        };
        Console.WriteLine($"É fim de semana? {ehFimDeSemana}");
    }
}
```

---

## 7. `Dictionary<K,V>` — Mapeamento Chave-Valor

```csharp
using System;
using System.Collections.Generic;

class DictionaryBasico
{
    static void Main()
    {
        // Dictionary — associa uma chave a um valor
        // chave deve ser ÚNICA
        Dictionary<string, int> idades = new Dictionary<string, int>();

        // Add — adiciona par chave/valor
        idades.Add("Ana", 25);
        idades.Add("Bruno", 30);
        idades.Add("Carlos", 22);

        // Acessar valor pela chave
        Console.WriteLine($"Idade da Ana: {idades["Ana"]}");

        // Verificar se chave existe (IMPORTANTE antes de acessar!)
        string nome = "Diana";
        if (idades.ContainsKey(nome))
        {
            Console.WriteLine($"Idade de {nome}: {idades[nome]}");
        }
        else
        {
            Console.WriteLine($"{nome} não está no dicionário");
        }

        // TryGetValue — acesso seguro (retorna false se não existir)
        if (idades.TryGetValue("Bruno", out int idadeBruno))
        {
            Console.WriteLine($"Idade do Bruno: {idadeBruno}");
        }

        // Atualizar valor (basta atribuir pela chave)
        idades["Ana"] = 26;
        Console.WriteLine($"Idade atualizada da Ana: {idades["Ana"]}");

        // Remover
        idades.Remove("Carlos");

        // Iterar sobre o dicionário
        Console.WriteLine("\n--- Todas as idades ---");
        foreach (KeyValuePair<string, int> par in idades)
        {
            Console.WriteLine($"  {par.Key}: {par.Value} anos");
        }

        // Contar ocorrências de palavras — uso clássico de Dictionary
        string frase = "banana maçã banana laranja maçã banana";
        string[] palavras = frase.Split(' ');
        Dictionary<string, int> contagem = new Dictionary<string, int>();

        foreach (string palavra in palavras)
        {
            if (contagem.ContainsKey(palavra))
                contagem[palavra]++;
            else
                contagem[palavra] = 1;
        }

        Console.WriteLine("\n--- Contagem de palavras ---");
        foreach (var par in contagem)
        {
            Console.WriteLine($"  {par.Key}: {par.Value}x");
        }
    }
}
```

---

## 8. Projeto Prático: Lista de Tarefas

```csharp
using System;
using System.Collections.Generic;

class ListaDeTarefas
{
    static void Main()
    {
        List<string> tarefas = new List<string>();
        string opcao;

        Console.WriteLine("=== Lista de Tarefas ===");

        do
        {
            Console.WriteLine($"\nTarefas: {tarefas.Count}");
            Console.WriteLine("1. Adicionar tarefa");
            Console.WriteLine("2. Listar tarefas");
            Console.WriteLine("3. Remover tarefa");
            Console.WriteLine("0. Sair");
            Console.Write("Opção: ");
            opcao = Console.ReadLine();

            switch (opcao)
            {
                case "1":
                    Console.Write("Nova tarefa: ");
                    string novaTarefa = Console.ReadLine();
                    if (!string.IsNullOrWhiteSpace(novaTarefa))
                    {
                        tarefas.Add(novaTarefa.Trim());
                        Console.WriteLine("✅ Tarefa adicionada!");
                    }
                    break;

                case "2":
                    if (tarefas.Count == 0)
                    {
                        Console.WriteLine("Nenhuma tarefa cadastrada.");
                    }
                    else
                    {
                        for (int i = 0; i < tarefas.Count; i++)
                        {
                            Console.WriteLine($"  {i + 1}. {tarefas[i]}");
                        }
                    }
                    break;

                case "3":
                    Console.Write("Número da tarefa para remover: ");
                    if (int.TryParse(Console.ReadLine(), out int idx) && idx >= 1 && idx <= tarefas.Count)
                    {
                        Console.WriteLine($"❌ Removendo: {tarefas[idx - 1]}");
                        tarefas.RemoveAt(idx - 1);
                    }
                    else
                    {
                        Console.WriteLine("Número inválido!");
                    }
                    break;
            }
        } while (opcao != "0");
    }
}
```

---

## 📝 Resumo do Nível Iniciante

| Conceito          | O que você aprendeu                                   |
|-------------------|-------------------------------------------------------|
| Arrays            | Coleção de tamanho fixo, acesso por índice           |
| Loop `for`        | Repetição com controle total (índice, condição)      |
| Loop `foreach`    | Percorrer coleções sem precisar do índice            |
| `while`           | Repetir enquanto condição for verdadeira             |
| `do-while`        | Executar pelo menos uma vez, depois verificar        |
| `List<T>`         | Lista dinâmica: Add, Remove, Count, Contains         |
| `switch`          | Selecionar entre múltiplos casos                     |
| `Dictionary<K,V>` | Mapear chave → valor, TryGetValue, ContainsKey       |

> **Próximo passo:** [Nível Intermediário](./apostila_intermediario.md) — Arrays aninhados, LINQ básico, Queue, Stack e mais!
