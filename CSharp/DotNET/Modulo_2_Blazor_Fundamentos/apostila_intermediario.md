# Módulo 2 — Blazor Fundamentos: Nível Intermediário

> **Pré-requisito:** Você já criou componentes Blazor, conhece `@bind`, eventos e parâmetros.  
> Aqui você aprenderá padrões reais de uso: ciclo de vida, comunicação avançada e formulários.

---

## 1. Ciclo de Vida dos Componentes

Todo componente Blazor passa por um ciclo de vida previsível. Entender isso é crucial para carregar dados, reagir a mudanças e evitar bugs:

```razor
@* CicloDeVida.razor *@
@inject ILogger<CicloDeVida> Logger
@inject IProdutoService ProdutoService

<h3>Demonstração do Ciclo de Vida</h3>

@if (_produto is null)
{
    <p>Carregando produto @ProdutoId...</p>
}
else
{
    <h4>@_produto.Nome</h4>
    <p>Preço: R$ @_produto.Preco.ToString("N2")</p>
}

@code {
    [Parameter]
    public int ProdutoId { get; set; }

    private Produto? _produto;

    // 1. SetParametersAsync — chamado ANTES de qualquer outro método
    // Recebe os parâmetros do componente pai. Raramente precisa ser sobrescrito.
    public override async Task SetParametersAsync(ParameterView parameters)
    {
        await base.SetParametersAsync(parameters); // SEMPRE chame o base!
        Logger.LogInformation("SetParametersAsync: ProdutoId={Id}", ProdutoId);
    }

    // 2. OnInitialized / OnInitializedAsync — chamado UMA VEZ quando o componente é criado
    // Ideal para: carregar dados que NÃO dependem de parâmetros variáveis
    protected override async Task OnInitializedAsync()
    {
        Logger.LogInformation("OnInitializedAsync: componente inicializado");
        // Carrega dados iniciais
        await CarregarProduto();
    }

    // 3. OnParametersSet / OnParametersSetAsync — chamado TODA VEZ que os parâmetros mudam
    // Ideal para: recarregar dados quando o parâmetro muda (ex: navegação para /produtos/2)
    protected override async Task OnParametersSetAsync()
    {
        Logger.LogInformation("OnParametersSetAsync: ProdutoId mudou para {Id}", ProdutoId);
        // Recarrega quando o ID muda
        await CarregarProduto();
    }

    // 4. OnAfterRender / OnAfterRenderAsync — chamado APÓS cada renderização
    // Ideal para: interações com DOM, inicializar bibliotecas JS
    // firstRender = true apenas na primeira vez
    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            Logger.LogInformation("OnAfterRenderAsync: primeira renderização concluída");
            // Aqui é seguro chamar JavaScript (DOM já existe)
            // await JS.InvokeVoidAsync("initializeTooltips");
        }
    }

    // 5. Dispose — chamado quando o componente é removido da tela
    // Ideal para: limpar recursos, cancelar timers, cancelar subscriptions
    // Implementar IAsyncDisposable para limpeza assíncrona
    public void Dispose()
    {
        Logger.LogInformation("Dispose: componente destruído");
        // _cancellationTokenSource?.Cancel();
        // _subscription?.Dispose();
    }

    private async Task CarregarProduto()
    {
        _produto = null; // Mostra loading enquanto recarrega
        StateHasChanged(); // Força re-render para mostrar "Carregando..."
        _produto = await ProdutoService.BuscarPorIdAsync(ProdutoId);
        // StateHasChanged() é chamado automaticamente ao fim de métodos de ciclo de vida
    }
}
```

---

## 2. Comunicação Pai → Filho com Parâmetros

