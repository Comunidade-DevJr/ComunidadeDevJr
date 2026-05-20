# Módulo 5: Python Avançado e Libs CLI - Exercícios

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Consumo de APIs e entendimento básico de geradores de terminal.

1. **ViaCEP Simples:** Usando a biblioteca `requests`, peça um CEP ao usuário, chame a API do ViaCEP e imprima o nome da Rua e da Cidade.
2. **Cotação Atual:** Conecte-se na API pública AwesomeAPI (ex: `https://economia.awesomeapi.com.br/last/USD-BRL`) e mostre no terminal o valor de conversão atual do Dólar para Real.
3. **Download de Arquivo Raw:** Faça um request do tipo `.get()` na URL direta (raw) de uma imagem ou arquivo PDF da internet. Em vez de ler `.json()`, pegue o conteúdo `.content` (binário) e salve localmente usando `open('foto.jpg', 'wb')` (Write Binary).
4. **Gerador (yield) Simples:** Crie uma função que `yield` números pares infinitamente a partir de 0. Num laço `while`, mande imprimir chamando o `next()` dessa função a cada Enter (input) que o usuário der.
5. **Argparse de Saudação:** Usando a lib nativa `argparse`, crie um script que receba dois argumentos ao ser chamado: `--nome` e `--idade`. Ele não deve ter `input()`. Se rodar `python script.py --nome Ana --idade 20`, deve printar a saudação.
6. **Módulo sys.argv:** Faça o mesmo exercício de cima, mas sem o `argparse`. Use a lista mais pura do python que captura argumentos do sistema chamada `sys.argv`. (Dica: o argumento 0 é o próprio nome do arquivo).
7. **Rich Print Básico:** Instale a biblioteca `Rich`. Crie um programa que faça 3 prints: Um aviso de Perigo (fundo vermelho), um Sucesso (verde bold), e um Informativo (azul).
8. **Expressões Regulares Básico (Regex):** Importe o módulo embutido `re`. Crie uma string de e-mail maluco `"Meu e-mail é carlos123@gmail.com, manda lá"`. Use `re.search()` com um padrão regex para extrair e printar somente a parte do e-mail de dentro da frase.
9. **Rich Table:** Usando o `Rich`, crie uma tabela 3x3 e a preencha manualmente com dados falsos só para visualizar o layout bonitão no terminal.
10. **Tratamento Timeout Requests:** Se a internet do usuário cair, o `.get()` do requests vai congelar o programa. Use `try...except requests.exceptions.Timeout` ou `ConnectionError` para tratar a falta de internet com uma mensagem elegante.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Integração completa entre dados locais e nuvem, decoradores e uso pleno de bibliotecas visuais de terminal.

11. **Autenticação em APIs:** Busque por uma API (ex: TMDB de Filmes) que precise de Header ou Token de API (`api_key`). Envie esse header e faça uma pesquisa de filme. Imprima a sinopse dele.
12. **O Decorador de Logs:** Crie um decorador `@log_acao` que você pode colocar acima de qualquer função. Ao ser chamada, a função original faz o seu trabalho em silêncio, mas o Decorador abre um arquivo `auditoria.txt` e insere qual função rodou, com quais argumentos, e a hora exata.
13. **Decorador de Repetição (Retry):** A internet falha. Crie um decorador `@retry(3)` que, se a função falhar com alguma Exception (ex: num Request de URL inválida), ele tenta rodar ela de novo. Ele só joga o erro na cara do usuário se falhar 3 vezes consecutivas.
14. **Web Scraping Básico (BeautifulSoup):** Muitas vezes o site não tem API oficial pronta. Use `requests` numa página normal (como o Wikipedia) para pegar o HTML inteiro. Use a lib `BeautifulSoup4` para extrair apenas a primeira tag `<h1>` (título principal) do site.
15. **Rich Progress Bar c/ Download:** Usando o `track` ou `Progress` do `Rich`, crie um simulador de download. Ele não baixa de verdade, mas faz um laço iterando 100 vezes com 0.05 segundos de `time.sleep`, e a barra colorida avança na tela.
16. **API de Tradução e OOP:** Crie uma classe `Tradutor`. No `__init__`, se quiser, insira a chave da API do DeepL (ou simule sem chave usando libraries obscuras como googletrans). Crie o método `.traduzir(texto, alvo)` que chama a API e retorna a string polida.
17. **Criptografia Simétrica (Fernet):** Ninguém gosta de senha pura. Usando a biblioteca externa `cryptography` (Fernet), crie uma função que leia o conteúdo sigiloso de um `.txt`, criptografe-o e sobrescreva. Faça o inverso depois.
18. **Prompt Avançado c/ Inquirer:** Bibliotecas como `questionary` ou `InquirerPy` dão aquele charme onde você seleciona as opções com as *Setinhas do Teclado* ⬆️⬇️ em vez de digitar números. Refaça um menu simples implementando elas.
19. **Threads Básicas (Execução Paralela):** Um requests pra uma API lenta demora 3 segundos. Se pedir 5 diferentes, demora 15 segundos no modo síncrono. Usando a biblioteca nativa `threading`, faça os 5 requests começarem exatamente ao mesmo tempo, finalizando o script inteiro em ~3 segundos!
20. **Formatador de Código (Flake8 / Black):** (Prática de ferramenta). Crie um arquivo python com a indentação nojenta e os nomes todos feios. Instale o pacote `black` e rode no terminal `black meu_arquivo.py`. Veja ele corrigir seu código inteirinho pra seguir os padrões da PEP8.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Arquiteturas complexas e profissionais (Scraping agressivo, SQLite embarcado + ORMs nativos como SQLAlchemy e Automação Desktop/Web).

