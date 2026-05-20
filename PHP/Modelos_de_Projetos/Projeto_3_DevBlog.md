# Projeto 3: DevBlog (Sistema de Blog / CMS)

Um clássico do desenvolvimento web que integra banco de dados relacional, relacionamentos entre tabelas, listagens com paginação simples e um painel de administração básico protegido por senha estática.

## Requisitos Core

### 1. Banco de Dados e Relacionamentos
Crie um banco de dados MySQL ou SQLite contendo as seguintes tabelas:
-   `categorias`: `id` (PK), `nome` (VARCHAR), `slug` (VARCHAR).
-   `posts`: `id` (PK), `categoria_id` (FK), `titulo` (VARCHAR), `conteudo` (TEXT), `data_publicacao` (DATETIME).
-   `comentarios`: `id` (PK), `post_id` (FK), `autor` (VARCHAR), `mensagem` (TEXT), `criado_em` (DATETIME).

### 2. Área Pública (Front-End)
-   `index.php`: Página inicial listando os posts mais recentes. Deve exibir o título, categoria, data e um resumo do conteúdo.
-   `post.php?id=X`: Detalhes do post. Exibe o post completo, a categoria correspondente e a lista de comentários. Abaixo, deve haver um formulário para que qualquer usuário adicione um comentário.
-   **Validação de Entrada:** Os comentários enviados pelos usuários devem passar por sanitização utilizando `htmlspecialchars($mensagem, ENT_QUOTES, 'UTF-8')` para evitar ataques de Cross-Site Scripting (XSS).

### 3. Painel Administrativo (`admin/`)
-   `admin/index.php`: Lista todos os posts cadastrados com botões de "Editar" e "Excluir". Deve conter também um link para "Criar Novo Post".
-   `admin/criar.php` e `admin/editar.php`: Formulários para preenchimento dos campos do post, incluindo um menu de seleção (`select`) dinâmico carregando as categorias cadastradas.
-   **Segurança Básica:** Proteja a pasta `admin` com uma autenticação simples baseada em sessão. Exemplo: um formulário de login verifica se a senha é "admin123". Se sim, salva `$_SESSION['admin_logado'] = true`. Todas as páginas do painel administrativo devem verificar se essa variável de sessão está ativa antes de carregar o conteúdo.

---

## Dicas de Implementação
-   **Sanitização de XSS:** Sempre que imprimir no navegador dados que vieram do usuário (como os comentários), utilize:
    ```php
    echo htmlspecialchars($comentario['mensagem']);
    ```
-   **Join SQL:** Na listagem de posts da página inicial, utilize o `INNER JOIN` para trazer o nome da categoria junto com as informações do post:
    ```sql
    SELECT posts.*, categorias.nome AS categoria_nome 
    FROM posts 
    INNER JOIN categorias ON posts.categoria_id = categorias.id 
    ORDER BY posts.data_publicacao DESC
    ```
