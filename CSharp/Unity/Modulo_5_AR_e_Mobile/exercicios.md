# Módulo 5: Desenvolvimento Mobile e Realidade Aumentada (AR) - Exercícios

Todos os exercícios devem ser desenvolvidos em C# focando na manipulação de toques na tela (Touch Input) e no framework AR Foundation da Unity.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Exercitar a leitura de toques na tela (Touch Input), fases de toque e configurações simples de desempenho mobile.

1. **Detector de Toque na Tela**: Crie um script que exiba no painel Console do celular `"Toque detectado!"` toda vez que o jogador encostar o dedo em qualquer posição da tela.
2. **Coordenadas de Toque**: Modifique o script anterior para exibir a coordenada exata de pixel ($X$ e $Y$) onde o toque aconteceu na tela do aparelho.
3. **Controle de Fases de Toque**: Crie um script que detecte as três principais fases de toque e exiba mensagens separadas para: `Começou a tocar`, `Arrastou o dedo` e `Retirou o dedo`.
4. **Contador de Dedos (Multi-Touch)**: Desenvolva uma lógica que imprima no console quantos dedos estão encostados na tela do celular simultaneamente (toques simultâneos).
5. **Travando Taxa de Quadros (FPS)**: Crie um script gerenciador que limite o desempenho do aplicativo para rodar a no máximo 30 quadros por segundo (`Application.targetFrameRate = 30`) para economizar bateria em aparelhos antigos.
6. **Mapeamento de Botões de Toque (UI)**: Crie botões de toque na tela usando Canvas. Configure um botão "Atirar" e faça a ação ser lida por script simulando clique do teclado.
7. **Empurrão Horizontal por Arrasto**: Crie um script que mova um GameObject 2D para a esquerda ou direita dependendo do sentido e velocidade que o usuário arrastar o dedo na tela.
8. **Detecção de Orientação de Tela**: Escreva um script que detecte se o celular está em modo Retrato (Portrait) ou Paisagem (Landscape) e exiba um alerta TMP na tela caso a orientação seja alterada.
9. **Simulador de Vibração Nativo**: Crie um script que execute uma vibração física curta no aparelho celular (`Handheld.Vibrate()`) toda vez que o jogador sofrer um dano ou colisão na partida.
10. **Aviso de Carregamento de Bateria**: Pesquise sobre as propriedades do sistema e crie um script que verifique a carga da bateria do celular (`SystemInfo.batteryLevel`) e exiba um alerta caso a bateria esteja abaixo de 15%.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Implementar seleções por toque usando Raycast comum em 3D, configurar gerenciadores de AR e programar a detecção de planos reais.

11. **Arrastar e Soltar Objeto na Tela (Drag and Drop)**: Desenvolva um script que permita ao usuário selecionar um GameObject 3D na cena ao tocá-lo com o dedo na tela e arrastá-lo de forma contínua pelo cenário usando Raycast da câmera.
12. **Toque Duplo (Double Tap)**: Desenvolva uma lógica que reconheça um toque duplo rápido (Double Tap) do usuário sobre o mesmo ponto da tela dentro de um intervalo de 0.3 segundos para disparar uma ação especial.
13. **Verificar Planos Ativos (AR Foundation)**: Configure um `ARPlaneManager` na cena. Crie um script que monitore a quantidade de planos físicos (chão/mesas) detectados pela câmera de AR e exiba o contador em um painel do HUD.
14. **Posicionador de Cubos em AR**: Escreva um script utilizando `ARRaycastManager`. Quando o usuário der um toque simples na tela, lance um Raycast de AR. Se colidir com um plano físico detectado, instancie um cubo 3D virtual exatamente no ponto da colisão real.
15. **Ocultar Planos Detectados**: Crie um botão de menu na tela de AR. Ao clicar, o script deve buscar todos os planos gerados pelo `ARPlaneManager` e desativar seus componentes visuais de renderização (`LineRenderer` / `MeshRenderer`), limpando a visão do usuário.
16. **Verificar Conectividade de Sensor**: Use APIs do Unity para verificar se o celular de teste possui o sensor de Giroscópio integrado e ativo fisicamente. Se não possuir, exiba uma mensagem de alerta informando a incompatibilidade.
17. **Destruir Cubo Selecionado em AR**: Na mecânica de AR, faça o toque sobre um cubo virtual instanciado anteriormente destruí-lo (usando raycast comum da câmera projetado sobre o plano virtual).
18. **Ajustar Escala por Slider (AR)**: Crie um slider na tela de AR. Associe o valor do slider ao tamanho (escala local) do objeto virtual selecionado para permitir aumentar ou diminuir o móvel na tela.
19. **Girar Objeto por Toque Lateral**: Desenvolva uma mecânica onde deslizar o dedo horizontalmente na metade direita da tela do telefone rotacione o objeto 3D virtual selecionado ao redor de seu eixo vertical Y.
20. **Detector de Perda de Rastreamento (Tracking State)**: Escreva um script que monitore o status de rastreamento do `ARSession`. Se o celular for apontado para o escuro ou movido muito rapidamente (perdendo o rastreamento), exiba um painel visual avisando `"Movimente o celular devagar para calibrar"`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver lógicas de AR interativas avançadas (toque com pinça para zoom, rotação com dois dedos, mapeamento de profundidade de AR e otimização profunda de compilação mobile).

