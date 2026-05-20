# Módulo 3 — .NET MAUI: Nível Avançado

> **Pré-requisito:** Você domina MVVM com CommunityToolkit, CollectionView e DI.  
> Aqui você aprenderá a criar controles customizados, handlers nativos e serviços de background.

---

## 1. Controles Customizados com ContentView

`ContentView` permite criar componentes de UI reutilizáveis com propriedades bindáveis:

```xml
<!-- Controls/RatingControl.xaml — controle de avaliação com estrelas -->
<ContentView xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="MeuApp.Controls.RatingControl">

    <HorizontalStackLayout x:Name="ContainerEstrelas"
                           Spacing="4"
                           HorizontalOptions="Center">
        <!-- Estrelas geradas dinamicamente no code-behind -->
    </HorizontalStackLayout>

</ContentView>
```

```csharp
// Controls/RatingControl.xaml.cs
public partial class RatingControl : ContentView
{
    // BindableProperty permite que o valor seja usado em XAML bindings
    public static readonly BindableProperty ValorProperty =
        BindableProperty.Create(
            propertyName: nameof(Valor),
            returnType: typeof(int),
            declaringType: typeof(RatingControl),
            defaultValue: 0,
            propertyChanged: OnValorChanged); // Callback quando o valor muda

    public static readonly BindableProperty MaximoProperty =
        BindableProperty.Create(nameof(Maximo), typeof(int), typeof(RatingControl), 5);

    public static readonly BindableProperty CorAtivaProperty =
        BindableProperty.Create(nameof(CorAtiva), typeof(Color), typeof(RatingControl),
            Colors.Gold);

    // Propriedades CLR que encapsulam as BindableProperties
    public int Valor
    {
        get => (int)GetValue(ValorProperty);
        set => SetValue(ValorProperty, value);
    }

    public int Maximo
    {
        get => (int)GetValue(MaximoProperty);
        set => SetValue(MaximoProperty, value);
    }

    public Color CorAtiva
    {
        get => (Color)GetValue(CorAtivaProperty);
        set => SetValue(CorAtivaProperty, value);
    }

    // EventHandler para notificar quando o rating muda
    public event EventHandler<int>? ValorAlterado;

    public RatingControl()
    {
        InitializeComponent();
        ConstruirEstrelas();
    }

    private static void OnValorChanged(BindableObject bindable, object oldValue, object newValue)
    {
        if (bindable is RatingControl control)
            control.AtualizarEstrelas((int)newValue);
    }

    private void ConstruirEstrelas()
    {
        ContainerEstrelas.Children.Clear();

        for (int i = 1; i <= Maximo; i++)
        {
            int numero = i; // Captura para closure
            var estrela = new Label
            {
                Text = "★",
                FontSize = 28,
                TextColor = Colors.LightGray,
                GestureRecognizers =
                {
                    new TapGestureRecognizer
                    {
                        Command = new Command(() =>
                        {
                            Valor = numero;
                            ValorAlterado?.Invoke(this, numero);
                        })
                    }
                }
            };
            ContainerEstrelas.Children.Add(estrela);
        }

        AtualizarEstrelas(Valor);
    }

    private void AtualizarEstrelas(int valor)
    {
        for (int i = 0; i < ContainerEstrelas.Children.Count; i++)
        {
            if (ContainerEstrelas.Children[i] is Label estrela)
                estrela.TextColor = i < valor ? CorAtiva : Colors.LightGray;
        }
    }
}
```

```xml
<!-- Usando o controle customizado em qualquer página -->
<ContentPage xmlns:controls="clr-namespace:MeuApp.Controls">

    <StackLayout Padding="20">
        <!-- Binding funciona porque usamos BindableProperty -->
        <controls:RatingControl
            Valor="{Binding AvaliacaoAtual}"
            Maximo="5"
            CorAtiva="Gold"
            ValorAlterado="OnAvaliacaoAlterada" />

        <Label Text="{Binding AvaliacaoAtual, StringFormat='Avaliação: {0}/5 estrelas'}" />
    </StackLayout>

</ContentPage>
```

