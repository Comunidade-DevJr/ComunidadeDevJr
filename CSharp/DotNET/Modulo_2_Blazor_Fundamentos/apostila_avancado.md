# Apostila Avançada — Módulo 2: Blazor Avançado

> 🔴 **Nível Avançado** — RenderFragments, Virtualization, JSInterop, componentes genéricos e otimização de renderização.

---

## 1. `RenderFragment` e `ChildContent`

`RenderFragment` permite que componentes aceitem conteúdo Razor arbitrário como parâmetro — a base de componentes de layout reutilizáveis.

```razor
@* Card.razor — componente genérico com slot de conteúdo *@
<div class="card">
    <div class="card-header">@Titulo</div>
    <div class="card-body">
        @ChildContent
    </div>
    @if (Rodape is not null)
    {
        <div class="card-footer">@Rodape</div>
    }
</div>

@code {
    [Parameter] public string Titulo { get; set; } = "";
    [Parameter] public RenderFragment? ChildContent { get; set; }
    [Parameter] public RenderFragment? Rodape { get; set; }
}
```

```razor
@* Uso na página *@
<Card Titulo="Perfil do Usuário">
    <p>Nome: @usuario.Nome</p>
    <p>E-mail: @usuario.Email</p>
    <Rodape>
        <button @onclick="Salvar">Salvar</button>
    </Rodape>
</Card>
```

---

## 2. Componentes Genéricos `@typeparam`

```razor
@* DataGrid.razor — tabela genérica para qualquer tipo *@
@typeparam TItem

<table class="table">
    <thead>
        <tr>@CabecalhoConteudo</tr>
    </thead>
    <tbody>
        @foreach (var item in Itens)
        {
            <tr>@LinhaConteudo(item)</tr>
        }
    </tbody>
</table>

@code {
    [Parameter, EditorRequired] public IEnumerable<TItem> Itens { get; set; } = [];
    [Parameter, EditorRequired] public RenderFragment? CabecalhoConteudo { get; set; }
    [Parameter, EditorRequired] public RenderFragment<TItem> LinhaConteudo { get; set; } = _ => __builder => { };
}
```

```razor
@* Uso — DataGrid fortemente tipado *@
<DataGrid TItem="Produto" Itens="produtos">
    <CabecalhoConteudo>
        <th>Nome</th><th>Preço</th>
    </CabecalhoConteudo>
    <LinhaConteudo Context="p">
        <td>@p.Nome</td><td>@p.Preco.ToString("C")</td>
    </LinhaConteudo>
</DataGrid>
```

---

## 3. `Virtualize` — Listas de Milhares de Itens

Sem virtualização, renderizar 10.000 itens trava o browser. `Virtualize` renderiza apenas os itens visíveis.

```razor
@* Lista com carregamento sob demanda (paginação automática) *@
<div style="height: 500px; overflow-y: auto;">
    <Virtualize Items="todosProdutos" Context="produto" OverscanCount="3">
        <ItemContent>
            <div class="produto-card">
                <strong>@produto.Nome</strong>
                <span>@produto.Preco.ToString("C")</span>
            </div>
        </ItemContent>
        <Placeholder>
            <div class="skeleton-card">Carregando...</div>
        </Placeholder>
    </Virtualize>
</div>

@* Com carregamento assíncrono da fonte de dados *@
<Virtualize Context="produto"
            ItemsProvider="CarregarProdutos"
            ItemSize="80">
    <div>@produto.Nome</div>
</Virtualize>

@code {
    private List<Produto> todosProdutos = new();

    private async ValueTask<ItemsProviderResult<Produto>> CarregarProdutos(
        ItemsProviderRequest request)
    {
        // Buscar apenas a página necessária da API
        var resultado = await ProdutoService.GetPaginadoAsync(
            request.StartIndex, request.Count, request.CancellationToken);

        return new ItemsProviderResult<Produto>(resultado.Itens, resultado.Total);
    }
}
```

---

## 4. JSInterop — Chamar JavaScript do C# e vice-versa

