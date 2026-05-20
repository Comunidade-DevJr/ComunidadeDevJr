# Projeto 3: Arena RPG (Combate Baseado em Turnos)

O objetivo deste projeto é exercitar profundamente os pilares da Programação Orientada a Objetos (Herança, Polimorfismo, Encapsulamento e Abstração) construindo um jogo de batalha em arena de texto (console) jogado em turnos entre um herói e um monstro.

## Requisitos Core

### 1. Hierarquia de Personagens (POO)
Crie uma classe base abstrata `Personagem`:
- Propriedades protegidas/públicas: `Nome` (string), `PontosVida` (int), `Ataque` (int), `Defesa` (int).
- Método virtual `Atacar(Personagem alvo)` que calcula o dano final causado como `Dano = AtaqueDoAtacante - DefesaDoAlvo`. Se o dano for menor que zero, considere 1 ponto de dano. Reduza os PontosVida do alvo.
- Método abstrato `UsarHabilidadeEspecial(Personagem alvo)` que cada subclasse deve implementar com mecânicas únicas.
- Propriedade booleana somente-leitura `EstaVivo => PontosVida > 0;`.

### 2. Classes de Heróis
Crie pelo menos duas subclasses de `Personagem`:
- **Guerreiro**: Habilidade especial `"Golpe Demolidor"` que dobra seu ataque no turno, mas consome 20 pontos de energia (Mana).
- **Mago**: Habilidade especial `"Bola de Fogo"` que ignora completamente a defesa do inimigo, causando dano mágico fixo baseado no seu ataque.

### 3. Classes de Monstros
Crie classes de monstros inimigos como:
- **Orc**: Habilidade especial `"Fúria"` que aumenta permanentemente seu atributo de ataque em 5 a cada vez que é usada.
- **Vampiro**: Habilidade especial `"Drenar Vida"` que causa dano ao herói e recupera a vida do próprio vampiro em 50% do dano causado.

### 4. Loop de Combate da Arena
Crie uma classe `Arena` que gerencie o loop do combate:
- Permita que o usuário escolha sua classe de herói e digite seu nome.
- Sorteie um monstro para enfrentar o herói.
- A cada turno, exiba a vida atual de ambos os combatentes e apresente um menu:
  `1 - Atacar Normal` | `2 - Usar Habilidade Especial` | `3 - Defender` (dobra a defesa do personagem para o próximo turno).
- O monstro age automaticamente no turno dele, decidindo aleatoriamente entre atacar normal ou usar habilidade especial.
- O combate continua até que um dos dois personagens morra (`EstaVivo == false`). Exiba uma mensagem final parabenizando o vencedor.

---

## Dicas de Implementação
- **Polimorfismo**: Chame `heroi.Atacar(inimigo)` ou `inimigo.UsarHabilidadeEspecial(heroi)` de forma polimórfica.
- **Sorteio Aleatório**: Use a classe `System.Random` para decidir as ações dos monstros e calcular variações críticas de danos (ex: 10% de chance de causar dano crítico de 1.5x).
