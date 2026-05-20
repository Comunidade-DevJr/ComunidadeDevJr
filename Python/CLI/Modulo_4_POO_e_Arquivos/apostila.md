# Apostila Módulo 4: Orientação a Objetos (POO) e Arquivos

Chegamos a um marco divisor de águas. Até aqui as variáveis eram dados isolados (`nome = "Ana"`, `idade = 20`) e as funções andavam soltas. Na Programação Orientada a Objetos (POO), nós agrupamos "Características" (Atributos/Variáveis) e "Ações" (Métodos/Funções) dentro de uma única "Caixa" inteligente chamada **Objeto**.

---

## 1. Classes e Instâncias

A **Classe** é o molde (a planta da casa). A **Instância** (ou Objeto) é a casa construída.

```python
# 1. Criando o Molde (Classe) com letra maiúscula
class Cachorro:
    
    # 2. O Método Construtor (__init__)
    # Executa automaticamente quando o cachorro "nasce" (é instanciado)
    # O 'self' é OBRIGATÓRIO. Ele representa "a mim mesmo" (o próprio objeto)
    def __init__(self, nome, raca):
        self.nome = nome # Atributo (Característica)
        self.raca = raca
        self.fome = True

    # 3. Métodos (Ações que o cachorro faz)
    def latir(self):
        print(f"{self.nome} diz: Au Au!")

    def comer(self):
        if self.fome:
            print(f"{self.nome} comeu a ração.")
            self.fome = False
        else:
            print(f"{self.nome} não está com fome.")

# 4. Criando Instâncias (Usando o molde para criar os cachorros físicos)
rex = Cachorro("Rex", "Pug")
totó = Cachorro("Totó", "Vira-lata")

# Usando as instâncias
rex.latir()
print(totó.raca) # "Vira-lata"
```

### 1.1 Herança (Reaproveitamento de Código)
E se eu quiser criar um `Gato`? Eu vou copiar os atributos nome e fome tudo de novo? Não, nós criamos uma classe "Pai" (Animal) e fazemos Gato e Cachorro herdarem dela.

```python
class Animal:
    def __init__(self, nome):
        self.nome = nome
    
    def mover(self):
        print(f"{self.nome} andou pra frente.")

# Cachorro "herda" de Animal passando (Animal) entre os parênteses
class Cachorro(Animal):
    def latir(self):
        print("Au!")

# O Cachorro sabe mover() porque herdou do Animal
dog = Cachorro("Bob")
dog.mover() 
```

---

## 2. Manipulação de Arquivos

Se o programa fechar, todos os nossos Objetos morrem na memória RAM. Precisamos salvar as coisas no HD do computador.

### 2.1 Abrindo Arquivos de Texto (`.txt`)
Usamos a função nativa `open()` associada ao bloco `with` (que garante que o arquivo será fechado depois, liberando memória mesmo se der erro).

**Modos de Abertura:**
- `'r'` (Read): Apenas lê.
- `'w'` (Write): Escreve (mas apaga tudo o que tinha antes).
- `'a'` (Append): Adiciona texto no final do arquivo sem apagar nada.

```python
# Escrevendo (Cria o arquivo se não existir)
with open('log.txt', 'w', encoding='utf-8') as arquivo:
    arquivo.write("Primeira linha de log.\n")

# Lendo o arquivo
with open('log.txt', 'r', encoding='utf-8') as arquivo:
    conteudo = arquivo.read()
    print(conteudo)
```

### 2.2 O Padrão JSON (Para salvar Dicionários/Listas)
Salvar coisas num `.txt` bagunçado dificulta a leitura. O JSON (JavaScript Object Notation) é o formato universal da internet. O Python converte Dicionários para JSON e vice-versa nativamente.

```python
import json

# 1. Nossos dados em memória (Dicionário)
perfil = {
    "nome": "Carlos",
    "idade": 30,
    "skills": ["Python", "SQL"]
}

# 2. Salvando (Dumping) no disco
with open('dados.json', 'w') as f:
    # json.dump(oque_salvar, onde_salvar, indentação)
    json.dump(perfil, f, indent=4) 

# 3. Carregando (Loading) de volta pra memória
with open('dados.json', 'r') as f:
    perfil_carregado = json.load(f)
    print(perfil_carregado["skills"]) # ["Python", "SQL"]
```

### 2.3 Manipulando Planilhas CSV nativamente
CSVs (Valores Separados por Vírgula) são a alma da engenharia de dados (Excel leve).

```python
import csv

# Escrevendo CSV
with open('pessoas.csv', 'w', newline='') as f:
    escritor = csv.writer(f)
    escritor.writerow(["Nome", "Idade"]) # Cabeçalho
    escritor.writerow(["Ana", 25])
    escritor.writerow(["Pedro", 40])

# Lendo CSV
with open('pessoas.csv', 'r') as f:
    leitor = csv.reader(f)
    for linha in leitor:
        print(linha) # Retorna uma lista: ['Ana', '25']
```

Neste módulo, juntaremos as Classes (POO) com a Persistência (Arquivos). Você construirá objetos, guardará os atributos deles num arquivo JSON, e recriará os objetos a partir do JSON quando o programa for reaberto. Isso é um sistema de verdade!
