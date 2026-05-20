# Modelo de Estudos: C# Puro e Aplicações CLI

Bem-vindo ao guia de estudos focado em **C# Puro e Desenvolvimento de Console (CLI)**! O C# é uma linguagem robusta, fortemente tipada, moderna e extremamente rápida que roda na plataforma multiplataforma .NET. Dominar a lógica pura, tipos e a orientação a objetos em C# é o primeiro passo indispensável para construir APIs de alta performance, aplicativos mobile ou jogos na Unity.

## Objetivo
Você sairá desta trilha dominando a sintaxe moderna do C# (C# 10/11/12+), os principais tipos genéricos, consultas avançadas com LINQ, manipulação de arquivos com tratamento seguro de erros e a construção de ferramentas de terminal (CLI) profissionais.

---

## Pré-requisitos e Ambiente de Trabalho

Para compilar e executar códigos C#, você precisará instalar o **.NET SDK**.
1. **Instalar o .NET 8.0 SDK**: Baixe e instale a versão mais recente em [dotnet.microsoft.com](https://dotnet.microsoft.com/).
2. **VS Code**: Instale a extensão oficial **C#** (da Microsoft) ou a **C# Dev Kit** para habilitar o autocompletar (IntelliSense) e a depuração (debugging).
3. **Execução rápida via terminal**:
   - Para criar um novo projeto de console:
     ```bash
     dotnet new console -o MeuProjeto
     ```
   - Para navegar até a pasta e executar o projeto:
     ```bash
     cd MeuProjeto
     dotnet run
     ```

---

## Estrutura do Curso

A trilha de C# Puro é estruturada em **5 Módulos Crescentes**:

### 1. Módulo 1: Fundamentos da Linguagem
Aprenda como a linguagem C# funciona, sua sintaxe fortemente tipada e o fluxo básico de entrada e saída.
* Execução e estrutura de arquivos `.cs`.
* Tipos primitivos: inteiros (`int`, `long`), ponto flutuante (`double`, `decimal`), strings (`string`, `char`) e booleanos (`bool`).
* Interpolação de Strings (`$"{variavel}"`) e formatação básica.
* Entrada/Saída no terminal (`Console.ReadLine()` e `Console.WriteLine()`).
* Operadores aritméticos, lógicos e de atribuição.

### 2. Módulo 2: Controle de Fluxo e Coleções
Aprenda a controlar a execução do seu programa e a trabalhar com conjuntos de dados estruturados.
* Condicionais: `if`, `else if`, `else` e expressões `switch`.
* Laços de repetição: `for`, `while`, `do-while` e o iterador `foreach`.
* Estruturas de Dados Básicas: Arrays (vetores e matrizes) e Coleções Genéricas (`List<T>`, `Dictionary<TKey, TValue>`).

### 3. Módulo 3: Programação Orientada a Objetos (POO) Avançada
Domine o paradigma principal do ecossistema .NET.
* Classes, Objetos, Construtores (`ctor`) e Modificadores de Acesso (`public`, `private`, `protected`, `internal`).
* Encapsulamento com propriedades modernas (`get; set;` e modificador `init`).
* Herança, Polimorfismo (métodos `virtual` e `override`), Classes Abstratas e Interfaces.

### 4. Módulo 4: LINQ e Recursos Modernos do C#
Aprenda a consultar dados como um profissional e a utilizar os recursos mais recentes da linguagem.
* Expressões Lambda e Delegados.
* Métodos do LINQ (`Where`, `Select`, `OrderBy`, `GroupBy`, `FirstOrDefault`, `ToList`).
* Recursos modernos: `Records` (imutabilidade), Pattern Matching avançado e Nullable Reference Types.

### 5. Módulo 5: Arquivos, Exceções e Construção de CLIs
Lide com erros e crie ferramentas de linha de comando úteis e integradas ao sistema de arquivos.
* Leitura e escrita de arquivos (`File.WriteAllText`, `File.ReadAllLines`, `StreamReader`/`StreamWriter`).
* Persistência de dados com serialização e deserialização JSON usando `System.Text.Json`.
* Tratamento de exceções (`try-catch-finally`) e criação de exceções personalizadas.
* Processamento de argumentos de terminal (`string[] args`).

---

## Modelos de Projetos Finais
Na pasta `Modelos_de_Projetos`, você encontrará as propostas para:
1. **Calculadora Científica CLI**: Execução baseada em argumentos e operações complexas.
2. **Gerenciador de Contatos JSON**: CRUD com persistência de dados em arquivo local JSON.
3. **RPG no Console**: Jogo baseado em turnos utilizando herança e polimorfismo de classes de personagens.

Bons estudos! Lembre-se de praticar criando e executando seus próprios projetos com o comando `dotnet run`.
