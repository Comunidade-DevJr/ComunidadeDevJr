# Módulo 3: Gameplay 3D, Animações e IA - Exercícios

Todos os exercícios devem ser desenvolvidos escrevendo scripts em C# para controle de comportamento tridimensional e testados no Unity Editor com modelos 3D ou primitivos da engine.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar a movimentação básica no espaço 3D, rotação simples e controle elementar do Animator.

1. **Movimento 3D Básico**: Crie um script de movimentação em 3D. O script deve ler as setas direcionais e alterar a posição do objeto nos eixos X e Z utilizando `transform.Translate`.
2. **Impulso de Salto 3D**: Crie um script que obtenha o componente `Rigidbody` (3D) do objeto e aplique uma força instantânea para cima (`Vector3.up`) quando a barra de espaço for pressionada.
3. **Mudar Parâmetro do Animator (Bool)**: Crie um script que ative (`true`) ou desative (`false`) o parâmetro booleano `"IsWalking"` no componente `Animator` do personagem quando ele estiver se movendo.
4. **Trigger de Ataque**: Escreva uma rotina onde o script ative o gatilho (`trigger`) de animação `"Attack"` no `Animator` sempre que o botão esquerdo do mouse for clicado.
5. **Olhar para o Cursor**: Crie um script de rotação de personagem 3D. O objeto deve girar suavemente no plano horizontal para apontar sua frente na direção onde o cursor do mouse está apontando na tela.
6. **Detector de Solo 3D**: Use `OnCollisionEnter` (3D) para identificar se o jogador tocou uma superfície física e exiba `"Tocou o solo!"` no console.
7. **Empurrão Físico 3D**: Desenvolva uma bala de canhão 3D. Ao colidir com qualquer objeto que possua um `Rigidbody`, aplique uma força forte no objeto empurrando-o na direção do impacto.
8. **Seguimento Linear Simples**: Crie um script `InimigoSeguidor` que mova o inimigo na direção do jogador de forma linear no Update usando `Vector3.MoveTowards`.
9. **Girar Moeda 3D**: Crie um script de rotação que gire um objeto 3D colecionável continuamente nos eixos X e Y de forma assíncrona.
10. **Parada Física de Rotação**: Desenvolva um script que limite a velocidade angular de rotação de um objeto físico 3D para evitar que ele fique rolando indefinidamente após colidir.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Integrar o componente NavMeshAgent para IA, gerenciar transições e velocidades de animação e configurar câmeras inteligentes.

11. **NavMesh Seguidor**: Configure um cenário com uma malha de navegação (NavMesh). Crie um script para o inimigo com o componente `NavMeshAgent` que siga a posição do jogador de forma contínua pelo cenário.
12. **Parada de Inimigo por Distância**: No exercício anterior, configure o inimigo para parar de andar e começar a atacar o jogador quando estiver a uma distância menor que 2 unidades do alvo.
13. **Blend Tree de Locomoção**: Crie uma Blend Tree no Animator Controller da Unity mapeando as animações de Idle (0), Walk (0.5) e Run (1.0). Atualize o valor do parâmetro float `"Speed"` no script enviando a velocidade real do Rigidbody.
14. **Salto com Trigger e GroundCheck**: Implemente um pulo físico 3D. O script deve ativar a animação `"Jump"` e aplicar força para cima apenas se o jogador estiver no chão e pressionar a tecla de pulo.
15. **Sistema de Patrulha de Inimigo**: Crie uma lista de pontos de passagem (`public Transform[] waypoints;`). Faça o `NavMeshAgent` do inimigo patrulhar de forma cíclica entre esses pontos, esperando 2 segundos em cada um antes de ir para o próximo.
16. **Camera Seguidora Suave (3D)**: Escreva um script para a câmera principal que a faça seguir o jogador a uma distância e altura fixas, suavizando o movimento através de `Vector3.Lerp`.
17. **Dano por Queda Físico**: Calcule a velocidade de queda do jogador. Se ele colidir com o solo vindo de uma queda com velocidade vertical $Y$ menor que -10, aplique "dano fictício" proporcional ao impacto.
18. **Evento de Animação (Animation Event)**: Adicione um evento em um frame específico da animação de ataque do personagem no Unity Editor para chamar a função `CausarDano()` no script C# e criar o efeito visual de impacto.
19. **Detector de Obstáculos à Frente (Raycast 3D)**: Faça o jogador lançar um raio físico invisível para a frente (`Physics.Raycast`) com alcance de 3 metros. Se houver uma parede ou porta, impeça-o de avançar e exiba um alerta.
20. **Animator Override Controller**: Crie um script que substitua em tempo de execução o conjunto de animações padrão do personagem por um conjunto alternativo (ex: mudando o andar comum por mancar) dependendo do estado de vida dele.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Implementar lógicas de IA avançadas (evasão, perseguição com raycast de validação), movimentação baseada em vetores de câmera (estilo Dark Souls/Zelda) e controle de Cinemachine.

