# Projeto 1: Calculadora Científica CLI

O objetivo deste projeto é criar uma calculadora científica executável diretamente pelo terminal utilizando argumentos (`string[] args`). O foco principal é evitar menus interativos usando `Console.ReadLine()` e fornecer uma ferramenta ágil para cálculo rápido.

## Requisitos Core

### 1. Comandos de Terminal
Sua calculadora deve aceitar argumentos de linha de comando. A execução deve seguir este padrão:
- `dotnet run -- somar 10 20` (Retorna: `Resultado: 30`)
- `dotnet run -- raiz 16` (Retorna: `Resultado: 4`)
- `dotnet run -- potencia 2 8` (Retorna: `Resultado: 256`)
- `dotnet run -- log 100` (Retorna: `Resultado: 2` - Base 10)

### 2. Operações Suportadas
Você deve implementar:
- **Aritmética Básica**: `somar`, `subtrair`, `multiplicar`, `dividir`.
- **Científica**: `potencia` ($a^b$), `raiz` ($\sqrt{x}$), `fatorial` ($n!$), `log` ($\log_{10}(x)$), `seno` ($\sin(x)$), `cosseno` ($\cos(x)$).

### 3. Tratamento de Erros e Validações
O programa deve lidar de forma elegante com situações excepcionais:
- Divisão por zero: Exiba `"Erro: Não é possível dividir por zero."`.
- Fatorial de números negativos: Exiba `"Erro: Fatorial não é definido para números negativos."`.
- Logaritmo de número menor ou igual a zero: Exiba `"Erro: O logaritmo exige um valor estritamente positivo."`.
- Argumentos insuficientes: Exiba um manual curto de como usar o programa.
- Erros de parsing: Exiba `"Erro: Os valores informados devem ser numéricos."` caso o usuário tente somar letras.

---

## Dicas de Implementação
- **Processamento de Args**: Utilize `args[0]` como a operação (`string`) e `args[1]`, `args[2]` como os parâmetros numéricos convertidos usando `double.TryParse()`.
- **Classe `System.Math`**: Utilize métodos como `Math.Sqrt()`, `Math.Pow()`, `Math.Log10()`, `Math.Sin()` e `Math.Cos()`. Lembre-se que as funções trigonométricas da Unity e do .NET geralmente recebem ângulos em radianos (converta graus para radianos usando `angulo * Math.PI / 180`).
- **Formatação de Saída**: Utilize a formatação de strings do C# para exibir resultados com no máximo 4 casas decimais.
