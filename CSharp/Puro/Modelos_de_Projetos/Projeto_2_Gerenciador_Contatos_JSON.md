# Projeto 2: Gerenciador de Contatos JSON

O objetivo deste projeto é construir uma agenda de contatos completa de terminal (CRUD) com persistência de dados local em arquivo formato JSON (`contatos.json`).

## Requisitos Core

### 1. Modelo de Dados
Defina um `record` ou `class` chamada `Contato` com as seguintes informações:
- `Id` (int) - Identificador único incremental.
- `Nome` (string)
- `Telefone` (string)
- `Email` (string)
- `DataCriacao` (DateTime)

### 2. Comandos CLI Suportados
O programa deve aceitar as seguintes ações baseadas em argumentos:
- `dotnet run -- add "[Nome]" "[Telefone]" "[Email]"` (Cria o contato com ID automático e salva no arquivo).
- `dotnet run -- listar` (Exibe uma lista contendo todos os contatos. Caso a lista esteja vazia, exiba um aviso).
- `dotnet run -- buscar "[Nome ou Email]"` (Filtra contatos cujo nome ou e-mail contenham o texto buscado, ignorando maiúsculas e minúsculas).
- `dotnet run -- remover [ID]` (Remove o contato com o ID correspondente e salva o estado atualizado).

### 3. Persistência de Dados e JSON
- Ao iniciar a execução de qualquer comando, o script deve ler o arquivo `contatos.json`. Se o arquivo não existir, crie uma lista vazia e salve-a como `[]`.
- Ao terminar operações de alteração (`add` e `remover`), converta a lista de volta para JSON estruturado e grave no arquivo.
- Use `System.Text.Json` para serializar e deserializar os contatos, configurando `WriteIndented = true` para salvar o JSON de forma amigável para leitura humana.

---

## Dicas de Implementação
- **Geração de IDs Incrementais**: Para evitar conflitos de IDs ao deletar itens, calcule o novo ID buscando o maior ID atual na lista e somando +1. Se a lista estiver vazia, comece do 1.
- **Validação com Expressões Regulares**: Opcionalmente, utilize `System.Text.RegularExpressions` para garantir que o formato de telefone e de e-mail informados pelo usuário sejam válidos antes de salvá-los.
- **Exceções**: Proteja as operações de leitura e escrita de arquivos usando blocos `try-catch` para capturar possíveis erros de permissão de escrita ou corrupção no formato JSON.
