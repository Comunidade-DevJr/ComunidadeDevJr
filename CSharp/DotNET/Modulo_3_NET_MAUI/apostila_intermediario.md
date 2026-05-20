# Módulo 3 — .NET MAUI: Nível Intermediário

> **Pré-requisito:** Você já conhece layouts, controles básicos e navegação com Shell.  
> Aqui você aprenderá o padrão MVVM, listas dinâmicas e integração com APIs.

---

## 1. MVVM com CommunityToolkit.Mvvm

MVVM (Model-View-ViewModel) separa a interface do usuário (View/XAML) da lógica (ViewModel/C#), tornando o código testável e organizado.

```bash
dotnet add package CommunityToolkit.Mvvm
```

### ViewModel com Source Generators

O `CommunityToolkit.Mvvm` usa **Source Generators** para eliminar boilerplate:

```csharp
// ViewModels/ProdutosViewModel.cs
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

// ObservableObject: implementa INotifyPropertyChanged automaticamente
public partial class ProdutosViewModel : ObservableObject
{
    private readonly IProdutoService _produtoService;

    public ProdutosViewModel(IProdutoService produtoService)
    {
        _produtoService = produtoService;
    }

    // [ObservableProperty] gera automaticamente:
    //   - private string _busca;
    //   - public string Busca { get => _busca; set => SetProperty(ref _busca, value); }
    // A view é notificada automaticamente quando o valor muda
    [ObservableProperty]
    private string _busca = string.Empty;

    [ObservableProperty]
    private bool _carregando = false;

    [ObservableProperty]
    private string _mensagemErro = string.Empty;

    // ObservableCollection notifica a UI quando itens são adicionados/removidos
    [ObservableProperty]
    private ObservableCollection<Produto> _produtos = new();

    // [RelayCommand] gera automaticamente:
    //   - public ICommand CarregarProdutosCommand { get; }
    //   - Suporta CanExecute e IsRunning (para botões que desabilitam durante execução)
    [RelayCommand]
    private async Task CarregarProdutos()
    {
        try
        {
            Carregando = true;
            MensagemErro = string.Empty;
            Produtos.Clear();

            var resultado = await _produtoService.BuscarAsync(Busca);

            foreach (var produto in resultado)
                Produtos.Add(produto);
        }
        catch (HttpRequestException ex)
        {
            MensagemErro = "Erro de conexão. Verifique sua internet.";
            Console.WriteLine(ex.Message);
        }
        finally
        {
            Carregando = false;
        }
    }

    // Comando com parâmetro (recebe o produto clicado)
    [RelayCommand]
    private async Task AbrirDetalhesProduto(Produto produto)
    {
        var parametros = new Dictionary<string, object>
        {
            { "Produto", produto }
        };
        await Shell.Current.GoToAsync("detalhe-produto", parametros);
    }

    // Propriedade calculada — atualiza quando Produtos muda
    public bool ExisteProdutos => Produtos.Any();

    // Notifica que ExisteProdutos mudou quando Produtos muda
    partial void OnProdutosChanged(ObservableCollection<Produto> value)
    {
        OnPropertyChanged(nameof(ExisteProdutos));
    }
}
```

### View conectada ao ViewModel

```xml
<!-- Pages/ListaProdutos.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:vm="clr-namespace:MeuApp.ViewModels"
             x:Class="MeuApp.Pages.ListaProdutos"
             Title="Produtos">

    <!-- Conecta a página ao ViewModel via ContentPage.BindingContext -->
    <ContentPage.BindingContext>
        <vm:ProdutosViewModel />
    </ContentPage.BindingContext>

    <Grid RowDefinitions="Auto,Auto,*">

        <!-- Campo de busca — {Binding Busca} conecta à propriedade do ViewModel -->
        <SearchBar Grid.Row="0"
                   Placeholder="Buscar produtos..."
                   Text="{Binding Busca}"
                   SearchCommand="{Binding CarregarProdutosCommand}" />

        <!-- Indicador de carregamento — visível quando Carregando=true -->
        <ActivityIndicator Grid.Row="1"
                           IsRunning="{Binding Carregando}"
                           IsVisible="{Binding Carregando}"
                           Color="#2196F3" />

        <!-- Mensagem de erro -->
        <Label Grid.Row="1"
               Text="{Binding MensagemErro}"
               IsVisible="{Binding MensagemErro, Converter={StaticResource StringToBoolConverter}}"
               TextColor="Red"
               HorizontalOptions="Center" />

        <!-- Lista de produtos -->
        <CollectionView Grid.Row="2"
                        ItemsSource="{Binding Produtos}"
                        SelectionMode="None">
            <CollectionView.EmptyView>
                <Label Text="Nenhum produto encontrado"
                       HorizontalOptions="Center"
                       VerticalOptions="Center"
                       TextColor="Gray" />
            </CollectionView.EmptyView>
            <CollectionView.ItemTemplate>
                <DataTemplate>
                    <Frame Margin="10,5" Padding="15" CornerRadius="8">
                        <Grid ColumnDefinitions="*,Auto">
                            <StackLayout Grid.Column="0">
                                <Label Text="{Binding Nome}" FontAttributes="Bold" FontSize="16" />
                                <Label Text="{Binding Categoria}" TextColor="Gray" />
                            </StackLayout>
                            <Label Grid.Column="1"
                                   Text="{Binding Preco, StringFormat='R$ {0:N2}'}"
                                   FontAttributes="Bold"
                                   VerticalOptions="Center"
                                   TextColor="#4CAF50" />
                        </Grid>
                    </Frame>
                </DataTemplate>
            </CollectionView.ItemTemplate>
        </CollectionView>
    </Grid>
</ContentPage>
```

---

## 2. CollectionView com DataTemplate

O `CollectionView` é o controle mais eficiente para listas no MAUI:

```xml
<!-- CollectionView avançado: grupos, layout em grade e seleção -->
<CollectionView ItemsSource="{Binding ProdutosPorCategoria}"
                SelectionMode="Single"
                SelectedItem="{Binding ProdutoSelecionado}"
                SelectionChangedCommand="{Binding AbrirDetalhesProdutoCommand}"
                SelectionChangedCommandParameter="{Binding SelectedItem, Source={RelativeSource Self}}">

    <!-- Layout em grade de 2 colunas -->
    <CollectionView.ItemsLayout>
        <GridItemsLayout Orientation="Vertical"
                         Span="2"           <!-- 2 colunas -->
                         VerticalItemSpacing="8"
                         HorizontalItemSpacing="8" />
    </CollectionView.ItemsLayout>

    <!-- Template de cada item -->
    <CollectionView.ItemTemplate>
        <DataTemplate x:DataType="models:Produto">
            <Border Padding="12"
                    StrokeShape="RoundRectangle 12"
                    Stroke="#E0E0E0"
                    BackgroundColor="White">
                <StackLayout Spacing="6">
                    <Image Source="{Binding ImagemUrl}"
                           HeightRequest="120"
                           Aspect="AspectFill" />
                    <Label Text="{Binding Nome}"
                           FontAttributes="Bold"
                           LineBreakMode="TailTruncation"
                           MaxLines="2" />
                    <Label Text="{Binding Preco, StringFormat='R$ {0:N2}'}"
                           TextColor="#E53935"
                           FontAttributes="Bold" />
                    <Label Text="{Binding EstoqueStatus}"
                           FontSize="12"
                           TextColor="Gray" />
                </StackLayout>
            </Border>
        </DataTemplate>
    </CollectionView.ItemTemplate>

    <!-- Pull to refresh -->
    <CollectionView.Header>
        <RefreshView Command="{Binding CarregarProdutosCommand}"
                     IsRefreshing="{Binding Carregando}">
            <BoxView HeightRequest="0" /> <!-- Elemento invisível para o RefreshView -->
        </RefreshView>
    </CollectionView.Header>
</CollectionView>
```

---

## 3. Navegação com Parâmetros (QueryProperty)

```csharp
// Pages/DetalhesProduto.xaml.cs ou ViewModel
[QueryProperty(nameof(ProdutoId), "id")]  // URL: /detalhe-produto?id=42
[QueryProperty(nameof(Produto), "Produto")] // Objeto direto
public partial class DetalhesProdutoViewModel : ObservableObject
{
    private readonly IProdutoService _service;

    public DetalhesProdutoViewModel(IProdutoService service)
    {
        _service = service;
    }

    // Preenchido automaticamente pelo Shell quando navega com ?id=42
    [ObservableProperty]
    private int _produtoId;

    // Preenchido com objeto direto (via Dictionary<string, object>)
    [ObservableProperty]
    private Produto? _produto;

    // Chamado pelo Shell quando os parâmetros são setados
    partial void OnProdutoIdChanged(int value)
    {
        if (value > 0)
            CarregarProdutoCommand.Execute(null);
    }

    [RelayCommand]
    private async Task CarregarProduto()
    {
        Produto = await _service.BuscarPorIdAsync(ProdutoId);
    }

    [RelayCommand]
    private async Task AdicionarAoCarrinho()
    {
        // Navega para o carrinho e volta à lista principal
        await Shell.Current.GoToAsync("//carrinho");
    }
}
```

---

## 4. DI Container no MauiProgram.cs

```csharp
// MauiProgram.cs com DI completo
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();

        builder
            .UseMauiApp<App>()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
            });

        // ==========================================
        // Registrando Pages (uma instância por uso)
        // ==========================================
        builder.Services.AddTransient<ListaProdutos>();
        builder.Services.AddTransient<DetalhesProduto>();
        builder.Services.AddTransient<CarrinhoPagina>();

        // ==========================================
        // Registrando ViewModels
        // ==========================================
        builder.Services.AddTransient<ProdutosViewModel>();
        builder.Services.AddTransient<DetalhesProdutoViewModel>();
        builder.Services.AddSingleton<CarrinhoViewModel>(); // Singleton = estado persistente

        // ==========================================
        // Registrando serviços de dados
        // ==========================================
        builder.Services.AddSingleton<ICarrinhoService, CarrinhoService>();

        // HttpClient configurado para a API
        builder.Services.AddHttpClient<IProdutoService, ProdutoService>(client =>
        {
            client.BaseAddress = new Uri("https://minha-api.com/api/");
            client.Timeout = TimeSpan.FromSeconds(30);
            client.DefaultRequestHeaders.Add("Accept", "application/json");
        });

        builder.Services.AddHttpClient<IPedidoService, PedidoService>(client =>
        {
            client.BaseAddress = new Uri("https://minha-api.com/api/");
        });

        // ==========================================
        // Configurações da aplicação
        // ==========================================
        builder.Services.Configure<AppConfig>(options =>
        {
            options.ApiBaseUrl = "https://minha-api.com/api/";
            options.VersaoApp = "1.0.0";
        });

        return builder.Build();
    }
}
```

---

## 5. HttpClient para Chamadas de API

```csharp
// Services/ProdutoService.cs
public class ProdutoService : IProdutoService
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<ProdutoService> _logger;

    public ProdutoService(HttpClient httpClient, ILogger<ProdutoService> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }

    public async Task<List<Produto>> BuscarAsync(string? busca = null)
    {
        try
        {
            var url = string.IsNullOrWhiteSpace(busca)
                ? "produtos"
                : $"produtos?busca={Uri.EscapeDataString(busca)}";

            // GetFromJsonAsync desserializa JSON automaticamente
            var resultado = await _httpClient.GetFromJsonAsync<List<Produto>>(url);
            return resultado ?? new List<Produto>();
        }
        catch (HttpRequestException ex)
        {
            _logger.LogError(ex, "Falha ao buscar produtos");
            throw; // Relança para o ViewModel tratar
        }
    }

    public async Task<Produto?> BuscarPorIdAsync(int id)
    {
        return await _httpClient.GetFromJsonAsync<Produto>($"produtos/{id}");
    }

    public async Task<Produto> CriarAsync(CriarProdutoDto dto)
    {
        // PostAsJsonAsync serializa o objeto e envia como JSON
        var response = await _httpClient.PostAsJsonAsync("produtos", dto);
        response.EnsureSuccessStatusCode(); // Lança se não for 2xx

        return await response.Content.ReadFromJsonAsync<Produto>()
               ?? throw new InvalidOperationException("Resposta inválida da API");
    }

    public async Task AtualizarAsync(int id, AtualizarProdutoDto dto)
    {
        var response = await _httpClient.PutAsJsonAsync($"produtos/{id}", dto);
        response.EnsureSuccessStatusCode();
    }

    public async Task RemoverAsync(int id)
    {
        var response = await _httpClient.DeleteAsync($"produtos/{id}");
        response.EnsureSuccessStatusCode();
    }
}
```

---

## 6. AlertDialog e DisplayPromptAsync

```csharp
// ViewModel ou ContentPage — diálogos do sistema
public partial class ProdutosViewModel : ObservableObject
{
    [RelayCommand]
    private async Task ConfirmarRemocao(Produto produto)
    {
        // Alerta simples
        await Shell.Current.DisplayAlert(
            "Atenção",
            "Produto removido com sucesso!",
            "OK");

        // Confirmação com duas opções
        bool confirmar = await Shell.Current.DisplayAlert(
            "Confirmar",
            $"Deseja remover o produto '{produto.Nome}'?",
            "Sim, remover",   // Retorna true
            "Cancelar");      // Retorna false

        if (!confirmar) return;

        // Remover o produto...
        Produtos.Remove(produto);
    }

    [RelayCommand]
    private async Task SolicitarQuantidade(Produto produto)
    {
        // Prompt de entrada de texto
        string? qtdStr = await Shell.Current.DisplayPromptAsync(
            "Adicionar ao carrinho",
            $"Quantas unidades de '{produto.Nome}'?",
            accept: "Adicionar",
            cancel: "Cancelar",
            placeholder: "Ex: 2",
            maxLength: 3,
            keyboard: Keyboard.Numeric,
            initialValue: "1");

        if (qtdStr is null) return; // Usuário cancelou

        if (int.TryParse(qtdStr, out int qtd) && qtd > 0)
        {
            // Adicionar ao carrinho...
        }
        else
        {
            await Shell.Current.DisplayAlert("Inválido",
                "Quantidade deve ser um número positivo", "OK");
        }
    }

    [RelayCommand]
    private async Task EscolherCategoria()
    {
        // Action sheet com múltiplas opções
        string? escolha = await Shell.Current.DisplayActionSheet(
            "Filtrar por categoria",
            "Cancelar",       // Botão de cancelar (retorna null)
            "Limpar filtro",  // Botão destrutivo
            "Eletrônicos", "Roupas", "Livros", "Alimentos");

        if (escolha is null || escolha == "Cancelar") return;
        if (escolha == "Limpar filtro")
        {
            // Limpa filtro...
            return;
        }

        // Filtra por escolha...
    }
}
```

---

## Resumo

| Conceito               | Biblioteca              | Benefício                                   |
|------------------------|-------------------------|---------------------------------------------|
| `[ObservableProperty]` | CommunityToolkit.Mvvm   | Elimina boilerplate de propriedades MVVM    |
| `[RelayCommand]`       | CommunityToolkit.Mvvm   | Gera ICommand com suporte a async/CanExecute|
| `CollectionView`       | MAUI nativo             | Lista performática com DataTemplate         |
| `[QueryProperty]`      | MAUI Shell              | Recebe parâmetros de navegação              |
| `AddHttpClient<T>()`   | Microsoft.Extensions    | HttpClient com DI e gestão de lifecycle     |
| `DisplayAlert()`       | MAUI nativo             | Diálogos do sistema operacional             |

**Próximo passo:** `apostila_avancado.md` — Controles customizados, Handlers, Behaviors e Background Services.
