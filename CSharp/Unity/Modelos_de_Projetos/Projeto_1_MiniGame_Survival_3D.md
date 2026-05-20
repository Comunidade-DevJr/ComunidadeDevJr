# Projeto 1: Arena de Sobrevivência 3D (Survival MiniGame)

O objetivo deste projeto é construir um mini-jogo 3D completo em turnos ou ondas onde o jogador deve se mover, atirar em inimigos controlados por inteligência artificial (NavMesh) e sobreviver o maior tempo possível acumulando pontuação.

## Requisitos Core

### 1. Movimentação e Tiro do Jogador (Teclado e Mouse)
- Controle o jogador no plano 3D (WASD). O jogador deve olhar na direção do ponteiro do mouse na tela.
- Ao clicar com o botão esquerdo do mouse, instancie dinamicamente um Prefab de "Projetil/Bala" na boca do canhão da arma.
- O Projétil deve possuir um componente de velocidade física ou mover-se para a frente de forma contínua, destruindo-se automaticamente após 4 segundos para otimizar o uso da memória.

### 2. Inimigos Inteligentes (IA NavMesh e Spawn por Ondas)
- Crie um inimigo 3D com um componente `NavMeshAgent` que calcule o caminho e persiga o jogador continuamente pela cena.
- Configure um script `GerenciadorOndas` (WaveManager) que crie ondas de spawns de inimigos. Exemplo: Onda 1 cria 5 inimigos, Onda 2 cria 10 inimigos. Novas ondas iniciam apenas quando todos os inimigos da anterior forem eliminados.
- Se a Bala colidir com o Inimigo, destrua o Inimigo, exiba um efeito visual de explosão (ou instancie um efeito de partículas simples) e adicione 100 pontos ao score do jogador.

### 3. Interface de Usuário (HUD Canvas)
- Crie uma interface na tela (Canvas) contendo:
  - **Texto de Score**: Exibe a pontuação atualizada.
  - **Barra de Vida (Slider)**: Mostra os pontos de vida restantes do jogador. O jogo inicia com 100 de vida. Cada colisão direta do inimigo no jogador deve reduzir sua vida em 10 pontos.
  - **Tela de Game Over**: Um painel contendo a mensagem de Game Over e um botão "Jogar Novamente" para recarregar a cena inicial da partida.

### 4. Áudio e Efeitos
- Adicione um som de disparo de tiro tocado via `AudioSource` toda vez que a arma disparar.
- Adicione um som de explosão/impacto quando o inimigo for destruído.

---

## Dicas de Implementação
- **Detecção de Solo (NavMesh)**: Certifique-se de marcar o chão e os obstáculos como "Static" no Inspector da Unity e clicar no botão "Bake" na janela Navigation para assar a malha transitável antes de executar o jogo.
- **Cinemachine**: Para ter um visual premium, instale o pacote Cinemachine da Unity e configure uma câmera virtual "Orbital Transposer" para seguir o jogador com suavidade e amortecimento de balanço.
