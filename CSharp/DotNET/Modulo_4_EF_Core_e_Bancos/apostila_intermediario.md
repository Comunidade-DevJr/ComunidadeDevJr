# Módulo 4 — EF Core e Bancos: Nível Intermediário

> **Pré-requisito:** Você já sabe criar DbContext, entidades e fazer CRUD básico com EF Core.  
> Aqui você aprenderá relacionamentos complexos, carregamento eficiente e boas práticas de produção.

---

## 1. Relacionamentos com Fluent API

### One-to-Many (Um para Muitos)

```csharp
// Models/Pedido.cs
public class Pedido
{
    public int Id { get; set; }
    public DateTime Data { get; set; } = DateTime.UtcNow;
    public decimal Total { get; set; }
    public string Status { get; set; } = "Pendente";

    // FK para Cliente
    public int ClienteId { get; set; }
    public Cliente Cliente { get; set; } = null!;

    // Um pedido tem muitos itens
    public List<ItemPedido> Itens { get; set; } = new();
}

public class ItemPedido
{
    public int Id { get; set; }
    public int Quantidade { get; set; }
    public decimal PrecoUnitario { get; set; }
    public decimal Subtotal => Quantidade * PrecoUnitario;

    // FK para Pedido (a chave estrangeira)
    public int PedidoId { get; set; }
    public Pedido Pedido { get; set; } = null!;

    public int ProdutoId { get; set; }
    public Produto Produto { get; set; } = null!;
}

// DbContext/AppDbContext.cs — configuração dos relacionamentos
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // ==========================================
    // Configuração de relacionamento 1:N
    // ==========================================
    modelBuilder.Entity<Pedido>(entity =>
    {
        entity.HasOne(p => p.Cliente)         // Pedido tem UM cliente
              .WithMany(c => c.Pedidos)        // Cliente tem MUITOS pedidos
              .HasForeignKey(p => p.ClienteId) // FK: PedidoId no banco
              .OnDelete(DeleteBehavior.Restrict); // Não apaga cascata

        entity.HasMany(p => p.Itens)          // Pedido tem MUITOS itens
              .WithOne(i => i.Pedido)          // Item tem UM pedido
              .HasForeignKey(i => i.PedidoId)
              .OnDelete(DeleteBehavior.Cascade); // Apaga itens junto com pedido

        entity.Property(p => p.Total).HasColumnType("decimal(18,2)");
        entity.Property(p => p.Status).HasMaxLength(50).IsRequired();
    });
}
```

### Many-to-Many (Muitos para Muitos)

```csharp
// Produto pode ter muitas tags; Tag pode estar em muitos produtos
public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    // EF Core 5+ gerencia a tabela de junção automaticamente!
    public List<Tag> Tags { get; set; } = new();
}

public class Tag
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public List<Produto> Produtos { get; set; } = new();
}

// Configuração no DbContext
modelBuilder.Entity<Produto>()
    .HasMany(p => p.Tags)
    .WithMany(t => t.Produtos)
    .UsingEntity<Dictionary<string, object>>(  // Tabela de junção implícita
        "ProdutoTag",                           // Nome da tabela de junção
        j => j.HasOne<Tag>().WithMany().HasForeignKey("TagId"),
        j => j.HasOne<Produto>().WithMany().HasForeignKey("ProdutoId"));
```

---

## 2. Include / ThenInclude — Eager Loading

Por padrão, o EF Core não carrega entidades relacionadas. Use `Include` para carregar junto:

