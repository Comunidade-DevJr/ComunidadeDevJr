# 📚 Módulo 1 — Fundamentos do C# | Índice de Navegação

> Bem-vindo ao Módulo 1! Aqui você aprende os blocos de construção essenciais da linguagem C#. Do primeiro `Console.WriteLine` até operações de alta performance com `Span<T>`.

---

## 🎯 Objetivo do Módulo

Dominar os fundamentos da linguagem C#: tipos de dados, variáveis, operadores, entrada/saída e formatação de texto — com progressão de iniciante a especialista em performance.

---

## 📖 Níveis Disponíveis

### 🟢 [Nível Iniciante](./apostila_iniciante.md)
Para quem está começando do zero em C#.

- `Console.WriteLine` e `Console.ReadLine`
- Tipos primitivos: `int`, `double`, `decimal`, `string`, `bool`, `char`
- A palavra-chave `var` e inferência de tipo
- Operadores aritméticos (`+`, `-`, `*`, `/`, `%`, `++`, `--`)
- Operadores relacionais (`==`, `!=`, `>`, `<`, `>=`, `<=`)
- Operadores lógicos (`&&`, `||`, `!`)
- Estrutura `if` / `else`

### 🟡 [Nível Intermediário](./apostila_intermediario.md)
Para quem já conhece o básico e quer ir mais fundo.

- Conversões de tipo: `Parse`, `Convert`, `TryParse`
- Métodos de string: `Trim`, `Replace`, `Split`, `Contains`, `Join`, etc.
- Interpolação de string avançada (`$"{valor:C2}"`, alinhamento)
- `DateTime` — criar, formatar, operar e comparar datas
- Nullable types (`int?`, `double?`) e operador `??`
- Operador null-conditional (`?.`)

### 🔴 [Nível Avançado](./apostila_avancado.md)
Para quem quer performance e controle total sobre memória.

- `Span<T>` para manipulação de strings/bytes sem alocação
- `stackalloc` — alocação na pilha
- Código `unsafe` e ponteiros
- `Encoding` e `CultureInfo` para internacionalização
- Switch expressions e pattern matching avançado
- `BigInteger` para números arbitrariamente grandes
- `checked`/`unchecked` para controle de overflow

---

## 🗺️ Quando Usar Cada Nível?

| Situação                                              | Nível Recomendado |
|-------------------------------------------------------|-------------------|
| Nunca programou em C# antes                          | 🟢 Iniciante      |
| Já fez tutoriais básicos, quer solidificar conceitos | 🟢 Iniciante      |
| Precisa validar entrada do usuário com segurança     | 🟡 Intermediário  |
| Trabalha com datas, formatação e internacionalização | 🟡 Intermediário  |
| Escreve código de alta performance (jogos, parsers)  | 🔴 Avançado       |
| Precisa interagir com APIs nativas (P/Invoke)        | 🔴 Avançado       |
| Desenvolve bibliotecas com foco em alocação zero     | 🔴 Avançado       |

---

## 📊 Tabela de Todos os Tipos Primitivos C#

| Tipo C#   | Alias .NET     | Bytes | Mínimo                       | Máximo                      | Uso Principal           |
|-----------|----------------|-------|------------------------------|-----------------------------|-------------------------|
| `sbyte`   | `System.SByte` | 1     | -128                         | 127                         | Bytes com sinal         |
| `byte`    | `System.Byte`  | 1     | 0                            | 255                         | Dados binários, cores   |
| `short`   | `System.Int16` | 2     | -32.768                      | 32.767                      | Inteiros pequenos       |
| `ushort`  | `System.UInt16`| 2     | 0                            | 65.535                      | Caracteres Unicode      |
| `int`     | `System.Int32` | 4     | -2.147.483.648               | 2.147.483.647               | Uso geral               |
| `uint`    | `System.UInt32`| 4     | 0                            | 4.294.967.295               | Dados sem sinal         |
| `long`    | `System.Int64` | 8     | -9,2 × 10¹⁸                 | 9,2 × 10¹⁸                 | IDs, timestamps         |
| `ulong`   | `System.UInt64`| 8     | 0                            | 1,8 × 10¹⁹                 | Bits e flags            |
| `float`   | `System.Single`| 4     | ~±1,5 × 10⁻⁴⁵               | ~±3,4 × 10³⁸               | Gráficos, jogos         |
| `double`  | `System.Double`| 8     | ~±5,0 × 10⁻³²⁴              | ~±1,7 × 10³⁰⁸              | Cálculos científicos    |
| `decimal` | `System.Decimal`| 16   | ~±1,0 × 10⁻²⁸               | ~±7,9 × 10²⁸               | Finanças, precisão      |
| `bool`    | `System.Boolean`| 1    | `false`                      | `true`                      | Condições               |
| `char`    | `System.Char`  | 2     | U+0000                       | U+FFFF                      | Caractere único         |
| `string`  | `System.String`| var   | (null ou "")                 | ~2 bilhões de chars         | Texto                   |
| `object`  | `System.Object`| var   | —                            | —                           | Tipo base de tudo       |

---

## 🔑 Conceitos-Chave do Módulo

- **Tipagem estática**: tipos são verificados em tempo de compilação, não em execução
- **`var`** não é dinâmico — é açúcar sintático, o tipo é inferido em compilação
- **`decimal`** para dinheiro, **`double`** para ciência — nunca misture os propósitos!
- **`TryParse`** é sempre preferível a `Parse` em código de produção
- **Strings são imutáveis** — cada operação cria um novo objeto
- **`Span<T>`** é a evolução moderna para evitar alocações desnecessárias
- **Interpolação** (`$""`) é mais legível e performática que concatenação com `+`

---

## 📝 Exercícios

Veja os exercícios práticos do módulo em: [exercicios.md](./exercicios.md)

---

## 🔗 Próximos Módulos

| Módulo | Tópico                         | Link                                                               |
|--------|--------------------------------|--------------------------------------------------------------------|
| 2      | Estruturas e Coleções          | [Módulo 2](../Modulo_2_Estruturas_e_Colecoes/apostila.md)         |
| 3      | POO Avançada                   | [Módulo 3](../Modulo_3_POO_Avancada/apostila.md)                  |
| 4      | LINQ e C# Moderno              | [Módulo 4](../Modulo_4_LINQ_e_C_Sharp_Moderno/apostila.md)       |
| 5      | Manipulação de Arquivos e CLI  | [Módulo 5](../Modulo_5_Manipulacao_de_Arquivos_e_CLI/apostila.md)|
| 6      | Banco de Dados com C#          | [Módulo 6](../Modulo_6_Banco_de_Dados/apostila.md)               |
