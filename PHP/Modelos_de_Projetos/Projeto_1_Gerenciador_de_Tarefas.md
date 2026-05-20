# Projeto 1: TaskMaster PHP (Gerenciador de Tarefas CLI)

O objetivo deste projeto é construir uma ferramenta de linha de comando (CLI) profissional para gerenciar tarefas, utilizando persistência em arquivo JSON. O foco é evitar menus interativos lentos (com `readline`) e passar a usar argumentos diretos de terminal (como `argv`).

## Requisitos Core

### 1. Comandos Diretos de Terminal (Via $argv)
Seu script `tarefas.php` deve aceitar argumentos de linha de comando. A execução deve seguir este padrão:
-   `php tarefas.php add "Estudar POO em PHP"`
-   `php tarefas.php listar`
-   `php tarefas.php completar 1` (onde 1 é o ID da tarefa)
-   `php tarefas.php remover 1`

### 2. A Classe Gerenciadora (Orientada a Objetos)
Crie uma classe `GerenciadorTarefas`. 
-   Ao ser instanciada (`__construct`), ela deve verificar se o arquivo `tarefas.json` existe. Se não existir, deve criá-lo com uma lista vazia `[]`. Se existir, deve carregar o conteúdo na memória.
-   Deve possuir métodos públicos como: `adicionar(string $descricao): void`, `listar(): array`, `completar(int $id): bool`, e `remover(int $id): bool`.
-   Um método privado `salvar(): void` deve ser chamado sempre que a lista de tarefas sofrer alterações, convertendo o array de volta para JSON e escrevendo no arquivo.

### 3. Estrutura do JSON
O arquivo `tarefas.json` deve seguir esta estrutura:
```json
[
    {
        "id": 1,
        "descricao": "Estudar POO em PHP",
        "status": "pendente",
        "criado_em": "2026-05-20 14:00:00"
    }
]
```

### 4. Interface Visual do Terminal
Na listagem das tarefas:
-   Use formatação simples. Se a tarefa estiver pendente, exiba `[ ]` e o ID/descrição. Se estiver concluída, exiba `[x]`.
-   Se o PHP estiver rodando em um terminal compatível (como bash/zsh/CMD moderno), experimente adicionar códigos de cores ANSI (ex: `\e[32m` para verde e `\e[31m` para vermelho) para colorir o `[x]` ou o `[ ]`.

---

## Dicas de Implementação
-   **Controle de Argumentos:** Use a variável global do PHP `$argv` para capturar a ação. `$argv[0]` é o nome do script, `$argv[1]` é a ação (`add`, `listar`, etc.) e `$argv[2]` é o valor complementar.
-   **Geração de IDs:** Não use o índice do array como ID (pois se você remover o item 0, o item 1 assume a posição 0 e os IDs mudam). Calcule o ID descobrindo o maior ID existente na lista, somando +1.
-   **Datas:** Use a função `date('Y-m-d H:i:s')` para salvar a data de criação.
