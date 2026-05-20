# Módulo 5: Persistência com PDO, Composer e PHP Moderno - Exercícios

Todos os exercícios devem ser executados em um ambiente PHP 8.x+ configurado localmente.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar conexão básica e inserção/consulta simples com PDO.

1.  **Conexão SQLite com PDO:** Escreva um script `conexao.php` que tente se conectar a um banco de dados SQLite local chamado `banco.db`. Se der erro, capture a exceção `PDOException` e exiba a mensagem correspondente.
2.  **Criação de Tabela:** Crie um script que se conecte ao SQLite e crie uma tabela `clientes` com as colunas: `id` (INTEGER PRIMARY KEY AUTOINCREMENT), `nome` (TEXT) e `email` (TEXT).
3.  **Inserção Direta (Prepared):** Crie um script que insira um novo cliente na tabela `clientes` utilizando Prepared Statements com marcadores posicionais (interrogação `?`).
4.  **Inserção com Marcadores Nomeados:** Faça o mesmo que o exercício anterior, mas utilize marcadores nomeados (ex: `:nome`, `:email`) na sua query.
5.  **Consulta Simples (fetchAll):** Crie um script que selecione todos os clientes do banco e os exiba no terminal de forma formatada.
6.  **Consulta Filtrada (fetch):** Crie uma função `buscarClientePorId(int $id)` que execute um select e retorne os dados de um cliente específico ou exiba "Cliente não encontrado".
7.  **Contador de Linhas:** Escreva um script que execute uma query de contagem (`SELECT COUNT(*)`) e exiba a quantidade total de registros inseridos na tabela `clientes`.
8.  **Atualização de Registro (Update):** Crie um script que altere o e-mail de um cliente específico buscando-o por seu ID no banco de dados.
9.  **Remoção de Registro (Delete):** Crie um script que apague um cliente da tabela `clientes` passando o ID por argumento no terminal.
10. **Resposta JSON Simples:** Crie um script PHP `api.php` que retorne um array de dados estáticos em formato JSON, garantindo o envio do cabeçalho `Content-Type: application/json`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar com relacionamentos no PDO, configurar autoload com Composer e criar endpoints de API simples.

11. **Configuração de Autoload:** Crie uma pasta de projeto vazia. Inicialize o Composer (`composer init`), configure a pasta `src/` com Namespace `App\\` no autoload (`composer.json`) e gere os arquivos executando o dump.
12. **Instalação de Pacotes:** Use o Composer para instalar a biblioteca famosa `vlucas/phpdotenv` para ler variáveis de ambiente `.env`. Escreva um script que carregue e exiba uma variável de ambiente fictícia de banco de dados do arquivo `.env`.
13. **CRUD Orientado a Objetos:** Crie uma classe `ClienteRepository` que receba a instância do `PDO` no construtor e possua métodos POO públicos para `inserir()`, `atualizar()`, `deletar()` e `buscarTodos()`.
14. **Relacionamento 1:N no PDO:** Crie as tabelas `usuarios` e `pedidos` (onde cada pedido tem uma chave estrangeira `usuario_id`). Insira dados de teste e escreva uma consulta utilizando `INNER JOIN` trazendo todos os pedidos de um usuário com suas informações consolidadas.
15. **Transações no PDO:** Escreva uma lógica de depósito/transferência bancária. Use transações (`$pdo->beginTransaction()` e `$pdo->commit()`) para realizar dois updates seguidos. Use `catch` para executar `$pdo->rollBack()` se algum dos updates falhar no caminho.
16. **Endpoint GET com JSON:** Crie um script `api/listar-clientes.php` que consulte a tabela do banco de dados e retorne a lista de clientes formatada em JSON com código HTTP `200 OK`.
17. **Endpoint POST (Ler JSON de Entrada):** Crie um script `api/cadastrar-cliente.php` que receba dados JSON enviados no corpo da requisição (utilizando `file_get_contents('php://input')`), valide se os campos são obrigatórios e faça a inserção no banco de dados, retornando status `201 Created` em JSON.
18. **Tratamento de Status HTTP:** Crie uma rota dinâmica simples. Se o usuário passar um ID que não existe na consulta da API, a resposta deve retornar um JSON de erro e o código HTTP de status `404 Not Found`.
19. **Busca com LIKE Dinâmico:** Crie um script CLI que receba um termo de busca e faça um select na tabela de clientes buscando nomes que contenham o termo digitado (ex: `WHERE nome LIKE :termo`), utilizando prepared statements de forma segura.
20. **Configuração de Classe PDO Singleton:** Crie uma classe utilitária de conexão `Database` aplicando o padrão Singleton para garantir que a conexão PDO seja compartilhada e não reconecte repetidamente em execuções de um mesmo fluxo.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercícios de APIs complexas, roteadores, controle de CORS, paginação de resultados no banco e boas práticas de arquitetura.