---

## 2. Handlers — Personalizando Controles Nativos

Handlers são a camada que mapeia controles MAUI para controles nativos de cada plataforma. Você pode customizá-los:

```csharp
// MauiProgram.cs — configurando handlers globalmente
builder.ConfigureMauiHandlers(handlers =>
{
    handlers.AddHandler<Entry, CustomEntryHandler>();
    handlers.AddHandler<Button, CustomButtonHandler>();
});

// Ou use ModifyMappings para mudanças menores sem criar handler completo
Microsoft.Maui.Handlers.EntryHandler.Mapper.AppendToMapping("CustomEntry", (handler, view) =>
{
#if ANDROID
    // Acesso direto ao controle nativo Android
    handler.PlatformView.SetBackgroundColor(Android.Graphics.Color.Transparent);
    handler.PlatformView.SetHintTextColor(
        Android.Graphics.Color.ParseColor("#999999").ToAndroidColor());
#elif IOS || MACCATALYST
    // Acesso direto ao UITextField nativo
    handler.PlatformView.BorderStyle = UIKit.UITextBorderStyle.None;
    handler.PlatformView.AttributedPlaceholder = new Foundation.NSAttributedString(
        handler.PlatformView.Placeholder ?? "",
        new UIKit.UIStringAttributes { ForegroundColor = UIKit.UIColor.SystemGray });
#elif WINDOWS
    // Acesso ao TextBox nativo do Windows
    handler.PlatformView.BorderThickness = new Microsoft.UI.Xaml.Thickness(0);
#endif
});

// Handler completamente customizado
public class CustomButtonHandler : ButtonHandler
{
    public static new IPropertyMapper<IButton, IButtonHandler> Mapper =
        new PropertyMapper<IButton, IButtonHandler>(ButtonHandler.Mapper)
        {
            [nameof(IButton.Background)] = MapBackground,
            [nameof(IButton.CornerRadius)] = MapCornerRadius,
        };

    public CustomButtonHandler() : base(Mapper) { }

    private static void MapBackground(IButtonHandler handler, IButton button)
    {
        // Customiza o background nativo
        ButtonHandler.MapBackground(handler, button);
    }

    private static void MapCornerRadius(IButtonHandler handler, IButton button)
    {
#if ANDROID
        if (handler.PlatformView is Android.Widget.Button androidButton &&
            button is Button mauiButton)
        {
            androidButton.Background = new Android.Graphics.Drawables.GradientDrawable();
            (androidButton.Background as Android.Graphics.Drawables.GradientDrawable)!
                .SetCornerRadius(mauiButton.CornerRadius * handler.MauiContext!.Context.Resources.DisplayMetrics!.Density);
        }
#endif
    }
}
```

---

## 3. Behaviors e Triggers em XAML

Behaviors adicionam comportamento a controles sem subclassificá-los:

```csharp
// Behaviors/NumericOnlyBehavior.cs
public class NumericOnlyBehavior : Behavior<Entry>
{
    protected override void OnAttachedTo(Entry entry)
    {
        entry.TextChanged += ValidarTexto;
        base.OnAttachedTo(entry);
    }

    protected override void OnDetachingFrom(Entry entry)
    {
        entry.TextChanged -= ValidarTexto;
        base.OnDetachingFrom(entry);
    }

    private void ValidarTexto(object? sender, TextChangedEventArgs args)
    {
        if (sender is not Entry entry) return;

        bool ehNumerico = args.NewTextValue.All(char.IsDigit);
        if (!ehNumerico)
            entry.Text = args.OldTextValue; // Reverte para o valor anterior
    }
}

// Behaviors/MaxLengthBehavior.cs
public class MaxLengthReachedBehavior : Behavior<Entry>
{
    public static readonly BindableProperty MaxLengthProperty =
        BindableProperty.Create(nameof(MaxLength), typeof(int), typeof(MaxLengthReachedBehavior), 0);

    public int MaxLength
    {
        get => (int)GetValue(MaxLengthProperty);
        set => SetValue(MaxLengthProperty, value);
    }

    public event EventHandler? MaxLengthReached;

    protected override void OnAttachedTo(Entry entry)
    {
        entry.TextChanged += OnTextChanged;
        base.OnAttachedTo(entry);
    }

    protected override void OnDetachingFrom(Entry entry)
    {
        entry.TextChanged -= OnTextChanged;
        base.OnDetachingFrom(entry);
    }

    private void OnTextChanged(object? sender, TextChangedEventArgs e)
    {
        if (e.NewTextValue.Length >= MaxLength)
            MaxLengthReached?.Invoke(sender, EventArgs.Empty);
    }
}
```

