# Módulo 1 — ASP.NET Core APIs: Nível Iniciante

> **Para quem é esta apostila?**  
> Para quem está começando do zero com ASP.NET Core. Você aprenderá a criar APIs do zero usando a abordagem **Minimal API**, a mais simples e moderna do .NET.

---

## 1. O que é uma API?

Uma **API (Application Programming Interface)** é um programa que recebe requisições HTTP e devolve respostas. Por exemplo:
- O aplicativo de celular chama `GET /produtos` → a API devolve a lista de produtos em JSON.
- O front-end web chama `POST /pedidos` → a API salva o pedido e devolve confirmação.

---

## 2. Criando seu primeiro projeto

Abra o terminal e execute:

```bash
# Cria uma nova Minimal API chamada "MinhaApi"
dotnet new web -n MinhaApi

# Entra na pasta do projeto
cd MinhaApi

# Executa a API
dotnet run
```

O .NET criará um projeto com apenas dois arquivos principais:
- `Program.cs` — onde tudo acontece
- `MinhaApi.csproj` — configurações do projeto

---

## 3. Entendendo o Program.cs padrão

```csharp
// Program.cs gerado automaticamente pelo template

// 1. Cria o "construtor" da aplicação (configura serviços)
var builder = WebApplication.CreateBuilder(args);

// 2. Constrói a aplicação com os serviços configurados
var app = builder.Build();

// 3. Define uma rota GET no caminho "/"
app.MapGet("/", () => "Hello World!");

// 4. Inicia o servidor e fica escutando requisições
app.Run();
```

---

## 4. Rotas HTTP: GET, POST, PUT, DELETE

As quatro operações principais de uma API REST:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// ==========================================
// GET — Buscar informações (sem corpo na requisição)
// ==========================================

// Retorna texto simples
app.MapGet("/", () => "API funcionando!");

// Retorna um objeto (automaticamente convertido para JSON)
app.MapGet("/produto", () => new { Id = 1, Nome = "Camiseta", Preco = 59.90 });

// Recebe parâmetro de rota: GET /produtos/42
app.MapGet("/produtos/{id}", (int id) =>
{
    // O {id} na URL é capturado como parâmetro int
    return $"Buscando produto com ID = {id}";
});

// ==========================================
// POST — Criar um novo recurso (tem corpo JSON)
// ==========================================

app.MapPost("/produtos", (ProdutoRequest request) =>
{
    // O corpo da requisição JSON é desserializado automaticamente
    Console.WriteLine($"Criando produto: {request.Nome}");
    return Results.Created($"/produtos/1", request);
});

// ==========================================
// PUT — Atualizar um recurso existente completo
// ==========================================

app.MapPut("/produtos/{id}", (int id, ProdutoRequest request) =>
{
    // Recebe ID pela URL e os dados atualizados pelo corpo
    Console.WriteLine($"Atualizando produto {id}: {request.Nome}");
    return Results.Ok(new { Mensagem = "Produto atualizado!", Id = id });
});

// ==========================================
// DELETE — Remover um recurso
// ==========================================

app.MapDelete("/produtos/{id}", (int id) =>
{
    Console.WriteLine($"Removendo produto {id}");
    return Results.NoContent(); // 204: sucesso sem conteúdo de retorno
});

app.Run();

// DTO (Data Transfer Object) — representa o corpo da requisição JSON
// "record" é uma classe imutável e concisa para dados
record ProdutoRequest(string Nome, decimal Preco, int EstoqueInicial);
```

---

## 5. Retornando resultados com IResult

O `Results` é uma classe que cria respostas HTTP padronizadas. Use sempre que possível:

```csharp
app.MapGet("/produtos/{id}", (int id) =>
{
    // Simula uma busca no banco de dados
    var produtoEncontrado = id == 1; // Só existe o produto de ID 1

    if (!produtoEncontrado)
    {
        // 404 Not Found — o recurso não existe
        return Results.NotFound(new { Mensagem = $"Produto {id} não encontrado" });
    }

    var produto = new { Id = id, Nome = "Camiseta", Preco = 59.90m };

    // 200 OK — tudo certo, retorna o objeto como JSON
    return Results.Ok(produto);
});

