# Modelo de Estudos: PHP Puro (Foco em Web Standard, CLI e APIs)

Bem-vindo ao guia de estudos focado em **PHP Moderno (PHP 8.x+)**. Ao contrário do senso comum, o PHP não é apenas uma linguagem de templates antigos; ele alimenta mais de 75% da web moderna, possui tipagem estrita, alta performance e um ecossistema robusto orientado a objetos.

## Objetivo
Você sairá deste curso capaz de entender a arquitetura HTTP da web, processar requisições, interagir com bancos de dados relacionais com segurança (evitando SQL Injection), gerenciar dependências com o Composer e construir APIs RESTful e aplicações web completas do zero, sem depender de frameworks pesados de início.

---

## Pré-requisitos e Ambiente de Trabalho

Diferente do Python, o PHP é focado na Web (arquitetura cliente-servidor). Para rodar os projetos e apostilas, você precisará de:
1.  **PHP 8.2 ou superior** instalado localmente.
2.  **Composer** (O gerenciador de pacotes do PHP).
3.  **Um Banco de Dados** (MySQL/MariaDB ou SQLite).
4.  *Recomendado:* Instalar o **XAMPP**, **Laragon** (Windows) ou usar containers **Docker** para gerenciar o servidor web (Apache/Nginx) e o banco de dados de forma simples.
5.  *Para rodar local de forma rápida:* Você pode usar o servidor embutido do PHP com o comando:
    ```bash
    php -S localhost:8000
    ```

---

## Estrutura do Curso

O curso é dividido em **5 Módulos Crescentes**, cada um contendo uma Apostila teórica/prática e uma lista de 30 exercícios (do Iniciante ao Avançado).

### 1. Módulo 1: Fundamentos do PHP
Aprenda os primeiros passos da linguagem.
*   Instalação, tags PHP (`<?php`) e execução CLI/Web.
*   Saídas no console/tela: `echo`, `print` e `print_r`.
*   Variáveis, Tipos de Dados Primitivos e Tipagem Estrita (`declare(strict_types=1)`).
*   Operadores Aritméticos, Relacionais e Lógicos.
*   Entrada de dados via terminal com `readline()`.

### 2. Módulo 2: Controle de Fluxo e Coleções (Arrays)
Aprenda a estruturar lógica complexa e agrupar dados.
*   Condicionais: `if`, `else`, `elseif`, `switch` e a moderna expressão `match`.
*   Laços de repetição: `for`, `while`, `do-while` e o iterador de arrays `foreach`.
*   Arrays no PHP (Indexados, Associativos e Multidimensionais) - Os superpoderes das listas no PHP.
*   Funções nativas de ordenação e filtragem de arrays.

### 3. Módulo 3: Funções, Tratamento de Erros e Modularização
Aprenda a escrever código reutilizável e tolerante a falhas.
*   Definição de funções (`function`), parâmetros nomeados e tipagem estrita de entrada/retorno.
*   Passagem de parâmetros por valor vs por referência (`&`).
*   Escopo de variáveis: `global`, `static` e a superglobal `$GLOBALS`.
*   Inclusão de arquivos: `include`, `require`, `include_once` e `require_once`.
*   Tratamento de Exceções (`try`, `catch`, `finally`, `throw`).

### 4. Módulo 4: Programação Orientada a Objetos (POO) no PHP
Aprenda o paradigma que estrutura sistemas profissionais.
*   Classes, objetos, atributos e métodos.
*   O construtor moderno (`__construct` com Constructor Property Promotion).
*   Modificadores de Acesso: `public`, `private` e `protected`.
*   Namespaces e padrões de carregamento de classes.
*   Herança, Interfaces e Polimorfismo.

### 5. Módulo 5: Persistência com PDO, Composer e PHP Moderno
Aprenda a conectar seu sistema com o mundo externo e bancos de dados.
*   Banco de dados e persistência utilizando PDO (Prepared Statements contra SQL Injection).
*   Introdução ao **Composer** e configuração do Autoload (`PSR-4`).
*   Manipulação de requisições HTTP e retorno de APIs RESTful puras em formato JSON.
*   Consumo de dados e envio de cabeçalhos (`header()`).

---

## Modelos de Projetos
Na pasta `Modelos_de_Projetos` você encontrará as especificações para 11 projetos que consolidarão seu aprendizado:
1.  **TaskMaster PHP:** Gerenciador de tarefas via terminal (CLI) usando JSON.
2.  **Encurtador de URLs:** Sistema web simples de encurtamento com SQLite.
3.  **DevBlog:** CMS completo com publicação de artigos, comentários e área administrativa.
4.  **Sistema de Agendamento:** Aplicação para reserva de horários com controle de concorrência.
5.  **ArenaRPG:** Jogo RPG baseado em texto no terminal aplicando POO.
6.  **API de Catálogo de Jogos:** API RESTful robusta com autenticação por API Key.
7.  **Portal de Autenticação Seguro:** Sistema de login com prevenção de XSS e CSRF.
8.  **Monitor de Servidores de Jogos:** Dashboard dinâmico que consulta status de servidores usando sockets TCP/UDP.
9.  **Carrinho de Compras:** E-commerce focado em sessões do PHP.
10. **Chat Web Real-Time:** Chat dinâmico com Long Polling e SQLite.
11. **Login Social Laravel:** Integração com Google/Facebook (OAuth2) utilizando o framework Laravel e Socialite.

Bom estudo! Lembre-se de praticar cada linha de código no seu terminal ou servidor local.
