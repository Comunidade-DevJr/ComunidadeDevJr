# Módulo 3 — .NET MAUI: Nível Iniciante

> **Para quem é esta apostila?**  
> Para quem quer criar apps para Android, iOS, Windows e macOS usando C# e XAML. Você aprenderá a estrutura do .NET MAUI do zero.

---

## 1. O que é .NET MAUI?

**.NET MAUI (Multi-platform App UI)** é a evolução do Xamarin.Forms da Microsoft. Com um único código C# + XAML, você gera apps nativos para:
- **Android** (via Java/Kotlin bridge)
- **iOS** e **macOS** (via Objective-C/Swift bridge)
- **Windows** (WinUI 3)

---

## 2. Criando seu primeiro projeto MAUI

```bash
# Verifica se o workload MAUI está instalado
dotnet workload install maui

# Cria um novo projeto MAUI
dotnet new maui -n MeuAppMaui

cd MeuAppMaui
dotnet run -f net9.0-android  # Ou net9.0-ios, net9.0-windows
```

---

## 3. Estrutura do Projeto MAUI

```
MeuAppMaui/
├── MauiProgram.cs          ← Ponto de entrada: configura serviços DI
├── App.xaml + App.xaml.cs  ← App root: define janela/shell inicial
├── AppShell.xaml           ← Shell: navegação e estrutura do app
├── MainPage.xaml           ← Primeira página
├── MainPage.xaml.cs        ← Code-behind da MainPage
├── Platforms/              ← Código específico de cada plataforma
│   ├── Android/
│   ├── iOS/
│   ├── Windows/
│   └── MacCatalyst/
├── Resources/              ← Imagens, fontes, ícones, splash screen
│   ├── Images/
│   ├── Fonts/
│   └── Styles/
└── Models/                 ← Suas classes de dados (crie você mesmo)
```

---

## 4. MauiProgram.cs — Configuração inicial

```csharp
// MauiProgram.cs
using Microsoft.Extensions.Logging;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();

        builder
            .UseMauiApp<App>()  // Define App como raiz
            .ConfigureFonts(fonts =>
            {
                // Registra fontes customizadas para usar no XAML
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

        // Registra serviços para DI (como no ASP.NET Core!)
        builder.Services.AddSingleton<MainPage>();
        builder.Services.AddSingleton<IProdutoService, ProdutoService>();

#if DEBUG
        // Logs detalhados só em debug
        builder.Logging.AddDebug();
#endif

        return builder.Build();
    }
}
```

---

## 5. Layouts: StackLayout, Grid e FlexLayout

Layouts controlam como os elementos são organizados na tela.

### StackLayout — empilha elementos vertical ou horizontalmente

```xml
<!-- MainPage.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="MeuAppMaui.MainPage"
             Title="Minha Página">

    <!-- StackLayout vertical (padrão) -->
    <StackLayout Padding="20" Spacing="15">
        <Label Text="Nome do App" FontSize="24" FontAttributes="Bold" />
        <Entry Placeholder="Digite seu nome" />
        <Button Text="Clique aqui!" Clicked="AoClicar" />
        <Label x:Name="LabelResultado" Text="Aguardando..." TextColor="Gray" />
    </StackLayout>

</ContentPage>
```

```csharp
// MainPage.xaml.cs
public partial class MainPage : ContentPage
{
    private int _cliques = 0;

    public MainPage()
    {
        InitializeComponent(); // Inicializa o XAML
    }

    private void AoClicar(object sender, EventArgs e)
    {
        _cliques++;
        LabelResultado.Text = $"Clicado {_cliques} vez(es)!";
    }
}
```

### Grid — organiza em linhas e colunas

```xml
<!-- Grid com 2 colunas e 3 linhas -->
<Grid Padding="20" RowSpacing="10" ColumnSpacing="10">

    <!-- Define colunas: * = proporcional, Auto = tamanho do conteúdo -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />      <!-- 50% da largura -->
        <ColumnDefinition Width="*" />      <!-- 50% da largura -->
    </Grid.ColumnDefinitions>

    <!-- Define linhas -->
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />     <!-- Altura do conteúdo -->
        <RowDefinition Height="200" />      <!-- 200 pixels fixos -->
        <RowDefinition Height="*" />        <!-- Resto do espaço -->
    </Grid.RowDefinitions>

    <!-- Grid.Column="0" Grid.Row="0" = primeira célula -->
    <Label Text="Nome:" Grid.Column="0" Grid.Row="0" />
    <Entry Grid.Column="1" Grid.Row="0" Placeholder="Seu nome" />

    <!-- Grid.ColumnSpan="2" = ocupa 2 colunas -->
    <Image Source="logo.png" Grid.Row="1" Grid.ColumnSpan="2"
           Aspect="AspectFit" />

    <Button Text="Cancelar" Grid.Column="0" Grid.Row="2" />
    <Button Text="Salvar" Grid.Column="1" Grid.Row="2" BackgroundColor="#4CAF50" />
</Grid>
```

