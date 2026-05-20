# Módulo 1 — ASP.NET Core APIs: Nível Avançado

> **Pré-requisito:** Você domina Minimal APIs, validação, configuração e Swagger.  
> Aqui você aprenderá a construir APIs prontas para produção: resilientes, observáveis e performáticas.

---

## 1. Rate Limiting — Proteção contra abuso

Rate limiting limita quantas requisições um cliente pode fazer em um período. Indispensável para evitar ataques DDoS e sobrecarga.

```bash
# Já incluso no .NET 7+, sem pacote adicional necessário
# Para .NET 6, use: dotnet add package AspNetCoreRateLimit
```

```csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);

// ==========================================
// Configurando políticas de Rate Limiting
// ==========================================
builder.Services.AddRateLimiter(options =>
{
    // Política 1: Fixed Window — N requisições por janela de tempo fixa
    options.AddFixedWindowLimiter("api-geral", limiterOptions =>
    {
        limiterOptions.PermitLimit = 100;        // 100 requisições
        limiterOptions.Window = TimeSpan.FromMinutes(1); // por minuto
        limiterOptions.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        limiterOptions.QueueLimit = 10;          // fila de até 10 esperando
    });

    // Política 2: Sliding Window — distribuído ao longo do tempo
    options.AddSlidingWindowLimiter("busca-produtos", limiterOptions =>
    {
        limiterOptions.PermitLimit = 30;
        limiterOptions.Window = TimeSpan.FromSeconds(30);
        limiterOptions.SegmentsPerWindow = 3;   // divide a janela em 3 segmentos
    });

    // Política 3: Token Bucket — por usuário autenticado
    options.AddTokenBucketLimiter("usuario-autenticado", limiterOptions =>
    {
        limiterOptions.TokenLimit = 50;          // bucket com 50 tokens
        limiterOptions.ReplenishmentPeriod = TimeSpan.FromSeconds(10);
        limiterOptions.TokensPerPeriod = 10;    // recarrega 10 a cada 10s
        limiterOptions.AutoReplenishment = true;
    });

    // Resposta padrão quando limite é atingido
    options.OnRejected = async (context, cancellationToken) =>
    {
        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        context.HttpContext.Response.Headers.RetryAfter = "60"; // segundos para tentar de novo

        await context.HttpContext.Response.WriteAsJsonAsync(new
        {
            Erro = "Limite de requisições atingido. Tente novamente em 60 segundos.",
            Tipo = "rate_limit_exceeded"
        }, cancellationToken);
    };
});

var app = builder.Build();

// Ativa o middleware de rate limiting (ordem importa!)
app.UseRateLimiter();

// Aplicando rate limiting por endpoint/grupo
var api = app.MapGroup("/api")
    .RequireRateLimiting("api-geral"); // Aplica a todo o grupo

api.MapGet("/produtos", (IProdutoService svc) => Results.Ok(svc.ListarTodos()))
    .RequireRateLimiting("busca-produtos"); // Sobrescreve com política mais restritiva

api.MapGet("/admin/relatorio", (IRelatorioService svc) => svc.GerarRelatorio())
    .RequireRateLimiting("usuario-autenticado")
    .RequireAuthorization("admin");

app.Run();
```

---

## 2. Middleware Customizado no Pipeline

O pipeline de middlewares do ASP.NET Core processa cada requisição em cadeia. Criar middlewares customizados permite interceptar todas as requisições:

