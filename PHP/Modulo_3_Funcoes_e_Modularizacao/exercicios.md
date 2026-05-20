# Módulo 3: Funções, Tratamento de Erros e Modularização - Exercícios

Todos os exercícios devem conter declaração de tipo estrito (`declare(strict_types=1);`) e serem testados no terminal.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar declaração de funções simples, passagem de parâmetros e retornos tipados.

1.  **Função de Boas-Vindas:** Crie uma função `saudar(string $nome): string` que retorna a mensagem "Olá, [nome]!". Chame a função e imprima o retorno.
2.  **Função Dobro:** Crie uma função `dobro(int $numero): int` que recebe um número inteiro e retorna o seu dobro.
3.  **Conversor de Temperatura:** Crie uma função `celsiusParaFahrenheit(float $celsius): float` que converta temperaturas.
4.  **Verificador de Paridade:** Crie uma função `ehPar(int $numero): bool` que retorne `true` se o número for par e `false` caso contrário.
5.  **Calculadora de Área:** Crie uma função `areaRetangulo(float $largura, float $altura): float` que calcule a área de um retângulo.
6.  **Saudação Opcional:** Crie uma função `saudarPeriodo(string $nome, string $periodo = "Dia"): string` que retorne "Bom [periodo], [nome]!".
7.  **Maior Valor:** Crie uma função `maior(float $a, float $b): float` que compare dois números e retorne o maior valor.
8.  **Média de Três:** Crie uma função `media(float $n1, float $n2, float $n3): float` que calcule a média de três notas.
9.  **Função Repetidora:** Crie uma função `repetirPalavra(string $palavra, int $vezes): string` que concatene a palavra informada o número de vezes solicitado e retorne o resultado.
10. **Desconto de Compra:** Crie uma função `calcularDesconto(float $valorTotal, float $porcentagemDesconto): float` que aplique o desconto e retorne o novo valor.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar passagem por referência, escopo de variáveis, inclusão de arquivos e tratamento básico de exceções.

11. **Incrementar por Referência:** Crie uma função `incrementar(int &$numero): void` que adicione +1 diretamente à variável original passada como argumento.
12. **Inverter Texto:** Crie uma função `inverterString(string $texto): string` que receba uma string e retorne a string invertida (sem usar a função pronta `strrev`).
13. **Contador Estático:** Crie uma função `chamarContador(): int`. Dentro dela, use uma variável `static` de modo que cada vez que a função for executada, ela retorne o número de vezes que foi chamada (1, 2, 3...).
14. **Calculadora com Try/Catch:** Crie uma função `dividir(float $a, float $b): float` que lance uma exceção (`Exception`) se o divisor for zero. Chame a função dentro de um bloco `try/catch` tratando o erro.
15. **Importação de Configurações:** Crie um arquivo `config.php` contendo constantes (ex: URL do site, nome do app). Em outro arquivo `main.php`, use `require_once` para importar o arquivo de configuração e imprima as constantes.
16. **Validador de Senha:** Crie uma função `validarSenha(string $senha): bool` que verifique se uma senha tem pelo menos 8 caracteres, pelo menos 1 número e pelo menos 1 caractere especial. Retorne `true` ou lance uma exceção detalhando a falha.
17. **Filtro de Elementos:** Crie uma função `filtrarNumerosPares(array $numeros): array` que receba um array de inteiros e retorne um novo contendo apenas os números pares.
18. **Busca de E-mail:** Crie uma função `validarEmail(string $email): bool`. Se o e-mail não for válido (use `filter_var`), lance uma `InvalidArgumentException`. Trate a chamada.
19. **Conversão de Moeda:** Crie duas funções. A primeira, `realParaDolar(float $reais, float $cotacao): float`. A segunda, `realParaEuro(float $reais, float $cotacao): float`. Coloque-as em um arquivo `conversores.php` e use `include` para testá-las em outro arquivo.
20. **Formatador de Telefone:** Crie uma função `formatarTelefone(string $numeros): string` que receba 11 caracteres numéricos e os retorne formatados como `(XX) XXXXX-XXXX`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercícios envolvendo funções recursivas, funções anônimas (closures) e manipulação avançada de erros customizados.

21. **Fatorial Recursivo:** Crie uma função recursiva `fatorial(int $n): int` que calcule o fatorial de um número.
22. **Busca Binária Recursiva:** Crie uma função recursiva `buscaBinaria(array $lista, int $alvo, int $inicio, int $fim): int` que retorne o índice do elemento em uma lista ordenada ou -1 se não encontrar.
23. **Fibonacci Recursivo:** Crie uma função recursiva `fibonacci(int $termo): int` que retorne o valor correspondente ao termo informado na sequência de Fibonacci.
24. **Função Callback:** Crie uma função `mapearArray(array $itens, callable $callback): array` que aplique a função de callback a cada elemento do array e retorne o resultado (simulando a função `array_map`).
25. **Classe de Exceção Customizada:** Crie uma classe de erro chamada `SaldoInsuficienteException` (que herda de `Exception`). Crie uma função `sacar(float &$saldo, float $valor): void` que lance essa exceção se o valor do saque for maior que o saldo em conta.
26. **Calculadora Modular Extensível:** Crie um sistema com múltiplos arquivos. Um arquivo `operacoes.php` possui funções matemáticas simples. Um arquivo `index.php` lê argumentos do terminal e executa a operação dinâmica, capturando exceções se argumentos inválidos forem enviados.
27. **Filtro de Nomes com Clousure:** Crie um script que use uma função anônima com a palavra-chave `use` (para importar variáveis do escopo externo) dentro de um `array_filter` para filtrar uma lista de nomes com base em um tamanho mínimo de caracteres definido dinamicamente pelo usuário.
28. **Recursividade de Diretórios:** Crie uma função recursiva `listarArquivos(string $diretorio): void` que percorra todas as pastas e subpastas de um diretório e exiba o nome de todos os arquivos encontrados (Dica: pesquise sobre as funções do PHP `is_dir`, `opendir` e `readdir`).
29. **Conversor de JSON com Erro Customizado:** Crie uma função `jsonParaArray(string $json): array` que converta uma string JSON em array PHP. Se a string JSON for malformada ou inválida, a função deve detectar a falha (pesquise sobre `json_last_error`) e lançar uma exceção específica `JsonException`.
30. **Pipeline de Funções:** Crie uma função `pipeline(mixed $valorInicial, array $funcoes): mixed` que receba um valor inicial e um array de funções callbacks. A função deve passar o resultado de uma função como entrada para a seguinte, retornando o valor final processado por todo o pipeline.
