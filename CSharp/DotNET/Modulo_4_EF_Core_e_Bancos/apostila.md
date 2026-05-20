# Apostila Módulo 4: Persistência com Entity Framework Core (EF Core)

O **Entity Framework Core (EF Core)** é o mapeador objeto-relacional (ORM) oficial da Microsoft para o .NET. Ele permite interagir com bancos de dados relacionais utilizando objetos C# fortemente tipados e LINQ, eliminando a necessidade de escrever consultas SQL manuais para a maior parte das operações cotidianas.

---

## 1. Configurando o DbContext e Entidades

O **DbContext** é a classe principal que gerencia as conexões com o banco de dados e expõe as tabelas mapeadas através de propriedades `DbSet<T>`.

```csharp
using Microsoft.EntityFrameworkCore;

// 1.1 Definição da Entidade (Tabela)
public class Cliente
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

// 1.2 Criação do Contexto de Banco de Dados
public class AppDbContext : DbContext
{
    public DbSet<Cliente> Clientes { get; set; }

    // Configurando a conexão local com o banco SQLite
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite("Data Source=banco.db");
    }
}
```

---

## 2. Migrations (Migrações)

As migrações permitem evoluir e atualizar a estrutura das tabelas do banco de dados de forma incremental a partir de alterações feitas em suas classes C#.
- **Instalar a ferramenta CLI do EF**:
  ```bash
  dotnet tool install --global dotnet-ef
  ```
- **Criar uma nova migração**:
  - Varre o código procurando entidades novas ou alteradas e gera arquivos de código contendo o plano de atualização SQL:
  ```bash
  dotnet ef migrations add CriarTabelaClientes
  ```
- **Aplicar migrações ao banco físico**:
  - Executa as alterações de banco pendentes no seu arquivo `banco.db` ou servidor:
  ```bash
  dotnet ef database update
  ```

---

## 3. Relacionamentos entre Entidades

O EF Core mapeia relacionamentos comuns de forma automática usando propriedades de navegação e chaves estrangeiras.

### 3.1 Relacionamento de 1 para Muitos (1:N)
```csharp
public class Categoria
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    
    // Propriedade de navegação: Uma categoria tem muitos produtos
    public List<Produto> Produtos { get; set; } = new();
}

public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
    
    // Chave Estrangeira e Propriedade de Navegação
    public int CategoriaId { get; set; }
    public Categoria Categoria { get; set; } = null!;
}
```

---

## 4. Consultas Eficientes com LINQ

Ao fazer consultas usando LINQ sobre propriedades `DbSet`, o EF Core traduz o código C# em instruções SQL parametrizadas de forma automática, o que **evita ataques de SQL Injection**.

```csharp
using (var db = new AppDbContext())
{
    // 4.1 Inserir Registro
    var novoCliente = new Cliente { Nome = "Maria", Email = "maria@email.com" };
    db.Clientes.Add(novoCliente);
    await db.SaveChangesAsync(); // Grava fisicamente no banco

    // 4.2 Buscar Registro com Filtro
    var cliente = await db.Clientes
        .FirstOrDefaultAsync(c => c.Email == "maria@email.com");

    // 4.3 Consultar com Carregamento Relacionado (Include)
    // Carrega produtos junto com os dados da categoria
    var produtosEletro = await db.Produtos
        .Include(p => p.Categoria)
        .Where(p => p.Categoria.Nome == "Eletrônicos")
        .ToListAsync();
}
```
*Atenção: Sempre utilize `Include` quando precisar ler dados de tabelas relacionadas (relacionamento Eager Loading), evitando o problema de múltiplas chamadas excessivas ao banco (N+1 Query Problem).*
