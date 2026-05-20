# Módulo 4 — EF Core e Bancos: Nível Iniciante

> **Para quem é esta apostila?**  
> Para quem quer salvar e buscar dados de um banco de dados usando C# sem escrever SQL na mão. O Entity Framework Core faz isso por você!

---

## 1. O que é EF Core?

**Entity Framework Core** é um **ORM (Object-Relational Mapper)** — ele mapeia suas classes C# para tabelas do banco de dados e vice-versa. Em vez de escrever SQL, você usa C# normal:

```csharp
// Sem EF Core (SQL puro):
var sql = "SELECT * FROM Produtos WHERE Id = @id";
// ... configurar conexão, command, reader...

// COM EF Core (C# puro!):
var produto = await context.Produtos.FindAsync(id);
```

---

## 2. Instalação e configuração inicial

```bash
# Instala o EF Core com SQL Server
dotnet add package Microsoft.EntityFrameworkCore.SqlServer

# Ou para SQLite (mais simples para desenvolvimento)
dotnet add package Microsoft.EntityFrameworkCore.Sqlite

# Ferramentas de linha de comando para migrations
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet tool install --global dotnet-ef
```

---

## 3. Criando Entidades (Classes)

Cada classe representa uma tabela no banco:

```csharp
// Models/Produto.cs
public class Produto
{
    // Id é reconhecido automaticamente como chave primária (convenção)
    public int Id { get; set; }

    // Propriedades mapeiam para colunas
    public string Nome { get; set; } = string.Empty;
    public string? Descricao { get; set; }  // ? = nullable = coluna NULL
    public decimal Preco { get; set; }
    public int EstoqueAtual { get; set; }
    public bool Ativo { get; set; } = true;
    public DateTime CriadoEm { get; set; } = DateTime.UtcNow;

    // Chave estrangeira para Categoria
    public int CategoriaId { get; set; }

    // Propriedade de navegação (EF Core carrega a Categoria relacionada)
    public Categoria Categoria { get; set; } = null!;
}

// Models/Categoria.cs
public class Categoria
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string? Descricao { get; set; }

    // Coleção inversa: uma Categoria tem muitos Produtos
    public List<Produto> Produtos { get; set; } = new();
}
```

---

## 4. DbContext — O coração do EF Core

O `DbContext` é a classe que representa a sessão com o banco de dados:

```csharp
// Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    // Construtor recebe as opções configuradas no DI (connection string, etc.)
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
    }

    // DbSet<T> = tabela no banco de dados
    // Cada propriedade aqui vira uma tabela
    public DbSet<Produto> Produtos { get; set; } = null!;
    public DbSet<Categoria> Categorias { get; set; } = null!;

    // OnModelCreating: configurações avançadas de mapeamento
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Configura a entidade Produto
        modelBuilder.Entity<Produto>(entity =>
        {
            // Nome da tabela no banco (padrão seria "Produtos")
            entity.ToTable("produtos");

            // Constraints de coluna
            entity.Property(p => p.Nome)
                  .HasMaxLength(200)
                  .IsRequired();

            entity.Property(p => p.Preco)
                  .HasColumnType("decimal(10, 2)"); // Precisão para dinheiro

            // Índice único no nome do produto
            entity.HasIndex(p => p.Nome).IsUnique();
        });

        // Dados iniciais (seed data)
        modelBuilder.Entity<Categoria>().HasData(
            new Categoria { Id = 1, Nome = "Eletrônicos", Descricao = "Produtos eletrônicos" },
            new Categoria { Id = 2, Nome = "Roupas", Descricao = "Vestuário em geral" }
        );
    }
}
```

---

## 5. Registrando o DbContext na DI

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Opção 1: SQLite (ótimo para desenvolvimento e testes)
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=meuapp.db"));

// Opção 2: SQL Server
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Principal")));

// appsettings.json para SQL Server:
// "ConnectionStrings": {
//   "Principal": "Server=localhost;Database=MeuAppDb;Trusted_Connection=true;TrustServerCertificate=true"
// }

