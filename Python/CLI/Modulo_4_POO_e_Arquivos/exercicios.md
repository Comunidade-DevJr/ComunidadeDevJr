# Módulo 4: Orientação a Objetos e Arquivos - Exercícios

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Sintaxe pura de POO (Criação de classes, init, self) e escrita simples de `.txt`.

1. **A Primeira Classe:** Crie uma classe `Pessoa` com os atributos `nome` e `idade`. Crie duas instâncias dessa classe e faça um print acessando `instancia.nome`.
2. **Métodos Básicos:** Adicione um método `apresentar()` na classe Pessoa. Quando chamado, ele deve imprimir "Olá, meu nome é {self.nome} e tenho {self.idade} anos".
3. **Escrita Simples:** Crie um programa que peça ao usuário para digitar 3 frutas. Use a função `with open('frutas.txt', 'w')` para salvar cada fruta em uma nova linha no arquivo.
4. **Leitura Simples:** Leia o arquivo `frutas.txt` gerado acima e imprima na tela o conteúdo usando `arquivo.read()`.
5. **Adicionando (Append):** Em vez de sobrescrever, use o modo de abertura `'a'`. Peça mais 1 fruta ao usuário e adicione no final do arquivo `frutas.txt`.
6. **O Carro:** Crie uma classe `Carro` com atributos `marca`, `modelo` e `ligado` (que começa como False no init). Crie os métodos `ligar()` e `desligar()`, que alteram a variável booleana e printam "Vrum!" ou "Desligado".
7. **Conta Bancária (Saque e Depósito):** Crie a classe `Conta` com `titular` e `saldo=0`. Crie os métodos `depositar(valor)` e `sacar(valor)`. O método sacar deve usar um `if` para checar se `self.saldo >= valor`.
8. **Classe Aluno (Média):** Crie `Aluno` com nome, nota1 e nota2. Crie um método `calcular_media()` que retorne a média das duas notas, e um método `ver_situacao()` que diz se ele está aprovado (média > 7).
9. **Gerador de Log (.txt):** Crie uma função `registrar_log(mensagem)`. Ela deve abrir `log.txt` em modo de adição `'a'` e escrever `[DATA E HORA ATUAL] - mensagem`, importando o módulo `datetime`.
10. **Lendo Linha por Linha:** Leia um arquivo `.txt` grande (ou o log). Use `arquivo.readlines()` ou um loop `for linha in arquivo:` para processar e contar quantas linhas o arquivo tem.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Herança, Atributos Privados, Manipulação estruturada de CSV e JSON.

11. **Herança Básica:** Crie a classe `Animal` com um método `falar()`. Crie as classes `Gato` e `Cachorro` que herdam de Animal e sobrescrevem (override) o método `falar()` com seus respectivos sons.
12. **Atributos Privados (Encapsulamento):** Modifique a classe `Conta`. O atributo `saldo` deve ser privado (colocando `__saldo`). Tente acessar `conta.__saldo` por fora e veja o erro ocorrer (isso é proposital). Crie um método `ver_saldo()` que retorna o valor de forma segura.
13. **JSON - Salvando Dicionários:** Crie um dicionário com os dados do seu computador (Processador, RAM, GPU). Use `json.dump()` para salvá-lo como `pc.json`.
14. **JSON - Leitura e Conversão:** Carregue os dados do `pc.json` usando `json.load()`. Imprima a chave que guarda a Memória RAM multiplicada por 2.
15. **Lendo CSV (Telefones):** Crie um arquivo texto cru chamado `contatos.csv` com nome,telefone. Use a biblioteca `csv.reader` para ler o arquivo e exibir apenas os telefones numa lista limpa.
16. **O RPG de Turnos (Batalha POO):** Crie uma classe `Guerreiro` com atributos Vida e Ataque. Crie o método `atacar(outro_guerreiro)` que retira o ataque de A da vida de B. Faça dois guerreiros baterem um no outro num `while` até a vida de alguém chegar a zero.
17. **O Loja de Eletrônicos (Associação):** Crie uma classe `Produto` (nome e preço). Crie uma classe `Carrinho` que tem o atributo `itens = []`. O Carrinho tem um método `adicionar_produto(produto)` que joga instâncias da classe Produto para dentro da lista. Crie o método `calcular_total()`.
18. **Limpador de Texto Básico:** Leia um arquivo `.txt` contendo um texto muito sujo (cheio de `\n\n`, e pontuações coladas). O programa varre o texto, aplica um filtro usando métodos de strings, e salva a versão limpa num novo arquivo `texto_limpo.txt`.
19. **Herança Múltipla e Super:** Crie a classe `Funcionario` (com salário base). Crie `Gerente` que herda de `Funcionario`. No método de pagamento do `Gerente`, invoque a classe pai com `super().pagamento()` e some o bônus de gerência em cima do salário base.
20. **Formatador de JSON:** Crie um programa Python que leia um arquivo `.json` minificado (escrito tudo numa linha só, sem quebras) e o sobrescreva com formatação humana (passando `indent=4` no json.dump).

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Persistência de Estados (Objetos -> JSON -> Objetos), Métodos Mágicos (`__str__`), Métodos de Classe (`@classmethod`), CSV com DictReader.

