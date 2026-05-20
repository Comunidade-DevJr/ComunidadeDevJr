# Módulo 1 — ASP.NET Core APIs: Nível Intermediário

> **Pré-requisito:** Você já criou Minimal APIs, conhece rotas e retornos IResult.  
> Aqui você aprenderá a tornar suas APIs mais robustas, documentadas e configuráveis.

---

## 1. Validação com Data Annotations e Filtros

Validar dados de entrada é crítico. Sem validação, sua API pode receber dados inválidos e gerar erros difíceis de depurar.

### Instalação

```bash
# Já incluído no SDK, mas adicione o pacote para filtros:
dotnet add package MinimalApis.Extensions
```

### Criando DTOs com Data Annotations

```csharp
using System.ComponentModel.DataAnnotations;

// DTO com regras de validação declarativas
public class CriarProdutoRequest
{
    [Required(ErrorMessage = "Nome é obrigatório")]
    [StringLength(100, MinimumLength = 3, ErrorMessage = "Nome deve ter entre 3 e 100 caracteres")]
    public string Nome { get; set; } = string.Empty;

    [Range(0.01, 99999.99, ErrorMessage = "Preço deve estar entre R$0,01 e R$99.999,99")]
    public decimal Preco { get; set; }

    [Range(0, int.MaxValue, ErrorMessage = "Estoque não pode ser negativo")]
    public int EstoqueInicial { get; set; }

    [EmailAddress(ErrorMessage = "Email do fornecedor inválido")]
    public string? EmailFornecedor { get; set; }
}
```

### ValidationFilter customizado

```csharp
using System.ComponentModel.DataAnnotations;

// Filtro que valida automaticamente antes de chamar o handler
public class ValidationFilter<T> : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        // Tenta encontrar o argumento do tipo T no contexto
        var argumentoParaValidar = context.Arguments
            .OfType<T>()
            .FirstOrDefault();

        if (argumentoParaValidar is null)
            return Results.BadRequest("Corpo da requisição inválido ou ausente.");

        // Executa a validação via Data Annotations
        var errosDeValidacao = new List<ValidationResult>();
        var contextoDeValidacao = new ValidationContext(argumentoParaValidar);
        bool valido = Validator.TryValidateObject(
            argumentoParaValidar,
            contextoDeValidacao,
            errosDeValidacao,
            validateAllProperties: true);

        if (!valido)
        {
            // Retorna 400 com mapa de campo → lista de erros
            var erros = errosDeValidacao
                .GroupBy(e => e.MemberNames.FirstOrDefault() ?? "geral")
                .ToDictionary(
                    g => g.Key,
                    g => g.Select(e => e.ErrorMessage!).ToArray());

            return Results.ValidationProblem(erros);
        }

        // Sem erros: continua para o handler real
        return await next(context);
    }
}

// Usando o filtro em endpoints
app.MapPost("/produtos", (CriarProdutoRequest request, IProdutoService service) =>
{
    var produto = service.Criar(request);
    return Results.Created($"/produtos/{produto.Id}", produto);
})
.AddEndpointFilter<ValidationFilter<CriarProdutoRequest>>();
// O filtro roda ANTES do handler acima
```

---

## 2. Configuração com IConfiguration e appsettings.json

Nunca coloque strings de conexão ou chaves de API diretamente no código. Use o sistema de configuração do .NET:

```json
// appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "Banco": {
    "ConexaoPrincipal": "Server=localhost;Database=MeuDb;Trusted_Connection=true",
    "TimeoutSegundos": 30,
    "MaxConexoes": 100
  },
  "ApiExterna": {
    "BaseUrl": "https://api.parceiro.com",
    "ChaveApi": "COLOQUE_NA_VARIAVEL_DE_AMBIENTE",
    "TimeoutMs": 5000
  },
  "Funcionalidades": {
    "CacheHabilitado": true,
    "LimiteProdutosPorPagina": 50
  }
}
```

```csharp
var builder = WebApplication.CreateBuilder(args);

// ==========================================
// Lendo configurações de forma tipada (Options Pattern)
// ==========================================

// 1. Define a classe de configuração
public class BancoOptions
{
    // O nome da seção em appsettings.json
    public const string NomeSeccao = "Banco";

    public string ConexaoPrincipal { get; set; } = string.Empty;
    public int TimeoutSegundos { get; set; } = 30;
    public int MaxConexoes { get; set; } = 10;
}

// 2. Registra e vincula a seção ao tipo
builder.Services.Configure<BancoOptions>(
    builder.Configuration.GetSection(BancoOptions.NomeSeccao));

var app = builder.Build();

// 3. Usa IOptions<T> no endpoint para acessar a configuração
app.MapGet("/config/banco", (IOptions<BancoOptions> options) =>
{
    var config = options.Value;
    // NUNCA retorne dados sensíveis em produção!
    return Results.Ok(new
    {
        TimeoutSegundos = config.TimeoutSegundos,
        MaxConexoes = config.MaxConexoes
        // Não retornamos a string de conexão por segurança
    });
});

// Leitura direta (menos preferida, mas útil para valores simples)
app.MapGet("/info", (IConfiguration config) =>
{
    var limiteItens = config.GetValue<int>("Funcionalidades:LimiteProdutosPorPagina");
    return Results.Ok(new { LimiteItens = limiteItens });
});
```

