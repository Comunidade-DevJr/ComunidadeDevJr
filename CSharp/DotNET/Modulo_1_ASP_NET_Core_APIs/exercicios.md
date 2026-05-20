# Módulo 1: ASP.NET Core e Minimal APIs - Exercícios

Todos os exercícios devem ser desenvolvidos criando um projeto webapi (.NET Minimal API) usando o comando `dotnet new webapi` e executados via terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar a criação de endpoints de leitura (GET) e manipulação básica de rotas.

1. **Hello API**: Crie um endpoint GET no caminho `/hello` que retorne a string `"Olá, Desenvolvedor Júnior!"`.
2. **Endpoint de Boas-Vindas**: Crie um endpoint GET no caminho `/welcome/{nome}` que receba uma string como parâmetro de rota e retorne `"Bem-vindo, [nome]!"`.
3. **Multiplicador de Rota**: Crie um endpoint GET no caminho `/dobro/{numero}` que receba um inteiro na rota e retorne o seu valor multiplicado por 2.
4. **Endpoint JSON Estático**: Crie um endpoint GET no caminho `/status` que retorne um objeto anônimo serializado automaticamente para JSON contendo as chaves `Status = "Online"` e `DataHora = DateTime.Now`.
5. **Diferença de Verbos**: Crie dois endpoints para o mesmo caminho `/teste`: um método GET que retorna `"Método GET executado"` e um POST que retorna `"Método POST executado"`.
6. **Query Parameter Simples**: Crie um endpoint GET no caminho `/saudar`. O endpoint deve receber um parâmetro de query chamado `nome` (ex: `/saudar?nome=Dev`) e saudar o usuário. Se o parâmetro for nulo, use `"Visitante"`.
7. **Calculadora Simples via Query**: Crie um endpoint GET no caminho `/somar` que receba os inteiros `a` e `b` via query strings e retorne a soma deles.
8. **Validador de Parâmetro Inteiro**: Crie um endpoint GET `/idades/{idade:int}`. Adicione uma restrição de tipo na rota para garantir que o endpoint só responda se o parâmetro for um número inteiro.
9. **Endpoint com Lista Estática**: Crie uma lista estática de strings contendo linguagens de programação. Crie o endpoint GET `/linguagens` que retorne a lista inteira.
10. **Resultado do Status 200**: Crie um endpoint GET `/sucesso` que retorne explicitamente um `Results.Ok()` contendo uma mensagem de sucesso.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Implementar endpoints POST e PUT com recebimento de dados via DTO, validação de regras de negócio básicas e uso de códigos de resposta apropriados.

11. **Cadastro de Usuário com DTO**: Crie o `record` `CriarUsuarioDto(string Nome, string Email)`. Crie um endpoint POST `/usuarios` que receba este DTO. Se o e-mail não contiver o caractere `@`, retorne `Results.BadRequest()`. Caso contrário, retorne o usuário com status `201 Created`.
12. **Busca em Lista**: Crie uma lista em memória de strings contendo produtos. Crie o endpoint GET `/produtos/buscar` que receba um parâmetro de query `termo`. Use LINQ para filtrar a lista e retornar apenas os produtos que contenham o termo.
13. **CRUD em Memória (Parte 1 - Listar e Buscar)**: Crie uma lista estática de objetos `Produto(int Id, string Nome, decimal Preco)`. Crie o endpoint GET `/produtos` para retornar todos e o GET `/produtos/{id:int}`. Se o produto com o ID não existir na lista, retorne `Results.NotFound()`.
14. **CRUD em Memória (Parte 2 - Criar)**: Crie o endpoint POST `/produtos` que receba um DTO `CriarProdutoDto(string Nome, decimal Preco)`. Gere um ID incremental automático, insira o produto na lista em memória e retorne `Results.Created`.
15. **CRUD em Memória (Parte 3 - Atualizar)**: Crie o endpoint PUT `/produtos/{id:int}` que receba um DTO de atualização e altere os dados do produto correspondente na lista. Se o produto não for localizado, retorne `Results.NotFound`.
16. **CRUD em Memória (Parte 4 - Remover)**: Crie o endpoint DELETE `/produtos/{id:int}` que remova o produto da lista em memória. Retorne `Results.NoContent` se for bem-sucedido ou `Results.NotFound` se não existir.
17. **Injeção de Dependência Singleton**: Crie a interface `IContador` e a classe implementadora `ContadorSingleton` que possui uma propriedade inteira `Valor` incrementada a cada chamada. Registre como Singleton na DI do ASP.NET. Injete-a no endpoint GET `/contador` e teste incrementando o valor a cada requisição.
18. **Injeção de Dependência Transient vs Scoped**: Crie duas interfaces com classes implementadoras que gerem um ID único (`Guid`). Registre uma como Transient e outra como Scoped. Injete ambas em um endpoint GET e verifique o comportamento do ID em diferentes requisições HTTP.
19. **Conversor de Moedas API**: Crie um endpoint GET `/converter` que receba um valor em Reais via query e uma string indicando a moeda destino ("USD" ou "EUR"). Retorne o valor convertido com o status HTTP 200 ou BadRequest se a moeda destino for inválida.
20. **Validador de Tamanho de Payload**: Crie um DTO contendo o campo de texto `Comentario`. No endpoint POST `/comentarios`, verifique se o tamanho do texto do comentário excede 140 caracteres. Se exceder, retorne um BadRequest com a mensagem `"Texto muito longo"`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver soluções de APIs RESTful integradas a serviços reais, lidar com upload de arquivos, gerenciar erros globais e construir roteamentos e validações complexas.

