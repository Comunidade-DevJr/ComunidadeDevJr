# Módulo 3: Programação Orientada a Objetos (POO) - Exercícios

Todos os exercícios devem ser desenvolvidos em C# utilizando princípios de orientação a objetos e executados pelo terminal (`dotnet run`).

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar a criação de classes simples, construtores, atributos e encapsulamento básico.

1. **Classe Pessoa**: Crie uma classe `Pessoa` com propriedades auto-implementadas `Nome` (string) e `Idade` (int). Escreva um método `Apresentar()` que exiba no console `"Olá, meu nome é [Nome] e tenho [Idade] anos."`. Instancie um objeto e execute o método.
2. **Classe Livro**: Crie uma classe `Livro` com propriedades para `Titulo`, `Autor` e `Paginas`. Inclua um construtor que inicialize todos os atributos na criação do objeto.
3. **Conversor de Temperatura Estático**: Crie uma classe `CalculadoraTemperatura` com um método estático `CelsiusParaFahrenheit(double c)` que retorne o valor correspondente convertido. Teste o método sem instanciar a classe.
4. **Classe Retangulo**: Crie uma classe `Retangulo` com as propriedades `Largura` e `Altura`. Inclua um método chamado `CalcularArea()` que retorne a área do retângulo.
5. **Conta Bancária Simplificada**: Crie uma classe `ContaBancaria` com as propriedades `NumeroConta` e `Saldo` (somente leitura interna). Crie métodos públicos `Depositar(decimal valor)` e `ExibirSaldo()`.
6. **Propriedade Customizada**: Crie uma classe `Funcionario` com as propriedades `Nome` e `Salario`. Adicione uma validação no setter de `Salario` para impedir valores negativos (caso seja negativo, atribua 0).
7. **Instanciamento Múltiplo**: Crie um array de 3 objetos da classe `Produto` (propriedades `Nome` e `Preco`). Leia os dados do console para preencher cada produto e exiba a lista ao final.
8. **Classe Circulo**: Crie uma classe `Circulo` com a propriedade `Raio`. Crie um método `CalcularPerimetro()` e outro `CalcularArea()`. Use a constante `Math.PI`.
9. **Construtor com Sobrecarga**: Crie uma classe `Usuario` com as propriedades `Login` e `Senha`. Faça duas versões do construtor: um que exige ambos os parâmetros e outro construtor vazio (padrão) que define valores padrão.
10. **Classe Carro Simples**: Crie uma classe `Carro` com as propriedades `Marca`, `Modelo` e `Ano`. Crie um método `ExibirInformacoes()` formatado.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Aplicar herança de classes, sobrescrita de métodos (polimorfismo) e classes abstratas.

11. **Herança de Animais**: Crie uma classe abstrata `Animal` com o método abstrato `EmitirSom()`. Crie as classes filhas `Cachorro` e `Gato` herdando de `Animal` e implementando sons específicos ("Au Au" e "Miau").
12. **Sobrescrita com Base**: Crie uma classe `Veiculo` com o método virtual `Ligar()`. Crie uma classe `Moto` que herda de `Veiculo`, sobrescreve o método `Ligar()` e executa a lógica da classe pai (`base.Ligar()`) antes de exibir `"A moto está ligada!"`.
13. **Folha de Pagamento**: Crie uma classe pai `Trabalhador` com `Nome` e `SalarioBase`. Crie uma classe filha `Programador` que ganha um adicional fixo de R$ 1.000,00 e sobrescreve o método de cálculo salarial.
14. **Geometria Abstrata**: Crie uma classe abstrata `FormaGeometrica` com um método abstrato `CalcularArea()`. Implemente as subclasses `Quadrado` e `Triangulo`, executando os cálculos específicos de área em cada uma.
15. **Classe de Conta Corrente e Poupança**: Crie uma classe abstrata `Conta` com método abstrato `Sacar(decimal valor)`. Implemente a classe `ContaCorrente` (cobra taxa de R$ 2,00 por saque) e `ContaPoupanca` (saque sem taxa, mas impede saldo negativo).
16. **Sistema de Clientes**: Crie uma classe pai `Cliente` com propriedades comuns. Crie as classes filhas `ClienteFisico` (CPF) e `ClienteJuridico` (CNPJ). Adicione construtores apropriados passando parâmetros para a classe base.
17. **Sobrecarga de Métodos (Overloading)**: Crie uma classe `Calculadora` com métodos `Somar` sobrecarregados: um que soma dois inteiros, outro que soma três inteiros, e um terceiro que soma dois números decimais.
18. **Classe Midia**: Crie uma classe `Midia` com `Titulo`. Crie classes filhas `DVD` (com duração em minutos) e `LivroFisico` (com número de páginas). Crie uma lista genérica `List<Midia>` e adicione objetos de ambas as classes filhas, iterando e imprimindo seus dados.
19. **Controle de Veículos em Garagem**: Crie uma classe `Garagem` que possua uma lista privada de `Veiculo` e métodos para adicionar veículo e listar os veículos que estão na garagem.
20. **Produto Importado**: Crie uma classe `ProdutoImportado` que herda de `Produto`. Ela deve possuir a propriedade adicional `TaxaAlfandegaria` e sobrescrever o método de exibição de preço para somar a taxa ao valor final.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Exercitar a criação e implementação de interfaces complexas, herança múltipla de contratos, segregação de interfaces e polimorfismo via contratos de interface.