```razor
@* FiltroProdutos.razor — componente filho que recebe configuração do pai *@

<div class="filtros">
    <h4>Filtros</h4>

    <label>Categoria:</label>
    <select @onchange="AoMudarCategoria">
        <option value="">Todas</option>
        @foreach (var cat in Categorias)
        {
            <option value="@cat">@cat</option>
        }
    </select>

    <label>Preço máximo: R$ @_precoMaximo.ToString("N0")</label>
    <input type="range" min="0" max="1000" step="10"
           @bind="_precoMaximo" @bind:event="oninput"
           @oninput="AoMudarPreco" />

    <button @onclick="LimparFiltros">Limpar</button>
</div>

@code {
    // Dados recebidos do pai
    [Parameter, EditorRequired]
    public IReadOnlyList<string> Categorias { get; set; } = Array.Empty<string>();

    // Callbacks para notificar o pai sobre mudanças
    [Parameter]
    public EventCallback<string> AoFiltrarPorCategoria { get; set; }

    [Parameter]
    public EventCallback<decimal> AoFiltrarPorPreco { get; set; }

    [Parameter]
    public EventCallback AoLimpar { get; set; }

    private decimal _precoMaximo = 1000;

    private async Task AoMudarCategoria(ChangeEventArgs e)
    {
        // Notifica o PAI com a categoria selecionada
        await AoFiltrarPorCategoria.InvokeAsync(e.Value?.ToString() ?? string.Empty);
    }

    private async Task AoMudarPreco(ChangeEventArgs e)
    {
        if (decimal.TryParse(e.Value?.ToString(), out var preco))
        {
            _precoMaximo = preco;
            await AoFiltrarPorPreco.InvokeAsync(_precoMaximo);
        }
    }

    private async Task LimparFiltros()
    {
        _precoMaximo = 1000;
        await AoLimpar.InvokeAsync();
    }
}
```

```razor
@* PaginaProdutos.razor — componente pai coordenando os filhos *@
@page "/produtos"
@inject IProdutoService ProdutoService

<h2>Catálogo de Produtos (@_produtosFiltrados.Count itens)</h2>

@* Filho recebe dados; pai reage aos callbacks *@
<FiltroProdutos
    Categorias="@_categorias"
    AoFiltrarPorCategoria="FiltrarPorCategoria"
    AoFiltrarPorPreco="FiltrarPorPreco"
    AoLimpar="LimparFiltros" />

<div class="grade-produtos">
    @foreach (var produto in _produtosFiltrados)
    {
        <CartaoProduto Nome="@produto.Nome" Preco="@produto.Preco" />
    }
</div>

@code {
    private List<Produto> _todosProdutos = new();
    private List<Produto> _produtosFiltrados = new();
    private List<string> _categorias = new();
    private string _categoriaFiltro = string.Empty;
    private decimal _precoMaxFiltro = 1000m;

    protected override async Task OnInitializedAsync()
    {
        _todosProdutos = await ProdutoService.ListarTodosAsync();
        _categorias = _todosProdutos.Select(p => p.Categoria).Distinct().ToList();
        AplicarFiltros();
    }

    // Estes métodos são passados como EventCallback para o filho
    private void FiltrarPorCategoria(string categoria)
    {
        _categoriaFiltro = categoria;
        AplicarFiltros();
    }

    private void FiltrarPorPreco(decimal precoMaximo)
    {
        _precoMaxFiltro = precoMaximo;
        AplicarFiltros();
    }

    private void LimparFiltros()
    {
        _categoriaFiltro = string.Empty;
        _precoMaxFiltro = 1000m;
        AplicarFiltros();
    }

    private void AplicarFiltros()
    {
        _produtosFiltrados = _todosProdutos
            .Where(p => string.IsNullOrEmpty(_categoriaFiltro) || p.Categoria == _categoriaFiltro)
            .Where(p => p.Preco <= _precoMaxFiltro)
            .ToList();
    }
}
```

---

## 3. Cascading Parameters — Dados para toda a árvore

Cascading Parameters permite passar dados para componentes em qualquer nível da hierarquia sem passar por cada nível:

```razor
@* TemaPadrao.razor — define tema para toda a sub-árvore *@

@* CascadingValue disponibiliza o valor para TODOS os filhos, netos, etc. *@
<CascadingValue Value="@_temaAtual" Name="Tema">
    <CascadingValue Value="@_usuarioLogado" Name="UsuarioAtual">
        @ChildContent
    </CascadingValue>
</CascadingValue>

@code {
    [Parameter]
    public RenderFragment? ChildContent { get; set; }

    private TemaApp _temaAtual = new() { Cor = "#4CAF50", FonteTamanho = 16 };
    private UsuarioInfo _usuarioLogado = new() { Nome = "João", Papel = "admin" };
}
```