```csharp
public class PedidoRepository
{
    private readonly AppDbContext _context;

    public PedidoRepository(AppDbContext context)
    {
        _context = context;
    }

    // Carrega pedido COM cliente (1 JOIN)
    public async Task<Pedido?> BuscarComClienteAsync(int id)
    {
        return await _context.Pedidos
            .Include(p => p.Cliente)      // JOIN na tabela de clientes
            .FirstOrDefaultAsync(p => p.Id == id);
    }

    // Carrega pedido COM itens E o produto de cada item (2 JOINs)
    public async Task<Pedido?> BuscarComItensAsync(int id)
    {
        return await _context.Pedidos
            .Include(p => p.Cliente)
            .Include(p => p.Itens)            // JOIN em ItemPedido
                .ThenInclude(i => i.Produto)  // JOIN em Produto (a partir de ItemPedido)
                .ThenInclude(prod => prod.Categoria) // JOIN em Categoria (a partir de Produto)
            .FirstOrDefaultAsync(p => p.Id == id);
    }

    // Include com filtro (EF Core 5+) — carrega apenas itens ativos
    public async Task<List<Pedido>> ListarComItensAtivosAsync()
    {
        return await _context.Pedidos
            .Include(p => p.Itens.Where(i => i.Quantidade > 0))
            .Where(p => p.Status == "Ativo")
            .ToListAsync();
    }
}
```

---

## 3. NoTracking — Queries de Leitura

Por padrão, o EF Core "rastreia" todos os objetos carregados (para detectar mudanças no SaveChanges). Para queries que só **leem** dados, desabilite o tracking para ganhar performance:

```csharp
public class ProdutoQueryService
{
    private readonly AppDbContext _context;

    public ProdutoQueryService(AppDbContext context)
    {
        _context = context;
    }

    // AsNoTracking: mais rápido, menos memória — use para leitura
    public async Task<List<ProdutoListaDto>> ListarParaExibicaoAsync()
    {
        return await _context.Produtos
            .AsNoTracking()           // Não rastreia mudanças — mais eficiente
            .Where(p => p.Ativo)
            .Include(p => p.Categoria)
            .Select(p => new ProdutoListaDto(p.Id, p.Nome, p.Preco, p.Categoria.Nome))
            .ToListAsync();
    }

    // AsNoTrackingWithIdentityResolution: NoTracking mas resolve entidades duplicadas
    // (necessário quando Include pode trazer o mesmo objeto por caminhos diferentes)
    public async Task<List<Pedido>> ListarPedidosAsync()
    {
        return await _context.Pedidos
            .AsNoTrackingWithIdentityResolution()
            .Include(p => p.Cliente)
            .Include(p => p.Itens).ThenInclude(i => i.Produto)
            .ToListAsync();
    }

    // Configurar NoTracking globalmente no DbContext (para contextos somente-leitura)
    // No DbContext: base.ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
}

record ProdutoListaDto(int Id, string Nome, decimal Preco, string Categoria);
```

---

## 4. Owned Entities — Tipos de Valor

Owned Entities mapeiam um tipo de valor como parte de outra entidade (sem tabela própria):

```csharp
// Types/Endereco.cs — Tipo de valor que não tem tabela própria
public class Endereco
{
    public string Logradouro { get; set; } = string.Empty;
    public string Numero { get; set; } = string.Empty;
    public string? Complemento { get; set; }
    public string Bairro { get; set; } = string.Empty;
    public string Cidade { get; set; } = string.Empty;
    public string Estado { get; set; } = string.Empty;
    public string Cep { get; set; } = string.Empty;
}

// Models/Cliente.cs
public class Cliente
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;

    // Endereço de entrega armazenado NA MESMA tabela de Cliente
    public Endereco EnderecoEntrega { get; set; } = new();
    public Endereco? EnderecoCobranca { get; set; }
}

// Configuração no OnModelCreating
modelBuilder.Entity<Cliente>(entity =>
{
    // OwnsOne: EnderecoEntrega armazenado na tabela Clientes
    // Cria colunas: EnderecoEntrega_Logradouro, EnderecoEntrega_Cidade, etc.
    entity.OwnsOne(c => c.EnderecoEntrega, endereco =>
    {
        endereco.Property(e => e.Logradouro).HasMaxLength(200).IsRequired();
        endereco.Property(e => e.Cep).HasMaxLength(9);
        // Renomeia as colunas no banco
        endereco.Property(e => e.Cep).HasColumnName("Cep_Entrega");
    });

    entity.OwnsOne(c => c.EnderecoCobranca, endereco =>
    {
        endereco.Property(e => e.Logradouro).HasMaxLength(200);
    });
});
```

