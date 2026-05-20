# Projeto 5: ArenaRPG (Jogo RPG de Texto CLI)

Este projeto tem o objetivo de treinar intensamente os conceitos de Programação Orientada a Objetos (POO) em PHP rodando no terminal. Você construirá uma arena de batalhas baseada em turnos, aplicando herança, encapsulamento e polimorfismo.

## Requisitos Core

### 1. Modelagem de Classes
Crie uma estrutura de classes orientada a objetos:
-   **Classe Abstrata `Personagem`:**
    -   Atributos protegidos: `nome` (string), `vida` (int), `forca` (int), `defesa` (int).
    -   Métodos públicos: `atacar(Personagem $alvo): void`, `receberDano(int $dano): void`, `estaVivo(): bool`.
-   **Classes de Personagens Específicos (Herança):**
    -   `Guerreiro`: Ganha bônus de defesa adicional temporário.
    -   `Mago`: Consome `mana` para lançar feitiços de dano alto (precisa controlar o atributo `mana`).
    -   `Arqueiro`: Chance de acerto crítico (dano dobrado) baseada em sorte.

### 2. O Fluxo de Batalha (Loop de Jogo)
-   O script CLI inicializa e pede ao usuário para digitar o nome do seu herói e escolher sua classe (1. Guerreiro, 2. Mago, 3. Arqueiro).
-   O sistema gera um inimigo aleatório (ex: "Orc Enfurecido" ou "Dragão Bebê").
-   **Loop de Combate:** O combate acontece em turnos:
    -   **Turno do Jogador:** Exibe a vida atual do jogador e do inimigo. Permite escolher entre: `1. Atacar` ou `2. Habilidade Especial` (específica de cada classe).
    -   **Turno do Inimigo:** O inimigo realiza uma ação de ataque automático contra o jogador.
-   O combate termina quando a vida de algum personagem chegar a 0.

### 3. Persistência de Pontuação (Placar)
Ao final da batalha, caso o jogador vença, o sistema deve salvar seu nome e a quantidade de turnos que levou para vencer em um arquivo `placar.txt` ou `placar.json`. O jogo deve ter uma opção na tela inicial para exibir os 5 melhores scores salvos.

---

## Dicas de Implementação
-   Use `declare(strict_types=1);` no topo de todos os arquivos de classes para garantir tipagem estrita nos parâmetros e retornos.
-   Para simular fatores aleatórios de ataque ou habilidades, use a função nativa `random_int(min, max)`.