```csharp
// ==========================================
// Middleware como classe (recomendado para lógica complexa)
// ==========================================
public class CorrelationIdMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<CorrelationIdMiddleware> _logger;
    private const string CorrelationIdHeader = "X-Correlation-ID";

    public CorrelationIdMiddleware(
        RequestDelegate next,
        ILogger<CorrelationIdMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Pega o correlation ID do header ou gera um novo
        var correlationId = context.Request.Headers[CorrelationIdHeader].FirstOrDefault()
                            ?? Guid.NewGuid().ToString();

        // Adiciona ao contexto para uso em toda a requisição
        context.Items["CorrelationId"] = correlationId;

        // Adiciona ao header de resposta para rastreabilidade
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[CorrelationIdHeader] = correlationId;
            return Task.CompletedTask;
        });

        // Adiciona ao escopo do log para todas as mensagens desta requisição
        using (_logger.BeginScope(new Dictionary<string, object>
        {
            ["CorrelationId"] = correlationId,
            ["Path"] = context.Request.Path
        }))
        {
            _logger.LogInformation("Requisição iniciada: {Method} {Path}",
                context.Request.Method, context.Request.Path);

            var sw = System.Diagnostics.Stopwatch.StartNew();
            await _next(context); // Passa para o próximo middleware
            sw.Stop();

            _logger.LogInformation("Requisição finalizada: {StatusCode} em {ElapsedMs}ms",
                context.Response.StatusCode, sw.ElapsedMilliseconds);
        }
    }
}

// Middleware de tratamento global de exceções
public class GlobalExceptionHandlerMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionHandlerMiddleware> _logger;

    public GlobalExceptionHandlerMiddleware(RequestDelegate next,
        ILogger<GlobalExceptionHandlerMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exceção não tratada em {Path}", context.Request.Path);
            await TratarExcecaoAsync(context, ex);
        }
    }

    private static async Task TratarExcecaoAsync(HttpContext context, Exception ex)
    {
        context.Response.ContentType = "application/problem+json";

        (int statusCode, string titulo, string detalhe) = ex switch
        {
            // Mapeia tipos de exceção para status HTTP
            ArgumentNullException => (400, "Argumento nulo", ex.Message),
            UnauthorizedAccessException => (401, "Não autorizado", "Acesso negado"),
            KeyNotFoundException => (404, "Não encontrado", ex.Message),
            InvalidOperationException => (409, "Conflito de estado", ex.Message),
            _ => (500, "Erro interno do servidor", "Ocorreu um erro inesperado")
        };

        context.Response.StatusCode = statusCode;

        await context.Response.WriteAsJsonAsync(new
        {
            type = $"https://httpstatuses.com/{statusCode}",
            title = titulo,
            status = statusCode,
            detail = detalhe,
            instance = context.Request.Path.ToString()
        });
    }
}

// Extensões para registro limpo dos middlewares
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseCorrelationId(this IApplicationBuilder app)
        => app.UseMiddleware<CorrelationIdMiddleware>();

    public static IApplicationBuilder UseGlobalExceptionHandler(this IApplicationBuilder app)
        => app.UseMiddleware<GlobalExceptionHandlerMiddleware>();
}

// Registrando no pipeline (Program.cs)
var app = builder.Build();

// ORDEM DO PIPELINE — crítica para funcionamento correto:
app.UseGlobalExceptionHandler(); // 1. Captura exceções de todo o pipeline
app.UseCorrelationId();          // 2. Correlação de rastreamento
app.UseRateLimiter();            // 3. Rate limiting
app.UseAuthentication();         // 4. Autenticação
app.UseAuthorization();          // 5. Autorização
// 6. Endpoints (MapGet, MapPost, etc.)
```

---

## 3. Health Checks com HealthChecksUI

Health checks permitem que orquestradores (Kubernetes, Azure, etc.) saibam se sua aplicação está saudável:

```bash
dotnet add package AspNetCore.HealthChecks.UI
dotnet add package AspNetCore.HealthChecks.UI.InMemory.Storage
dotnet add package AspNetCore.HealthChecks.SqlServer
dotnet add package AspNetCore.HealthChecks.Redis
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddHealthChecks()
    // Verifica conectividade com banco SQL Server
    .AddSqlServer(
        connectionString: builder.Configuration.GetConnectionString("Principal")!,
        name: "banco-sql",
        failureStatus: HealthStatus.Degraded, // Degraded em vez de Unhealthy
        tags: new[] { "database", "sql" })
    // Verifica Redis
    .AddRedis(
        redisConnectionString: builder.Configuration["Redis:ConnectionString"]!,
        name: "cache-redis",
        tags: new[] { "cache" })
    // Health check customizado
    .AddCheck<ServicoExternoHealthCheck>("servico-externo", tags: new[] { "external" });

// UI de visualização dos health checks
builder.Services
    .AddHealthChecksUI(options =>
    {
        options.SetEvaluationTimeInSeconds(30);  // Avalia a cada 30 segundos
        options.MaximumHistoryEntriesPerEndpoint(50);
        options.AddHealthCheckEndpoint("API Principal", "/health");
    })
    .AddInMemoryStorage(); // Armazena histórico em memória

var app = builder.Build();

// Endpoint simples para probes de liveness (Kubernetes)
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false, // Ignora todos os checks — só verifica se o processo está vivo
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

// Endpoint completo de readiness
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

// Endpoint filtrado por tag
app.MapHealthChecks("/health/database", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("database"),
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

// UI visual disponível em /healthchecks-ui
app.MapHealthChecksUI();

app.Run();

// Health check customizado para serviço externo
public class ServicoExternoHealthCheck : IHealthCheck
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<ServicoExternoHealthCheck> _logger;

    public ServicoExternoHealthCheck(IHttpClientFactory clientFactory,
        ILogger<ServicoExternoHealthCheck> logger)
    {
        _httpClient = clientFactory.CreateClient("externo");
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var resposta = await _httpClient.GetAsync("/ping", cancellationToken);
            return resposta.IsSuccessStatusCode
                ? HealthCheckResult.Healthy("Serviço externo respondendo normalmente")
                : HealthCheckResult.Degraded($"Serviço externo retornou {resposta.StatusCode}");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Falha ao verificar serviço externo");
            return HealthCheckResult.Unhealthy("Serviço externo inacessível", ex);
        }
    }
}
```

