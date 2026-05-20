# Módulo 4: Persistência com Entity Framework Core - Exercícios

Todos os exercícios devem ser desenvolvidos em C# utilizando o Entity Framework Core configurado com SQLite (`Microsoft.EntityFrameworkCore.Sqlite`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar mapeamento de entidades simples, inicialização do DbContext e operações básicas de inserção e leitura.

1. **Entidade de Produto**: Crie a classe `Produto` com propriedades `Id` (int), `Nome` (string) e `Preco` (decimal). Mapeie como tabela do banco de dados no seu `DbContext`.
2. **Conexão SQLite**: Configure o `OnConfiguring` do seu `DbContext` para utilizar a string de conexão indicando um arquivo local chamado `loja.db`.
3. **Primeira Inserção**: Crie uma aplicação console. Instancie o `DbContext`, adicione um novo produto com valores quaisquer e salve no banco de dados.
4. **Listar Tudo**: Escreva um método que leia todos os produtos cadastrados no banco de dados e os exiba no console.
5. **Busca por ID**: Escreva uma consulta para ler um único produto informando o seu `Id`. Se o produto não existir, informe uma mensagem apropriada no terminal.
6. **Atualizar Preço**: Recupere um produto do banco de dados pelo ID, altere o valor do seu preço em 10% de desconto e salve a alteração de volta no banco de dados.
7. **Remover Produto**: Escreva um código que receba o ID de um produto do usuário e o exclua permanentemente do banco de dados.
8. **Contador de Registros**: Escreva uma consulta que retorne a quantidade total de produtos cadastrados no banco usando o LINQ `CountAsync()`.
9. **Filtrar por Preço**: Use o LINQ `Where` para filtrar e exibir no terminal apenas os produtos que possuem preço maior que R$ 50,00.
10. **Inserção em Lote**: Crie uma lista com 3 produtos. Use o método `AddRange` do DbContext para inserir os três de uma única vez e salve as alterações.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar com relacionamentos de tabelas (1:N), executar carregamentos relacionados (Eager Loading) e aplicar projeções de dados.

11. **Mapeando Categoria (1:N)**: Adicione a entidade `Categoria` ao seu banco de dados e associe-a com `Produto` (uma Categoria para muitos Produtos).
12. **Inserir com Relacionamento**: Escreva um código para cadastrar uma nova Categoria ("Livros") e insira dois produtos vinculando a chave estrangeira dela.
13. **Consulta com Carregamento (Include)**: Escreva uma consulta para ler todos os produtos do banco. Use o método `.Include(p => p.Categoria)` para carregar a categoria correspondente e exibir `"Produto: [Nome] | Categoria: [NomeCategoria]"`.
14. **Filtrar por Nome de Categoria**: Filtre e exiba apenas os produtos pertencentes a uma categoria de nome "Eletrônicos".
15. **Projeção de DTO com Select**: Use o LINQ `.Select()` em uma consulta de produtos para retornar apenas um objeto simplificado contendo as strings `Nome` e o `NomeCategoria`, evitando carregar as entidades inteiras na memória.
16. **Mapeamento de 1 para 1 (1:1)**: Crie a entidade `Cliente` e a entidade `Endereco`. Mapeie um relacionamento de 1 para 1 entre eles e escreva um código de inserção de ambos na mesma transação.
17. **Transação Simples**: Crie uma transação explícita usando `db.Database.BeginTransaction()`. Tente inserir uma categoria e um produto. Se a inserção de produto falhar, force um rollback para que a categoria também seja desfeita.
18. **Atualização em Lote Fictícia**: Escreva um código que aumente o preço de todos os produtos pertencentes a uma determinada Categoria ID em R$ 5,00 simultaneamente usando o método `ExecuteUpdateAsync` do EF Core moderno.
19. **Busca Sem Rastreamento (AsNoTracking)**: Escreva uma consulta de leitura de produtos apenas para exibição em tela. Use o método `.AsNoTracking()` para otimizar o desempenho desativando o cache de rastreamento do EF.
20. **Validador de Existência**: Escreva uma consulta rápida que apenas retorne se existe ou não algum produto com preço menor que R$ 1,00 cadastrado no banco, usando o método `.AnyAsync()`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Implementar relacionamentos de muitos para muitos (N:N), configurar filtros globais, lidar com concorrência otimista e construir buscas dinâmicas parametrizadas.

21. **Mapeamento de Muitos para Muitos (N:N)**: Crie a entidade `Estudante` e a entidade `Curso`. Mapeie um relacionamento N:N entre elas (um Estudante pode cursar vários Cursos e vice-versa). Desenvolva o código de inserção de estudantes vinculados a múltiplos cursos simultâneos.
22. **Carregamento Relacionado Profundo**: No relacionamento N:N do exercício anterior, escreva uma consulta que busque um Curso específico e traga em lote a lista de nomes de todos os Estudantes matriculados nele.
23. **Filtro de Consulta Global (Soft Delete)**: Adicione a propriedade `bool Ativo` na entidade `Produto`. Configure um filtro global no método `OnModelCreating` do DbContext (`HasQueryFilter(p => p.Ativo)`) para que exclusões apenas marquem `Ativo = false` e as consultas omitam produtos inativos automaticamente.
24. **Tratamento de Concorrência Otimista**: Adicione uma propriedade `byte[] VersaoLinha` marcada com o atributo `[Timestamp]` na entidade `Produto`. Simule duas edições simultâneas do mesmo produto em memórias diferentes e capture a exceção `DbUpdateConcurrencyException` tratando a concorrência.
25. **Execução de SQL Puro Segura**: Use o método `FromSqlRaw` ou `FromSql` para ler produtos usando uma consulta SQL de string, garantindo que parâmetros dinâmicos de filtro fornecidos por usuário sejam injetados com segurança (prevenindo injeção SQL).
26. **Paginação Eficiente com EF Core**: Crie uma consulta de produtos que receba `TamanhoPagina` e `NumeroPagina`. Use as cláusulas `Skip` e `Take` do LINQ traduzidas para OFFSET e LIMIT do SQLite para obter apenas a fatia correspondente dos dados do banco.
27. **Indexação de Campos**: Adicione uma anotação de dados ou configuração no Fluent API para criar um índice único no campo `Email` da tabela de Clientes para otimizar as buscas por e-mail e impedir cadastros duplicados.
28. **Conversor de Valor Customizado**: Mapeie um campo do tipo Enum `StatusPedido` no banco de dados. Configure o EF para gravar no SQLite o valor correspondente do Enum como string (ex: "Pendente") em vez do valor numérico padrão.
29. **Mapeamento de Tabela Dividida (Table Splitting)**: Mapeie as classes `Usuario` e `PerfilUsuario` (contendo foto e biografia) para que compartilhem a mesma tabela única física no banco de dados chamada `Usuarios`.
30. **Relatório de Agrupamento SQL Avançado**: Crie um relatório agrupado usando LINQ no EF Core. Agrupe os produtos por categoria, calcule a média de preço e a soma de itens em estoque, garantindo que o EF Core traduza e processe o agrupamento (GROUP BY) no banco de dados em vez de em memória.