### FlexLayout — layout flexível (como CSS Flexbox)

```xml
<!-- FlexLayout: distribui elementos de forma flexível -->
<FlexLayout Direction="Row"          <!-- Direção: Row ou Column -->
            Wrap="Wrap"              <!-- Quebra linha quando não cabe -->
            JustifyContent="SpaceAround"  <!-- Espaço entre itens -->
            AlignItems="Center"
            Padding="10">

    <!-- Cada item pode ter tamanho diferente -->
    <Frame BackgroundColor="#E3F2FD" Padding="15" CornerRadius="8"
           FlexLayout.Basis="45%">    <!-- 45% da largura do FlexLayout -->
        <Label Text="Eletrônicos" HorizontalOptions="Center" />
    </Frame>

    <Frame BackgroundColor="#E8F5E9" Padding="15" CornerRadius="8"
           FlexLayout.Basis="45%">
        <Label Text="Roupas" HorizontalOptions="Center" />
    </Frame>

    <Frame BackgroundColor="#FFF3E0" Padding="15" CornerRadius="8"
           FlexLayout.Basis="45%">
        <Label Text="Livros" HorizontalOptions="Center" />
    </Frame>
</FlexLayout>
```

---

## 6. Controles Básicos: Label, Button, Entry, Image

```xml
<ScrollView>
    <StackLayout Padding="20" Spacing="12">

        <!-- Label: exibe texto -->
        <Label Text="Bem-vindo ao MAUI!"
               FontSize="28"
               FontAttributes="Bold"
               TextColor="#333333"
               HorizontalOptions="Center" />

        <!-- Label com formatação por spans -->
        <Label>
            <Label.FormattedText>
                <FormattedString>
                    <Span Text="Preço: " FontSize="16" />
                    <Span Text="R$ 99,90" FontSize="20" FontAttributes="Bold"
                          TextColor="#E53935" />
                </FormattedString>
            </Label.FormattedText>
        </Label>

        <!-- Entry: campo de texto de uma linha -->
        <Entry x:Name="EntryEmail"
               Placeholder="seuemail@exemplo.com"
               Keyboard="Email"          <!-- Teclado específico (Email, Numeric, etc.) -->
               MaxLength="100"
               ReturnType="Next"         <!-- Botão "Próximo" no teclado mobile -->
               Completed="AoCompletarEmail" />

        <!-- Editor: campo de texto de múltiplas linhas -->
        <Editor Placeholder="Descreva o produto..."
                HeightRequest="120"
                AutoSize="TextChanges" />

        <!-- Button: botão clicável -->
        <Button Text="Salvar"
                BackgroundColor="#2196F3"
                TextColor="White"
                CornerRadius="8"
                HeightRequest="50"
                Clicked="AoSalvar"
                FontAttributes="Bold" />

        <!-- Image: exibe imagem local ou remota -->
        <Image Source="https://via.placeholder.com/300x200"
               HeightRequest="200"
               Aspect="AspectFill"       <!-- Preenche mantendo proporção -->
               HorizontalOptions="FillAndExpand" />

        <!-- Image local (arquivo em Resources/Images) -->
        <Image Source="logo.png" HeightRequest="80" />

        <!-- Switch: toggle on/off -->
        <HorizontalStackLayout Spacing="10">
            <Label Text="Notificações:" VerticalOptions="Center" />
            <Switch x:Name="SwitchNotificacoes" IsToggled="True"
                    Toggled="AoAlternarNotificacoes" />
        </HorizontalStackLayout>

        <!-- Slider: valor em um intervalo -->
        <Label Text="Volume: 50%" x:Name="LabelVolume" />
        <Slider Minimum="0" Maximum="100" Value="50"
                ValueChanged="AoMudarVolume" />

        <!-- Picker: seletor de opções -->
        <Picker Title="Selecione uma categoria"
                x:Name="PickerCategoria"
                SelectedIndexChanged="AoSelecionarCategoria">
            <Picker.Items>
                <x:String>Eletrônicos</x:String>
                <x:String>Roupas</x:String>
                <x:String>Livros</x:String>
            </Picker.Items>
        </Picker>

    </StackLayout>
</ScrollView>
```

```csharp
// Code-behind dos eventos
public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void AoCompletarEmail(object sender, EventArgs e)
    {
        // Foca o próximo campo automaticamente
    }

    private async void AoSalvar(object sender, EventArgs e)
    {
        await DisplayAlert("Sucesso", "Dados salvos!", "OK");
    }

    private void AoAlternarNotificacoes(object sender, ToggledEventArgs e)
    {
        Console.WriteLine($"Notificações: {(e.Value ? "Ativadas" : "Desativadas")}");
    }

    private void AoMudarVolume(object sender, ValueChangedEventArgs e)
    {
        LabelVolume.Text = $"Volume: {(int)e.NewValue}%";
    }

    private void AoSelecionarCategoria(object sender, EventArgs e)
    {
        Console.WriteLine($"Categoria: {PickerCategoria.SelectedItem}");
    }
}
```