app.MapPost("/produtos", (ProdutoRequest request) =>
{
    if (string.IsNullOrWhiteSpace(request.Nome))
    {
        // 400 Bad Request — dados inválidos enviados pelo cliente
        return Results.BadRequest(new { Mensagem = "Nome do produto é obrigatório" });
    }

    var novoProduto = new { Id = 99, Nome = request.Nome, Preco = request.Preco };

    // 201 Created — recurso criado com sucesso
    // Primeiro argumento: URL para acessar o novo recurso
    // Segundo argumento: o objeto criado (vai no corpo da resposta)
    return Results.Created($"/produtos/{novoProduto.Id}", novoProduto);
});
```

### Tabela rápida de IResult mais usados

| Método               | Status HTTP | Quando usar                          |
|----------------------|-------------|--------------------------------------|
| `Results.Ok(obj)`    | 200         | Sucesso com dados para retornar       |
| `Results.Created()`  | 201         | Recurso criado com sucesso            |
| `Results.NoContent()`| 204         | Sucesso, nada a retornar              |
| `Results.BadRequest()` | 400       | Dados inválidos do cliente            |
| `Results.NotFound()` | 404         | Recurso não encontrado                |

---

## 6. Injeção de Dependência (DI) básica

Injeção de Dependência é uma forma de criar serviços e deixar o .NET gerenciar quem os usa. Você "registra" o serviço e depois "pede" ele nos endpoints.

```csharp
var builder = WebApplication.CreateBuilder(args);

// ==========================================
// Registrando serviços no contêiner de DI
// ==========================================

// AddSingleton: cria UMA instância para toda a vida da aplicação
builder.Services.AddSingleton<IEstoqueService, EstoqueService>();

// AddScoped: cria UMA instância por requisição HTTP
builder.Services.AddScoped<IProdutoService, ProdutoService>();

// AddTransient: cria uma NOVA instância cada vez que é pedida
// (menos comum, use para serviços leves e stateless)
builder.Services.AddTransient<IEmailService, EmailService>();

var app = builder.Build();

// O .NET injeta automaticamente o serviço pelo tipo
app.MapGet("/estoque/{produtoId}", (int produtoId, IEstoqueService estoqueService) =>
{
    // estoqueService foi criado e injetado pelo .NET automaticamente
    var quantidade = estoqueService.ObterQuantidade(produtoId);
    return Results.Ok(new { ProdutoId = produtoId, Quantidade = quantidade });
});

app.MapPost("/produtos", (ProdutoRequest request, IProdutoService produtoService) =>
{
    var novoProduto = produtoService.Criar(request.Nome, request.Preco);
    return Results.Created($"/produtos/{novoProduto.Id}", novoProduto);
});

app.Run();

// ==========================================
// Interfaces e implementações dos serviços
// ==========================================

// Interface define o "contrato" — o que o serviço DEVE fazer
public interface IEstoqueService
{
    int ObterQuantidade(int produtoId);
}

// Implementação concreta — como realmente faz
public class EstoqueService : IEstoqueService
{
    // Em um projeto real, aqui consultaria o banco de dados
    private readonly Dictionary<int, int> _estoque = new()
    {
        { 1, 50 },
        { 2, 12 },
        { 3, 0  }
    };

    public int ObterQuantidade(int produtoId)
    {
        return _estoque.TryGetValue(produtoId, out var qtd) ? qtd : -1;
    }
}

public interface IProdutoService
{
    Produto Criar(string nome, decimal preco);
}

public class ProdutoService : IProdutoService
{
    private static int _proximoId = 1;

    public Produto Criar(string nome, decimal preco)
    {
        return new Produto { Id = _proximoId++, Nome = nome, Preco = preco };
    }
}

// Modelos de dados
public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
}

// DTO de entrada
record ProdutoRequest(string Nome, decimal Preco);
```

---

## 7. Query Strings — Parâmetros na URL

Além de parâmetros de rota (`/produtos/{id}`), você pode receber parâmetros de query string (`/produtos?categoria=roupas&pagina=1`):

```csharp
// GET /produtos?categoria=roupas&pagina=2&tamanhoPagina=10
app.MapGet("/produtos", (string? categoria, int pagina = 1, int tamanhoPagina = 10) =>
{
    // Parâmetros com "?" são opcionais (podem ser null)
    // Parâmetros com valor padrão (= 1) têm valor se não informados
    return Results.Ok(new
    {
        Pagina = pagina,
        TamanhoPagina = tamanhoPagina,
        Categoria = categoria ?? "todas",
        Produtos = new[] { "Camiseta", "Calça", "Tênis" }
    });
});
```

---

## 8. Projeto completo: API de Tarefas

Vamos criar uma API completa de lista de tarefas para praticar tudo que aprendemos:

```csharp
// Program.cs — API de Tarefas completa
var builder = WebApplication.CreateBuilder(args);

// Registra o repositório de tarefas como singleton (dados na memória)
builder.Services.AddSingleton<ITarefaRepository, TarefaRepository>();

var app = builder.Build();

