# Módulo 2 — Blazor Fundamentos: Nível Iniciante

> **Para quem é esta apostila?**  
> Para quem quer criar interfaces web interativas com C# ao invés de JavaScript. Você aprenderá a criar componentes Blazor do zero.

---

## 1. O que é Blazor?

**Blazor** é uma framework da Microsoft que permite criar interfaces web interativas usando **C#** em vez de JavaScript. Você escreve componentes em arquivos `.razor` que misturam HTML com C#.

Existem três modos principais:
- **Blazor Server**: o C# roda no servidor, UI atualizada via SignalR
- **Blazor WebAssembly (WASM)**: o C# roda no navegador via WebAssembly
- **Blazor Hybrid**: dentro de apps .NET MAUI (desktop/mobile)

---

## 2. Criando seu primeiro projeto

```bash
# Blazor Server (mais fácil para começar)
dotnet new blazorserver -n MeuAppBlazor

# Blazor WebAssembly
dotnet new blazorwasm -n MeuAppBlazor

cd MeuAppBlazor
dotnet run
```

---

## 3. Estrutura de um componente .razor

Todo componente Blazor é um arquivo `.razor` com três partes:

```razor
@* MeuPrimeiroComponente.razor *@

@* PARTE 1: TEMPLATE HTML *@
<div class="meu-componente">
    <h2>@Titulo</h2>
    <p>Contador: @_contador</p>
    <button @onclick="Incrementar">Incrementar</button>
    <button @onclick="Resetar">Resetar</button>
</div>

@* PARTE 2: BLOCO DE CÓDIGO C# *@
@code {
    // Parâmetros recebidos de componentes pai (como props no React)
    [Parameter]
    public string Titulo { get; set; } = "Meu Componente";

    // Campo privado — estado interno do componente
    private int _contador = 0;

    // Método chamado quando botão é clicado
    private void Incrementar()
    {
        _contador++;
        // O Blazor detecta automaticamente a mudança e re-renderiza a UI
    }

    private void Resetar()
    {
        _contador = 0;
    }
}
```

### Usando o componente em outra página:

```razor
@* Index.razor (ou qualquer outra página) *@
<h1>Minha Aplicação</h1>

@* Usando o componente — o parâmetro Titulo é passado como atributo HTML *@
<MeuPrimeiroComponente Titulo="Contador de Cliques" />
<MeuPrimeiroComponente Titulo="Outro Contador" />
```

---

## 4. Data Binding com @bind

`@bind` cria uma ligação bidirecional entre um campo C# e um elemento HTML — quando o usuário digita, o campo é atualizado automaticamente:

```razor
@* FormularioCadastro.razor *@

<h3>Formulário de Cadastro</h3>

<div>
    <label>Nome:</label>
    @* @bind faz TWO-WAY binding: HTML → C# e C# → HTML *@
    <input type="text" @bind="_nome" placeholder="Digite seu nome" />
    <p>Você digitou: <strong>@_nome</strong></p>
</div>

<div>
    <label>Email:</label>
    <input type="email" @bind="_email" />
</div>

<div>
    <label>Idade:</label>
    @* @bind funciona com tipos numéricos também *@
    <input type="number" @bind="_idade" />
</div>

<div>
    <label>Aceito os termos:</label>
    <input type="checkbox" @bind="_aceitouTermos" />
</div>

<div>
    <label>Cidade:</label>
    <select @bind="_cidadeSelecionada">
        <option value="">-- Selecione --</option>
        <option value="SP">São Paulo</option>
        <option value="RJ">Rio de Janeiro</option>
        <option value="BH">Belo Horizonte</option>
    </select>
</div>

<button @onclick="Enviar" disabled="@(!_aceitouTermos)">Cadastrar</button>

@if (_cadastrado)
{
    <div class="alerta-sucesso">
        ✅ Cadastro realizado! Bem-vindo, @_nome!
    </div>
}

@code {
    private string _nome = string.Empty;
    private string _email = string.Empty;
    private int _idade = 0;
    private bool _aceitouTermos = false;
    private string _cidadeSelecionada = string.Empty;
    private bool _cadastrado = false;

    private void Enviar()
    {
        if (!string.IsNullOrWhiteSpace(_nome) && !string.IsNullOrWhiteSpace(_email))
        {
            _cadastrado = true;
            Console.WriteLine($"Cadastro: {_nome} - {_email} - {_cidadeSelecionada}");
        }
    }
}
```

---

## 5. Tratamento de Eventos

Blazor suporta todos os eventos HTML com a sintaxe `@nomeevento`:

```razor
@* EventosExemplo.razor *@

<h3>Exemplos de Eventos</h3>

@* @onclick — clique simples *@
<button @onclick="AoClicar">Clique aqui</button>

@* @onclick com argumento MouseEventArgs *@
<button @onclick="AoClicarComInfo">Clique com detalhes</button>

@* @onkeydown — tecla pressionada em input *@
<input @onkeydown="AoPresionarTecla" @bind-value="_textoInput" 
       @bind-value:event="oninput" placeholder="Digite algo..." />

@* @onmouseover / @onmouseout — hover *@
<div @onmouseover="AoPassarMouse" @onmouseout="AoSairMouse"
     style="padding:20px; background:@_corFundo; cursor:pointer">
    Passe o mouse aqui!
</div>

@* @onchange — mudança em select *@
<select @onchange="AoMudarSelecao">
    <option value="opcao1">Opção 1</option>
    <option value="opcao2">Opção 2</option>
</select>

<p>Último evento: @_ultimoEvento</p>

@code {
    private string _textoInput = string.Empty;
    private string _ultimoEvento = "nenhum";
    private string _corFundo = "#f0f0f0";

    private void AoClicar()
    {
        _ultimoEvento = "Botão clicado!";
    }

    // MouseEventArgs contém informações sobre o clique
    private void AoClicarComInfo(MouseEventArgs e)
    {
        _ultimoEvento = $"Clicado em X:{e.ClientX}, Y:{e.ClientY} " +
                        $"com Ctrl:{e.CtrlKey}";
    }

    // KeyboardEventArgs contém a tecla pressionada
    private void AoPresionarTecla(KeyboardEventArgs e)
    {
        _ultimoEvento = $"Tecla: {e.Key} (código: {e.Code})";

        // Detecta Enter para enviar formulário
        if (e.Key == "Enter")
        {
            _ultimoEvento += " → Enter pressionado!";
        }
    }

    private void AoPassarMouse(MouseEventArgs e)
    {
        _corFundo = "#4CAF50"; // Verde ao hover
        _ultimoEvento = "Mouse entrou!";
    }

    private void AoSairMouse(MouseEventArgs e)
    {
        _corFundo = "#f0f0f0"; // Cinza ao sair
        _ultimoEvento = "Mouse saiu!";
    }

    private void AoMudarSelecao(ChangeEventArgs e)
    {
        _ultimoEvento = $"Selecionado: {e.Value}";
    }
}
```

---

## 6. Parâmetros de Componentes ([Parameter])

Componentes recebem dados do componente pai através de parâmetros:

```razor
@* CartaoProduto.razor — componente filho *@

<div class="cartao-produto">
    <img src="@ImagemUrl" alt="@Nome" style="width:100%" />
    <h3>@Nome</h3>
    <p>@Descricao</p>
    <span class="preco">R$ @Preco.ToString("N2")</span>

    @if (EmEstoque)
    {
        <span class="badge-verde">Em estoque</span>
        <button @onclick="AdicionarAoCarrinho">Adicionar ao Carrinho</button>
    }
    else
    {
        <span class="badge-vermelho">Esgotado</span>
    }
</div>

@code {
    // [Parameter] — valores obrigatórios passados pelo componente pai
    [Parameter, EditorRequired]  // EditorRequired: avisa no editor se não for passado
    public string Nome { get; set; } = string.Empty;

    [Parameter, EditorRequired]
    public decimal Preco { get; set; }

    // Parâmetros opcionais com valor padrão
    [Parameter]
    public string? Descricao { get; set; }

    [Parameter]
    public string ImagemUrl { get; set; } = "/images/produto-padrao.jpg";

    [Parameter]
    public bool EmEstoque { get; set; } = true;

    // EventCallback — método que o PAI passa para o filho executar
    [Parameter]
    public EventCallback<string> AoAdicionarAoCarrinho { get; set; }

    private async Task AdicionarAoCarrinho()
    {
        // Chama o método do componente PAI
        await AoAdicionarAoCarrinho.InvokeAsync(Nome);
    }
}
```

```razor
@* ListaProdutos.razor — componente pai usando CartaoProduto *@

<h2>Produtos em Destaque</h2>

<div style="display: flex; gap: 20px;">
    @foreach (var produto in _produtos)
    {
        @* Passa os parâmetros como atributos HTML *@
        <CartaoProduto
            Nome="@produto.Nome"
            Preco="@produto.Preco"
            Descricao="@produto.Descricao"
            EmEstoque="@produto.EmEstoque"
            AoAdicionarAoCarrinho="AdicionarAoCarrinho" />
    }
</div>

@if (_mensagem != string.Empty)
{
    <div class="notificacao">@_mensagem</div>
}

@code {
    private string _mensagem = string.Empty;

    private List<ProdutoViewModel> _produtos = new()
    {
        new("Camiseta Dev", 79.90m, "100% algodão, cor preta", true),
        new("Caneca .NET", 45.00m, "Caneca de 350ml", false),
        new("Mousepad XL", 129.00m, "60x30cm antiderrapante", true),
    };

    private void AdicionarAoCarrinho(string nomeProduto)
    {
        _mensagem = $"✅ '{nomeProduto}' adicionado ao carrinho!";
    }

    record ProdutoViewModel(string Nome, decimal Preco, string Descricao, bool EmEstoque);
}
```