---

## 5. Shadow Properties — Colunas sem campo na entidade

Shadow Properties existem no banco mas não como campos na classe C#:

```csharp
// Configuração no OnModelCreating
modelBuilder.Entity<Produto>(entity =>
{
    // Cria colunas "CriadoPor" e "ModificadoPor" no banco
    // sem que a classe Produto precise desses campos!
    entity.Property<string>("CriadoPor")
          .HasMaxLength(200)
          .HasDefaultValue("sistema");

    entity.Property<DateTime>("ModificadoEm")
          .HasDefaultValueSql("GETUTCDATE()");
});

// Acessando shadow properties via EF.Property
var produtosCriadosPorAdmin = await _context.Produtos
    .Where(p => EF.Property<string>(p, "CriadoPor") == "admin")
    .ToListAsync();

// Setando shadow property ao salvar
var produto = new Produto { Nome = "Novo" };
_context.Produtos.Add(produto);
_context.Entry(produto).Property("CriadoPor").CurrentValue = "usuario@email.com";
await _context.SaveChangesAsync();
```

---

## 6. Global Query Filters — Filtros automáticos

Global Query Filters aplicam um `WHERE` automaticamente a todas as queries de uma entidade:

```csharp
// Soft Delete — nunca apaga fisicamente, só marca como deletado
public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public bool Deletado { get; set; } = false;  // Soft delete flag
    public int? TenantId { get; set; }  // Multi-tenancy
}

// Configuração no OnModelCreating
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Filtro global: NUNCA retorna produtos deletados (em queries normais)
    modelBuilder.Entity<Produto>()
        .HasQueryFilter(p => !p.Deletado);

    // Filtro de multi-tenant: só retorna dados do tenant atual
    // _tenantId é um campo do DbContext injetado
    modelBuilder.Entity<Produto>()
        .HasQueryFilter(p => p.TenantId == null || p.TenantId == _tenantId);
}

// Uso:
var produtos = await _context.Produtos.ToListAsync();
// SQL gerado: SELECT * FROM Produtos WHERE Deletado = 0

// Para IGNORAR o filtro (ex: admin vendo todos):
var todosProdutos = await _context.Produtos
    .IgnoreQueryFilters()  // Sem o filtro de soft delete
    .ToListAsync();

// "Soft delete" no repositório
public async Task SoftDeleteAsync(int id)
{
    var produto = await _context.Produtos.FindAsync(id);
    if (produto is null) return;

    produto.Deletado = true;  // Marca como deletado
    await _context.SaveChangesAsync();
    // Produto continua no banco mas não aparece em queries
}
```

---

## 7. Audit Fields Automáticos

Adicione automaticamente `CreatedAt`, `UpdatedAt` e `CreatedBy` a todas as entidades:

```csharp
// Interfaces de auditoria
public interface IAuditavel
{
    DateTime CriadoEm { get; set; }
    DateTime? AtualizadoEm { get; set; }
    string CriadoPor { get; set; }
    string? AtualizadoPor { get; set; }
}

// Classe base para entidades auditáveis
public abstract class EntidadeAuditavel : IAuditavel
{
    public DateTime CriadoEm { get; set; }
    public DateTime? AtualizadoEm { get; set; }
    public string CriadoPor { get; set; } = "sistema";
    public string? AtualizadoPor { get; set; }
}

// Entidade herda da classe de auditoria
public class Produto : EntidadeAuditavel
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
}

// DbContext com auditoria automática
public class AppDbContext : DbContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public AppDbContext(
        DbContextOptions<AppDbContext> options,
        IHttpContextAccessor httpContextAccessor) : base(options)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    // Sobrescreve SaveChangesAsync para adicionar auditoria automaticamente
    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        var usuario = _httpContextAccessor.HttpContext?.User.Identity?.Name ?? "sistema";
        var agora = DateTime.UtcNow;

        foreach (var entry in ChangeTracker.Entries<IAuditavel>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CriadoEm = agora;
                    entry.Entity.CriadoPor = usuario;
                    break;

                case EntityState.Modified:
                    entry.Entity.AtualizadoEm = agora;
                    entry.Entity.AtualizadoPor = usuario;
                    // Não permite alterar o campo CriadoEm
                    entry.Property(nameof(IAuditavel.CriadoEm)).IsModified = false;
                    entry.Property(nameof(IAuditavel.CriadoPor)).IsModified = false;
                    break;
            }
        }

        return await base.SaveChangesAsync(ct);
    }
}
```

