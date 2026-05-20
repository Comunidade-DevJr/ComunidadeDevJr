# Módulo 4: Programação Orientada a Objetos (POO) - Exercícios

Todos os exercícios devem aplicar as melhores práticas de encapsulamento e tipagem forte nos métodos e construtores.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar modelagem básica de classes, construtores e herança simples.

1.  **Classe Livro:** Crie uma classe `Livro` com os atributos públicos `titulo`, `autor` e `paginas`. Crie um construtor convencional e um método `detalhes(): string` que retorne uma frase apresentando o livro.
2.  **Property Promotion:** Crie uma classe `Computador` com os atributos `marca`, `processador` e `ram` utilizando a sintaxe de *Constructor Property Promotion* do PHP 8.
3.  **Classe Animal e Cachorro:** Crie uma classe `Animal` com um método `emitirSom(): string` retornando "O animal emite um som". Crie uma classe filha `Cachorro` que herde de `Animal` e sobrescreva o método `emitirSom()` para retornar "Au Au!".
4.  **Calculadora de Geometria:** Crie uma classe `Circulo` que receba o `raio` no construtor. Adicione um método `calcularArea(): float` que utilize a constante matemática `M_PI` do PHP para retornar a área.
5.  **Encapsulamento Simples:** Crie uma classe `Garrafa`. Defina o atributo `capacidadeMl` como privado. Crie métodos de leitura (get) e escrita (set) que validem se o volume inserido é positivo.
6.  **Conta de Luz:** Crie uma classe `Fatura` que armazene a quantidade de `kWh` consumidos e o `valorKwh`. Crie um método `calcularTotal(): float` que retorne o valor a ser pago.
7.  **Classe Retangulo:** Crie uma classe `Retangulo` com atributos `largura` e `altura` e um método `calcularPerimetro(): float`.
8.  **Classe Pessoa:** Crie uma classe `Pessoa` com atributos `nome` e `idade` públicos. Instancie três objetos em um array e percorra exibindo quem é o mais velho.
9.  **Classe Lampada:** Crie uma classe `Lampada` com o atributo booleano privado `ligada`. Crie os métodos `ligar()`, `desligar()` e `status(): string` (que retorna "Ligada" ou "Desligada").
10. **Classe Estudante:** Crie uma classe `Estudante` que armazene nome, e um array de notas. Crie um método `media(): float` que calcule a média das notas informadas.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar herança, namespaces, classes abstratas, interfaces e polimorfismo.

11. **Classe Abstrata Funcionario:** Crie uma classe abstrata `Funcionario` com o método abstrato `calcularSalario(): float`. Crie as classes filhas `Gerente` (com salário fixo de R$ 5.000 + bônus) e `Desenvolvedor` (com pagamento por hora trabalhada).
12. **Interface Autenticavel:** Crie uma interface `Autenticavel` contendo os métodos `login(string $user, string $pass): bool` e `logout(): void`. Crie uma classe `UsuarioSistema` que implemente essa interface.
13. **Organização com Namespace:** Crie um arquivo contendo a classe `Cliente` sob o namespace `App\Clientes`. Em outro arquivo sob o namespace `App\Financeiro`, tente instanciar um `Cliente` importando-o com a palavra-chave `use`.
14. **Conta Bancária Protegida:** Crie uma classe `ContaBancaria` com atributo protegido `saldo`. Crie as classes filhas `ContaCorrente` (com taxa de saque de R$ 2,00) e `ContaPoupanca` (que rende 0.5% ao chamar o método `aplicarRendimento()`).
15. **Carrinho de Compras POO:** Crie uma classe `Item` (nome e preço) e uma classe `CarrinhoDeCompras`. O carrinho deve armazenar um array privado de objetos da classe `Item` e possuir os métodos `adicionarItem(Item $item)`, `removerItem(string $nome)` e `calcularTotal(): float`.
16. **Polimorfismo de Notificação:** Crie uma interface `NotificacaoSender` com o método `enviar(string $mensagem): bool`. Crie as classes `EmailSender` e `SmsSender` implementando a interface. Crie uma função externa que receba a interface e faça o envio de forma polimórfica.
17. **Conversor de Unidades (Estático):** Crie uma classe `Conversor` com métodos estáticos (`static`) para converter Celsius em Fahrenheit e Metros em Quilômetros. Chame os métodos sem instanciar a classe.
18. **Classe de Erro Customizada:** Crie uma classe `EstoqueInsuficienteException` herdando de `Exception`. Crie uma classe `Produto` com atributos `nome` e `quantidadeEstoque`. Crie um método `vender(int $quantidade)` que lance a exceção se a quantidade vendida for maior que o estoque.
19. **Sistema de Log:** Crie uma interface `Logger` com o método `log(string $msg): void`. Crie a classe `FileLogger` (que escreve a mensagem em um arquivo `log.txt`) e a classe `DatabaseLogger` (que apenas exibe um echo simulado no terminal).
20. **Atributo Readonly (PHP 8.1+):** Crie uma classe `ConfigBancoDados` que possua atributos de conexão (host, database, user) definidos como públicos e `readonly` (somente leitura após a inicialização no construtor).

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Aplicar conceitos avançados de POO como composição de objetos, classes anônimas, traits e injeção de dependência.

