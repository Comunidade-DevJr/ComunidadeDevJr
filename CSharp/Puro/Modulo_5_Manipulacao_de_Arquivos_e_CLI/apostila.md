# Apostila Módulo 5: Manipulação de Arquivos, Exceções e Parâmetros CLI

Neste último módulo de C# Puro, você aprenderá a ler e salvar dados no disco rígido (arquivos de texto e JSON), tratar erros de forma robusta e receber parâmetros diretamente do terminal para construir ferramentas CLI profissionais.

---

## 1. Manipulação de Arquivos (`System.IO`)

O namespace `System.IO` fornece classes para ler e escrever arquivos físicos no computador. As formas mais diretas e modernas são através da classe estática `File`.

### 1.1 Escrita e Leitura de Texto
```csharp
using System.IO;

string caminho = "dados.txt";
string conteudo = "Comunidade Dev Jr - Trilha de C#";

// Escrever texto em um arquivo (sobrescreve se já existir)
File.WriteAllText(caminho, conteudo);

// Adicionar texto ao final de um arquivo existente
File.AppendAllText(caminho, "\nNova linha de texto.");

// Ler todo o conteúdo do arquivo como uma única string
string textoLido = File.ReadAllText(caminho);
Console.WriteLine(textoLido);

// Ler o arquivo como um array de strings (uma por linha)
string[] linhas = File.ReadAllLines(caminho);
```

---

## 2. Persistência de Dados com JSON (`System.Text.Json`)

Para salvar estados complexos de objetos, a serialização JSON é o padrão no .NET através do namespace `System.Text.Json`.

```csharp
using System.Text.Json;

public record Aluno(string Nome, double Nota);

// 2.1 Serialização (Objeto -> String JSON)
var aluno = new Aluno("Rodrigo", 9.2);
string jsonString = JsonSerializer.Serialize(aluno);
File.WriteAllText("aluno.json", jsonString);

// 2.2 Deserialização (String JSON -> Objeto)
string jsonLido = File.ReadAllText("aluno.json");
Aluno? alunoCarregado = JsonSerializer.Deserialize<Aluno>(jsonLido);
Console.WriteLine($"Aluno: {alunoCarregado?.Nome} | Nota: {alunoCarregado?.Nota}");
```

---

## 3. Tratamento de Exceções (`try-catch-finally`)

Para evitar que erros de execução quebrem a aplicação (como tentar ler um arquivo que não existe), estruturamos blocos de tratamento de exceções.

```csharp
try
{
    string conteudo = File.ReadAllText("arquivo_inexistente.txt");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"Erro: O arquivo não foi encontrado. Detalhe: {ex.Message}");
}
catch (Exception ex)
{
    // Captura qualquer outro erro genérico
    Console.WriteLine($"Erro inesperado: {ex.Message}");
}
finally
{
    // Bloco executado SEMPRE, ocorrendo erro ou não (ideal para fechar conexões)
    Console.WriteLine("Fim da operação.");
}
```

### 3.1 Criando Exceções Personalizadas
```csharp
public class SaldoInsuficienteException : Exception
{
    public SaldoInsuficienteException(string mensagem) : base(mensagem) { }
}

// Lançando a exceção
// throw new SaldoInsuficienteException("Você não tem saldo suficiente para realizar esta operação.");
```

---

## 4. Construindo Ferramentas CLI com Argumentos (`args`)

Em programas C# executados no console, qualquer argumento digitado após o comando de execução é passado para o programa através de um array de strings. Se usarmos Top-Level Statements, o array `args` está automaticamente disponível no escopo do arquivo.

```csharp
// Exemplo de execução: dotnet run -- add "Tarefa de teste"

if (args.Length == 0)
{
    Console.WriteLine("Uso do programa:");
    Console.WriteLine("  dotnet run -- listar");
    Console.WriteLine("  dotnet run -- add [nome]");
    return;
}

string comando = args[0].ToLower();

switch (comando)
{
    case "listar":
        Console.WriteLine("Exibindo lista de itens...");
        break;
    case "add":
        if (args.Length < 2)
        {
            Console.WriteLine("Erro: Você deve informar o nome do item a ser adicionado.");
            return;
        }
        string nomeItem = args[1];
        Console.WriteLine($"Item '{nomeItem}' adicionado com sucesso!");
        break;
    default:
        Console.WriteLine("Comando desconhecido.");
        break;
}
```
*Dica: O caractere `--` separa os argumentos do comando `dotnet run` dos argumentos que serão realmente enviados para o seu programa C#.*