var app = builder.Build();
app.Run();
```

---

## 6. Migrations — Sincronizando o banco com o código

Migrations são "scripts" que atualizam o banco de dados quando você muda suas entidades:

```bash
# Cria uma migration (gera o script de criação das tabelas)
dotnet ef migrations add CriacaoInicial

# Aplica todas as migrations pendentes ao banco
dotnet ef database update

# Quando adicionar uma nova entidade ou modificar existente:
dotnet ef migrations add AdicionarCampoPeso
dotnet ef database update

# Ver o SQL que será executado (sem executar)
dotnet ef migrations script

# Reverter para uma migration anterior
dotnet ef database update NomeDaMigrationAnterior

# Remover a última migration (se ainda não foi aplicada ao banco)
dotnet ef migrations remove
```

---

## 7. Operações CRUD Assíncronas

```csharp
// Repositories/ProdutoRepository.cs
public class ProdutoRepository : IProdutoRepository
{
    // DbContext é injetado — sempre use Scoped para DbContext!
    private readonly AppDbContext _context;

    public ProdutoRepository(AppDbContext context)
    {
        _context = context;
    }

    // ==========================================
    // CREATE — Criar novo registro
    // ==========================================
    public async Task<Produto> CriarAsync(Produto produto)
    {
        // AddAsync adiciona o objeto à memória do EF
        await _context.Produtos.AddAsync(produto);

        // SaveChangesAsync persiste no banco (executa o INSERT)
        await _context.SaveChangesAsync();

        // Após SaveChanges, o Id é preenchido automaticamente pelo banco
        return produto;
    }

    // ==========================================
    // READ — Buscar registros
    // ==========================================

    // Buscar por chave primária (mais rápido — usa cache interno do EF)
    public async Task<Produto?> BuscarPorIdAsync(int id)
    {
        return await _context.Produtos.FindAsync(id);
        // Retorna null se não encontrar
    }

    // Buscar todos os registros
    public async Task<List<Produto>> ListarTodosAsync()
    {
        return await _context.Produtos.ToListAsync();
    }

    // Buscar com filtro
    public async Task<List<Produto>> ListarAtivosAsync()
    {
        return await _context.Produtos
            .Where(p => p.Ativo)
            .OrderBy(p => p.Nome)
            .ToListAsync();
    }

    // Verificar existência sem carregar o objeto completo
    public async Task<bool> ExisteAsync(int id)
    {
        return await _context.Produtos.AnyAsync(p => p.Id == id);
    }

    // Contar registros
    public async Task<int> ContarAsync()
    {
        return await _context.Produtos.CountAsync();
    }

    // ==========================================
    // UPDATE — Atualizar registro
    // ==========================================
    public async Task<bool> AtualizarAsync(Produto produto)
    {
        // Verifica se existe
        var existe = await _context.Produtos.AnyAsync(p => p.Id == produto.Id);
        if (!existe) return false;

        // Update marca o objeto como modificado
        _context.Produtos.Update(produto);

        // SaveChanges executa o UPDATE no banco
        await _context.SaveChangesAsync();
        return true;
    }

    // Atualizar campo específico sem carregar o objeto todo
    public async Task AtualizarPrecoAsync(int id, decimal novoPreco)
    {
        var produto = await _context.Produtos.FindAsync(id);
        if (produto is null) return;

        produto.Preco = novoPreco;  // EF detecta automaticamente a mudança (change tracking)
        await _context.SaveChangesAsync();
    }