---

## 3. Swagger / OpenAPI com Swashbuckle

Swagger gera documentação interativa da sua API automaticamente — seus colegas e clientes poderão ver e testar os endpoints pelo navegador.

```bash
dotnet add package Swashbuckle.AspNetCore
```

```csharp
var builder = WebApplication.CreateBuilder(args);

// Adiciona serviços necessários para o Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "Minha API de Produtos",
        Version = "v1",
        Description = "API para gerenciamento de produtos do e-commerce",
        Contact = new OpenApiContact
        {
            Name = "Time de Desenvolvimento",
            Email = "dev@empresa.com"
        }
    });
});

var app = builder.Build();

// Habilita o Swagger apenas em ambiente de desenvolvimento
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();       // Gera o JSON da spec OpenAPI
    app.UseSwaggerUI();     // Serve a interface visual em /swagger
}

// Adicionando metadados aos endpoints para o Swagger
app.MapGet("/produtos/{id}", (int id, IProdutoService service) =>
{
    var produto = service.BuscarPorId(id);
    return produto is null ? Results.NotFound() : Results.Ok(produto);
})
.WithName("BuscarProduto")           // Nome da operação
.WithSummary("Busca um produto por ID")
.WithDescription("Retorna os detalhes completos de um produto. Retorna 404 se não encontrado.")
.WithTags("Produtos")                // Agrupa na UI do Swagger
.Produces<Produto>(200)              // Documenta o tipo de retorno
.Produces(404);                      // Documenta o status 404

app.MapPost("/produtos", (CriarProdutoRequest request, IProdutoService service) =>
{
    var produto = service.Criar(request);
    return Results.Created($"/produtos/{produto.Id}", produto);
})
.WithName("CriarProduto")
.WithSummary("Cria um novo produto")
.WithTags("Produtos")
.Produces<Produto>(201)
.Produces<ValidationProblemDetails>(400);

app.Run();
```

---

## 4. Grupos de Rotas com MapGroup

Organize endpoints relacionados evitando repetição de prefixos:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IProdutoService, ProdutoService>();
builder.Services.AddScoped<ICategoriaService, CategoriaService>();
var app = builder.Build();

// ==========================================
// Sem MapGroup (repetição de prefixo)
// ==========================================
// app.MapGet("/api/v1/produtos", ...);
// app.MapGet("/api/v1/produtos/{id}", ...);
// app.MapPost("/api/v1/produtos", ...);
// app.MapGet("/api/v1/categorias", ...);

// ==========================================
// COM MapGroup (prefixo centralizado)
// ==========================================

// Define o grupo com prefixo base + tag Swagger
var produtos = app.MapGroup("/api/v1/produtos")
    .WithTags("Produtos")
    .RequireAuthorization(); // Aplica autenticação para TODOS do grupo

produtos.MapGet("/", (IProdutoService service) =>
    Results.Ok(service.ListarTodos()));

produtos.MapGet("/{id}", (int id, IProdutoService service) =>
{
    var produto = service.BuscarPorId(id);
    return produto is null ? Results.NotFound() : Results.Ok(produto);
});

produtos.MapPost("/", (CriarProdutoRequest req, IProdutoService service) =>
{
    var produto = service.Criar(req);
    return Results.Created($"/api/v1/produtos/{produto.Id}", produto);
})
.AddEndpointFilter<ValidationFilter<CriarProdutoRequest>>();

// Grupo aninhado para sub-recursos
var categorias = app.MapGroup("/api/v1/categorias").WithTags("Categorias");

categorias.MapGet("/", (ICategoriaService service) =>
    Results.Ok(service.ListarTodas()));

categorias.MapGet("/{id}/produtos", (int id, IProdutoService service) =>
    Results.Ok(service.ListarPorCategoria(id)));

app.Run();
```

---

## 5. Filtros de Endpoint (EndpointFilter)

Filtros executam lógica ANTES e/ou DEPOIS de cada handler. Úteis para logging, timing, autorização customizada:

```csharp
// Filtro de logging: registra duração de cada requisição
public class LoggingFilter : IEndpointFilter
{
    private readonly ILogger<LoggingFilter> _logger;

    public LoggingFilter(ILogger<LoggingFilter> logger)
    {
        _logger = logger;
    }

    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var endpoint = context.HttpContext.GetEndpoint()?.DisplayName ?? "desconhecido";
        var inicio = DateTime.UtcNow;

        _logger.LogInformation("Iniciando {Endpoint}", endpoint);

        // Executa o próximo filtro ou o handler real
        var resultado = await next(context);