---

## 7. Navegação com Shell

O Shell é o sistema de navegação do MAUI — define a estrutura e hierarquia de páginas:

```xml
<!-- AppShell.xaml -->
<Shell xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
       xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
       xmlns:pages="clr-namespace:MeuAppMaui.Pages"
       x:Class="MeuAppMaui.AppShell"
       Shell.FlyoutBehavior="Flyout">

    <!-- FlyoutItem: item no menu lateral (hamburger) -->
    <FlyoutItem Title="Início" Icon="home.png">
        <ShellContent
            ContentTemplate="{DataTemplate pages:PaginaInicio}" />
    </FlyoutItem>

    <FlyoutItem Title="Produtos" Icon="products.png">
        <!-- Tab: guias dentro de um FlyoutItem -->
        <Tab>
            <ShellContent Title="Lista" ContentTemplate="{DataTemplate pages:ListaProdutos}" />
            <ShellContent Title="Favoritos" ContentTemplate="{DataTemplate pages:FavoritosProdutos}" />
        </Tab>
    </FlyoutItem>

    <FlyoutItem Title="Perfil" Icon="person.png">
        <ShellContent ContentTemplate="{DataTemplate pages:PaginaPerfil}" />
    </FlyoutItem>

</Shell>
```

```csharp
// AppShell.xaml.cs — registro de rotas para navegação
public partial class AppShell : Shell
{
    public AppShell()
    {
        InitializeComponent();

        // Registra rotas para navegação programática
        Routing.RegisterRoute("detalhe-produto", typeof(DetalhesProduto));
        Routing.RegisterRoute("carrinho", typeof(CarrinhoPagina));
        Routing.RegisterRoute("checkout", typeof(CheckoutPagina));
    }
}
```

```csharp
// Navegação em qualquer ContentPage ou ViewModel
public class ListaProdutosViewModel
{
    // Navegar para uma rota registrada
    public async Task AbrirDetalhes(int produtoId)
    {
        // Navega para "detalhe-produto" passando parâmetro na URL
        await Shell.Current.GoToAsync($"detalhe-produto?id={produtoId}");
    }

    // Voltar à página anterior
    public async Task Voltar()
    {
        await Shell.Current.GoToAsync("..");
    }

    // Navegar com objeto como parâmetro (mais seguro que query string)
    public async Task AbrirDetalhesComObjeto(Produto produto)
    {
        var parametros = new Dictionary<string, object>
        {
            { "Produto", produto }
        };
        await Shell.Current.GoToAsync("detalhe-produto", parametros);
    }
}
```

---

## 8. Ciclo de Vida de Página e BindingContext

```csharp
// PaginaProdutos.xaml.cs
public partial class PaginaProdutos : ContentPage
{
    private readonly IProdutoService _produtoService;

    public PaginaProdutos(IProdutoService produtoService)
    {
        InitializeComponent();
        _produtoService = produtoService;

        // BindingContext conecta a página a um objeto de dados
        // (para binding XAML funcionar)
        BindingContext = this; // Ou um ViewModel separado
    }

    // Chamado TODA VEZ que a página fica visível (incluindo voltar de outra página)
    protected override async void OnAppearing()
    {
        base.OnAppearing();
        Console.WriteLine("Página aparecendo — recarregando dados");
        await CarregarProdutos();
    }

    // Chamado TODA VEZ que a página deixa de ser visível
    protected override void OnDisappearing()
    {
        base.OnDisappearing();
        Console.WriteLine("Página desaparecendo — pausando operações");
        // Pause timers, cancele requisições em andamento
    }

    private async Task CarregarProdutos()
    {
        // Carrega e atualiza a UI
        var produtos = await _produtoService.ListarAsync();
        // Atualiza binding...
    }
}
```

---

## Resumo

| Conceito           | MAUI                        | Web equivalente           |
|--------------------|-----------------------------|---------------------------|
| Layout vertical    | `StackLayout`               | `div` com `flex-direction: column` |
| Layout de grade    | `Grid` com rows/columns     | CSS Grid                  |
| Layout flexível    | `FlexLayout`                | CSS Flexbox               |
| Texto              | `Label`                     | `<p>`, `<h1>`-`<h6>`      |
| Input de texto     | `Entry`                     | `<input type="text">`     |
| Botão              | `Button`                    | `<button>`                |
| Imagem             | `Image`                     | `<img>`                   |
| Navegação          | `Shell.GoToAsync()`         | `router.push()`           |
| DI                 | `MauiProgram.cs` Services   | `Program.cs` Services     |

**Próximo passo:** `apostila_intermediario.md` — MVVM com CommunityToolkit, CollectionView e HttpClient.