21. **Locomoção Relativa à Câmera**: Desenvolva um script de movimentação em terceira pessoa. O personagem deve se mover na direção das teclas WASD relativa à rotação da câmera (se segurar "W", ele corre para a frente de onde a câmera está apontando, girando suavemente para a direção correta).
22. **IA com Máquina de Estados e Campo de Visão**: Desenvolva uma IA de inimigo com três estados (Patrulha, Perseguição e Ataque). O inimigo deve patrulhar até que o jogador entre em seu ângulo de visão de 90 graus na frente e não haja obstáculos sólidos entre eles (verificado usando Raycast 3D).
23. **Física de Escalada de Ladeiras**: Crie um controlador de personagem 3D que use `Physics.Raycast` para verificar a inclinação do chão sob os pés do jogador. Se a inclinação for maior que 45 graus, impeça o movimento e faça o personagem escorregar ladeira abaixo.
24. **Sistema de Trava de Alvo (Lock-On)**: Crie uma mecânica de combate. Ao pressionar o botão central do mouse, localize o inimigo mais próximo e force a câmera e o jogador a olharem e orbitarem ao redor desse inimigo continuamente até destravar.
25. **Ragdoll Ativado Dinamicamente**: Crie a estrutura física de Ragdoll (ossos físicos) no personagem 3D. Escreva um script que desative o componente `Animator` e ative a física do Ragdoll instantaneamente quando o personagem sofrer um impacto letal.
26. **NavMesh com Links Dinâmicos (Off-Mesh Link)**: Configure o cenário com plataformas separadas por um vão. Use links de NavMesh para permitir que a IA inteligente salte de uma plataforma para a outra, acionando a animação de pulo correspondente durante o salto.
27. **Tiro com Balística Realística**: Desenvolva um lança-granadas 3D. Ao disparar, calcule a trajetória parabólica do projétil e desenhe visualmente o caminho da curva da bala na tela do jogo usando um componente `LineRenderer` antes de efetuar o disparo físico.
28. **Cinemachine Camera Shake**: Integre o pacote Cinemachine da Unity. Escreva um script que acione uma vibração de ruído na câmera virtual Cinemachine (`MultiChannelPerlin`) toda vez que o jogador disparar uma arma ou sofrer uma colisão forte.
29. **IA Fuga Inteligente (Evade)**: Crie um comportamento de IA de fuga. O inimigo deve varrer 8 direções ao seu redor e usar o `NavMeshAgent` para correr exatamente na direção transitável que o afasta o máximo possível da posição do jogador.
30. **Escalada Dinâmica com IK (Inverse Kinematics)**: Pesquise sobre cinemática inversa (IK) no Animator da Unity. Escreva um script que ajuste a posição dos pés do modelo 3D do personagem dinamicamente para que os pés fiquem sempre apoiados exatamente na altura correta do degrau da escada ou terreno inclinado que estiver pisando.