21. **Zoom Dinâmico com Pinça (Pinch Gesture)**: Desenvolva um script de entrada por gestos. Ao usar dois dedos na tela, calcule a distância entre os toques. Conforme os dedos se afastam ou se aproximam (efeito pinça), altere o tamanho (escala) do objeto 3D virtual focado na cena.
22. **Girar Objeto com Dois Dedos (Twist Gesture)**: Desenvolva a lógica que calcula o ângulo de rotação entre dois toques simultâneos na tela do aparelho móvel, rotacionando o objeto correspondente conforme o usuário gira os dois dedos na tela.
23. **Colocar Objeto Apenas em Planos Horizontais**: Configure o `ARRaycastManager` para filtrar resultados do Raycast. Garanta que o spawn de objetos 3D ocorra apenas se o plano detectado for estritamente horizontal (chão ou mesa) e ignore planos verticais (paredes).
24. **Sistema de Oclusão Física (AR Occlusion)**: Pesquise e integre o pacote `AROcclusionManager` da Unity. Configure a câmera para ocultar partes do objeto virtual 3D que ficarem posicionados atrás de elementos do mundo real (como pernas de cadeiras reais ou cantos de paredes físicas).
25. **Gerenciador de Spawns Limitados em AR**: Desenvolva uma rotina que impeça o spawn infinito de objetos no cenário. O usuário só pode posicionar um novo móvel na cena se a distância deste em relação a outros móveis já instanciados for maior do que 1 metro, exibindo um alerta visual vermelho de colisão se tentar colocar muito próximo.
26. **AR Light Estimation (Estimativa de Luz Real)**: Configure a estimativa de iluminação no `ARCameraManager`. Escreva um script que capture a intensidade de luz real capturada pela câmera física do telefone e ajuste o brilho e a intensidade da fonte de luz virtual (Directional Light) da cena Unity para combinar as sombras do objeto virtual com o cômodo real.
27. **Salvar Coordenadas AR no Disco (Persistence)**: Desenvolva uma funcionalidade de salvar posições. O script deve registrar as coordenadas locais relativas de todos os objetos virtuais instanciados no cenário real de AR e salvá-los em formato JSON para recarregar exatamente no mesmo ponto físico quando o aplicativo for reiniciado.
28. **Modo Economia de Energia Inteligente**: Escreva um script de otimização de bateria. Se o aplicativo não registrar nenhum toque na tela ou alteração de posição do acelerômetro do smartphone nos últimos 15 segundos, reduza a taxa de quadros de execução (`targetFrameRate`) para 15 FPS. Retorne para 60 FPS assim que detectar atividade do usuário.
29. **Mapeamento de Nuvem de Pontos (ARPointCloud)**: Desenvolva um script que desenhe pequenos círculos ou efeitos visuais em tempo real na tela exatamente sobre cada ponto de recurso físico (Feature Point) que o motor de AR estiver usando para calcular a profundidade do cenário.
30. **Compressão Automática de Texturas Mobile via Editor Script**: Crie um script de editor da Unity (colocado na pasta `/Editor`) que varra automaticamente todas as imagens e texturas importadas para o projeto e as converta para o formato de compressão ASTC ou ETC2 otimizado para plataformas Android e iOS ao iniciar um build móvel.