21. **Interface ICarregavel e IDescarregavel**: Crie duas interfaces: `ICarregavel` com método `Carregar()` e `IDescarregavel` com `Descarregar()`. Crie a classe `Caminhao` que implementa ambas as interfaces. Crie a classe `Navio` que também as implementa. Crie um método genérico fora delas que simule a logística de carga e descarga de qualquer veículo compatível.
22. **Sistema de Pagamentos**: Crie uma interface `IPagamento` contendo o método `ProcessarPagamento(decimal valor)`. Crie classes `PagamentoBoleto`, `PagamentoCartao` e `PagamentoPix` que implementam a interface com regras de simulação próprias. Crie um gerenciador de vendas que processe o pagamento sem saber qual meio de pagamento está sendo usado (acoplamento fraco).
23. **Segregação de Interfaces**: Crie um sistema de impressão. Crie as interfaces `IImpressora` (`Imprimir()`), `IScanner` (`Escanear()`) e `ICopiadora` (`Copiar()`). Crie uma classe `Multifuncional` que implementa as três. Crie a classe `ImpressoraSimples` que implementa apenas a primeira. Teste ambas mostrando o design de contratos.
24. **Sistema de Notificações**: Crie uma interface `INotificador` com o método `EnviarNotificacao(string mensagem)`. Crie as classes `NotificadorEmail`, `NotificadorSMS` e `NotificadorWhatsApp`. Crie uma classe `GerenciadorNotificacoes` que receba uma lista de notificadores e envie uma mensagem para todos em lote usando um loop.
25. **Interface de Persistência**: Crie a interface `IRepositorio<T>` com métodos `Salvar(T entidade)`, `Listar()` e `Excluir(int id)`. Implemente a classe `RepositorioUsuario` que simula essas ações na memória usando listas.
26. **Combate de RPG Avançado**: Crie a interface `IAtacante` (`Atacar(IPersonagem alvo)`) e a interface `IDefensor` (`Defender(int dano)`). Crie a classe abstrata `PersonagemBase` que implementa ambas. Crie subclasses `Guerreiro` (ataque forte) e `Mago` (ataque mágico com mana). Faça uma rodada de combate no console mostrando o polimorfismo em ação.
27. **Propriedades Init-Only e Construtor Primário**: Crie uma classe utilizando o C# moderno (C# 9+) com propriedades `init-only` (somente leitura após criação). Tente alterar uma delas após a instância e comente o resultado do erro do compilador.
28. **Interface Comparadora**: Crie uma classe `Estudante` (propriedades `Nome` e `Nota`). Implemente a interface padrão do .NET `IComparable<Estudante>` na classe para ordenar uma lista de estudantes por nota de forma decrescente ao chamar `lista.Sort()`.
29. **Design Pattern State Simples**: Desenvolva uma simulação de semáforo usando POO. Crie a interface `IEstadoSinal` com o método `Exibir()`. Crie as classes `SinalVerde`, `SinalAmarelo` e `SinalVermelho`. Crie a classe `Semaforo` que contém uma propriedade da interface e um método `MudarSinal()` que altera o estado do semáforo.
30. **Classe com Dispose (IDisposable)**: Crie uma classe `GerenciadorRecursos` que implemente a interface `IDisposable`. Implemente o método `Dispose()` exibindo a mensagem `"Recursos de memória liberados."`. Demonstre o uso da classe utilizando a instrução `using` (ex: `using (var g = new GerenciadorRecursos()) { ... }`).