```xml
<!-- Usando Behaviors no XAML -->
<Entry Placeholder="Somente números" Keyboard="Numeric">
    <Entry.Behaviors>
        <behaviors:NumericOnlyBehavior />
    </Entry.Behaviors>
</Entry>

<!-- Triggers: mudam propriedades baseado em condição -->
<Entry x:Name="EntryEmail" Placeholder="Email">
    <Entry.Triggers>
        <!-- DataTrigger: reage a binding -->
        <DataTrigger TargetType="Entry"
                     Binding="{Binding EmailValido}"
                     Value="True">
            <Setter Property="BackgroundColor" Value="#E8F5E9" />
        </DataTrigger>
        <DataTrigger TargetType="Entry"
                     Binding="{Binding EmailValido}"
                     Value="False">
            <Setter Property="BackgroundColor" Value="#FFEBEE" />
        </DataTrigger>

        <!-- EventTrigger: reage a evento -->
        <EventTrigger Event="Focused">
            <animations:FadeToAction FadeTo="1" />
        </EventTrigger>
    </Entry.Triggers>
</Entry>

<!-- MultiTrigger: combina múltiplas condições -->
<Button Text="Enviar">
    <Button.Triggers>
        <MultiTrigger TargetType="Button">
            <MultiTrigger.Conditions>
                <BindingCondition Binding="{Binding NomePreenchido}" Value="True" />
                <BindingCondition Binding="{Binding EmailValido}" Value="True" />
            </MultiTrigger.Conditions>
            <Setter Property="BackgroundColor" Value="#4CAF50" />
            <Setter Property="IsEnabled" Value="True" />
        </MultiTrigger>
    </Button.Triggers>
</Button>
```

---

## 4. ControlTemplate — Templates de UI reutilizáveis

```xml
<!-- App.xaml ou ResourceDictionary -->
<Application.Resources>
    <!-- Template para um "card" com bordas e sombra -->
    <ControlTemplate x:Key="CardTemplate">
        <Border Padding="16"
                StrokeShape="RoundRectangle 12"
                Stroke="#E0E0E0"
                BackgroundColor="White"
                Shadow="{StaticResource CardShadow}">
            <!-- ContentPresenter injeta o conteúdo da view que usa este template -->
            <ContentPresenter />
        </Border>
    </ControlTemplate>

    <!-- Template com cabeçalho customizável -->
    <ControlTemplate x:Key="SectionTemplate">
        <StackLayout Spacing="0">
            <Label Text="{TemplateBinding Title}"
                   FontAttributes="Bold"
                   FontSize="18"
                   Padding="0,0,0,8" />
            <BoxView HeightRequest="1" BackgroundColor="#E0E0E0" Margin="0,0,0,12" />
            <ContentPresenter />
        </StackLayout>
    </ControlTemplate>
</Application.Resources>
```

```xml
<!-- Usando ControlTemplate em um ContentView -->
<ContentView ControlTemplate="{StaticResource CardTemplate}">
    <!-- Este conteúdo vai para o ContentPresenter do template -->
    <StackLayout>
        <Label Text="Produto XYZ" FontAttributes="Bold" />
        <Label Text="R$ 99,90" TextColor="#E53935" />
    </StackLayout>
</ContentView>
```

