# Módulo 2: Física, Colisões e Gameplay 2D - Exercícios

Todos os exercícios devem ser desenvolvidos escrevendo scripts em C# e configurando componentes físicos 2D (`Rigidbody2D`, `Collider2D`) no Unity Editor.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Compreender a física de corpos rígidos 2D, aplicação de forças simples e detecção de colisões.

1. **Adicionar Impulso Inicial**: Crie um script que obtenha a referência do `Rigidbody2D` do GameObject atual e aplique uma força instantânea (`ForceMode2D.Impulse`) para cima no `Start()`.
2. **Empurrão Horizontal**: Desenvolva uma mecânica que, ao pressionar a tecla `Setas para os lados`, adicione uma força horizontal contínua no Rigidbody2D.
3. **Detector de Obstáculos Sólidos**: Escreva um script que identifique colisões sólidas usando `OnCollisionEnter2D`. Caso bata em uma parede com a tag `"Parede"`, mude a escala do objeto para indicar esmagamento.
4. **Coletor de Moedas (Trigger)**: Crie um script de coleta de itens usando `OnTriggerEnter2D`. Quando o jogador passar por um objeto com a tag `"Moeda"`, exiba `"Moeda Coletada!"` no console e destrua o item.
5. **Gravidade Alterada**: Desenvolva um script que dobre o multiplicador de gravidade (`gravityScale`) do `Rigidbody2D` assim que o objeto for instanciado.
6. **Detector de Saída de Gatilho**: Use o método `OnTriggerExit2D` para detectar quando um objeto sai de uma zona demarcada (ex: saindo da água) e exiba `"Fora da zona segura!"` no console.
7. **Empuxo Constante**: Crie um script que aplique uma força contínua para cima (`FixedUpdate()`) no Rigidbody2D simulando um balão flutuando de forma lenta.
8. **Parada Física Abrupta**: Desenvolva um script que zere a velocidade física linear (`velocity = Vector2.zero`) e angular do `Rigidbody2D` se o usuário pressionar a tecla `S`.
9. **Destruição por Queda**: Crie um limitador de queda. Se a coordenada Y do objeto dinâmico cair abaixo de -10 no cenário, destrua-o automaticamente.
10. **Rebote Físico (Material)**: Configure um script que modifique dinamicamente a elasticidade (Bounciness) de um `PhysicsMaterial2D` anexado ao Collider do objeto em tempo de execução ao pressionar a tecla `B`.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Implementar o Novo Input System, gerenciar estados de colisão complexos e aplicar vetores de força controlados.

11. **Movimentação do Novo Input System**: Configure uma Action no Novo Input System para ler um vetor bidimensional (`Vector2`). Mova o Rigidbody2D do jogador no eixo horizontal baseado nessa leitura.
12. **Salto com Força Física (Jump)**: Use o Novo Input System para detectar um clique de botão (Action de Button). Aplique um impulso vertical para cima no Rigidbody2D caso o jogador pressione o botão de pulo.
13. **Verificador de Chão (Grounded Check)**: Crie uma verificação de pulo. O jogador só pode pular se um sensor circular virtual (`Physics2D.OverlapCircle`) posicionado sob seus pés detectar colisão com a camada (Layer) `"Chao"`.
14. **Gatilho de Dano com Atraso (Stay)**: Crie uma poça de lava usando Collider 2D com Is Trigger. Use `OnTriggerStay2D` para aplicar "dano fictício" (imprimir no console) a cada 0.5 segundos enquanto o jogador permanecer parado dentro da lava.
15. **Empurrador Lateral (Bumper)**: Crie um objeto "Bumper". Quando o jogador colidir com ele (`OnCollisionEnter2D`), calcule a direção entre o bumper e o jogador, e aplique uma força forte empurrando o jogador para longe na direção contrária.
16. **Plataforma Unidirecional (One-Way)**: Configure uma plataforma usando os componentes `PlatformEffector2D` e `BoxCollider2D` na Unity. Escreva um script que desative temporariamente a colisão da plataforma se o jogador segurar a tecla de seta para baixo, permitindo que ele caia por ela.
17. **Arrasto de Água (Drag Dinâmico)**: Crie um script de zona de água. Quando o jogador entrar no gatilho da água, aumente o arrasto linear (`linearDrag`) do seu `Rigidbody2D` para 5 para simular resistência física da água. Ao sair, retorne para 0.
18. **Seguidor de Mouse Físico**: Desenvolva um script que converta a posição do cursor do mouse na tela para coordenadas do jogo (`Camera.main.ScreenToWorldPoint`) e use forças físicas (`AddForce`) para atrair suavemente o Rigidbody2D na direção do mouse.
19. **Detector de Velocidade Máxima**: Escreva um script que monitore a velocidade linear (`velocity.magnitude`) do Rigidbody2D no `FixedUpdate()`. Se a velocidade ultrapassar o limite de `velocidadeMaxima` (float), force-a de volta ao limite.
20. **Plataforma Móvel com Kinematic**: Crie uma plataforma móvel com `Rigidbody2D` marcado como Kinematic. Faça a plataforma mover-se de forma suave e contínua entre dois pontos, garantindo que o jogador se mova junto com ela quando estiver em cima (fazendo o jogador virar filho da plataforma na hierarquia ao colidir).

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Criar mecânicas de física avançada 2D, raycasting complexo para mira ou sensores, e manipulação fina de componentes de articulação (Joints).