21. **Selenium Básico (Automação Web):** Tem hora que Requests não adianta porque o site exige rodar JavaScript para carregar o conteúdo (ex: Instagram). Baixe a biblioteca `Selenium`. Crie um script python que literalmente abre o Google Chrome invisível, clica sozinho e pega o texto da tela.
22. **O CLI Robusto com Click:** A biblioteca de linha de comando `Click` é tida como o novo padrão da indústria por cima do `argparse`. Crie um script (Command) e passe nele os Decoradores `@click.command()` e `@click.option('--porta')`. Se o cara não digitar a porta, o framework cuidará de pedir.
23. **FastAPI (Iniciante):** Seu script Python agora não quer buscar dados, ele quer SERVE dados. Usando a lib `FastAPI` e o servidor `uvicorn` num arquivo único de 10 linhas, crie uma rota `GET /ola` que retorne um `{"mensagem": "Oi da minha propria API!"}` num IP local, e teste acessando no seu navegador.
24. **PyAutoGUI (Automação de Desktop):** O script interage não com a web, mas com seu Windows/Linux. Crie um script que (cuidado) dá um `sleep` de 5 segundos pra você colocar o mouse sobre um campo de formulário e a biblioteca vai usar o mouse sozinha para clicar e seu teclado sozinho para digitar `Olá mundo`.
25. **PyInstaller (Gerando o executável):** Como eu mando meu script pra um amigo que não tem Python instalado e não sabe abrir o terminal? Instale o `pyinstaller`. Execute o comando de compilação apontando para seu `main.py` para gerar um `.exe` portátil do seu programa CLI!
26. **PyTest e Fixtures:** Testar o código apertando Enter 500 vezes cansa. Crie um arquivo solto com uma lógica de calculadora ou banco. Noutro arquivo `testes.py`, usando a lib `pytest`, escreva 5 funções de teste com `assert resultado == esperado`. Rode o comando `pytest` no terminal para ele testar seu código milissegundo a milissegundo.
27. **SQLAlchemy Leve:** Já vimos SQL no SQLite e vimos POO. Agora junte os dois. Instale o `SQLAlchemy`. Crie uma classe modelo de `Usuario` estendida da Base declarativa. O SQLAlchemy converterá essa Classe em uma Tabela SQLite real e suas instâncias serão linhas, sem você escrever uma única linha de código SQL (Ex: `db.add(Usuario(nome='Zezinho'))`).
28. **Metaclasses (Somente Leitura):** Pesquise o que é uma Metaclass em Python (o tipo que cria as classes). Crie uma pequena Metaclass `Singleton` e associe a uma de suas classes normais para garantir que o sistema não consiga instanciar a mesma classe duas vezes na memória ao mesmo tempo (Padrão Singleton de Projeto).
29. **Rich Live Updates:** O terminal não precisa ser de imprimir uma vez só. Use o painel `Live` da biblioteca `Rich` num loop `while` infinito (consumindo APIs de cotações a cada 5 segundos) e atualizando uma Tabela que permanece parada sempre no mesmo lugar visual da sua tela de terminal, como se fosse um painel de ações de WallStreet.
30. **Projeto de Integração "Chat do Terminal":** Usando sockets nativos (`import socket`), threading e CLI. Crie o arquivo `servidor.py` e o `cliente.py`. Ponha os dois para rodar em terminais diferentes na mesma máquina. Use `input` no Cliente para enviar bytes de rede e imprima do outro lado no Servidor! Você acabou de reinventar o Discord primitivo no seu prompt.
