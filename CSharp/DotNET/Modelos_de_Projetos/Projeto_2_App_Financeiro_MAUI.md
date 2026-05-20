# Projeto 2: App Financeiro Multiplataforma (MAUI)

O objetivo deste projeto é construir um aplicativo móvel e desktop multiplataforma usando **.NET MAUI** para auxiliar no controle de finanças pessoais. O aplicativo salvará as informações localmente no celular ou computador do usuário usando um banco de dados **SQLite** embarcado.

## Requisitos Core

### 1. Modelo de Transação
Crie uma classe `TransacaoFinanceira` com as propriedades:
- `Id` (int - Chave Primária incremental do SQLite).
- `Descricao` (string - Ex: "Almoço", "Salário").
- `Valor` (decimal - Valor positivo para receitas e negativo para despesas).
- `Data` (DateTime).
- `Categoria` (string - Ex: "Alimentação", "Trabalho", "Lazer").

### 2. Telas do Aplicativo
- **Dashboard Principal**: Exibe no cabeçalho o saldo geral consolidado (soma de todas as transações), o total de receitas e o total de despesas do mês corrente. Exibe uma lista (`CollectionView`) contendo as transações mais recentes.
- **Formulário de Nova Transação**: Uma tela ou modal contendo campos para digitar a descrição, o valor (positivo/negativo), a data e selecionar uma categoria em um Picker. Ao salvar, grava no banco SQLite e retorna para a página principal atualizando os dados.

### 3. Persistência SQLite Nativa
- Adicione o pacote Nuget `sqlite-net-pcl` no seu projeto MAUI.
- Crie uma classe auxiliar `BancoDadosFinanceiro` que inicialize a conexão de forma assíncrona, crie a tabela de transações e implemente métodos para:
  - `SalvarTransacaoAsync(TransacaoFinanceira transacao)` (Insere ou atualiza).
  - `ObterTransacoesAsync()` (Retorna todas as transações ordenadas pela data mais recente).
  - `DeletarTransacaoAsync(TransacaoFinanceira transacao)`.

### 4. Recursos de Hardware e Segurança
- Use a API Essentials `Connectivity` para exibir um aviso no rodapé da página principal caso o usuário fique offline, alertando que o app continuará funcionando normalmente com os dados locais.
- Utilize pop-ups nativos (`DisplayAlert`) para confirmar a exclusão de transações ao arrastar um item da lista para o lado (utilizando `SwipeView`).

---

## Dicas de Implementação
- **Caminho do Banco de Dados**: No MAUI, o caminho do arquivo SQLite deve ser configurado utilizando o diretório local de dados do aplicativo:
  ```csharp
  string caminhoBanco = Path.Combine(FileSystem.AppDataDirectory, "financas.db3");
  ```
- **Interface Bonita**: Utilize estilos CSS locais ou recursos do XAML do MAUI para colorir valores positivos de receitas em verde e valores negativos de despesas em vermelho, facilitando a legibilidade.
