# Módulo 1 — ASP.NET Core APIs: Índice e Guia de Navegação

> **Trilha .NET Web & Mobile** | Módulo 1 de 6  
> Aprenda a construir APIs modernas com ASP.NET Core Minimal APIs

---

## 🎯 Objetivo do Módulo

Ao final deste módulo, você será capaz de criar APIs REST completas com ASP.NET Core, desde uma Minimal API simples até uma API pronta para produção com segurança, documentação, cache e observabilidade.

---

## 🗺️ Anatomia de uma Minimal API (Pipeline de Requisição)

```
Cliente HTTP
    │
    ▼
[Kestrel — Servidor HTTP]
    │
    ▼
┌─────────────────────────────────────────┐
│           PIPELINE DE MIDDLEWARE         │
│                                          │
│  1. GlobalExceptionHandler               │
│  2. CorrelationId Middleware             │
│  3. RateLimiter                          │
│  4. CORS                                 │
│  5. Authentication                       │
│  6. Authorization                        │
│  7. OutputCache                          │
│  8. Routing (encontra o endpoint)        │
│                                          │
│         [Endpoint Filters]               │
│           LoggingFilter                  │
│           ValidationFilter              │
│                └──► [Handler Lambda]     │
│                        │                │
│                    IResult              │
└─────────────────────────────────────────┘
    │
    ▼
Resposta HTTP → Cliente
```

---

## 📚 O que cada nível cobre

### [🟢 Iniciante](./apostila_iniciante.md)
- Criar projeto com `dotnet new web`
- Anatomia do `Program.cs`
- Rotas: `MapGet`, `MapPost`, `MapPut`, `MapDelete`
- Retornos com `IResult` (`Ok`, `NotFound`, `BadRequest`, `Created`, `NoContent`)
- Parâmetros: rota `{id}`, query string `?campo=valor`, corpo JSON
- Injeção de Dependência: `AddSingleton`, `AddScoped`, `AddTransient`
- `record` como DTO de requisição/resposta
- Projeto prático: API de Tarefas completa

### [🟡 Intermediário](./apostila_intermediario.md)
- Validação com Data Annotations + `ValidationFilter`
- Options Pattern com `IConfiguration` e `appsettings.json`
- Documentação Swagger/OpenAPI com Swashbuckle
- Grupos de rotas com `MapGroup`
- Filtros de endpoint (`IEndpointFilter`)
- Configuração de CORS por ambiente
- Projeto prático: API de E-commerce estruturada

### [🔴 Avançado](./apostila_avancado.md)
- Rate Limiting (`FixedWindow`, `SlidingWindow`, `TokenBucket`)
- Middleware customizado no pipeline (`IMiddleware`)
- Health Checks com `HealthChecksUI`
- Output Caching com invalidação por tag
- Problem Details RFC 7807
- API Versioning com `Asp.Versioning.Http`
- Organização modular com Carter
- Checklist de API pronta para produção

---

## 🗺️ Quando usar cada nível

| Situação                                           | Nível recomendado  |
|----------------------------------------------------|--------------------|
| Nunca fez uma API em C#                            | 🟢 Iniciante       |
| Já tem uma API mas quer torná-la mais robusta      | 🟡 Intermediário   |
| Vai para produção ou trabalha em equipe            | 🔴 Avançado        |
| Quer aprender tudo do zero, do começo              | 🟢 → 🟡 → 🔴      |

---

## 📋 Tabela de IResult — Referência Rápida

| Método                        | Status | Quando usar                                |
|-------------------------------|--------|--------------------------------------------|
| `Results.Ok(obj)`             | 200    | Sucesso com dados a retornar               |
| `Results.Created(url, obj)`   | 201    | Recurso criado com sucesso                 |
| `Results.Accepted()`          | 202    | Operação aceita, processamento assíncrono  |
| `Results.NoContent()`         | 204    | Sucesso sem corpo de resposta              |
| `Results.BadRequest(obj)`     | 400    | Dados inválidos enviados pelo cliente      |
| `Results.Unauthorized()`      | 401    | Não autenticado                            |
| `Results.Forbid()`            | 403    | Autenticado mas sem permissão              |
| `Results.NotFound(obj)`       | 404    | Recurso não existe                         |
| `Results.Conflict(obj)`       | 409    | Conflito de estado (ex: já existe)         |
| `Results.UnprocessableEntity()` | 422  | Entidade semanticamente inválida           |
| `Results.Problem(...)`        | 4xx/5xx| Problem Details RFC 7807                  |
| `Results.ValidationProblem()` | 400    | Erros de validação estruturados            |
| `Results.File()`              | 200    | Download de arquivo                        |
| `Results.Stream()`            | 200    | Streaming de dados                         |
| `Results.Redirect(url)`       | 302    | Redirecionamento                           |

---

## 🔒 Checklist de Segurança Básica de API

```
[ ] HTTPS habilitado e HTTP redirecionado (UseHttpsRedirection)
[ ] CORS configurado de forma restritiva em produção
[ ] Rate Limiting ativo para prevenir abuso
[ ] Autenticação JWT ou OAuth implementada
[ ] Dados sensíveis fora do código (User Secrets / variáveis de ambiente)
[ ] Inputs validados antes de processar
[ ] Logs sem dados sensíveis (senhas, tokens, CPFs)
[ ] Health checks sem expor detalhes de infraestrutura publicamente
[ ] Versão do servidor ocultada (RemoveServerHeader)
[ ] Problem Details sem stack traces em produção
```

---

## 🔗 Links Úteis

- [Documentação oficial Minimal APIs](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis)
- [Swashbuckle para Minimal APIs](https://github.com/domaindrivendev/Swashbuckle.AspNetCore)
- [Carter — Módulos para Minimal APIs](https://github.com/CarterCommunity/Carter)
- [Asp.Versioning — API Versioning](https://github.com/dotnet/aspnet-api-versioning)

---

## 📁 Arquivos deste Módulo

| Arquivo                      | Conteúdo                                      |
|------------------------------|-----------------------------------------------|
| `apostila_iniciante.md`      | Fundamentos de Minimal API e rotas            |
| `apostila_intermediario.md`  | Validação, configuração, Swagger, CORS        |
| `apostila_avancado.md`       | Rate Limiting, middleware, health, cache      |
| `exercicios.md`              | Exercícios práticos com desafios progressivos |
