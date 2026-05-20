# Módulo 4: LINQ e C# Moderno - Exercícios

Todos os exercícios devem ser desenvolvidos em C# utilizando recursos modernos (C# 10+) e LINQ, executando os programas pelo terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar expressões lambda simples, ações (`Action`), funções (`Func`) e operadores básicos de LINQ.

1. **Lambda Quadrado**: Crie um delegado do tipo `Func<double, double>` usando expressão lambda que calcule o quadrado de um número. Teste-o no terminal.
2. **Action de Log**: Crie um delegado do tipo `Action<string>` que receba um texto e o exiba no terminal no formato: `"[LOG - [HoraAtual]]: [Mensagem]"`.
3. **Filtro de Pares com LINQ**: Dada a lista `{ 1, 4, 7, 10, 15, 18, 22, 25 }`, use o método LINQ `Where` para filtrar apenas os números pares e exiba o resultado.
4. **Mapeamento de Nomes**: Dada uma lista de nomes (`List<string>`), use o método LINQ `Select` para converter todos os nomes para letras maiúsculas e exiba a lista resultante.
5. **Busca por Condição**: Crie uma lista de inteiros de 1 a 20. Use o LINQ `FirstOrDefault` para encontrar o primeiro número maior do que 12 que seja múltiplo de 3.
6. **Ordenação Simples**: Crie uma lista de nomes de cidades. Ordene-a em ordem alfabética decrescente usando `OrderByDescending` e exiba o resultado.
7. **Record Carro**: Crie um `record` posicional `CarroDto(string Marca, string Modelo, int Ano)`. Instancie dois carros com dados idênticos e compare-os usando `==` demonstrando que a comparação é por valor.
8. **Operador Null-Coalescing**: Crie uma variável `string? nome = null;`. Imprima a variável na tela usando o operador `??` para exibir a palavra `"Visitante"` caso ela seja nula.
9. **Contagem Condicional**: Crie uma lista de notas de alunos (decimais). Use o LINQ `Count` para obter a quantidade de alunos aprovados (nota maior ou igual a 7.0).
10. **Record Estudante**: Crie um `record` `Estudante(string Nome, double Nota)`. Instancie um objeto e use a instrução `with` para criar uma cópia dele alterando apenas a nota.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Combinar múltiplos operadores LINQ (encadeamento), utilizar records em coleções, lidar com nulos de forma segura e implementar expressões switch avançadas.

11. **Filtrar e Ordenar Produtos**: Crie um `record` `Produto(string Nome, decimal Preco, string Categoria)`. Crie uma lista de produtos. Use LINQ para obter todos os produtos da categoria "Eletrônicos" com preço maior que R$ 100,00, ordenados do mais barato ao mais caro.
12. **Média de Notas com LINQ**: Crie uma lista de objetos `Estudante(string Nome, double Nota)`. Use o LINQ `Average` para calcular a média de notas da turma inteira e o LINQ `Max` para descobrir a maior nota.
13. **Verificar Todos e Qualquer**: Dada uma lista de produtos, use o LINQ `All` para verificar se todos custam mais de R$ 5,00. Use `Any` para verificar se há algum produto custando mais de R$ 1.000,00.
14. **Pattern Matching de Impostos**: Crie um método que receba um objeto de uma classe `Produto`. Usando a expressão `switch` com pattern matching, calcule o imposto:
    - Se a Categoria for "Livro", imposto = 0%.
    - Se a Categoria for "Alimento", imposto = 5%.
    - Se a Categoria for "Eletrônico" e o preço for maior que R$ 500, imposto = 20%.
    - Caso contrário, imposto = 10%.
