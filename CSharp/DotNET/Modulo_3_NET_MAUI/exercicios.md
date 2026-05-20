# Módulo 3: Aplicativos Multiplataforma com .NET MAUI - Exercícios

Todos os exercícios devem ser desenvolvidos criando páginas e componentes com XAML e C# code-behind no .NET MAUI.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar a declaração de interfaces com XAML, manipulação de propriedades visuais e eventos básicos.

1. **Minha Primeira Tela**: Crie uma página MAUI que exiba um `Label` com `"Minha primeira tela no .NET MAUI"`, um tamanho de fonte destacado (ex: 24) e cor de texto customizada.
2. **Botão de Ação**: Crie uma tela contendo um `Button` e um `Label`. Ao clicar no botão, mude o texto do `Label` para `"Botão pressionado!"`.
3. **Conversor de Texto**: Crie um campo `Entry` e um `Label`. Conforme o usuário digita no `Entry`, exiba o texto em letras maiúsculas no `Label` (use o evento `TextChanged`).
4. **Layout Simples**: Crie uma tela utilizando `VerticalStackLayout` contendo: um título, uma imagem centralizada e um botão de ação no rodapé da página.
5. **Ajuste de Brilho Fictício**: Insira um componente `Slider` de 0 a 100 e um `Label`. Mostre dinamicamente o valor selecionado do Slider no `Label`.
6. **Interruptor de Modo**: Crie um controle do tipo `Switch` e associe-o a um `Label`. Ao ligar ou desligar o Switch, exiba `"Ativo"` ou `"Inativo"` no texto.
7. **Formulário de Cadastro**: Crie campos para Nome, E-mail e Telefone. Adicione um botão "Cadastrar" que valide se os campos foram digitados. Ao clicar, exiba um pop-up de sucesso (`DisplayAlert`).
8. **Mapeando Cliques de Cores**: Adicione 3 botões em uma linha (`HorizontalStackLayout`), cada um com a cor de fundo correspondente a uma cor primária. Ao clicar, mude a cor do texto do Label principal da tela para a cor correspondente.
9. **Componente de Imagem Local**: Adicione um controle `Image` à sua interface e configure-o para carregar um ícone de imagem localizado na pasta compartilhada `Resources/Images`.
10. **Pop-up de Confirmação**: Crie um botão "Excluir". Ao ser clicado, deve exibir um `DisplayAlert` com opções de "Sim" e "Não", e exibir no terminal a resposta escolhida pelo usuário.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Integrar navegação entre telas, utilizar o componente Grid, instanciar HttpClient e trabalhar com APIs de sensores.

11. **Calculadora com Grid**: Crie uma interface de calculadora usando o layout `Grid` do XAML, distribuindo botões de números e operadores em uma grade de 4 colunas e 5 linhas.
12. **Navegação de Telas**: Crie duas páginas no MAUI (`PaginaPrincipal` e `PaginaDetalhes`). Crie um botão na primeira página que navegue para a segunda usando `Navigation.PushAsync()`. Crie um botão de retorno.
13. **Passagem de Parâmetros na Navegação**: No exercício anterior, passe uma string digitada no Entry da `PaginaPrincipal` para o construtor da `PaginaDetalhes` e exiba o texto na tela de destino.
14. **Consumidor de API Cep**: Crie um formulário no MAUI que receba um CEP. Ao clicar no botão "Buscar", faça uma requisição HTTP assíncrona usando `HttpClient` e exiba Cidade, Bairro e Rua nos labels da tela.
15. **Verificador de Rede**: Use a API Essentials `Connectivity`. Ao abrir a tela, verifique o status da internet. Exiba um banner ou label informativo: `"Você está conectado à internet"` ou `"Sem conexão. Verifique suas redes."`.
16. **Compartilhador de Texto**: Crie um Entry e um Button no MAUI. Use a API Essentials `Share` para abrir a caixa de compartilhamento nativa do sistema operacional (Android/iOS) enviando o texto digitado.
17. **Lista de Tarefas em Memória (MAUI)**: Crie uma tela contendo um Entry e um Button para adicionar tarefas, e um componente `CollectionView` para exibir a lista. Permita adicionar novos itens dinamicamente à tela usando `ObservableCollection<string>`.
18. **Componente ActivityIndicator**: Na chamada de CEP (exercício 14), insira um `ActivityIndicator`. Deixe-o ativo (`IsRunning="True"`) enquanto a chamada assíncrona da API estiver processando e oculte-o no término da requisição.
19. **Navegação por Abas (TabbedPage)**: Configure a inicialização do seu app MAUI usando uma `TabbedPage`. Crie 3 abas independentes, cada uma contendo uma tela funcional diferente desenvolvida por você.
20. **Formatador de CPF no Entry**: Crie um Entry para CPF. Use a lógica de eventos do MAUI para formatar dinamicamente o CPF no padrão `XXX.XXX.XXX-XX` conforme o usuário digita na tela.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver lógicas nativas integradas ao hardware, gerenciar o ciclo de vida do aplicativo, criar elementos visuais complexos baseados em estado de rede e banco local.