        var duracao = DateTime.UtcNow - inicio;
        _logger.LogInformation("Finalizado {Endpoint} em {DuracaoMs}ms",
            endpoint, duracao.TotalMilliseconds);

        return resultado;
    }
}

// Aplicando filtros — a ordem importa! São executados de fora para dentro
app.MapPost("/produtos", (CriarProdutoRequest req, IProdutoService service) =>
{
    var produto = service.Criar(req);
    return Results.Created($"/produtos/{produto.Id}", produto);
})
.AddEndpointFilter<LoggingFilter>()                          // Executa 1º (mais externo)
.AddEndpointFilter<ValidationFilter<CriarProdutoRequest>>(); // Executa 2º (mais interno)
// Ordem real: LoggingFilter → ValidationFilter → Handler → ValidationFilter → LoggingFilter
```

---

## 6. Configuração de CORS

CORS (Cross-Origin Resource Sharing) controla quais domínios podem acessar sua API pelo navegador:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors(options =>
{
    // Política permissiva para desenvolvimento
    options.AddPolicy("Desenvolvimento", policy =>
        policy.AllowAnyOrigin()    // Qualquer domínio
              .AllowAnyMethod()   // GET, POST, PUT, DELETE...
              .AllowAnyHeader()); // Qualquer header

    // Política restritiva para produção
    options.AddPolicy("Producao", policy =>
        policy.WithOrigins(
                "https://meuapp.com",
                "https://www.meuapp.com")
              .WithMethods("GET", "POST", "PUT", "DELETE")
              .WithHeaders("Content-Type", "Authorization")
              .AllowCredentials()); // Permite cookies e auth
});

var app = builder.Build();

// Aplica CORS globalmente (DEVE vir antes dos endpoints)
if (app.Environment.IsDevelopment())
    app.UseCors("Desenvolvimento");
else
    app.UseCors("Producao");

// Ou aplica por endpoint específico
app.MapGet("/publico", () => "Acessível por todos")
    .RequireCors("Desenvolvimento");

app.Run();
```

---

## 7. Projeto Intermediário: API de E-commerce

Projeto combinando todos os conceitos com estrutura real:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(o => o.SwaggerDoc("v1",
    new OpenApiInfo { Title = "E-commerce API", Version = "v1" }));

builder.Services.AddCors(o => o.AddDefaultPolicy(p =>
    p.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader()));

builder.Services.Configure<AppSettings>(
    builder.Configuration.GetSection("AppSettings"));
builder.Services.AddSingleton<IProdutoService, ProdutoService>();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseCors();

// Grupo de produtos com validação e logging automáticos
var produtos = app.MapGroup("/api/v1/produtos")
    .WithTags("Produtos")
    .AddEndpointFilter<LoggingFilter>();

produtos.MapGet("/", (IProdutoService svc, string? busca, int pagina = 1) =>
{
    var resultado = svc.Listar(busca, pagina);
    return Results.Ok(resultado);
})
.WithSummary("Lista produtos com paginação e busca");

produtos.MapGet("/{id:int}", (int id, IProdutoService svc) =>
{
    var produto = svc.BuscarPorId(id);
    return produto is null
        ? Results.NotFound(new { Mensagem = $"Produto {id} não encontrado" })
        : Results.Ok(produto);
})
.WithSummary("Busca produto por ID")
.Produces<Produto>(200)
.Produces(404);

produtos.MapPost("/", (CriarProdutoRequest req, IProdutoService svc) =>
{
    var produto = svc.Criar(req);
    return Results.Created($"/api/v1/produtos/{produto.Id}", produto);
})
.AddEndpointFilter<ValidationFilter<CriarProdutoRequest>>()
.WithSummary("Cria novo produto")
.Produces<Produto>(201)
.Produces<ValidationProblemDetails>(400);

app.Run();

// DTOs e configurações
public class CriarProdutoRequest
{
    [Required] [StringLength(200, MinimumLength = 3)]
    public string Nome { get; set; } = string.Empty;

    [Range(0.01, 999999)] public decimal Preco { get; set; }
    [Range(0, 10000)] public int Estoque { get; set; }
}

public class AppSettings
{
    public int LimitePorPagina { get; set; } = 20;
    public bool SwaggerHabilitado { get; set; } = true;
}
```

---

## Resumo

| Tópico           | Quando usar                                                      |
|------------------|------------------------------------------------------------------|
| ValidationFilter | Sempre que receber dados de entrada do usuário                   |
| IConfiguration   | Para qualquer valor que muda por ambiente (dev/staging/prod)     |
| Swagger          | Em todo projeto API que terá outros consumidores                  |
| MapGroup         | Quando há 3+ endpoints com o mesmo prefixo/comportamento         |
| CORS             | Sempre que o front-end estiver em domínio/porta diferente da API |

**Próximo passo:** `apostila_avancado.md` — Rate Limiting, middleware customizado e Health Checks.
