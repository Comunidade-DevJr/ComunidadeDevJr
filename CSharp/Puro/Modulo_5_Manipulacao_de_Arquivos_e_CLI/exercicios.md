# Módulo 5: Manipulação de Arquivos, Exceções e CLI - Exercícios

Todos os exercícios devem ser desenvolvidos em C# utilizando recursos de persistência de dados, tratamento de erros e argumentos do terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar leitura e escrita de arquivos texto e tratamento de exceções básicas.

1. **Gravar Texto**: Crie um programa que leia uma frase digitada pelo usuário e grave em um arquivo chamado `mensagem.txt`.
2. **Ler Texto**: Crie um programa que leia o arquivo `mensagem.txt` gerado no exercício anterior e exiba o seu conteúdo no console. Se o arquivo não existir, exiba uma mensagem amigável sem quebrar o programa.
3. **Divisão Segura**: Peça dois números inteiros ao usuário. Tente dividi-los e exiba o resultado. Use um bloco `try-catch` para capturar a exceção de divisão por zero (`DivideByZeroException`) e exibir um aviso.
4. **Conversão Segura**: Peça para o usuário digitar uma data no console. Use `try-catch` para capturar erros de formatação na conversão usando `DateTime.Parse`.
5. **Adicionar Nomes**: Crie um programa que receba nomes digitados no terminal e os adicione ao final de um arquivo `nomes.txt`, um por linha, sem apagar o conteúdo anterior.
6. **Contar Linhas de Arquivo**: Desenvolva uma aplicação que leia um arquivo de texto e exiba quantas linhas ele possui.
7. **Argumento Simples**: Crie um programa de console. Se o usuário passar pelo menos um argumento via terminal, imprima `"Argumento recebido: [argumento]"`. Caso contrário, exiba `"Nenhum argumento informado."`.
8. **Captura Genérica**: Peça ao usuário que digite um número inteiro de 0 a 10. Force o programa a ler de um array de tamanho 3 na posição informada pelo usuário. Use `try-catch` para tratar a exceção `IndexOutOfRangeException` se o número digitado for maior que 2.
9. **Gerador de Log**: Escreva uma função que receba uma mensagem e adicione uma linha em um arquivo `log.txt` contendo a data e hora do evento e a mensagem.
10. **Excluir Arquivo**: Crie um programa que tente excluir o arquivo `mensagem.txt`. Verifique se o arquivo existe antes de tentar excluí-lo.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Exercitar a serialização de objetos para JSON, busca e filtragem em arquivos e processamento avançado de exceções.

11. **Salvar Objeto JSON**: Crie um `record` `Tarefa(int Id, string Descricao, bool Concluida)`. Instancie uma tarefa, serialize-a para JSON e salve em um arquivo `tarefa.json`.
12. **Ler Objeto JSON**: Leia o arquivo `tarefa.json`, deserialize-o de volta para o record `Tarefa` e exiba os detalhes do objeto no console.
13. **Lista de Tarefas JSON**: Crie uma lista com 3 tarefas. Serialize a lista inteira e grave em `lista_tarefas.json`. Em seguida, carregue a lista do arquivo e liste-a no console.
14. **Calculadora CLI via Args**: Crie uma ferramenta de terminal que execute operações matemáticas simples baseadas em argumentos:
    - Ex: `dotnet run -- somar 10 5` (retorna 15)
    - Ex: `dotnet run -- subtrair 10 5` (retorna 5)