21. **API de Consulta de CEP Simples**: Crie um endpoint GET `/cep/{numero}`. O endpoint deve usar a classe `HttpClient` injetada para fazer uma chamada HTTP interna para a API pública ViaCEP (`https://viacep.com.br/ws/[cep]/json/`), retornar os dados recebidos ao usuário ou retornar NotFound se o CEP for inválido.
22. **Injeção de Serviço de Repositório**: Desenvolva uma interface `IRepositorioClientes` com métodos de CRUD. Crie a implementação em memória. Registre-a na DI e injete-a em um conjunto de Minimal APIs organizadas na rota `/clientes`.
23. **Endpoint de Upload de Arquivos**: Crie um endpoint POST `/arquivos/upload` que aceite um parâmetro do tipo `IFormFile`. Salve o arquivo enviado fisicamente em uma pasta `Uploads/` do projeto webapi. Trate exceções de arquivos vazios ou extensões inválidas (permita apenas `.txt` ou `.pdf`).
24. **Sistema de Cache Simples**: Crie uma Minimal API que simule uma operação demorada (use `Thread.Sleep` de 2 segundos). Crie um serviço registrado como Singleton que armazene em cache o resultado da última chamada. Adicione um cabeçalho HTTP de resposta personalizado indicando se o resultado veio do cache (`X-Cache: HIT`) ou do processamento real (`X-Cache: MISS`).
25. **Filtro de Endpoint Customizado**: Pesquise sobre filtros em Minimal APIs (`Endpoint Filters` introduzidos no .NET 7). Crie um filtro que intercepte chamadas para endpoints administrativos e verifique a presença de um cabeçalho HTTP chamado `X-Admin-Token`. Se o cabeçalho não estiver presente ou for inválido, retorne `Results.Unauthorized()`.
26. **API de Autenticação Básica Fictícia**: Crie um endpoint POST `/login` que receba um DTO com Login e Senha. Se o login for `"admin"` e a senha for `"segredo"`, retorne um objeto JSON contendo um Token fictício e o status de autenticado.
27. **Endpoint de Download de Arquivo**: Crie um endpoint GET `/arquivos/download/{nome}` que busque um arquivo em uma pasta local do servidor e retorne o arquivo físico para download usando o método `Results.File`.
28. **Validador de Payload Complexo com FluentValidation**: Instale o pacote Nuget `FluentValidation.AspNetCore`. Crie regras para validar o DTO `CriarContaBancariaDto` (ex: CPF obrigatório e válido, Saldo Inicial não-negativo). Intercepte a requisição do endpoint POST `/contas` e retorne os erros estruturados caso a validação falhe.
29. **API de Encurtador de URLs em Memória**: Crie um serviço que armazene em memória um mapeamento entre URLs longas e chaves aleatórias curtas de 6 caracteres. Crie os endpoints:
    - POST `/encurtar`: Recebe URL longa e retorna a curta.
    - GET `/u/{chave}`: Redireciona o navegador do usuário (`Results.Redirect`) para a URL longa original correspondente.
30. **Tratamento Global de Exceções Personalizado**: Configure um middleware customizado ou utilize a funcionalidade nativa `UseExceptionHandler` para capturar todas as exceções não tratadas da API e retornar um objeto JSON padronizado com campos `Status = 500`, `Mensagem` e `Rastro` (apenas em ambiente de desenvolvimento).