15. **Agrupamento por Categoria**: Dada uma lista de produtos, use o LINQ `GroupBy` para agrupar os produtos por categoria. Exiba no terminal o nome da categoria seguido pelos produtos que pertencem a ela.
16. **Navegação Segura (Null-Safe)**: Crie uma classe `Endereco` (propriedade `Cidade`) e uma classe `Cliente` (propriedade `Endereco?`). Peça os dados, simule que o cliente não tem endereço e use o operador de navegação segura `?.` para exibir a cidade sem gerar erro.
17. **Transformar Lista para Dicionário**: Crie uma lista de estudantes. Use o método LINQ `ToDictionary` para converter a lista em um dicionário onde a chave é o nome do estudante e o valor é o próprio objeto estudante.
18. **União de Listas**: Crie duas listas de strings. Use o operador LINQ `Union` para juntar as duas listas removendo eventuais duplicatas e exiba o resultado.
19. **Paginação com Skip e Take**: Crie uma lista contendo os números de 1 a 30. Simule uma paginação de dados: exiba a "página 3" sabendo que cada página exibe exatamente 5 itens (Use os métodos `Skip` e `Take`).
20. **Filtro de Tipos**: Crie uma lista contendo objetos de tipos variados (`int`, `string`, `double`, `bool`). Use o método LINQ `OfType<string>()` para filtrar e exibir no terminal apenas os elementos que são do tipo string.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver soluções de alto desempenho usando consultas LINQ complexas, junções de dados (join), agrupamentos multidimensionais e lógica de pattern matching aninhada.

21. **Junção de Coleções (LINQ Join)**: Crie um `record` `Categoria(int Id, string Nome)` e um `record` `Produto(string Nome, int CategoriaId)`. Crie duas listas correspondentes. Use o LINQ `Join` para juntar os dados e imprimir na tela no formato: `"Produto: [Nome] | Categoria: [NomeCategoria]"`.
22. **Agrupamento com Agregação Complexa**: Dada uma lista de transações bancárias (`record Transacao(string Categoria, decimal Valor, DateTime Data)`), use LINQ para agrupar as transações por categoria e calcular o total gasto e o gasto médio por categoria em uma única query.
23. **Pattern Matching de Formas**: Crie as classes `Circulo(double Raio)`, `Retangulo(double Largura, double Altura)` e `Triangulo(double Base, double Altura)`. Crie um método `CalcularArea(object forma)` que utilize pattern matching (`switch` com tipos e desestruturação de variáveis) para calcular e retornar a área de qualquer uma das três formas passadas como parâmetro `object`.
24. **Encontrar Elemento com Maior Frequência**: Dada uma lista de inteiros contendo números repetidos, use consultas LINQ para descobrir qual número aparece mais vezes na lista e exiba a quantidade de ocorrências dele.
25. **Diferença de Conjuntos (LINQ Except)**: Dadas duas listas de e-mails (`List<string>`), use o método LINQ `Except` para encontrar todos os e-mails da lista A que não estão presentes na lista B.
26. **Subconsultas de Notas**: Crie uma classe de alunos com nome e lista de notas (`List<double>`). Use o LINQ para filtrar apenas os alunos cuja média de notas individuais foi maior ou igual a 8.0, ordenando pelo nome.
27. **LINQ SelectMany**: Crie uma classe `Editora` contendo o nome e uma lista de livros (`List<string>`). Dada uma lista de editoras, use o LINQ `SelectMany` para extrair uma lista única e plana contendo todos os títulos de livros de todas as editoras combinadas, ordenando-os alfabeticamente.
28. **Conversão Customizada de String**: Leia uma string de números separados por vírgula (ex: `"10,4,22,8,13"`). Use LINQ para quebrar a string (`Split`), convertê-la para inteiros, filtrar apenas os maiores do que 10 e somar o total, tudo em uma única linha de código.
29. **Pattern Matching Relacional em Loop**: Crie um loop que receba a idade de várias pessoas e retorne a classificação utilizando expressões switch relacionais modernas (C# 9+): `< 12` => `"Criança"`, `12 to 17` => `"Adolescente"`, `18 to 64` => `"Adulto"`, `>= 65` => `"Idoso"`.
30. **Procura por Elementos Vizinhos com LINQ (Zip)**: Crie uma lista com os números de vendas mensais. Use o método LINQ `Zip` para fundir a lista de vendas com ela mesma deslocada de um índice, permitindo comparar o crescimento de vendas mês a mês e exibir a diferença absoluta de vendas.
