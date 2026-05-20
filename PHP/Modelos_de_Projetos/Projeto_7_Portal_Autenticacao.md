# Projeto 7: Portal de Autenticação Seguro

Autenticação é o pilar mais sensível do desenvolvimento web. Este projeto propõe a criação de um sistema de cadastro e login robusto, sem frameworks, aplicando conceitos fundamentais de segurança para evitar os ataques mais comuns que ocorrem em aplicações web.

## Requisitos Core

### 1. Banco de Dados e Registro Seguro
Tabela `usuarios`: `id`, `nome`, `email` (único), `senha_hash`, `criado_em`.
-   **Segurança de Senhas:** Nunca salve senhas em texto limpo. Ao cadastrar um usuário, utilize a função nativa `password_hash($senha, PASSWORD_BCRYPT)` para criar um hash criptográfico forte.
-   Ao fazer login, verifique o hash com a função `password_verify($senha, $senha_hash_do_banco)`.

### 2. Gerenciamento de Sessão Seguro
Ao logar o usuário:
-   Inicie a sessão com segurança, definindo parâmetros de cookies de sessão que impeçam o roubo de cookies via JavaScript (`HttpOnly` e `Secure` se em HTTPS).
-   Gere um novo ID de sessão no login para evitar ataques de fixação de sessão:
    ```php
    session_start();
    session_regenerate_id(true);
    ```

### 3. Proteção contra Vulnerabilidades Core

#### A. Cross-Site Scripting (XSS)
-   Todas as saídas na tela devem ser filtradas com `htmlspecialchars($dado, ENT_QUOTES, 'UTF-8')`.

#### B. SQL Injection
-   Absolutamente todas as queries enviadas para o banco devem utilizar Prepared Statements através de PDO. Nunca concatene variáveis diretamente na string SQL.

#### C. Cross-Site Request Forgery (CSRF)
-   Para todos os formulários que fazem modificações (como alterar senha ou cadastrar itens), crie um token aleatório gerado na sessão (`$_SESSION['csrf_token'] = bin2hex(random_bytes(32))`).
-   Insira esse token como um campo oculto no formulário e verifique no backend se o token enviado corresponde ao da sessão antes de executar a ação.

---

## Estrutura de Páginas a Desenvolver
-   `cadastro.php`: Formulário de registro de novos usuários.
-   `login.php`: Formulário de acesso ao sistema.
-   `dashboard.php`: Página restrita que exibe mensagens de boas-vindas personalizadas apenas para usuários logados. Se não estiver logado, redireciona para `login.php`.
-   `logout.php`: Destrói todas as sessões e cookies vinculados e redireciona o usuário para fora.
