# Módulo 2: Aplicações Web com Blazor - Exercícios

Todos os exercícios devem ser desenvolvidos utilizando componentes Razor e executados dentro de um projeto Blazor (.NET Blazor Web App ou Blazor WebAssembly).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar a criação de componentes Razor, roteamento `@page`, interpolação e data binding simples.

1. **Minha Primeira Página**: Crie um componente Blazor acessível na rota `/minha-pagina`. Exiba um título `<h1>` e um parágrafo contendo o seu nome.
2. **Contador Customizado**: Crie uma página na rota `/contador` com um botão que incrementa um contador na tela em 1 a cada clique, e outro botão que decrementa em 1.
3. **Formulário de Saudação**: Crie um input de texto associado a uma variável `nome` com `@bind`. Abaixo do input, exiba a mensagem: `"Seja bem-vindo, [nome]!"` em tempo real.
4. **Visibilidade Condicional**: Crie um botão chamado `"Mostrar/Esconder"`. Use a diretiva Razor `@if` para mostrar ou ocultar uma mensagem de alerta de boas-vindas na tela ao clicar no botão.
5. **Lista Dinâmica de Cores**: Crie um array contendo o nome de 5 cores. Use a diretiva `@foreach` para listar essas cores no HTML como uma lista não ordenada (`<ul>`).
6. **Mapeamento de Botões**: Crie 3 botões contendo nomes de frutas. Ao clicar em qualquer um deles, exiba no final da tela qual fruta foi clicada (passando parâmetros de string para a função).
7. **Calculadora Blazor**: Crie dois inputs numéricos (`@bind`) e botões para as quatro operações básicas. Ao clicar, exiba o resultado do cálculo.
8. **Componente de Status de Conexão**: Crie um indicador visual (um círculo verde ou vermelho). Associe a visibilidade de uma classe CSS ou estilo à propriedade booleana `EstaOnline`.
9. **Roteamento com Parâmetro**: Crie uma página Blazor na rota `/perfil/{nomeUsuario}`. Leia o parâmetro `{nomeUsuario}` e exiba-o em um cabeçalho.
10. **Reset de Campos**: Crie um formulário com inputs de Nome, E-mail e Telefone. Adicione um botão "Limpar" que define todas as variáveis correspondentes de volta para vazio.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar com comunicação entre componentes (parâmetros do tipo `[Parameter]`), passagem de eventos com `EventCallback` e ciclo de vida.

11. **Componente Filho de Alerta**: Crie um componente filho chamado `Alerta.razor` que possua um parâmetro do tipo string `Mensagem` e um parâmetro do tipo string `TipoAlert` (ex: "success", "danger"). Utilize-o em sua página principal.
12. **Carregamento Assíncrono Fictício**: Crie uma página. No método de ciclo de vida `OnInitializedAsync()`, simule uma chamada de banco de dados usando `Task.Delay(1500)`. Exiba `"Carregando..."` na tela e, após o atraso, exiba uma tabela com dados fictícios.
13. **Comunicação Filho-Pai (EventCallback)**: Crie um componente filho `BotaoAcao.razor` que possua um evento `EventCallback` chamado `AoClicar`. Faça o componente pai capturar o clique do filho e disparar uma ação.
14. **Tabela de Alunos Interativa**: Crie uma classe `Aluno(string Nome, double Nota)`. Defina uma lista de alunos na página Blazor. Exiba-os em uma tabela HTML. Adicione um botão ao lado de cada aluno para removê-lo da lista em tempo real.
15. **Filtro Dinâmico de Tabela**: Na tabela do exercício anterior, insira um input de busca. Use LINQ no loop `@foreach` para filtrar a exibição da tabela de alunos conforme o usuário digita no input.
16. **Validando Form de Contato**: Crie uma classe de modelo `Contato` com propriedades e use o componente padrão do Blazor `<EditForm>` junto com `<DataAnnotationsValidator>` para exibir avisos se o usuário enviar campos vazios.
17. **Consumo de API REST Síncrono no Wasm**: Injete o serviço `HttpClient` em uma página Blazor. No método `OnInitializedAsync`, consuma um JSON público da API ViaCEP (`https://viacep.com.br/ws/01001000/json/`) e exiba o endereço na tela.
18. **Componente de Cronômetro**: Crie um cronômetro na tela. Use a classe `System.Timers.Timer` para incrementar um contador a cada 1 segundo e dispare `StateHasChanged()` para atualizar o HTML da página.
19. **Galeria de Imagens Simples**: Crie uma lista com URLs de 4 imagens. Crie um carrossel ou área de exibição simples onde o usuário clica em "Próximo" ou "Anterior" para navegar pelas imagens da galeria.
20. **Dropdown Relacionado**: Crie dois elementos `<select>`. O primeiro seleciona um Estado (SP, RJ). O segundo select é preenchido dinamicamente com cidades daquele estado com base na seleção do primeiro select.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver componentes de UI robustos que simulem componentes profissionais (tabelas paginadas, modais com controles de estado, arrastar e soltar leves e comunicação profunda de componentes).

