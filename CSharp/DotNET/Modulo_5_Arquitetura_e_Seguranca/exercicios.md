# Módulo 5: Arquitetura, JWT e Segurança - Exercícios

Todos os exercícios devem ser resolvidos criando projetos webapi ou bibliotecas de classes (.NET 8.0) integrando lógicas de autenticação, leitura de configurações e estruturação limpa.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar leitura de configurações locais, verificação de ambiente do sistema e proteção de rotas básicas.

1. **Lendo AppSettings**: Crie um arquivo `appsettings.json` com a chave `"NomeAplicativo": "API Dev Jr"`. Escreva um endpoint GET `/app-info` que leia e retorne esse valor.
2. **Endpoint Seguro**: Crie um endpoint GET `/seguro` e adicione o método `.RequireAuthorization()` para exigir autenticação básica dele.
3. **Verificar Ambiente**: Crie um endpoint GET `/ambiente` que retorne `"Desenvolvimento"` ou `"Produção"` dependendo da configuração ativa verificada no `WebApplication` (`app.Environment`).
4. **Endpoint Público vs Privado**: Em uma mesma API, crie a rota `/publico` (livre) e a rota `/privado` (protegida com `.RequireAuthorization()`). Teste acessá-los no navegador.
5. **Leitura de Dicionário AppSettings**: Mapeie um bloco de chaves sob `"ConfiguracoesSuporte"` contendo E-mail e Telefone. Leia essa estrutura inteira em um objeto DTO e retorne-o em uma rota.
6. **Customizar Mensagem de Não-Autorizado**: Configure o middleware do JWT para que, quando uma chamada anônima tentar acessar uma rota protegida, retorne o status 401 Unauthorized com o texto customizado `"Acesso negado: Token inválido ou ausente."`.
7. **Simulação de Token String**: Crie um endpoint POST `/login-simples` que receba e-mail e senha. Se as credenciais forem válidas, retorne uma string randômica qualquer (`Guid.NewGuid().ToString()`) simulando um token de acesso.
8. **Cabeçalho de Autenticação Manual**: Crie um endpoint GET `/autorizar-manual` que leia o cabeçalho HTTP `Authorization`. Se o valor for `"SenhaUltraSecreta"`, retorne `"Acesso Liberado"`. Caso contrário, retorne status HTTP 403 Forbidden.
9. **Desativar Swagger em Produção**: Configure as diretivas no `Program.cs` para que o gerador de Swagger (`app.UseSwagger()`) seja carregado apenas se o ambiente de execução for `Development`.
10. **Classe de Configurações Fortemente Tipada**: Crie um record `JwtConfig(string Chave, int ExpiracaoHoras)`. Use o método `.Bind()` ou `.Get<JwtConfig>()` do `builder.Configuration` para preencher esse objeto a partir do JSON do `appsettings.json`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Desenvolver rotas protegidas usando tokens JWT reais assinados, trabalhar com Roles de usuários e gerenciar middlewares de erro.

11. **Gerador de Token JWT**: Escreva uma classe `ServicoToken` que receba dados de usuário e retorne um token JWT assinado digitalmente usando a biblioteca `System.IdentityModel.Tokens.Jwt`.
12. **Endpoint de Autenticação Completo**: Crie a rota POST `/login` que valide se o usuário e senha existem em uma lista mockada. Se existirem, use a classe do exercício anterior para gerar e retornar o token JWT real.
13. **Verificar Token no Endpoint**: Proteja a rota GET `/dados-financeiros` com JWT. Gere o token no endpoint `/login`, use-o no cabeçalho HTTP da requisição e verifique se o endpoint libera o acesso aos dados.
14. **Role de Administrador (Role-Based Authorization)**: Adicione uma Claim de Role no seu token JWT. Crie o endpoint GET `/admin` configurado para exigir a Role `"Admin"`. Teste o acesso com um usuário comum (deve retornar 403) e com um usuário Admin (deve retornar 200).
15. **Middleware de Log de Requisições**: Crie um middleware de requisição customizado (`IMiddleware`) que capture toda requisição recebida pela API e escreva no terminal o Método HTTP, a Rota acessada e o tempo gasto para processar.
16. **Validando claims de Usuário**: Crie uma rota protegida GET `/meu-perfil`. Dentro do código do endpoint, acesse a propriedade `HttpContext.User` e extraia a Claim contendo o E-mail do usuário autenticado a partir do token, exibindo-o na resposta.
17. **Duração do Token JWT**: Configure o serviço de geração de token para expirar o acesso após 2 minutos. Teste fazer chamadas na rota protegida logo após logar (sucesso) e após 2 minutos (falha 401).
18. **Middleware de Captura de Erro Global**: Escreva um middleware customizado para tratamento de erros. Se qualquer endpoint da sua API disparar uma exceção não-tratada, o middleware deve interceptar e retornar um JSON com status 500 formatado de forma limpa.
19. **Estrutura Clean Core (Solution)**: Use o CLI do dotnet para criar um arquivo de solução `.sln` e adicione três projetos nele: um do tipo `webapi` (API), um do tipo `classlib` (Dominio) e outro `classlib` (Infraestrutura). Configure as referências entre eles.
20. **Configurar Politicas de Autorização (Policies)**: No `Program.cs`, registre uma política de autorização chamada `"MaiorIdade"`. A política deve exigir uma Claim `"Idade"` com valor maior ou igual a 18. Proteja um endpoint usando essa política.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Implementar fluxos de segurança complexos (refresh tokens), gerenciar permissões refinadas e estruturar auditoria em arquitetura em camadas reais.

