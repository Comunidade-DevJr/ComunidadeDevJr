# Apostila Módulo 5: Python Avançado e Bibliotecas CLI Profissionais

Chegamos ao último nível. Se você chegou até aqui entendendo bem POO e manipulação de arquivos, você já é um programador de verdade. Neste módulo, vamos aprender os "truques de mágica" sintáticos do Python, como conectar seus scripts à internet e como fazer o seu programa de terminal parecer um software profissional bonito e interativo.

---

## 1. O Açúcar Sintático (Decoradores)

Imagine que você quer calcular quanto tempo suas funções demoram para rodar. Em vez de ficar alterando todas as suas 50 funções uma por uma adicionando código de cronômetro, você cria uma função "Envoltório" (Wrapper). Isso é um Decorador.

```python
import time

# O Decorador é uma função que recebe outra função como argumento
def cronometro(funcao_original):
    # O wrapper é a função real que vai ser executada no lugar da original
    def wrapper(*args, **kwargs):
        inicio = time.time()
        
        # Executa a função que foi passada
        resultado = funcao_original(*args, **kwargs) 
        
        fim = time.time()
        print(f"A função {funcao_original.__name__} demorou {fim - inicio:.4f}s")
        return resultado
    return wrapper

# Aplicando o decorador usando a sintaxe de @
@cronometro
def operacao_pesada():
    print("Processando...")
    time.sleep(2) # Simula lentidão

# Quando eu chamo, ele na verdade roda o 'wrapper' mágico ali de cima
operacao_pesada() 
```

---

## 2. Consumo de APIs HTTP (`requests`)

A biblioteca mais famosa do universo Python. Para conversar com a web de forma **síncrona** (no terminal puro, não precisamos do aiohttp assíncrono dos Bots, pois aqui o script roda linha por linha para um único usuário).

Instalação: `pip install requests`

```python
import requests

url = "https://viacep.com.br/ws/01001000/json/"

# 1. Fazendo o GET
resposta = requests.get(url)

# 2. Avaliando se deu erro de conexão (ex: Erro 404)
if resposta.status_code == 200:
    # 3. Transforma o resultado (texto cru) em um Dicionário Python
    dados = resposta.json()
    print(f"Logradouro: {dados['logradouro']}")
    print(f"Bairro: {dados['bairro']}")
else:
    print("Erro ao consultar CEP.")
```

---

## 3. Comandos Nativos de Terminal (`argparse`)

Sabe quando você roda algo no terminal tipo `python script.py --help` ou `git commit -m "mensagem"`? O Python possui a biblioteca embutida `argparse` que lê essas palavras enviadas pelo usuário antes mesmo do programa iniciar.

```python
import argparse

# 1. Cria o analisador de argumentos
parser = argparse.ArgumentParser(description='Script para gerar senhas no terminal.')

# 2. Define os argumentos esperados
# -t ou --tamanho (Argumento longo e curto)
parser.add_argument('-t', '--tamanho', type=int, help='Tamanho da senha a gerar', default=8)
# Argumento do tipo "Flag" booleano (se existir, é True)
parser.add_argument('-n', '--numeros', action='store_true', help='Incluir números na senha')

# 3. Captura o que o usuário digitou
args = parser.parse_args()

print(f"Gerando senha de tamanho {args.tamanho}...")
if args.numeros:
    print("Com números incluídos!")
```
Se o usuário rodar no terminal: `python main.py -t 12 -n`
O script já entende o que ele quer fazer, sem precisar daqueles menus feios com `input("Digite 1 para X")`.

---

## 4. Deixando o CLI Lindo com a Biblioteca `Rich`

O terminal preto e branco assusta as pessoas normais. A biblioteca `Rich` muda as regras do jogo.

Instalação: `pip install rich`

```python
from rich.console import Console
from rich.table import Table
from rich.progress import track
import time

console = Console()

# Print com cores e marcação (Estilo Markdown/HTML)
console.print("Isso é [bold red]CRÍTICO[/bold red] e isso é [green]SUCESSO[/green]!")

# Tabelas elegantes
tabela = Table(title="Lista de Funcionários")
tabela.add_column("Nome", justify="left", style="cyan")
tabela.add_column("Salário", justify="right", style="green")

tabela.add_row("João Silva", "R$ 5000")
tabela.add_row("Maria Souza", "R$ 8000")

console.print(tabela)

# Barras de Progresso incrivelmente fáceis para loops longos
for _ in track(range(10), description="Baixando dados..."):
    time.sleep(0.5)

console.print("[bold green]Tudo finalizado![/]")
```

### O Último Degrau

O conhecimento purista do Python acaba por aqui. Daqui para frente, não é mais sobre "aprender Python", mas sim "Aprender Ecossistemas do Python". 
Se for para Dados, você vai importar o `Pandas` e tudo parecerá novo. Se for para Bots, usará o `discord.py` ou `Selenium`. Se for web, usará o `Django` ou `FastAPI`.

Mas o esqueleto de todos eles (A POO, os Decoradores, os Dicionários, o Try-Except e os Requests) **será exatamente o mesmo que você aprendeu nestas 5 apostilas.** Use os projetos finais para solidificar!