---

## 5. Background Services

```csharp
// Services/SincronizacaoBackgroundService.cs
public class SincronizacaoBackgroundService : IHostedService, IDisposable
{
    private readonly ILogger<SincronizacaoBackgroundService> _logger;
    private readonly IProdutoService _produtoService;
    private Timer? _timer;

    public SincronizacaoBackgroundService(
        ILogger<SincronizacaoBackgroundService> logger,
        IProdutoService produtoService)
    {
        _logger = logger;
        _produtoService = produtoService;
    }

    public Task StartAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Serviço de sincronização iniciado");

        // Sincroniza a cada 15 minutos
        _timer = new Timer(
            callback: SincronizarAsync,
            state: null,
            dueTime: TimeSpan.Zero,          // Executa imediatamente
            period: TimeSpan.FromMinutes(15) // Repete a cada 15 min
        );

        return Task.CompletedTask;
    }

    private async void SincronizarAsync(object? state)
    {
        try
        {
            _logger.LogInformation("Sincronizando dados em background...");
            await _produtoService.SincronizarComServidorAsync();
            _logger.LogInformation("Sincronização concluída");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Falha na sincronização em background");
        }
    }

    public Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Serviço de sincronização parado");
        _timer?.Change(Timeout.Infinite, 0);
        return Task.CompletedTask;
    }

    public void Dispose()
    {
        _timer?.Dispose();
    }
}

// Registrando o background service
// MauiProgram.cs
builder.Services.AddHostedService<SincronizacaoBackgroundService>();
```

---

## 6. Push Notifications — Conceitos básicos

```csharp
// Services/NotificacaoService.cs
public class NotificacaoService : INotificacaoService
{
    // Mostra uma notificação local (sem servidor)
    public async Task MostrarNotificacaoLocalAsync(
        string titulo,
        string mensagem,
        int? badgeCount = null)
    {
        // Em produção use Plugin.LocalNotification
        // dotnet add package Plugin.LocalNotification

        var notificacao = new NotificationRequest
        {
            NotificationId = new Random().Next(1000),
            Title = titulo,
            Description = mensagem,
            BadgeNumber = badgeCount ?? 0,
            Schedule = new NotificationRequestSchedule
            {
                NotifyTime = DateTime.Now.AddSeconds(1)
            }
        };

        await LocalNotificationCenter.Current.Show(notificacao);
    }

    // Solicita permissão (necessário no iOS e Android 13+)
    public async Task<bool> SolicitarPermissaoAsync()
    {
        var status = await Permissions.RequestAsync<Permissions.PostNotifications>();
        return status == PermissionStatus.Granted;
    }
}
```

---

## Checklist de Performance Mobile

```
☑ Usar CollectionView (não ListView) para todas as listas
☑ Imagens: usar HeightRequest/WidthRequest para evitar layout thrashing
☑ Imagens remotas: usar cache (CacheStorage no Image)
☑ Evitar nested layouts profundos (preferir Grid sobre StackLayout aninhados)
☑ Usar compiled bindings: x:DataType nas DataTemplates
☑ Handlers: evitar customizações pesadas no thread principal
☑ Background services: sempre usar CancellationToken
☑ Inicializar serviços pesados no splash screen (não na MainPage)
☑ Usar Shell para navegação (mais performático que NavigationPage manual)
☑ ControlTemplate: preferível a duplicar XAML
```

---

## Resumo

| Técnica avançada      | Quando usar                                              |
|-----------------------|----------------------------------------------------------|
| `ContentView` + `BindableProperty` | Componentes UI reutilizáveis com binding    |
| `Handlers`           | Customizar aparência nativa por plataforma               |
| `Behavior<T>`        | Adicionar comportamento reutilizável a controles         |
| `Triggers` / `MultiTrigger` | Mudanças visuais automáticas baseadas em estado   |
| `ControlTemplate`    | Templates de layout aplicáveis a múltiplas views         |
| `IHostedService`     | Tarefas de background recorrentes ou contínuas           |
