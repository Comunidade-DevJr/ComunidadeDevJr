# Apostila Iniciante — Módulo 3: POO Avançada C#

> 🟢 **Nível Iniciante** — Criando suas primeiras classes, propriedades, herança e encapsulamento de forma clara e prática.

---

## 1. Classes e Objetos

Uma **classe** é o molde. Um **objeto** é a instância criada a partir do molde.

```csharp
// Definindo a classe (o molde)
public class Pessoa
{
    // Campos privados — dados internos
    private string _nome;
    private int _idade;

    // Construtor — chamado com 'new'
    public Pessoa(string nome, int idade)
    {
        _nome = nome;
        _idade = idade;
    }

    // Método público — ação que a Pessoa pode fazer
    public void Apresentar()
    {
        Console.WriteLine($"Olá! Meu nome é {_nome} e tenho {_idade} anos.");
    }
}

// Criando objetos (instâncias)
Pessoa pessoa1 = new Pessoa("Ana", 25);
Pessoa pessoa2 = new Pessoa("Carlos", 30);

pessoa1.Apresentar(); // Olá! Meu nome é Ana e tenho 25 anos.
pessoa2.Apresentar(); // Olá! Meu nome é Carlos e tenho 30 anos.
```

---

## 2. Propriedades — Getters e Setters

Propriedades expõem dados de forma controlada, permitindo validação.

```csharp
public class ContaBancaria
{
    private decimal _saldo;

    // Propriedade com validação no set
    public decimal Saldo
    {
        get { return _saldo; }
        private set // só a própria classe pode alterar o saldo
        {
            if (value < 0)
                throw new InvalidOperationException("Saldo não pode ser negativo.");
            _saldo = value;
        }
    }

    // Auto-property — quando não precisa de validação
    public string Titular { get; set; } = "";

    // Property com init — só pode ser definida na criação
    public string Numero { get; init; } = "";

    public ContaBancaria(string titular, string numero, decimal saldoInicial)
    {
        Titular = titular;
        Numero = numero;
        Saldo = saldoInicial;
    }

    public void Depositar(decimal valor)
    {
        if (valor <= 0) throw new ArgumentException("Valor deve ser positivo.");
        Saldo += valor;
        Console.WriteLine($"Depósito de {valor:C}. Novo saldo: {Saldo:C}");
    }
}

var conta = new ContaBancaria("Ana", "001-2", 500m);
conta.Depositar(200m); // Depósito de R$ 200,00. Novo saldo: R$ 700,00
```

---

## 3. Encapsulamento — Modificadores de Acesso

```csharp
public class Veiculo
{
    public string Modelo { get; set; } = "";     // qualquer um acessa
    protected int AnoFabricacao { get; set; }    // só esta classe e filhas
    private string _numeroChassi = "";            // só esta classe

    internal decimal ValorFIPE { get; set; }     // só dentro do mesmo projeto (assembly)

    public Veiculo(string modelo, int ano, string chassi)
    {
        Modelo = modelo;
        AnoFabricacao = ano;
        _numeroChassi = chassi;
    }

    // Método que usa o campo privado internamente
    public string ObterResumo()
        => $"{Modelo} ({AnoFabricacao}) - Chassi: {_numeroChassi[..4]}****";
}
```

---

## 4. Herança com `: BaseClass`

```csharp
public class Animal
{
    public string Nome { get; set; }
    public int Idade { get; set; }

    public Animal(string nome, int idade)
    {
        Nome = nome;
        Idade = idade;
    }

    // virtual = pode ser sobrescrito nas classes filhas
    public virtual void FazerSom()
    {
        Console.WriteLine($"{Nome} faz um som.");
    }

    public void Respirar()
    {
        Console.WriteLine($"{Nome} respira.");
    }
}

public class Cachorro : Animal
{
    public string Raca { get; set; }

    public Cachorro(string nome, int idade, string raca)
        : base(nome, idade) // chama o construtor do Animal
    {
        Raca = raca;
    }

    // override = sobrescreve o comportamento do pai
    public override void FazerSom()
    {
        Console.WriteLine($"{Nome} ({Raca}) late: Au Au!");
    }
}

public class Gato : Animal
{
    public Gato(string nome, int idade) : base(nome, idade) { }

    public override void FazerSom()
    {
        Console.WriteLine($"{Nome} mia: Miau!");
    }
}

// Polimorfismo básico
var animais = new List<Animal>
{
    new Cachorro("Rex", 3, "Labrador"),
    new Gato("Mimi", 2),
    new Animal("Peixe", 1)
};

foreach (var animal in animais)
{
    animal.FazerSom(); // cada um faz o som correto automaticamente!
}
```

---

## 5. `abstract` — Classe que Não Pode ser Instanciada

Classes abstratas definem um contrato parcial — filhos **devem** implementar os métodos abstratos.

```csharp
public abstract class Forma
{
    public string Cor { get; set; } = "Branco";

    // abstract = sem implementação — OBRIGATÓRIO nas filhas
    public abstract double CalcularArea();

    // Método concreto — herdado por todas as filhas
    public void ExibirInfo()
    {
        Console.WriteLine($"Forma: {GetType().Name}, Cor: {Cor}, Área: {CalcularArea():F2}");
    }
}

public class Circulo : Forma
{
    public double Raio { get; set; }

    public Circulo(double raio) { Raio = raio; }

    public override double CalcularArea() => Math.PI * Raio * Raio;
}

public class Retangulo : Forma
{
    public double Largura { get; set; }
    public double Altura { get; set; }

    public Retangulo(double l, double h) { Largura = l; Altura = h; }

    public override double CalcularArea() => Largura * Altura;
}

// Forma forma = new Forma(); // ❌ ERRO — não pode instanciar abstrata
var circulo = new Circulo(5);
var retangulo = new Retangulo(4, 6);

circulo.Cor = "Vermelho";
circulo.ExibirInfo();    // Forma: Circulo, Cor: Vermelho, Área: 78.54
retangulo.ExibirInfo();  // Forma: Retangulo, Cor: Branco, Área: 24.00
```

---

## 6. `base` — Acessar Membros da Classe Pai

```csharp
public class Funcionario : Pessoa
{
    public string Cargo { get; set; }
    public decimal Salario { get; set; }

    public Funcionario(string nome, int idade, string cargo, decimal salario)
        : base(nome, idade) // chama o construtor de Pessoa
    {
        Cargo = cargo;
        Salario = salario;
    }

    public override void Apresentar()
    {
        base.Apresentar(); // executa a versão da classe pai primeiro
        Console.WriteLine($"Trabalho como {Cargo} com salário de {Salario:C}.");
    }
}

var func = new Funcionario("Bruno", 28, "Dev Jr", 3500m);
func.Apresentar();
// Olá! Meu nome é Bruno e tenho 28 anos.
// Trabalho como Dev Jr com salário de R$ 3.500,00.
```