21. **Traits de Auditoria:** Crie uma Trait chamada `Auditor` contendo um método `registrarLog(string $acao): void`. Importe essa trait em classes distintas como `Venda` e `Usuario` para auditoria de ações.
22. **Injeção de Dependência:** Crie uma classe `Pedido` que exija em seu construtor uma instância de uma interface `GatewayPagamento` (com métodos `pagar` e `reembolsar`). Implemente classes de gateways reais como `MercadoPago` e `Stripe` e injete-os na classe Pedido.
23. **Classe Anônima:** Crie uma função que ordene um array de objetos usando `usort` e passe um critério de ordenação customizado encapsulado em uma classe anônima que implemente uma interface de comparação criada por você.
24. **Métodos Mágicos (`__get` e `__set`):** Crie uma classe `DicionarioDinamico` que use os métodos mágicos do PHP `__get()` e `__set()` para armazenar e resgatar dados de um array privado interno, simulando propriedades dinâmicas na classe.
25. **Método Mágico `__toString`:** Crie uma classe `PerfilUsuario` (nome, email, avatar). Implemente o método mágico `__toString()` para retornar uma representação HTML formatada em string com as informações do perfil.
26. **Composição Complexa:** Crie uma classe `Pedido` que contenha um objeto `Cliente`, um array de objetos `Item` e um objeto `EnderecoEntrega`. Escreva os métodos necessários para gerenciar e calcular os custos do pedido.
27. **Fábrica de Conexões (Factory Pattern):** Crie uma classe estática `DatabaseConnectionFactory` que receba uma string de driver (ex: `mysql`, `sqlite`) e retorne a instância correta de conexão PDO configurada.
28. **Singleton Pattern:** Crie uma classe `ConfiguradorSistema` aplicando o padrão de design Singleton (construtor privado, método estático `getInstance()` e atributo estático privado para salvar a instância única) de modo a garantir que exista apenas uma instância da classe em memória no sistema.
29. **Validador de Atributos com Attributes (Metadados):** Pesquise sobre *Attributes* (anotações/metadados) no PHP 8+. Crie um atributo `ValidaNumero(int $min, int $max)` e aplique-o em um atributo de classe. Escreva uma classe validadora que use *Reflection API* para ler o atributo e validar o valor em tempo de execução.
30. **Reflection API CLI:** Crie um script CLI que receba o nome de uma classe do sistema. Utilizando a classe `ReflectionClass` do PHP, o script deve extrair e exibir no terminal de forma formatada todos os métodos públicos, atributos, construtores e interfaces da classe informada.