---

## 4. Output Caching

Output Caching armazena respostas completas, reduzindo drásticamente a carga em endpoints frequentemente acessados:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOutputCache(options =>
{
    // Política base: cache de 60 segundos, varia por Accept-Language
    options.AddBasePolicy(policy =>
        policy.Expire(TimeSpan.FromSeconds(60))
              .SetVaryByHeader("Accept-Language"));

    // Política para produtos: cache de 5 minutos com tag para invalidação
    options.AddPolicy("produtos-lista", policy =>
        policy.Expire(TimeSpan.FromMinutes(5))
              .SetVaryByQuery("categoria", "pagina")
              .Tag("produtos")); // Tag usada para invalidação

    // Política para produto individual
    options.AddPolicy("produto-individual", policy =>
        policy.Expire(TimeSpan.FromMinutes(10))
              .SetVaryByRouteValue("id")
              .Tag("produtos", "produto-{id}"));
});

var app = builder.Build();

app.UseOutputCache(); // Deve vir antes dos endpoints

app.MapGet("/produtos", (IProdutoService svc) => Results.Ok(svc.ListarTodos()))
    .CacheOutput("produtos-lista");

app.MapGet("/produtos/{id}", (int id, IProdutoService svc) =>
{
    var produto = svc.BuscarPorId(id);
    return produto is null ? Results.NotFound() : Results.Ok(produto);
})
.CacheOutput("produto-individual");

// Invalidar cache quando um produto é atualizado
app.MapPut("/produtos/{id}", async (int id, AtualizarProdutoRequest req,
    IProdutoService svc, IOutputCacheStore cacheStore, CancellationToken ct) =>
{
    svc.Atualizar(id, req);

    // Remove do cache todos os itens com a tag "produtos"
    await cacheStore.EvictByTagAsync("produtos", ct);

    return Results.Ok();
});

app.Run();
```

---

## 5. Problem Details — RFC 7807

Problem Details é o padrão HTTP para respostas de erro estruturadas, permitindo que clientes entendam e tratem erros automaticamente:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Habilita ProblemDetails automático para exceções
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        // Adiciona ID de rastreamento a todos os erros
        context.ProblemDetails.Extensions["traceId"] =
            context.HttpContext.TraceIdentifier;
        context.ProblemDetails.Extensions["ambiente"] =
            context.HttpContext.RequestServices
                .GetRequiredService<IWebHostEnvironment>().EnvironmentName;
    };
});

var app = builder.Build();
app.UseExceptionHandler();   // Usa o handler do ProblemDetails para exceções
app.UseStatusCodePages();    // Gera ProblemDetails para 4xx sem corpo

// Retornando Problem Details manualmente em endpoints
app.MapGet("/pedidos/{id}", (int id, IPedidoService svc, HttpContext http) =>
{
    var pedido = svc.BuscarPorId(id);

    if (pedido is null)
    {
        // Erro 404 com Problem Details completo
        return Results.Problem(
            type: "https://meuapp.com/erros/pedido-nao-encontrado",
            title: "Pedido não encontrado",
            detail: $"O pedido com ID {id} não existe no sistema.",
            statusCode: 404,
            extensions: new Dictionary<string, object?>
            {
                ["pedidoId"] = id,
                ["sugestao"] = "Verifique o ID e tente novamente"
            });
    }

    if (pedido.Status == "Cancelado")
    {
        return Results.Problem(
            type: "https://meuapp.com/erros/pedido-cancelado",
            title: "Operação inválida para pedido cancelado",
            detail: $"O pedido {id} foi cancelado em {pedido.DataCancelamento:dd/MM/yyyy}.",
            statusCode: 409);
    }

    return Results.Ok(pedido);
});

app.Run();
```

---

## 6. API Versioning

Versionar sua API permite evoluir sem quebrar clientes existentes:

