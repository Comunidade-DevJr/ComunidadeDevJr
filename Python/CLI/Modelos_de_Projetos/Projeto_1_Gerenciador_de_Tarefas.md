# Projeto 1: TaskMaster (Gerenciador de Tarefas CLI)

O clássico de entrada em qualquer linguagem, mas construído de forma profissional. O objetivo aqui não é usar o terminal só com `input()`, mas usar `argparse` para criar comandos de sistema (como o git) e manter a persistência perfeita em `.json`.

## Requisitos Core

### 1. Comandos Nativos (Via sys.argv ou argparse)
Seu script `tarefas.py` não deve abrir um menu `[1] Adicionar`. Ele deve ser executado da seguinte maneira no terminal:
- `python tarefas.py add "Lavar a louça"`
- `python tarefas.py listar`
- `python tarefas.py completar 1` (Onde 1 é o ID da tarefa)
- `python tarefas.py remover 1`

### 2. A Classe Gerenciadora
Crie uma classe `GerenciadorTarefas`. Quando ela inicializar (`__init__`), ela deve carregar o conteúdo de `data.json` na memória.
Ela terá métodos isolados como `adicionar_tarefa(descricao)`, `listar_tarefas()` e `salvar_banco()`.

### 3. O Formato do JSON
Seu banco de dados deve ser uma lista de dicionários salvos, estruturada assim:
```json
[
    {
        "id": 1,
        "descricao": "Lavar a louça",
        "status": "pendente",
        "criado_em": "2026-05-11 10:00:00"
    }
]
```

### 4. Retorno Visual
Na listagem (`listar`), use cores. Se a tarefa estiver pendente, exiba um `[ ]` em vermelho. Se estiver completa, exiba um `[x]` em verde. 

---
## Dicas
- Se a pessoa rodar o script sem argumentos (só `python tarefas.py`), exiba um *help* personalizado explicando como usar as flags de adição e remoção.
- Como lidar com IDs? Ao adicionar, o sistema busca na lista o maior ID existente, soma 1 e atribui à nova tarefa. Não use o índice da lista como ID, pois a lista encolhe quando algo é removido.
