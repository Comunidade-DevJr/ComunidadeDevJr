# Módulo 2 — Blazor Fundamentos: Índice e Guia de Navegação

> **Trilha .NET Web & Mobile** | Módulo 2 de 6  
> Crie interfaces web interativas com C# usando Blazor

---

## 🎯 Objetivo do Módulo

Ao final deste módulo, você será capaz de criar aplicações web completas com Blazor, incluindo componentes reutilizáveis, formulários com validação, navegação entre páginas e integração com APIs — tudo em C#.

---

## 📊 Tabela Comparativa: Blazor WASM vs Server vs Hybrid

| Característica       | 🖥️ Blazor Server      | 🌐 Blazor WASM          | 📱 Blazor Hybrid       |
|----------------------|------------------------|--------------------------|------------------------|
| **Onde roda o C#**   | Servidor ASP.NET Core  | Navegador (WebAssembly)  | Nativo (.NET MAUI)     |
| **Latência de UI**   | Depende da rede        | Nenhuma (local)          | Nenhuma (local)        |
| **Payload inicial**  | Pequeno (~200KB)       | Grande (~5-10MB)         | Não se aplica          |
| **Funciona offline** | ❌ Não                 | ✅ Sim (PWA)             | ✅ Sim                 |
| **Acesso ao banco**  | ✅ Direto              | ❌ Apenas via API        | ✅ Direto              |
| **Segredo no código**| ✅ Servidor            | ❌ Exposto ao browser    | ✅ Dispositivo         |
| **Escalabilidade**   | Por conexão SignalR    | Ilimitada (client-side)  | Por instância          |
| **Deploy**           | Servidor/Container     | CDN/Azure Static Web     | App Store/MSIX         |
| **Melhor para**      | Apps corporativos, B2B | PWA público, SPA         | Desktop e mobile       |

### Quando usar cada um?

```
📋 Use Blazor SERVER quando:
   - Precisa de acesso direto ao banco de dados
   - Segurança é crítica (código não exposto)
   - App corporativo com usuários internos (boa rede)
   - Quer a menor complexidade de setup

🌐 Use Blazor WASM quando:
   - Quer funcionar offline (PWA)
   - Audience pública (não quer pagar por servidor)
   - Performance de UI é crítica (sem latência de rede)
   - Quer hospedar em CDN (custo baixo)

📱 Use Blazor HYBRID quando:
   - Desenvolvendo para desktop ou mobile
   - Quer compartilhar componentes entre web e app
   - App precisa de acesso a hardware (câmera, GPS, notificações)
```

---

## 🔗 Guia de Comunicação Entre Componentes

```
┌──────────────────────────────────────────────────────────────┐
│                    COMUNICAÇÃO EM BLAZOR                      │
├────────────────┬─────────────────────────────────────────────┤
│ PAI → FILHO    │ [Parameter] — passa dados para baixo        │
├────────────────┼─────────────────────────────────────────────┤
│ FILHO → PAI    │ EventCallback<T> — notifica o pai           │
├────────────────┼─────────────────────────────────────────────┤
│ AVÓS → NETOS   │ [CascadingParameter] — dados em cascata     │
├────────────────┼─────────────────────────────────────────────┤
│ QUALQUER → ANY │ Serviço injetado (INotificacaoService etc.)  │
├────────────────┼─────────────────────────────────────────────┤
│ REAL-TIME      │ SignalR Hub connection                       │
└────────────────┴─────────────────────────────────────────────┘
```

---

## 📚 O que cada nível cobre

### [🟢 Iniciante](./apostila_iniciante.md)
- Estrutura de um componente `.razor` e bloco `@code`
- Data binding bidirecional com `@bind`
- Eventos: `@onclick`, `@onkeydown`, `@onchange`, `@onmouseover`
- Parâmetros de componentes com `[Parameter]`
- Navegação com `NavigationManager`
- Renderização condicional (`@if`) e listas (`@foreach`)
- Projeto prático: catálogo de produtos com cartões

### [🟡 Intermediário](./apostila_intermediario.md)
- Ciclo de vida completo: `OnInitializedAsync`, `OnParametersSetAsync`, `OnAfterRenderAsync`, `Dispose`
- Comunicação pai→filho com parâmetros
- Comunicação filho→pai com `EventCallback<T>`
- `CascadingParameter` para dados globais (tema, usuário)
- `EditForm` com validação por Data Annotations
- Injeção de serviço com `@inject`
- `StateHasChanged()` e `InvokeAsync`
- Projeto prático: formulário de cadastro com filtros

### [🔴 Avançado](./apostila_avancado.md)
- `RenderFragment` e `ChildContent` (componentes com slots)
- `Virtualize` para listas de alto desempenho
- `IJSRuntime` e JSInterop (InvokeAsync, ElementReference)
- Módulos JS com `import()` lazy loading
- Componentes genéricos com `@typeparam`
- Diferenças de renderização: WASM vs Server vs Hybrid
- Integração direta com SignalR
- Otimização com `ShouldRender`
- Checklist de performance

---

## 🗺️ Quando usar cada nível

| Situação                                              | Nível recomendado  |
|-------------------------------------------------------|--------------------|
| Primeiro contato com Blazor                           | 🟢 Iniciante       |
| Já fez componentes simples, quer formulários e APIs   | 🟡 Intermediário   |
| Construindo app em produção, precisa de performance   | 🔴 Avançado        |

---

## 📋 Componentes Nativos do EditForm — Referência

| Componente              | Tipo HTML equivalente        | Tipo C# vinculado      |
|-------------------------|------------------------------|------------------------|
| `<InputText>`           | `<input type="text">`        | `string`               |
| `<InputNumber<T>>`      | `<input type="number">`      | `int`, `decimal`, etc. |
| `<InputDate<T>>`        | `<input type="date">`        | `DateTime`, `DateOnly` |
| `<InputCheckbox>`       | `<input type="checkbox">`    | `bool`                 |
| `<InputSelect<T>>`      | `<select>`                   | Qualquer tipo          |
| `<InputTextArea>`       | `<textarea>`                 | `string`               |
| `<InputFile>`           | `<input type="file">`        | `IBrowserFile`         |
| `<InputRadioGroup<T>>`  | `<input type="radio">`       | Qualquer tipo          |

---

## 📁 Arquivos deste Módulo

| Arquivo                      | Conteúdo                                          |
|------------------------------|---------------------------------------------------|
| `apostila_iniciante.md`      | Componentes, bind, eventos, parâmetros, navegação |
| `apostila_intermediario.md`  | Ciclo de vida, EventCallback, CascadingParam, Form|
| `apostila_avancado.md`       | RenderFragment, Virtualize, JSInterop, performance|
| `exercicios.md`              | Exercícios práticos com desafios progressivos     |

---

## 🔗 Links Úteis

- [Documentação oficial Blazor](https://learn.microsoft.com/aspnet/core/blazor/)
- [Blazor University (guia comunitário)](https://blazor-university.com/)
- [MudBlazor — biblioteca de componentes UI](https://mudblazor.com/)
- [Radzen Blazor Components](https://blazor.radzen.com/)
