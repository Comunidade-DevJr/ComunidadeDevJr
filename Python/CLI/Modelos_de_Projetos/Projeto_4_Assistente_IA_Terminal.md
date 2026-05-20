# Projeto 4: J.A.R.V.I.S (Assistente Pessoal Baseado em IA)

Esse não é um simples `input` que te responde. Aqui conectaremos o poder da Programação Orientada a Objetos com a API nativa da OpenAI (ou Ollama/Local) e o armazenamento de histórico.

## Requisitos Core

### 1. A Classe Inteligente
Crie uma Classe `AssistenteIA`. No construtor dela (`__init__`), você injeta a chave da API (ou carrega via `.env`) e inicializa uma Lista `self.historico = []`.

### 2. Conversa Contínua (Contexto)
Diferente dos tutoriais normais onde cada input cria uma nova sessão, seu CLI será um chat.
Sempre que você enviar a mensagem do usuário via `input()`, você anexa essa mensagem (Dicionário padrão `{"role": "user", "content": text}`) no seu array de histórico.
Você enviará o Histórico INTEIRO para a API no corpo da requisição POST (`requests.post`), e quando a IA responder, você anexa o dicionário dela de volta no histórico e imprime no terminal. Dessa forma, ela vai "lembrar" do seu nome se você disse na primeira mensagem.

### 3. Salvamento de Sessão (Memória Cache)
Sessões de ChatGPT custam tokens. E é triste você fechar o script e o seu bot esquecer de você no dia seguinte.
Crie dois comandos no terminal de prompt:
`> /salvar`: Executa um método da classe que faz o dump da Lista inteira de histórico num `conversa.json`.
`> /carregar`: Abre o json e recoloca ele no `self.historico`, fazendo a IA recuperar a "memória longa" da outra vez que vocês se falaram.

### 4. Cores do Diálogo
Você: [Texto normal ou cinza]
Assistente: [Apenas as falas dela vêm em um bloco azul forte usando o `Console` do pacote `Rich`, para clareza visual].

---
## Dicas
- Certifique-se de instruir (System Prompt) o modelo com o que ele é. (Ex: O primeiro elemento oculto do array histórico antes do usuário falar pode ser: `{"role": "system", "content": "Você é um assistente mal humorado de linha de comando"}`).
- Limites de memória: Strings de contexto infinito podem estourar a API. Crie um `if len(self.historico) > 20:`, cortando e apagando as falas mais antigas do começo do array para mantê-lo limpo e leve.