---

## 7. Navegação com NavigationManager

Navegue entre páginas programaticamente:

```razor
@* PaginaLogin.razor *@
@page "/login"
@inject NavigationManager Nav

<h2>Login</h2>

<input type="text" @bind="_usuario" placeholder="Usuário" />
<input type="password" @bind="_senha" placeholder="Senha" />
<button @onclick="Entrar">Entrar</button>

@if (_erro != string.Empty)
{
    <p style="color:red">@_erro</p>
}

@code {
    private string _usuario = string.Empty;
    private string _senha = string.Empty;
    private string _erro = string.Empty;

    private void Entrar()
    {
        if (_usuario == "admin" && _senha == "123")
        {
            // Navega para /dashboard após login bem-sucedido
            Nav.NavigateTo("/dashboard");
        }
        else if (_usuario == "admin")
        {
            // Navega para a URL atual (refresh)
            Nav.NavigateTo(Nav.Uri, forceLoad: true);
        }
        else
        {
            _erro = "Usuário ou senha incorretos";
        }
    }
}
```

```razor
@* Dashboard.razor *@
@page "/dashboard"
@page "/dashboard/{Secao}"   @* Aceita dois padrões de URL *@
@inject NavigationManager Nav

<h2>Dashboard — Seção: @(Secao ?? "Principal")</h2>

@* Obtendo a URL atual e parâmetros de query *@
<p>URL atual: @Nav.Uri</p>

<button @onclick='() => Nav.NavigateTo("/dashboard/relatorios")'>
    Ir para Relatórios
</button>

<button @onclick='() => Nav.NavigateTo("/login")'>
    Sair
</button>

@code {
    [Parameter]
    public string? Secao { get; set; }
}
```

---

## 8. Renderização Condicional e Listas

```razor
@* ExemplosRenderizacao.razor *@
@page "/renderizacao"

<h2>Exemplos de Renderização</h2>

@* Condicional simples *@
@if (_carregando)
{
    <p>⏳ Carregando...</p>
}
else if (_itens.Count == 0)
{
    <p>Nenhum item encontrado.</p>
}
else
{
    @* Renderiza lista *@
    <ul>
        @foreach (var item in _itens)
        {
            <li key="@item.Id">
                <strong>@item.Nome</strong> — @item.Categoria
            </li>
        }
    </ul>
}

@* Switch com @switch *@
@switch (_status)
{
    case "ativo":
        <span style="color:green">● Ativo</span>
        break;
    case "inativo":
        <span style="color:red">● Inativo</span>
        break;
    default:
        <span style="color:gray">● Desconhecido</span>
        break;
}

<button @onclick="Carregar">Carregar Itens</button>

@code {
    private bool _carregando = false;
    private string _status = "ativo";
    private List<(int Id, string Nome, string Categoria)> _itens = new();

    private async Task Carregar()
    {
        _carregando = true;
        await Task.Delay(1000); // Simula carregamento assíncrono
        _itens = new()
        {
            (1, "Produto A", "Eletrônicos"),
            (2, "Produto B", "Roupas"),
            (3, "Produto C", "Livros"),
        };
        _carregando = false;
    }
}
```

---

## Resumo

| Conceito          | Sintaxe Blazor                        | Equivalente HTML/JS           |
|-------------------|----------------------------------------|-------------------------------|
| Exibir valor      | `@_variavel`                          | `{{ variable }}`              |
| Two-way binding   | `@bind="_campo"`                      | `v-model` / `[(ngModel)]`     |
| Evento de clique  | `@onclick="Metodo"`                   | `onclick="metodo()"`          |
| Parâmetro filho   | `[Parameter] public T Prop`           | props/inputs                  |
| Condicional       | `@if (...) { } else { }`             | `*ngIf` / `v-if`              |
| Lista             | `@foreach (var x in lista) { }`      | `*ngFor` / `v-for`            |
| Navegar           | `Nav.NavigateTo("/rota")`             | `router.push('/rota')`        |

**Próximo passo:** `apostila_intermediario.md` — ciclo de vida, comunicação entre componentes e formulários com validação.