// Listar todas as tarefas (com filtro opcional por status)
app.MapGet("/tarefas", (bool? concluida, ITarefaRepository repo) =>
{
    var tarefas = repo.ListarTodas();

    if (concluida.HasValue)
        tarefas = tarefas.Where(t => t.Concluida == concluida.Value).ToList();

    return Results.Ok(tarefas);
});

// Buscar uma tarefa por ID
app.MapGet("/tarefas/{id}", (int id, ITarefaRepository repo) =>
{
    var tarefa = repo.BuscarPorId(id);
    return tarefa is null
        ? Results.NotFound(new { Mensagem = $"Tarefa {id} não encontrada" })
        : Results.Ok(tarefa);
});

// Criar nova tarefa
app.MapPost("/tarefas", (CriarTarefaRequest request, ITarefaRepository repo) =>
{
    if (string.IsNullOrWhiteSpace(request.Titulo))
        return Results.BadRequest(new { Mensagem = "Título é obrigatório" });

    var tarefa = repo.Criar(request.Titulo, request.Descricao);
    return Results.Created($"/tarefas/{tarefa.Id}", tarefa);
});

// Marcar tarefa como concluída
app.MapPut("/tarefas/{id}/concluir", (int id, ITarefaRepository repo) =>
{
    var tarefa = repo.BuscarPorId(id);
    if (tarefa is null)
        return Results.NotFound();

    repo.Concluir(id);
    return Results.Ok(new { Mensagem = "Tarefa concluída!" });
});

// Remover tarefa
app.MapDelete("/tarefas/{id}", (int id, ITarefaRepository repo) =>
{
    if (repo.BuscarPorId(id) is null)
        return Results.NotFound();

    repo.Remover(id);
    return Results.NoContent();
});

app.Run();

// ==========================================
// Modelos e repositório
// ==========================================

public class Tarefa
{
    public int Id { get; set; }
    public string Titulo { get; set; } = string.Empty;
    public string? Descricao { get; set; }
    public bool Concluida { get; set; }
    public DateTime CriadaEm { get; set; }
}

record CriarTarefaRequest(string Titulo, string? Descricao);

public interface ITarefaRepository
{
    List<Tarefa> ListarTodas();
    Tarefa? BuscarPorId(int id);
    Tarefa Criar(string titulo, string? descricao);
    void Concluir(int id);
    void Remover(int id);
}

public class TarefaRepository : ITarefaRepository
{
    private readonly List<Tarefa> _tarefas = new();
    private int _proximoId = 1;

    public List<Tarefa> ListarTodas() => _tarefas.ToList();

    public Tarefa? BuscarPorId(int id) =>
        _tarefas.FirstOrDefault(t => t.Id == id);

    public Tarefa Criar(string titulo, string? descricao)
    {
        var tarefa = new Tarefa
        {
            Id = _proximoId++,
            Titulo = titulo,
            Descricao = descricao,
            Concluida = false,
            CriadaEm = DateTime.UtcNow
        };
        _tarefas.Add(tarefa);
        return tarefa;
    }

    public void Concluir(int id)
    {
        var tarefa = BuscarPorId(id);
        if (tarefa is not null) tarefa.Concluida = true;
    }

    public void Remover(int id)
    {
        var tarefa = BuscarPorId(id);
        if (tarefa is not null) _tarefas.Remove(tarefa);
    }
}
```

---

## 9. Testando sua API

Use o **curl** no terminal ou instale o **Postman** (gratuito):

```bash
# Listar tarefas
curl http://localhost:5000/tarefas

# Criar tarefa (envia JSON no corpo)
curl -X POST http://localhost:5000/tarefas \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Estudar .NET", "descricao": "Módulo 1 da trilha"}'

# Buscar tarefa por ID
curl http://localhost:5000/tarefas/1

# Concluir tarefa
curl -X PUT http://localhost:5000/tarefas/1/concluir

# Remover tarefa
curl -X DELETE http://localhost:5000/tarefas/1
```

---

## Resumo

| Conceito          | O que aprendemos                                      |
|-------------------|-------------------------------------------------------|
| Minimal API       | `WebApplication.Create()` + `MapGet/Post/Put/Delete`  |
| IResult           | `Results.Ok/Created/NotFound/BadRequest/NoContent`    |
| Parâmetros        | Rota `{id}`, query string `?campo=valor`, corpo JSON  |
| DI                | `AddSingleton/Scoped/Transient` + injeção nos lambdas |
| record/DTO        | Modelar dados de entrada/saída de forma simples        |

**Próximo passo:** Leia a `apostila_intermediario.md` para aprender validação, configuração e documentação com Swagger.