    // ==========================================
    // DELETE — Remover registro
    // ==========================================
    public async Task<bool> RemoverAsync(int id)
    {
        // Busca o objeto para remover
        var produto = await _context.Produtos.FindAsync(id);
        if (produto is null) return false;

        // Remove da memória do EF
        _context.Produtos.Remove(produto);

        // SaveChanges executa o DELETE
        await _context.SaveChangesAsync();
        return true;
    }
}
```

---

## 8. Usando o repositório em endpoints

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=meuapp.db"));

builder.Services.AddScoped<IProdutoRepository, ProdutoRepository>();

var app = builder.Build();

// Aplicar migrations automaticamente ao iniciar (dev only!)
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
}

// Endpoints usando o repositório
app.MapGet("/produtos", async (IProdutoRepository repo) =>
    Results.Ok(await repo.ListarTodosAsync()));

app.MapGet("/produtos/{id}", async (int id, IProdutoRepository repo) =>
{
    var produto = await repo.BuscarPorIdAsync(id);
    return produto is null ? Results.NotFound() : Results.Ok(produto);
});

app.MapPost("/produtos", async (CriarProdutoDto dto, IProdutoRepository repo) =>
{
    var produto = new Produto
    {
        Nome = dto.Nome,
        Preco = dto.Preco,
        CategoriaId = dto.CategoriaId,
        CriadoEm = DateTime.UtcNow
    };

    var criado = await repo.CriarAsync(produto);
    return Results.Created($"/produtos/{criado.Id}", criado);
});

app.MapPut("/produtos/{id}", async (int id, AtualizarProdutoDto dto, IProdutoRepository repo) =>
{
    var produto = await repo.BuscarPorIdAsync(id);
    if (produto is null) return Results.NotFound();

    produto.Nome = dto.Nome;
    produto.Preco = dto.Preco;

    await repo.AtualizarAsync(produto);
    return Results.Ok(produto);
});

app.MapDelete("/produtos/{id}", async (int id, IProdutoRepository repo) =>
{
    var removido = await repo.RemoverAsync(id);
    return removido ? Results.NoContent() : Results.NotFound();
});

app.Run();

record CriarProdutoDto(string Nome, decimal Preco, int CategoriaId);
record AtualizarProdutoDto(string Nome, decimal Preco);
```

---

## 9. DbSet Query — LINQ com EF Core

O EF Core converte LINQ para SQL automaticamente:

```csharp
// Exemplos de queries LINQ → SQL gerado pelo EF Core

// SELECT * FROM Produtos WHERE Ativo = 1 AND Preco <= 100
var produtosBaratos = await _context.Produtos
    .Where(p => p.Ativo && p.Preco <= 100m)
    .ToListAsync();

// SELECT TOP 5 * FROM Produtos ORDER BY Preco DESC
var maisCoros = await _context.Produtos
    .OrderByDescending(p => p.Preco)
    .Take(5)
    .ToListAsync();

// SELECT Nome, Preco FROM Produtos (só as colunas necessárias)
var resumo = await _context.Produtos
    .Select(p => new { p.Nome, p.Preco })
    .ToListAsync();

// Paginação: OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY
var pagina = await _context.Produtos
    .Skip(20)   // Pula os primeiros 20
    .Take(10)   // Pega os próximos 10
    .ToListAsync();

// Contagem: SELECT COUNT(*) FROM Produtos WHERE Ativo = 1
var qtdAtivos = await _context.Produtos.CountAsync(p => p.Ativo);

// Verificação: SELECT TOP 1 1 FROM Produtos WHERE Nome = 'X'
var jaExiste = await _context.Produtos.AnyAsync(p => p.Nome == "Produto X");
```

---

## Resumo

| Conceito          | Equivalente SQL             | Método EF Core                 |
|-------------------|-----------------------------|-------------------------------|
| Inserir           | `INSERT INTO`               | `AddAsync` + `SaveChangesAsync`|
| Buscar por PK     | `SELECT ... WHERE Id = @id` | `FindAsync(id)`                |
| Listar todos      | `SELECT * FROM`             | `ToListAsync()`                |
| Filtrar           | `WHERE`                     | `.Where(x => ...)`             |
| Ordenar           | `ORDER BY`                  | `.OrderBy` / `.OrderByDescending` |
| Limitar           | `TOP N` / `LIMIT N`         | `.Take(N)`                     |
| Pular             | `OFFSET N`                  | `.Skip(N)`                     |
| Contar            | `COUNT(*)`                  | `CountAsync()`                 |
| Atualizar         | `UPDATE SET`                | `Update` + `SaveChangesAsync`  |
| Deletar           | `DELETE FROM`               | `Remove` + `SaveChangesAsync`  |

**Próximo passo:** `apostila_intermediario.md` — relacionamentos, eager loading e audit fields.