21. **Localizador Geográfico (GPS)**: Crie um aplicativo de geolocalização. O usuário clica em "Obter Localização". Peça permissão de GPS nativa. Caso aprovado, use a API Essentials `Geolocation` para exibir latitude, longitude e precisão atual na tela em tempo real.
22. **Lista Avançada com Refresh e Delete (SwipeView)**: Crie uma lista de contatos usando `CollectionView`. Adicione suporte a atualizar puxando para baixo (`Pull to Refresh`) e envolva cada item da lista em um `SwipeView` contendo um botão de excluir rápido ao arrastar para a esquerda.
23. **Reprodutor de Som Local**: Pesquise sobre bibliotecas de áudio para o .NET MAUI (como `Plugin.Maui.Audio`). Crie uma página simples que carregue um arquivo de som wav/mp3 das pastas de recursos e forneça botões de tocar, pausar e controlar o volume via Slider.
24. **Tema Dinâmico (Claro/Escuro)**: Use o suporte a AppTheme do .NET MAUI no XAML. Crie recursos de estilo que alterem as cores do aplicativo automaticamente de acordo com o tema preferido do sistema operacional do smartphone (Claro/Escuro).
25. **Cache Local de Imagens**: Crie uma CollectionView que carregue imagens da web. Configure a propriedade de cache do elemento `Image` no XAML para salvar localmente na memória do telefone para que as fotos carreguem instantaneamente em execuções seguintes offline.
26. **Formulário de Imagem com Câmera**: Desenvolva uma tela que permita ao usuário capturar uma foto usando a câmera do telefone através do serviço Essentials `MediaPicker`. Exiba a imagem capturada em um controle `Image` da página do app.
27. **Leitor de Código de Barras / QR Code**: Instale a biblioteca Nuget `ZXing.Net.Maui`. Configure uma câmera leitora de QR Code na tela. Ao identificar um código, pare a câmera, emita um bip de áudio e exiba o link ou texto descriptografado do QR Code na tela.
28. **Salvamento de Estado de Ciclo de Vida**: Use os métodos de ciclo de vida globais da classe `App.xaml.cs` (`OnSleep` e `OnResume`). Salve o texto digitado em um Entry temporariamente no armazenamento local quando o aplicativo for minimizado para segundo plano, e recupere o texto quando o app for aberto novamente.
29. **Painel Dinâmico de Progresso de Upload**: Crie um simulador de envio de arquivos grandes para uma API. Use o componente `ProgressBar` do MAUI. Ao clicar no botão, atualize a barra de progresso de 0% a 100% de forma assíncrona baseando-se em eventos de bytes enviados.
30. **App com Banco de Dados Local SQLite**: Integre o pacote Nuget `sqlite-net-pcl` no projeto MAUI. Crie uma classe de banco de dados local. Desenvolva uma tela de Notas Rápidas que permita criar, listar e remover anotações diretamente de um arquivo de banco de dados SQLite salvo no diretório interno do aplicativo do celular.
