# Apostila Módulo 5: Arquitetura, JWT e Segurança no .NET

No desenvolvimento profissional de software, escrever código limpo e seguro é essencial. Neste módulo final de .NET, aprenderemos a organizar o projeto em camadas lógicas e a proteger endpoints críticos utilizando autenticação por **JWT (JSON Web Tokens)**.

---

## 1. Arquitetura em Camadas (Layered Architecture)

Para evitar acoplamento excessivo e facilitar a manutenção, dividimos nossa aplicação .NET em projetos/camadas lógicas com responsabilidades bem definidas:
1. **Camada de Apresentação (Presentation/API)**: Responsável por receber requisições HTTP, lidar com roteamentos, DTOs e retornar as respostas ao cliente. Não faz acessos diretos ao banco.
2. **Camada de Aplicação/Negócio (Application/Domain)**: Contém as regras de negócio centrais, validações e serviços de processamento.
3. **Camada de Infraestrutura/Dados (Infrastructure/Data)**: Lida com a persistência física (EF Core, queries, conexões de banco de dados, envio de e-mails, etc.).

---

## 2. Autenticação e Autorização com JWT (JSON Web Tokens)

A autenticação garante que o usuário é quem ele diz ser (Login). A autorização valida se ele tem permissão para realizar determinada ação (Roles/Claims). O padrão de mercado para APIs REST é o **JWT**.

### 2.1 Como Funciona o JWT?
1. O cliente envia e-mail e senha para o endpoint `/login`.
2. A API valida as credenciais e gera um Token criptografado contendo informações chamadas **Claims** (ex: `Id`, `Email`, `Role`).
3. O cliente armazena o token (no `localStorage` ou cookies) e o anexa no cabeçalho HTTP de cada requisição futura (`Authorization: Bearer [TOKEN]`).
4. A API decodifica o token usando uma chave secreta e autoriza a requisição.

### 2.2 Configurando JWT no `Program.cs`
```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);

// Adicionando serviços de Autenticação JWT
var chaveSecreta = Encoding.ASCII.GetBytes("MinhaChaveSuperSecretaComMaisDe32Caracteres!");
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(chaveSecreta),
        ValidateIssuer = false,
        ValidateAudience = false
    };
});

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseAuthentication(); // Executa primeiro: identifica quem é
app.UseAuthorization();  // Executa depois: valida o que pode fazer

// Protegendo um endpoint com o atributo RequireAuthorization
app.MapGet("/dados-sensiveis", () => "Parabéns, você está autenticado!")
   .RequireAuthorization();
```

---

## 3. Configurações de Ambiente (AppSettings)

Configurações sensíveis (como chaves secretas ou conexões de banco de dados) nunca devem ser gravadas diretamente no código (Hardcoded). Em vez disso, são salvas no arquivo `appsettings.json` e lidas dinamicamente, permitindo alterar valores facilmente entre desenvolvimento e produção.

`appsettings.json`:
```json
{
  "ConnectionStrings": {
    "BancoSqlite": "Data Source=loja.db"
  },
  "JwtSettings": {
    "Segredo": "MinhaChaveSuperSecretaComMaisDe32Caracteres!"
  }
}
```

Leitura no C#:
```csharp
string stringConexao = builder.Configuration.GetConnectionString("BancoSqlite");
string jwtSegredo = builder.Configuration["JwtSettings:Segredo"];
```
*Dica de Segurança: Em servidores de produção (Azure, AWS, Docker), utilize Variáveis de Ambiente do sistema operacional para injetar as credenciais sem precisar salvar senhas em arquivos de texto no repositório Git.*