21. **Fluxo de Refresh Token**: Implemente o padrão de Refresh Token. Quando o token JWT de curta duração expirar, a API deve fornecer uma rota POST `/refresh` que receba um Refresh Token persistido em banco para gerar um novo token JWT sem exigir novo login do usuário.
22. **Auditoria de Ações de Banco de Dados**: Crie um `DbContext` do EF Core. Sobrescreva o método `SaveChangesAsync()`. Antes de gravar qualquer alteração fisicamente no banco de dados, insira automaticamente registros em uma tabela de `LogsAuditoria` contendo o ID do usuário autenticado (lido do token), a data e a ação efetuada (Inserção/Exclusão).
23. **Prevenção de Ataques XSS e Proteção de Cookies**: Configure um endpoint que retorne o token JWT em um Cookie HTTP seguro (`HttpOnly` e `Secure`), garantindo que scripts maliciosos de Javascript rodando no navegador não consigam ler o token do cookie (prevenindo roubos de sessão).
24. **Criptografia Simples de Senhas (PBKDF2)**: Crie uma classe de segurança para cadastro de usuários. Nunca grave a senha em formato de texto limpo no banco de dados. Implemente uma função que gere uma hash criptográfica segura utilizando sal (Salt) e o algoritmo PBKDF2 (`Rfc2898DeriveBytes`) para comparar senhas no login.
25. **Segurança de Endpoints MAUI com JWT**: Desenvolva uma tela no aplicativo .NET MAUI contendo campos de login. Ao logar, o aplicativo consome a API REST, recebe o Token JWT, e o salva de forma segura usando o serviço Essentials `SecureStorage`. Anexe esse token no cabeçalho HTTP de todas as chamadas futuras do `HttpClient` do aplicativo.
26. **Middleware de Rate Limiting (Controle de SPAM)**: Pesquise e configure o middleware nativo de controle de requisições do .NET 8 (`AddRateLimiter`). Defina um limite de no máximo 5 requisições por segundo por IP do cliente. Retorne o código 429 Too Many Requests caso o limite seja excedido.
27. **Configuração de CORS Profissional**: Configure as regras de CORS (Cross-Origin Resource Sharing) no `Program.cs`. Permita chamadas externas apenas vindas de origens confiáveis específicas (ex: seu domínio do app Blazor) e rejeite requisições JavaScript de qualquer outro site de domínio desconhecido.
28. **Injeção de Dependência em Projetos Separados**: Na sua solução de três projetos (Solution), crie um método de extensão na camada de Infraestrutura (`IServiceCollectionExtensions`) para que a camada de API possa registrar todas as dependências de banco de dados em uma única linha de código (`builder.Services.AddInfrastructure()`).
29. **Prevenção de Ataques de Redirecionamento Aberto**: Crie um endpoint de logout que redirecione o usuário para uma URL externa passada como parâmetro. Adicione validações rígidas para garantir que o redirecionamento ocorra apenas se a URL de destino pertencer à sua lista de domínios seguros autorizados.
30. **Criptografia Assimétrica para Assinatura de Tokens**: Configure sua API para assinar e validar tokens JWT utilizando criptografia assimétrica (chaves públicas e privadas - RSA). A API autenticadora assina o token com a chave privada, e microserviços externos validam a integridade do token usando apenas a chave pública disponível.