```razor
@* BotaoTema.razor — componente neto que usa o tema sem recebê-lo como parâmetro *@

@* [CascadingParameter] captura o valor de qualquer ancestral *@
<button style="background-color: @Tema?.Cor; font-size: @(Tema?.FonteTamanho)px">
    Olá, @UsuarioAtual?.Nome!
</button>

@code {
    [CascadingParameter(Name = "Tema")]
    public TemaApp? Tema { get; set; }

    [CascadingParameter(Name = "UsuarioAtual")]
    public UsuarioInfo? UsuarioAtual { get; set; }
}
```

---

## 4. EditForm com Validação

O `EditForm` é o componente oficial do Blazor para formulários com validação integrada:

```razor
@* FormularioCadastroProduto.razor *@
@using System.ComponentModel.DataAnnotations

<h3>Cadastro de Produto</h3>

@* EditForm usa o modelo para validação *@
<EditForm Model="@_modelo" OnValidSubmit="Salvar" OnInvalidSubmit="AoInvalidar">
    @* DataAnnotationsValidator habilita validação via atributos *@
    <DataAnnotationsValidator />

    @* ValidationSummary mostra TODOS os erros de uma vez *@
    <ValidationSummary class="alerta-erro" />

    <div class="campo">
        <label>Nome do Produto:</label>
        <InputText @bind-Value="_modelo.Nome" class="input" />
        @* ValidationMessage mostra erro de um campo específico *@
        <ValidationMessage For="() => _modelo.Nome" class="erro-campo" />
    </div>

    <div class="campo">
        <label>Preço:</label>
        <InputNumber @bind-Value="_modelo.Preco" class="input" />
        <ValidationMessage For="() => _modelo.Preco" />
    </div>

    <div class="campo">
        <label>Categoria:</label>
        <InputSelect @bind-Value="_modelo.Categoria" class="input">
            <option value="">-- Selecione --</option>
            <option value="Eletronicos">Eletrônicos</option>
            <option value="Roupas">Roupas</option>
            <option value="Livros">Livros</option>
        </InputSelect>
        <ValidationMessage For="() => _modelo.Categoria" />
    </div>

    <div class="campo">
        <label>Data de Validade:</label>
        <InputDate @bind-Value="_modelo.DataValidade" class="input" />
        <ValidationMessage For="() => _modelo.DataValidade" />
    </div>

    <div class="campo">
        <label>Ativo:</label>
        <InputCheckbox @bind-Value="_modelo.Ativo" />
    </div>

    <button type="submit" disabled="@_salvando">
        @(_salvando ? "Salvando..." : "Salvar Produto")
    </button>
</EditForm>

@if (_salvoComSucesso)
{
    <div class="alerta-sucesso">Produto salvo com sucesso!</div>
}

@code {
    // Modelo com anotações de validação
    private ProdutoFormModel _modelo = new();
    private bool _salvando = false;
    private bool _salvoComSucesso = false;

    // Chamado apenas quando o formulário é válido
    private async Task Salvar()
    {
        _salvando = true;
        _salvoComSucesso = false;

        await Task.Delay(1000); // Simula chamada à API
        Console.WriteLine($"Salvando: {_modelo.Nome} - R$ {_modelo.Preco}");

        _salvando = false;
        _salvoComSucesso = true;
        _modelo = new(); // Limpa o formulário
    }

    private void AoInvalidar()
    {
        Console.WriteLine("Formulário inválido — verifique os erros acima");
    }

    // Modelo do formulário com validações
    public class ProdutoFormModel
    {
        [Required(ErrorMessage = "Nome é obrigatório")]
        [StringLength(100, MinimumLength = 3, ErrorMessage = "Entre 3 e 100 caracteres")]
        public string Nome { get; set; } = string.Empty;

        [Required(ErrorMessage = "Preço é obrigatório")]
        [Range(0.01, 99999.99, ErrorMessage = "Preço deve ser positivo")]
        public decimal Preco { get; set; }

        [Required(ErrorMessage = "Selecione uma categoria")]
        public string Categoria { get; set; } = string.Empty;

        [Required(ErrorMessage = "Data de validade é obrigatória")]
        [DataType(DataType.Date)]
        public DateTime DataValidade { get; set; } = DateTime.Today.AddYears(1);

        public bool Ativo { get; set; } = true;
    }
}
```