```razor
@inject IJSRuntime JS

<button @onclick="AbrirModal">Abrir Modal JS</button>
<button @onclick="CopiarTexto">Copiar para Área de Transferência</button>

@code {
    // Chamar função JS a partir do C#
    private async Task AbrirModal()
    {
        await JS.InvokeVoidAsync("bootstrap.Modal.getOrCreateInstance",
            "#meuModal").InvokeVoidAsync("show");
    }

    private async Task CopiarTexto()
    {
        await JS.InvokeVoidAsync("navigator.clipboard.writeText", "Texto copiado!");
    }

    // Retornar valor do JS
    private async Task<string> ObterUserAgent()
    {
        return await JS.InvokeAsync<string>("eval", "navigator.userAgent");
    }

    // Importar módulo ES6
    private IJSObjectReference? _modulo;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
            _modulo = await JS.InvokeAsync<IJSObjectReference>(
                "import", "./js/meu-modulo.js");
    }

    public async ValueTask DisposeAsync()
    {
        if (_modulo is not null)
            await _modulo.DisposeAsync();
    }
}
```

```javascript
// wwwroot/js/meu-modulo.js
export function iniciarGrafico(elementId, dados) {
    const ctx = document.getElementById(elementId);
    new Chart(ctx, { type: 'bar', data: dados });
}

// JS chamando C# de volta (DotNetObjectReference)
export function registrarCallback(dotNetRef) {
    window.addEventListener('resize', () => {
        dotNetRef.invokeMethodAsync('OnJanelaRedimensionada', window.innerWidth);
    });
}
```

---

## 5. `ShouldRender()` — Controle Fino de Re-renderização

Por padrão, Blazor re-renderiza o componente a cada mudança de estado pai. Use `ShouldRender()` para otimizar.

```razor
@code {
    [Parameter] public Produto Produto { get; set; } = new();
    private Produto _ultimoProduto = new();

    // Só re-renderiza se o produto mudou de fato
    protected override bool ShouldRender()
    {
        if (Produto.Id == _ultimoProduto.Id &&
            Produto.Preco == _ultimoProduto.Preco)
            return false;

        _ultimoProduto = Produto with { };
        return true;
    }
}
```

---

## 6. Cascading Parameters — Contexto Global

```razor
@* App.razor — tema global disponível para toda a árvore *@
<CascadingValue Value="temaAtual" Name="Tema">
    <Router ...>
        ...
    </Router>
</CascadingValue>

@code {
    private TemaApp temaAtual = new() { Escuro = true, CorPrimaria = "#6200ee" };
}
```

```razor
@* QualquerComponenteFilho.razor *@
@code {
    [CascadingParameter(Name = "Tema")]
    public TemaApp Tema { get; set; } = new();
}

<div style="background: @(Tema.Escuro ? "#121212" : "#ffffff")">
    Conteúdo adaptado ao tema
</div>
```

---

## 7. Diferenças de Renderização: WASM vs Server vs Hybrid

| Aspecto | Blazor Server | Blazor WASM | Blazor Hybrid (MAUI) |
|---|---|---|---|
| Onde o C# roda | Servidor | Browser (WebAssembly) | App nativo |
| Latência de UI | Depende da rede | Zero (local) | Zero (local) |
| Primeiro carregamento | Rápido | Lento (~5MB+ download) | App install |
| Offline | ❌ | ✅ | ✅ |
| Acesso a hardware | Via JS | Via JS | Direto (APIs .NET) |
| Escalabilidade | Por conexão SignalR | Sem servidor | N/A |
| Ideal para | Apps internos, dashboards | PWAs, SPAs offline | Apps mobile/desktop |

---

## 8. SignalR Integration — Notificações em Tempo Real

```razor
@inject NavigationManager Nav
@implements IAsyncDisposable

<ul>
    @foreach (var msg in mensagens)
    {
        <li>@msg</li>
    }
</ul>

@code {
    private HubConnection? hub;
    private List<string> mensagens = new();

    protected override async Task OnInitializedAsync()
    {
        hub = new HubConnectionBuilder()
            .WithUrl(Nav.ToAbsoluteUri("/hub/notificacoes"))
            .WithAutomaticReconnect()
            .Build();

        hub.On<string>("NovaNotificacao", msg =>
        {
            mensagens.Add(msg);
            InvokeAsync(StateHasChanged); // atualizar UI da thread SignalR
        });

        await hub.StartAsync();
    }

    public async ValueTask DisposeAsync()
    {
        if (hub is not null)
            await hub.DisposeAsync();
    }
}
```
