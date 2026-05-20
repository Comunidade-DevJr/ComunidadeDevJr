# Módulo 3 — POO Avançada | Índice e Guia de Navegação

> **Trilha C# Puro** | Módulo 3 de 6  
> Do encapsulamento básico até design patterns e genéricos covariantes.

---

## 🎯 Objetivo

Dominar a Orientação a Objetos em C# com profundidade: herança, interfaces, polimorfismo, composição e os padrões de projeto que tornam código extensível e testável.

---

## 📖 Níveis Disponíveis

### [🟢 Iniciante](./apostila_iniciante.md)
- Classes, construtores e objetos
- Propriedades com `get`/`set` e auto-properties
- Encapsulamento: `private`, `public`, `protected`, `internal`
- Herança com `: BaseClass` e `override`
- `virtual` vs `abstract`
- `base` para acessar membros da classe pai

### [🟡 Intermediário](./apostila_intermediario.md)
- Interfaces (`interface`) e implementação múltipla
- Classes abstratas vs interfaces — quando usar cada uma
- Polimorfismo na prática: listas de tipo base
- `sealed` para impedir herança
- `partial class` para separar código gerado
- Extension methods para tipos externos
- `IComparable<T>` e `IComparer<T>` para ordenação customizada

### [🔴 Avançado](./apostila_avancado.md)
- Covariância (`out T`) e contravariância (`in T`) em genéricos
- Fluent Builder Pattern para construção complexa de objetos
- Factory Method e Abstract Factory
- Prototype Pattern com `ICloneable`
- Pattern Matching avançado: `is`, `switch` com guards
- Records vs Structs vs Classes: análise de performance e semântica
- `IDisposable` e `IAsyncDisposable` corretos

---

## 🗺️ Quando usar cada nível?

| Situação | Nível |
|---|---|
| Nunca criou uma classe própria | 🟢 Iniciante |
| Criou classes mas não usa interfaces | 🟡 Intermediário |
| Quer criar bibliotecas reutilizáveis | 🔴 Avançado |
| Trabalha com DI/IoC Container | 🟡 + 🔴 |

---

## 📊 Classes vs Structs vs Records vs Interfaces

| | Classe | Struct | Record (class) | Record (struct) | Interface |
|---|---|---|---|---|---|
| Tipo de valor | Referência | Valor | Referência | Valor | — |
| Herança | ✅ | ❌ | ✅ | ❌ | ✅ |
| Mutável | ✅ | ✅* | ❌ (por padrão) | ❌ | — |
| Igualdade | Referencial | Estrutural | Estrutural | Estrutural | — |
| `with` expression | ❌ | ❌ | ✅ | ✅ | — |
| Ideal para | Entidades | Coordenadas, cores | DTOs, Value Objects | High-perf DTO | Contratos |

---

## 🔑 Conceitos-chave

- **Herança** modela "é um" — `Cachorro` é um `Animal`
- **Composição** modela "tem um" — `Carro` tem um `Motor` (preferível à herança)
- **Interface** define um contrato — `INotificavel` pode notificar, não importa como
- **Polimorfismo** permite tratar tipos diferentes uniformemente
- **Extension methods** adicionam comportamento sem herança

---

## 🔗 Próximos Módulos

| Módulo | Tópico | Link |
|---|---|---|
| 4 | LINQ e C# Moderno | [Módulo 4](../Modulo_4_LINQ_e_C_Sharp_Moderno/apostila.md) |
| 5 | Manipulação de Arquivos | [Módulo 5](../Modulo_5_Manipulacao_de_Arquivos_e_CLI/apostila.md) |
| 6 | Banco de Dados | [Módulo 6](../Modulo_6_Banco_de_Dados/apostila.md) |