15. **Busca de Palavra em Arquivo**: Crie um programa de console que receba o caminho de um arquivo de texto e uma palavra de busca. Exiba em quais linhas do arquivo a palavra pesquisada foi encontrada.
16. **Lançamento de Erro Personalizado**: Crie uma exceção personalizada `IdadeInvalidaException`. Crie um programa que receba a idade do usuário. Se a idade for menor que 0 ou maior que 120, lance a exceção.
17. **Cópia de Arquivo de Segurança**: Desenvolva uma ferramenta que copie o conteúdo de um arquivo de texto origem para um arquivo destino, mas apenas se o arquivo destino ainda não existir.
18. **Filtrar Dados de Arquivo**: Crie um arquivo contendo uma lista de notas (uma por linha). O programa deve ler o arquivo, ignorar valores que não sejam números (tratando o erro de conversão) e calcular a média dos válidos.
19. **Exportador CSV Simples**: Crie uma lista de objetos `Produto(string Nome, double Preco)`. Salve-os em um arquivo `produtos.csv` no formato `Nome;Preco`, uma linha para cada produto.
20. **Tratamento Multicatch**: Crie um bloco try que leia um número de um arquivo de texto e tente fazer uma divisão por esse número. Capture especificamente `FileNotFoundException`, `FormatException` (caso o arquivo não contenha um número válido) e `DivideByZeroException`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Criar aplicações de linha de comando robustas com menu de opções e persistência baseada em arquivos de dados complexos, integrando validações de fluxo de entrada e controle de erros.

21. **CRUD Completo CLI com JSON**: Crie um gerenciador de estoque simples. O programa deve receber argumentos CLI para gerenciar produtos salvos em um arquivo `estoque.json`.
    - `dotnet run -- add "[Nome]" [Quantidade] [Preco]` (insere um produto gerando ID incremental)
    - `dotnet run -- listar` (exibe todos os produtos em formato de tabela simples)
    - `dotnet run -- remover [ID]` (exclui o produto correspondente)
22. **Exceção de Validação de Dados**: Crie um sistema de cadastro de clientes em arquivos. Se o cliente tentar se cadastrar com um e-mail sem `@` ou um CPF com tamanho diferente de 11 dígitos, lance uma exceção customizada `ValidacaoDadosException`. Capture o erro no console exibindo o campo que falhou.
23. **Simulador de Rollback de Arquivo**: Crie um programa que edite um arquivo de banco de dados fictício em texto. Se ocorrer qualquer erro durante o processamento do texto, o programa deve restaurar o arquivo para o estado original (backup temporário), simulando uma transação segura.
24. **Localizador de Arquivos Duplicados**: Desenvolva uma ferramenta de linha de comando que receba o caminho de um diretório. O programa deve varrer todos os arquivos de texto (.txt) do diretório e identificar se existem arquivos com nomes diferentes mas com conteúdo idêntico.
25. **Compactador CLI Fictício**: Crie uma ferramenta que leia um arquivo de texto longo e gere um arquivo compactado `.zipf` (formato fictício) substituindo repetições de palavras por códigos numéricos indexados em um dicionário salvo na primeira linha.
26. **Importador Seguro de Dados**: Crie um programa que leia um arquivo CSV contendo dados de usuários (Nome, Idade, E-mail). Trate de forma independente a falha de cada linha (ex: idade inválida ou formato de texto corrompido), permitindo que o programa continue processando as linhas seguintes e salve os registros válidos em JSON.
27. **Monitor de Alterações de Arquivos**: Pesquise sobre a classe `FileSystemWatcher` do .NET. Escreva um programa de console que monitore uma pasta específica e exiba alertas em tempo real sempre que um arquivo for criado, modificado ou deletado dentro dela.
28. **Agendador de Tarefas com Cronograma**: Desenvolva uma ferramenta CLI que adicione tarefas com data e hora específicas em um arquivo JSON. Ao rodar o comando `dotnet run -- verificar`, o programa deve comparar a hora atual do sistema com a hora das tarefas e alertar quais estão atrasadas ou vencendo agora.
29. **Criptografia Simples de Arquivo (Cifra de César)**: Crie uma ferramenta de terminal que aceite argumentos para criptografar ou descriptografar um arquivo usando um deslocamento de caracteres informado.
    - Ex: `dotnet run -- criptografar dados.txt 3` (desloca cada caractere em 3 posições e salva)
    - Ex: `dotnet run -- descriptografar dados.txt 3` (reverte o processo)
30. **Analisador de Logs de Erro**: Crie um programa de console que leia um arquivo de logs de um servidor web (com milhares de linhas). Use LINQ para analisar o arquivo, descobrir e exibir quais erros (status HTTP 4XX ou 5XX) aconteceram mais vezes, agrupados por código de erro e por horário.