21. **Métodos Mágicos:** Na classe Pessoa, modifique o método `__str__(self)`. Esse método especial define o que será impresso quando você der um `print(instancia)`. Faça ele retornar uma string super detalhada.
22. **O Sistema CRUD Local Completo (POO + JSON):** Crie a classe `BancoDeDadosJSON`. Ela deve ter métodos para carregar e salvar JSON. Crie um loop interativo CLI onde o usuário adiciona Usuários, remove e edita, e a cada ação, a classe regrava o `.json`. Isso substitui o "banco de dados" real por enquanto.
23. **Deserializando Objetos:** Você leu um JSON cheio de personagens: `[{"nome": "Ze", "classe": "Arqueiro"}, ...]`. No Python, o `json.load()` te devolve uma lista de Dicionários. O desafio: Percorra a lista e transforme cada dicionário numa verdadeira **Instância da classe** `Personagem` e adicione a uma nova lista.
24. **Csv DictWriter e DictReader:** Diferente do `csv.reader` (que retorna listas `[0]`), o `DictReader` lê as colunas e retorna Dicionários baseados no cabeçalho. Pratique reescrever um CSV antigo usando as novas abordagens de Dicionário do módulo `csv`.
25. **Métodos Estáticos (@staticmethod):** Crie uma classe `MatematicaFinanceira`. Nela crie um método estático `calcular_juros_compostos(c, i, t)`. Diferente dos métodos normais, o `@staticmethod` não usa `self` e pode ser chamado direto da Classe sem criar uma Instância (ex: `MatematicaFinanceira.calcular_juros_compostos(100, 10, 5)`).
26. **Property e Setters (@property):** Modifique o acesso à temperatura de uma classe `Termometro`. Use `@property` no método `temperatura()` para ele ser acessado como variável (`t.temperatura`) e o setter `@temperatura.setter` para validar se a pessoa está tentando jogar uma temperatura abaixo do zero absoluto antes de gravar.
27. **Gestão de Inventário CLI:** Um arquivo `estoque.csv` guarda os estoques (ID, Produto, Quantidade). Sua classe `Inventario` ao iniciar, varre o CSV. Quando você vende um produto (método vender), ela baixa na memória da instância. Ao final do dia, chame um método para "escrever" o estado da memória atual sobrescrevendo o `.csv`.
28. **Analisador de Logs Grandioso (Generator com Arquivos):** Se você abrir um log `.txt` de 10 GigaBytes usando `.read()`, sua memória RAM estoira. O `for linha in arquivo:` na verdade age como um "Generator", lendo 1 linha por vez. Crie uma classe que faça um "search" em um arquivo gigante e printe a linha apenas se contiver a palavra "ERROR", otimizando totalmente a RAM.
29. **Cópia Profunda de Objetos (Deepcopy):** Se você criar `obj1 = Carro()`, depois disser que `obj2 = obj1` e pintar o `obj2` de "Preto", o `obj1` também ficará Preto, pois ambos apontam para a mesma memória. Entenda esse conceito caótico estudando o módulo `copy` e aplique o `copy.deepcopy()` para consertar.
30. **Serialização Pickle (Aviso de Segurança):** Assim como o JSON, o módulo nativo `pickle` consegue salvar as suas Instâncias exatas em um arquivo binário (incluindo qual a classe dela). Salve uma classe inteira e a recarregue. (Nota: Leia por que Pickle não deve ser recebido da internet por falhas de injeção de código).
