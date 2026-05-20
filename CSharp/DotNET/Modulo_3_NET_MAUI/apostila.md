# Módulo 3 — .NET MAUI: Índice e Guia de Navegação

> **Trilha .NET Web & Mobile** | Módulo 3 de 6  
> Crie apps nativos para Android, iOS, Windows e macOS com um único código C#

---

## 🎯 Objetivo do Módulo

Ao final deste módulo, você será capaz de criar aplicativos mobile e desktop completos com .NET MAUI, utilizando o padrão MVVM, integração com APIs, controles customizados e recursos nativos de cada plataforma.

---

## 🗺️ Mapa de Layouts MAUI — Quando usar cada um

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LAYOUTS DO MAUI                               │
├──────────────────┬──────────────────────────────────────────────────┤
│ StackLayout      │ Empilha elementos em sequência (vertical ou       │
│                  │ horizontal). Simples, mas evitar aninhamentos.    │
│                  │ Use para: formulários simples, listas pequenas    │
├──────────────────┼──────────────────────────────────────────────────┤
│ Grid             │ Layout em linhas e colunas. Mais eficiente que    │
│                  │ StackLayouts aninhados. Suporta ColSpan/RowSpan.  │
│                  │ Use para: formulários complexos, layouts 2D       │
├──────────────────┼──────────────────────────────────────────────────┤
│ FlexLayout       │ Baseado em CSS Flexbox. Quebra automaticamente.   │
│                  │ Use para: grades de cards, tags, layout adaptável │
├──────────────────┼──────────────────────────────────────────────────┤
│ AbsoluteLayout   │ Posicionamento absoluto por coordenadas ou %.     │
│                  │ Use para: overlays, popups, elementos decorativos │
├──────────────────┼──────────────────────────────────────────────────┤
│ CollectionView   │ Lista virtualizada, alta performance.             │
│                  │ Use para: qualquer lista com 10+ itens            │
├──────────────────┼──────────────────────────────────────────────────┤
│ ScrollView       │ Adiciona scroll a qualquer conteúdo.              │
│                  │ Use para: páginas mais longas que a tela          │
└──────────────────┴──────────────────────────────────────────────────┘
```

### Regra de ouro:
> Prefira `Grid` sobre `StackLayout` sempre que tiver 2+ dimensões.  
> Use `CollectionView` para QUALQUER lista dinâmica.

---

## 📊 Tabela de Controles Nativos por Plataforma

| Controle MAUI    | Android              | iOS                    | Windows           |
|------------------|----------------------|------------------------|-------------------|
| `Entry`          | `EditText`           | `UITextField`          | `TextBox`         |
| `Button`         | `MaterialButton`     | `UIButton`             | `Button`          |
| `Label`          | `TextView`           | `UILabel`              | `TextBlock`       |
| `Image`          | `ImageView`          | `UIImageView`          | `Image`           |
| `Switch`         | `SwitchCompat`       | `UISwitch`             | `ToggleSwitch`    |
| `Slider`         | `SeekBar`            | `UISlider`             | `Slider`          |
| `Picker`         | `Spinner`            | `UIPickerView`         | `ComboBox`        |
| `DatePicker`     | `DatePickerDialog`   | `UIDatePicker`         | `CalendarDatePicker`|
| `CollectionView` | `RecyclerView`       | `UICollectionView`     | `ItemsControl`    |
| `WebView`        | `WebView`            | `WKWebView`            | `WebView2`        |

---

## 📚 O que cada nível cobre

### [🟢 Iniciante](./apostila_iniciante.md)
- Estrutura do projeto MAUI e `MauiProgram.cs`
- Layouts: `StackLayout`, `Grid`, `FlexLayout`
- Controles: `Label`, `Button`, `Entry`, `Image`, `Switch`, `Slider`, `Picker`
- Navegação com Shell (`GoToAsync`, `FlyoutItem`, `Tab`)
- `BindingContext` básico e data binding
- Ciclo de vida: `OnAppearing` / `OnDisappearing`
- Projeto prático: app de cadastro de produtos

### [🟡 Intermediário](./apostila_intermediario.md)
- MVVM com `CommunityToolkit.Mvvm`
- `[ObservableProperty]` e `[RelayCommand]` com Source Generators
- `CollectionView` com `DataTemplate`, `GridItemsLayout` e `EmptyView`
- Navegação com parâmetros via `[QueryProperty]`
- DI completo no `MauiProgram.cs` com `AddHttpClient<T>`
- `HttpClient` para chamadas de API REST
- Diálogos: `DisplayAlert`, `DisplayPromptAsync`, `DisplayActionSheet`
- Projeto prático: catálogo de produtos com API

### [🔴 Avançado](./apostila_avancado.md)
- Controles customizados com `ContentView` e `BindableProperty`
- `Handlers` para personalizar controles nativos por plataforma
- `Behavior<T>` para comportamentos reutilizáveis
- `Triggers`, `DataTrigger`, `MultiTrigger` no XAML
- `ControlTemplate` para templates de UI reutilizáveis
- Background Services com `IHostedService`
- Push Notifications locais
- Checklist de performance mobile

---

## 🗺️ Quando usar cada nível

| Situação                                              | Nível recomendado  |
|-------------------------------------------------------|--------------------|
| Nunca fez um app mobile com .NET                      | 🟢 Iniciante       |
| Já tem a tela básica, quer MVVM e chamadas à API      | 🟡 Intermediário   |
| App em produção, precisa de controles customizados    | 🔴 Avançado        |

---

## ✅ Checklist de Performance Mobile

```
[ ] CollectionView (não ListView) para todas as listas dinâmicas
[ ] x:DataType nas DataTemplates (compiled bindings)
[ ] Images com HeightRequest/WidthRequest definidos
[ ] Evitar StackLayout aninhados — preferir Grid
[ ] Background Services com CancellationToken
[ ] OnAppearing: recarregar dados; OnDisappearing: pausar operações
[ ] Shell para toda a navegação (mais eficiente que NavigationPage)
[ ] Permissões solicitadas apenas quando necessárias
[ ] Splash Screen para inicialização de serviços pesados
```

---

## 📁 Arquivos deste Módulo

| Arquivo                      | Conteúdo                                          |
|------------------------------|---------------------------------------------------|
| `apostila_iniciante.md`      | Layouts, controles, Shell, ciclo de vida          |
| `apostila_intermediario.md`  | MVVM, CollectionView, DI, HttpClient, Dialogs     |
| `apostila_avancado.md`       | Controles customizados, Handlers, Background      |
| `exercicios.md`              | Exercícios práticos progressivos                  |

---

## 🔗 Links Úteis

- [Documentação oficial .NET MAUI](https://learn.microsoft.com/dotnet/maui/)
- [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/)
- [.NET MAUI Community Toolkit](https://learn.microsoft.com/dotnet/communitytoolkit/maui/)
- [Plugin.LocalNotification](https://github.com/thudugala/Plugin.LocalNotification)