21. **Giroscópio / Gancho de Escala (DistanceJoint2D)**: Crie uma mecânica de gancho (Grappling Hook). Quando o jogador clicar com o botão do mouse em um ponto do cenário, lance um Raycast2D. Se acertar um teto, instancie um `DistanceJoint2D` dinamicamente em código ligando o jogador ao ponto atingido para fazê-lo balançar fisicamente.
22. **Raycast 2D de Visão de Inimigo**: Desenvolva o sensor de um inimigo. A cada frame, lance um `Physics2D.Raycast` a partir dos olhos do inimigo para a frente. Se o raio colidir com o jogador (identificado pela tag ou layer) dentro de uma distância máxima de 8 unidades sem nenhuma parede bloqueando o caminho, exiba no console `"Jogador avistado!"`.
23. **Imã Físico (Força de Atração/Repulsão)**: Desenvolva um script de ímã. Use `Physics2D.OverlapCircleAll` para encontrar todos os Rigidbodies em um raio de 5 unidades. Aplique forças de atração em direção ao centro do ímã para objetos metálicos (Layer `"Metal"`) ou forças de repulsão para objetos magnéticos contrários.
24. **Sistema de Pulo Duplo com Buffer de Input**: Desenvolva uma lógica robusta de movimentação de plataforma. Permita pulo duplo apenas se o jogador já tiver realizado o primeiro pulo e implemente um buffer de input (se o botão de pulo for pressionado 0.1s antes de tocar o chão, execute o pulo assim que tocar).
25. **Projétil com Física de Queda Balística**: Crie um canhão que dispare balas físicas. O script de disparo deve calcular o vetor de velocidade inicial necessário em $X$ e $Y$ para atingir um alvo específico no cenário considerando a aceleração da gravidade e aplicar essa velocidade no disparo.
26. **Controle de Atrito Dinâmico na Parede (Wall Slide)**: Desenvolva uma mecânica de deslizar na parede. Se o jogador estiver colidindo lateralmente com uma parede e caindo, reduza sua velocidade de descida para simular atrito de escalada e permita que ele execute um pulo de parede (Wall Jump) empurrando o corpo na direção oposta.
27. **Quebrar Articulação por Peso (HingeJoint2D)**: Crie uma ponte suspensa composta por múltiplos segmentos interligados por `HingeJoint2D`. Adicione um script que monitore a força de reação da articulação. Se o jogador (ou um objeto pesado) passar pela ponte e exercer uma força maior que o limite, quebre a articulação destruindo o componente joint.
28. **Controle de Rotação Suave para Frente (Ajuste de Torque)**: Crie um script para um veículo 2D (estilo moto de física). Ao pressionar teclas de rotação no ar, aplique um torque (`AddTorque`) ao `Rigidbody2D` para ajustar a inclinação da moto suavemente para pousar com as rodas no chão.
29. **Lançador Estilo Angry Birds (SlingShot)**: Desenvolva uma mecânica de estilingue 2D. O jogador clica sobre um objeto e o arrasta com o mouse dentro de um raio limite. Ao soltar o mouse, calcule a distância do arraste e aplique um impulso físico correspondente na direção contrária de forma a lançar o projétil.
30. **Esteira Rolante Física**: Crie uma esteira rolante usando `SurfaceEffector2D`. Escreva um script associado à esteira que inverta o sentido do rolamento e altere a velocidade de transporte dos objetos de acordo com um temporizador cíclico ou o pressionar de um botão no cenário do jogo.
