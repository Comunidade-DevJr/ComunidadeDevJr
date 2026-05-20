# Projeto 1: Catálogo de Jogos Blazor

O objetivo deste projeto é construir uma aplicação Web Single Page Application (SPA) responsiva utilizando **Blazor** que consome uma API externa ou local de jogos, permitindo realizar pesquisas, visualizações detalhadas e um painel de gerenciamento (CRUD).

## Requisitos Core

### 1. Telas Principais do App
Sua aplicação Blazor deve possuir as seguintes páginas organizadas com rotas Razor:
- **Página de Catálogo (Home - `/`)**: Exibe uma grade contendo cartões (Cards) de jogos com imagens, títulos, gêneros e notas. Deve conter um campo de busca para filtrar jogos em tempo real por título.
- **Página de Detalhes do Jogo (`/jogo/{id:int}`)**: Exibe todas as informações de um jogo específico (sinopse completa, desenvolvedora, data de lançamento e requisitos).
- **Painel Administrativo (`/admin/gerenciar`)**: Uma tabela simples listando todos os jogos. Inclui um botão para abrir um modal ou página de formulário para cadastrar novos jogos ou deletar itens existentes.

### 2. Integração de Serviços e Chamadas HTTP
- Crie um serviço `JogoServico` registrado na Injeção de Dependências.
- O serviço deve utilizar o `HttpClient` para obter dados. Se preferir, configure um backend rápido usando Minimal API com SQLite (trabalhado no Módulo 1 e 4), ou utilize dados mockados na memória caso queira focar 100% no Front-End do Blazor.

### 3. Recursos de Interface (Aesthetica & UI)
- Utilize Bootstrap ou CSS customizado para garantir que o painel e os cards sejam responsivos e tenham um visual limpo e agradável.
- Adicione loaders visuais (`Activity Indicators` ou esqueletos de tela) durante o tempo em que a chamada assíncrona de carregamento estiver buscando as informações do servidor.

---

## Dicas de Implementação
- **Componentes Reutilizáveis**: Crie um componente filho chamado `JogoCard.razor` para renderizar o card de cada jogo individual, passando o objeto de dados como parâmetro (`[Parameter]`).
- **Validação de Formulários**: No painel de cadastro de novos jogos, utilize o componente `<EditForm>` do Blazor com validações baseadas em Data Annotations (`[Required]`, `[Range]`) para exibir mensagens de erro amigáveis caso o usuário preencha dados inválidos.