21. **API com Controle de CORS:** Crie um endpoint de API PHP que responda adequadamente a requisições Cross-Origin (CORS), tratando cabeçalhos HTTP necessários como `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` e lidando com requisições do tipo `OPTIONS`.
22. **Paginação de Resultados SQL:** Desenvolva um script de paginação de dados do banco de dados. A API deve receber os parâmetros `?limite=X` e `?pagina=Y`. Calcule o deslocamento (`OFFSET`) dinamicamente e faça a consulta limitando os dados, retornando metadados de paginação (página atual, total de páginas, registros totais).
23. **Roteador Avançado pura (Router):** Crie um arquivo `index.php` centralizado atuando como Front Controller. Crie uma classe `Router` que mapeie rotas dinâmicas (ex: `/usuarios/(\d+)`) usando expressões regulares (regex) para extrair parâmetros da URL e direcionar para os métodos corretos dos Controllers.
24. **Sistema de Migrations Simples:** Crie uma ferramenta básica de Migrations baseada em linha de comando. Ao rodar `php migrar.php`, o script deve ler arquivos SQL contidos em uma pasta `migrations/` em ordem cronológica, executá-los no banco e salvar em uma tabela `migrations` local os nomes dos arquivos já executados para evitar repetições.
25. **API com JWT (Tokens):** Pesquise sobre Jason Web Tokens (JWT) e instale a biblioteca Firebase JWT via Composer (`composer require firebase/php-jwt`). Crie um endpoint de login que retorne um token JWT assinado e um endpoint protegido que valide o token JWT enviado no cabeçalho `Authorization: Bearer [token]` antes de exibir os dados.
26. **Exportador CSV de Banco de Dados:** Crie um script que consulte uma tabela gigante de clientes e escreva e disponibilize para download um arquivo `.csv` utilizando as funções de manipulação de stream do PHP (`fopen`, `fputcsv`).
27. **Logger Automatizado de Queries:** Crie um decorador ou estenda a classe PDO do PHP para criar uma classe `LoggerPDO`. Ela deve interceptar todas as queries executadas no banco e salvá-las em um arquivo `sql_log.txt` contendo a data, hora, query executada e o tempo que ela levou para rodar.
28. **Upload de Imagem na API:** Crie um formulário HTML que envie uma imagem. No PHP, crie um script que receba a imagem via `$_FILES`, faça validações de segurança rígidas (extensão, tamanho máximo, mimetype) e salve o arquivo com um nome gerado aleatoriamente de forma segura no disco rígido.
29. **API REST com CRUD Completo e MVC:** Crie uma estrutura MVC básica pura em PHP. Crie a rota `/produtos`. Configure Controllers (`ProdutoController`), Models (`Produto`) e Views (JSON) divididos em pastas com namespaces. O projeto deve suportar GET, POST, PUT e DELETE completos com tratamento correto de dados usando PDO.
30. **Testes Unitários Automatizados com PHPUnit:** Crie uma classe utilitária simples (ex: Calculadora ou Validador). Use o Composer para instalar o `PHPUnit` como dependência de desenvolvimento (`composer require --dev phpunit/phpunit`). Escreva um teste automatizado na pasta `tests/` que garanta a integridade lógica da classe utilitária criada.