21. **Tabela Dinâmica Paginada Genérica**: Crie um componente de tabela Blazor reutilizável chamado `TabelaPaginada.razor` que receba uma lista genérica de dados, exiba 5 itens por página e forneça botões funcionais para avançar e voltar de página.
22. **Sistema Kanban de Cards**: Crie um painel estilo Kanban simplificado com duas colunas ("A Fazer" e "Concluído"). Ao clicar em um card na coluna 1, ele deve migrar instantaneamente para a coluna 2 em memória e atualizar a tela.
23. **Modal de Confirmação Reutilizável**: Crie um modal de diálogo customizado no Blazor (`ModalConfirmacao.razor`) que use propriedades CSS de sobreposição. Ele deve expor métodos de abrir e fechar, e disparar uma ação de aprovação (`EventCallback<bool>`) de volta para o componente pai.
24. **Grafico de Barras Puras HTML/CSS**: Crie um componente que receba uma lista de valores numéricos correspondendo a vendas de meses. Desenvolva um gráfico de barras vertical construído puramente com tags HTML e estilos inline ajustando a propriedade `height: [valor]%` do CSS.
25. **Auto-Complete Input**: Desenvolva um componente de input customizado que simule busca inteligente. Ao digitar, o componente busca em uma lista estática de palavras e exiba uma lista suspensa de sugestões no HTML abaixo do input. Clicar em uma sugestão preenche o input.
26. **Área de Chat Simulada**: Crie uma interface de chat. O usuário digita uma mensagem. Ao enviar, adicione a mensagem na tela. Use um método assíncrono em segundo plano para fazer o bot "responder" automaticamente com uma frase aleatória após 1 segundo.
27. **Controle de Formulário Multi-Etapa (Wizard)**: Desenvolva um formulário composto por 3 etapas (Passo 1: Dados Pessoais, Passo 2: Endereço, Passo 3: Revisão). Crie botões "Avançar" e "Voltar" que alteram a exibição das seções sem atualizar a página web.
28. **State Container para Carrinho**: Pesquise sobre compartilhamento de estado em Blazor (State Containers). Crie uma classe registrada como Singleton `CarrinhoServico` que armazena a lista de itens. Use-a para sincronizar o contador de itens no menu superior com as adições de itens feitas na página de catálogo de produtos.
29. **Painel de Configurações Persistidas**: Crie um painel de preferências do usuário (Tema Claro/Escuro, Tamanho da Fonte). Use JSInterop para persistir essas configurações no `localStorage` do navegador do cliente e carregá-las ao iniciar o componente.
30. **Grade de Layout Customizável (Dashboard)**: Crie uma tela Dashboard. O usuário pode clicar em botões para adicionar ou remover widgets dinamicamente. Os widgets devem ser renderizados usando a diretiva Razor `@RenderFragment` para que o painel receba componentes arbitrários de forma dinâmica.