---

## 8. Projeto Completo: Repository Pattern com EF Core

```csharp
// Repositories/GenericRepository.cs — repositório genérico reutilizável
public abstract class RepositorioBase<T> where T : class
{
    protected readonly AppDbContext Context;
    protected readonly DbSet<T> DbSet;

    protected RepositorioBase(AppDbContext context)
    {
        Context = context;
        DbSet = context.Set<T>();
    }

    public virtual async Task<T?> BuscarPorIdAsync(int id) =>
        await DbSet.FindAsync(id);

    public virtual async Task<List<T>> ListarTodosAsync() =>
        await DbSet.AsNoTracking().ToListAsync();

    public virtual async Task<T> AdicionarAsync(T entidade)
    {
        await DbSet.AddAsync(entidade);
        await Context.SaveChangesAsync();
        return entidade;
    }

    public virtual async Task AtualizarAsync(T entidade)
    {
        DbSet.Update(entidade);
        await Context.SaveChangesAsync();
    }

    public virtual async Task RemoverAsync(T entidade)
    {
        DbSet.Remove(entidade);
        await Context.SaveChangesAsync();
    }

    public virtual async Task<bool> ExisteAsync(int id) =>
        await DbSet.FindAsync(id) is not null;
}

// Repositório específico com queries especializadas
public class ProdutoRepository : RepositorioBase<Produto>, IProdutoRepository
{
    public ProdutoRepository(AppDbContext context) : base(context) { }

    public async Task<List<Produto>> BuscarPorCategoriaAsync(int categoriaId)
    {
        return await DbSet
            .AsNoTracking()
            .Include(p => p.Categoria)
            .Where(p => p.CategoriaId == categoriaId && p.Ativo)
            .OrderBy(p => p.Nome)
            .ToListAsync();
    }

    public async Task<List<Produto>> BuscarPorFaixaDePrecoAsync(decimal min, decimal max)
    {
        return await DbSet
            .AsNoTracking()
            .Where(p => p.Preco >= min && p.Preco <= max && p.Ativo)
            .ToListAsync();
    }
}
```

---

## Resumo

| Conceito           | O que resolve                                       | Sintaxe                    |
|--------------------|-----------------------------------------------------|----------------------------|
| `HasOne/HasMany`   | Define relacionamentos entre entidades              | Fluent API no OnModelCreating |
| `Include`          | Carrega entidades relacionadas junto (eager loading)| `.Include(x => x.Filho)` |
| `ThenInclude`      | Carrega relacionamentos aninhados                   | `.ThenInclude(x => x.Neto)` |
| `AsNoTracking`     | Melhora performance em queries de leitura           | `.AsNoTracking()`          |
| `OwnsOne`          | Tipo de valor sem tabela própria                    | `entity.OwnsOne(x => x.Prop)` |
| Shadow Property    | Colunas sem campo na entidade C#                    | `modelBuilder.Entity<T>().Property<Tipo>("NomeColuna")` |
| Global Query Filter| WHERE automático em todas as queries                | `.HasQueryFilter(x => ...)` |
| SaveChanges override | Auditoria automática de criação/atualização       | `override SaveChangesAsync` |

**Próximo passo:** `apostila_avancado.md` — N+1 problem, interceptors, compiled queries e bulk operations.