```bash
dotnet add package Asp.Versioning.Http
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true; // Adiciona headers api-supported-versions

    // Estratégia: versão na URL /api/v1/...
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
});

var app = builder.Build();

var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .ReportApiVersions()
    .Build();

// V1: retorna objeto simples
app.MapGet("/api/v{version:apiVersion}/produtos", (IProdutoService svc) =>
    Results.Ok(svc.ListarTodos()))
    .WithApiVersionSet(versionSet)
    .MapToApiVersion(1, 0);

// V2: retorna com paginação e metadados adicionais
app.MapGet("/api/v{version:apiVersion}/produtos", (IProdutoService svc,
    int pagina = 1, int tamanhoPagina = 20) =>
{
    var resultado = svc.ListarPaginado(pagina, tamanhoPagina);
    return Results.Ok(new
    {
        Dados = resultado.Items,
        Pagina = resultado.Pagina,
        TotalPaginas = resultado.TotalPaginas,
        TotalItens = resultado.TotalItens
    });
})
.WithApiVersionSet(versionSet)
.MapToApiVersion(2, 0);

app.Run();
```

---

## 7. Minimal API com Carter

Carter é uma biblioteca que organiza Minimal APIs em módulos, similar a controllers mas mais limpo:

```bash
dotnet add package Carter
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCarter();
builder.Services.AddScoped<IProdutoService, ProdutoService>();

var app = builder.Build();
app.MapCarter(); // Descobre e registra todos os módulos automaticamente
app.Run();

// ProdutosModule.cs — cada módulo em seu próprio arquivo
public class ProdutosModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/v1/produtos")
            .WithTags("Produtos");

        group.MapGet("/", ListarProdutos);
        group.MapGet("/{id:int}", BuscarProduto);
        group.MapPost("/", CriarProduto);
        group.MapPut("/{id:int}", AtualizarProduto);
        group.MapDelete("/{id:int}", RemoverProduto);
    }

    // Handlers como métodos separados — mais testáveis
    private static IResult ListarProdutos(IProdutoService service, string? busca)
        => Results.Ok(service.Listar(busca));

    private static IResult BuscarProduto(int id, IProdutoService service)
    {
        var produto = service.BuscarPorId(id);
        return produto is null ? Results.NotFound() : Results.Ok(produto);
    }

    private static IResult CriarProduto(CriarProdutoRequest request, IProdutoService service)
    {
        // Validação e criação
        var produto = service.Criar(request);
        return Results.Created($"/api/v1/produtos/{produto.Id}", produto);
    }

    private static IResult AtualizarProduto(int id, AtualizarProdutoRequest request,
        IProdutoService service)
    {
        if (!service.Atualizar(id, request))
            return Results.NotFound();
        return Results.Ok();
    }

    private static IResult RemoverProduto(int id, IProdutoService service)
    {
        if (!service.Remover(id))
            return Results.NotFound();
        return Results.NoContent();
    }
}

// PedidosModule.cs — completamente separado
public class PedidosModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/v1/pedidos")
            .WithTags("Pedidos")
            .RequireAuthorization();

        group.MapGet("/", (IPedidoService svc, string? status) =>
            Results.Ok(svc.Listar(status)));

        group.MapPost("/{id}/cancelar", async (int id, IPedidoService svc) =>
        {
            await svc.CancelarAsync(id);
            return Results.Ok(new { Mensagem = "Pedido cancelado com sucesso" });
        });
    }
}
```

---

## Checklist de API Pronta para Produção

```
☑ Rate Limiting configurado (por IP e por usuário)
☑ Middleware de correlação ID em todas as requisições
☑ Global exception handler com Problem Details
☑ Health Checks para banco, cache e serviços externos
☑ Output Caching em endpoints de leitura frequente
☑ Versionamento de API implementado
☑ Logs estruturados com contexto (CorrelationId, UserId)
☑ HTTPS obrigatório em produção
☑ Headers de segurança (HSTS, X-Content-Type-Options)
☑ Documentação Swagger atualizada e completa
```

---

## Resumo

| Feature             | Benefício principal                                   | .NET package          |
|---------------------|-------------------------------------------------------|-----------------------|
| Rate Limiting       | Proteção contra abuso e DDoS                          | Built-in (.NET 7+)    |
| Middleware customizado | Lógica transversal (log, auth, correlação)          | Built-in              |
| Health Checks       | Integração com Kubernetes/Azure/AWS                   | HealthChecks.UI       |
| Output Caching      | -90% de carga em endpoints frequentes                 | Built-in (.NET 7+)    |
| Problem Details     | Erros padronizados e consumíveis por clientes         | Built-in              |
| API Versioning      | Evolução sem breaking changes                         | Asp.Versioning.Http   |
| Carter              | Organização modular de Minimal APIs                   | Carter                |