---

## 5. Injeção de Serviço em Componentes

```razor
@* PaginaPedidos.razor *@
@page "/pedidos"
@inject IPedidoService PedidoService    @* Equivalente a [Inject] no @code *@
@inject ILogger<PaginaPedidos> Logger
@inject NavigationManager Nav

<h2>Meus Pedidos</h2>

@if (_erro is not null)
{
    <div class="alerta-erro">Erro: @_erro <button @onclick="Recarregar">Tentar novamente</button></div>
}
else if (_carregando)
{
    <p>Carregando pedidos...</p>
}
else
{
    <table>
        <thead><tr><th>ID</th><th>Data</th><th>Total</th><th>Status</th></tr></thead>
        <tbody>
            @foreach (var pedido in _pedidos)
            {
                <tr @onclick="() => AbrirPedido(pedido.Id)" style="cursor:pointer">
                    <td>@pedido.Id</td>
                    <td>@pedido.Data.ToString("dd/MM/yyyy")</td>
                    <td>R$ @pedido.Total.ToString("N2")</td>
                    <td>@pedido.Status</td>
                </tr>
            }
        </tbody>
    </table>
}

@code {
    private List<Pedido> _pedidos = new();
    private bool _carregando = true;
    private string? _erro;

    protected override async Task OnInitializedAsync()
    {
        await Recarregar();
    }

    private async Task Recarregar()
    {
        _carregando = true;
        _erro = null;

        try
        {
            _pedidos = await PedidoService.ListarPedidosAsync();
            Logger.LogInformation("Carregados {Count} pedidos", _pedidos.Count);
        }
        catch (HttpRequestException ex)
        {
            _erro = "Falha ao conectar com o servidor";
            Logger.LogError(ex, "Erro ao carregar pedidos");
        }
        catch (Exception ex)
        {
            _erro = "Erro inesperado ao carregar pedidos";
            Logger.LogError(ex, "Erro inesperado");
        }
        finally
        {
            _carregando = false;
        }
    }

    private void AbrirPedido(int id)
    {
        Nav.NavigateTo($"/pedidos/{id}");
    }
}
```

---

## 6. StateHasChanged — Controle manual de re-render

```razor
@* ProgressoDownload.razor *@
@implements IDisposable

<h3>Download em Progresso</h3>
<progress value="@_progresso" max="100"></progress>
<p>@_progresso% concluído</p>

@if (!_iniciado)
{
    <button @onclick="Iniciar">Iniciar Download</button>
}

@code {
    private int _progresso = 0;
    private bool _iniciado = false;
    private Timer? _timer;

    private void Iniciar()
    {
        _iniciado = true;

        // Timer roda em thread de background — precisa notificar o Blazor
        _timer = new Timer(async _ =>
        {
            _progresso = Math.Min(_progresso + 5, 100);

            // InvokeAsync garante execução na thread do Blazor
            await InvokeAsync(StateHasChanged);

            if (_progresso >= 100)
                _timer?.Change(Timeout.Infinite, Timeout.Infinite);

        }, null, TimeSpan.Zero, TimeSpan.FromMilliseconds(200));
    }

    public void Dispose()
    {
        _timer?.Dispose(); // Limpa o timer ao destruir o componente
    }
}
```

---

## Resumo

| Conceito                  | Quando usar                                               |
|---------------------------|-----------------------------------------------------------|
| `OnInitializedAsync`      | Carregar dados ao montar o componente (uma vez)           |
| `OnParametersSetAsync`    | Recarregar quando parâmetros do pai mudam                 |
| `OnAfterRenderAsync`      | Inicializar bibliotecas JS, acessar elementos DOM         |
| `EventCallback<T>`        | Filho notifica pai sobre ações/mudanças                   |
| `CascadingParameter`      | Compartilhar dados globais sem passar por cada nível      |
| `EditForm` + `DataAnnotationsValidator` | Formulários com validação declarativa     |
| `@inject`                 | Acessar serviços DI dentro de componentes                 |
| `StateHasChanged()`       | Forçar re-render quando estado muda fora do Blazor        |

**Próximo passo:** `apostila_avancado.md` — JSInterop, Virtualization, componentes genéricos e otimizações.
