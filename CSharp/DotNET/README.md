# Modelo de Estudos: .NET Web & Mobile (.NET Core, Blazor & MAUI)

Bem-vindo ao guia de estudos focado no ecossistema de desenvolvimento de software profissional da Microsoft: o **.NET**! Nesta trilha, você sairá de aplicações de console para desenvolver sistemas que rodam na Web e em dispositivos móveis/desktop multiplataforma de forma nativa.

## Objetivo
Você sairá desta trilha capaz de desenhar e programar APIs RESTful robustas usando ASP.NET Core, criar painéis administrativos interativos para a web com Blazor, e construir aplicações móveis nativas para iOS/Android e desktop (Windows/macOS) usando .NET MAUI, conectando-as a bancos de dados através do Entity Framework Core (EF Core).

---

## Pré-requisitos e Ambiente de Trabalho

Além do .NET 8.0 SDK (já instalado na trilha anterior), você precisará de:
1. **Ferramenta de Banco de Dados**: Usaremos o **SQLite** como banco relacional local por ser extremamente leve. Instale uma extensão como o *SQLite Viewer* no VS Code ou o software *DB Browser for SQLite*.
2. **Dependências do .NET MAUI (para Mobile)**:
   - No Windows, você precisará habilitar o suporte para desenvolvimento móvel no Visual Studio Installer ou rodar o comando:
     ```bash
     dotnet workload install maui
     ```
3. **Execução rápida via terminal**:
   - Criar API Web ASP.NET:
     ```bash
     dotnet new webapi -o MinhaApi
     ```
   - Criar Web App Blazor:
     ```bash
     dotnet new blazor -o MeuAppBlazor
     ```
   - Criar App .NET MAUI:
     ```bash
     dotnet new maui -o MeuAppMaui
     ```

---

## Estrutura do Curso

A trilha de .NET Web & Mobile é estruturada em **5 Módulos Crescentes**:

### 1. Módulo 1: ASP.NET Core e Minimal APIs
Crie endpoints HTTP rápidos e escaláveis sem a necessidade de controllers pesadas.
* Conceito de arquitetura Cliente-Servidor e protocolo HTTP.
* Endpoints REST (GET, POST, PUT, DELETE).
* Injeção de Dependências (Dependency Injection) nativa do .NET.
* Validação de dados de entrada e transferência de dados com DTOs.

### 2. Módulo 2: Aplicações Web com Blazor
Crie aplicações web SPA (Single Page Applications) utilizando C# e HTML em vez de Javascript.
* Componentes Razor e ciclo de vida de componentes (`OnInitialized`, `OnParametersSet`).
* Data Binding síncrono e assíncrono e manipulação de eventos.
* Diferença entre renderização Blazor Server e Blazor WebAssembly (Wasm).
* Roteamento de páginas e navegação.

### 3. Módulo 3: Aplicativos Multiplataforma com .NET MAUI
Desenvolva um único projeto que compila nativamente para Android, iOS, Windows e macOS.
* Arquitetura de aplicações multiplataforma.
* Layouts em XAML (StackLayout, Grid, FlexLayout) e componentes visuais (Entry, Button, Label).
* Consumo de APIs REST (HttpClient) no aplicativo móvel.
* Acesso a sensores do dispositivo (Geolocalização, Câmera e Conectividade).

### 4. Módulo 4: Persistência com Entity Framework Core (EF Core)
Aprenda a conectar e persistir dados da sua aplicação em bancos de dados relacionais com facilidade.
* Configuração do `DbContext` e mapeamento de entidades.
* Criação e aplicação de migrações (`dotnet ef migrations`).
* Consultas relacionais eficientes (1:N, N:N) usando LINQ.
* Prevenção a SQL Injection através de prepared statements automáticos.

### 5. Módulo 5: Arquitetura, JWT e Boas Práticas
Estruture sua aplicação de forma profissional e adicione camadas de segurança.
* Arquitetura em camadas (Separando API de regras de negócio e acesso a dados).
* Autenticação e Autorização baseada em tokens JWT (JSON Web Tokens).
* Tratamento global de exceções e logs de auditoria.
* Preparação de builds e publicação de aplicativos.

---

## Modelos de Projetos Finais
Na pasta `Modelos_de_Projetos`, você encontrará as propostas para:
1. **Catálogo de Jogos Blazor**: Consumo de API REST, tabelas com paginação e área administrativa completa.
2. **App Financeiro Multiplataforma MAUI**: Aplicativo para controle de finanças pessoais com gráficos locais e banco de dados SQLite.

Bons estudos!
