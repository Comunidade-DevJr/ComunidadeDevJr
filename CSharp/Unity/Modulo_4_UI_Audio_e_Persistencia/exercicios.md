# Módulo 4: UI, Áudio, FSM e Persistência - Exercícios

Todos os exercícios devem ser desenvolvidos escrevendo scripts em C# focando em interface de usuário (Canvas/TextMeshPro), controladores de áudio, máquinas de estados (FSM) e salvamento de dados locais no Unity Editor.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Praticar a manipulação básica de UI de texto, sliders, botões e reprodução simples de áudio.

1. **Atualizador de Score UI**: Crie um script que atualize o texto de um componente `TextMeshProUGUI` na tela do jogo sempre que uma propriedade inteira `pontos` for alterada.
2. **Barra de Vida Proporcional**: Crie um script que controle um `Slider` do Canvas. Escreva uma função `SetVida(int atual, int maxima)` que ajuste o valor decimal da barra de forma proporcional.
3. **Botão de Clique Simples**: Crie um script de botão. Associe a função `OnCLick` do botão do Canvas via código no `Start()` usando `button.onClick.AddListener()`.
4. **Tocar Efeito de Som**: Crie um script contendo a referência de um `AudioSource` e um `AudioClip`. Ao pressionar a barra de espaço, toque o efeito de som uma única vez usando `PlayOneShot()`.
5. **Controle de Mute**: Desenvolva uma mecânica que ative ou desative o silenciador (`mute = true/false`) do `AudioSource` da cena inteira ao pressionar a tecla `M`.
6. **Salvando Recorde (PlayerPrefs)**: Crie uma rotina que salve a pontuação atual do jogador na chave `"Recorde"` do `PlayerPrefs` ao encerrar ou perder a partida.
7. **Carregando Recorde**: No `Start()` do seu jogo, carregue a pontuação salva no `PlayerPrefs` na chave `"Recorde"`. Se não existir, exiba `0`. Mostre o resultado em um texto TMP.
8. **Slide de Ajuste de Volume**: Crie um script associado a um Slider de Menu. Ajuste o volume global do seu `AudioSource` diretamente baseado no valor do slider (variando de 0.0 a 1.0).
9. **Mudar Cor de Botão**: Escreva um comportamento onde, ao clicar em um botão da tela, a cor de transição do botão seja alterada dinamicamente via script.
10. **Zerar PlayerPrefs**: Crie um script que delete todas as chaves salvas no `PlayerPrefs` (`PlayerPrefs.DeleteAll()`) ao clicar em um botão "Zerar Configurações".

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Desenvolver uma máquina de estados finita básica (FSM), manipular som 3D e salvar dados estruturados em JSON simples.

11. **FSM de Inimigo Simples**: Crie uma máquina de estados finita simples usando um `enum` (`Patrulhar`, `Perseguir`). Altere o estado no script com base na proximidade do jogador e exiba o estado ativo no console.
12. **Alternador de Cenas (SceneManager)**: Crie um script de menu. Ao clicar no botão "Iniciar Jogo", carregue a cena de gameplay de índice `1` usando `SceneManager.LoadScene()`. Trate a importação do namespace de gerenciamento de cenas.
13. **Painel de Pausa**: Desenvolva um script que congele o tempo de execução do jogo (`Time.timeScale = 0f`) e abra um painel de UI de pausa na tela quando a tecla `Escape` for pressionada. Pressionar novamente deve retomar o jogo (`timeScale = 1f`).
14. **Som 3D Dinâmico**: Configure um `AudioSource` para modo 3D (`spatialBlend = 1.0`). Escreva um script que simule o som de um rádio no cenário que fica mais silencioso ou barulhento conforme a câmera se afasta dele na cena 3D.
15. **Playlist de Música Linear**: Crie um script gerenciador de áudio. Declare um array contendo 3 músicas (`AudioClip`). Quando a primeira música terminar de tocar no `AudioSource`, comece a tocar a segunda automaticamente e assim por diante.
16. **Salvar Configurações DTO**: Crie uma classe simples `ConfiguracoesJogo` contendo float volume e int dificuldade. Crie métodos para serializar esse objeto usando `JsonUtility.ToJson` e salve-o em um arquivo de texto no disco na pasta temporária `Application.persistentDataPath`.
17. **Carregar Configurações JSON**: Escreva a rotina inversa do exercício anterior para carregar e deserializar o JSON do arquivo local utilizando `JsonUtility.FromJson` no `Start()`.
18. **Mapeamento de Botão de Inventário**: Crie uma interface de inventário rápida. Ao clicar na tecla `I`, alterne a visibilidade do painel de inventário na tela e trave/destrave o cursor do mouse no centro da tela (`Cursor.lockState`).
19. **FSM de Alerta Visível**: Crie um indicador visual de alerta acima da cabeça do inimigo (um ícone/imagem). Conforme a FSM do inimigo muda de estado (Patrulha para Perseguição), altere a imagem dinâmica para uma exclamação vermelha.
20. **Detector de Som Ambiente Dinâmico**: Crie uma área de floresta usando Trigger. Quando o jogador entrar no gatilho, faça um crossfade (transição suave de volume) diminuindo a música da cidade e aumentando o som de grilos da floresta.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver sistemas de salvar/carregar complexos (criptografados ou múltiplos slots), interfaces ricas (inventários interativos com drag and drop simples) e FSMs completas orientadas a objetos.

21. **Salvar Slots de Jogo Dinâmicos**: Crie um gerenciador de salvamento que suporte 3 slots diferentes. O jogador pode salvar ou carregar o progresso do jogo (vida, posição, itens) escolhendo o Slot 1, 2 ou 3 em botões do Canvas, gravando arquivos separados no disco.
22. **Máquina de Estados de Estado Abstrato (State Pattern)**: Implemente o padrão de projeto State (FSM avançada). Crie uma classe abstrata `StateBase` com métodos `Enter()`, `Update()` e `Exit()`. Crie as subclasses concretas de estados para o jogador (IdleState, WalkState, JumpState) gerenciando a transição através de uma classe controladora.
23. **Sistema de Inventário com HUD Interativo**: Desenvolva uma interface de inventário baseada em slots. O jogador pode coletar itens do cenário que preenchem os espaços vazios do HUD. Clique com o botão direito sobre o slot deve consumir o item (ex: poção que regenera a vida) e atualizar a UI da barra de vida.
24. **Sistema de Pop-up de Diálogos com Filas (Queue)**: Desenvolva uma UI de diálogos estilo RPG. Crie uma fila (`Queue<string>`) de diálogos no script. Ao clicar em um NPC, exiba o primeiro texto em um painel do Canvas. Clicar no botão "Avançar" deve remover o texto da fila e exibir o próximo, ocultando a janela quando a fila ficar vazia.
25. **Gerenciador de Áudio Master com AudioMixer**: Configure um `AudioMixer` na Unity dividindo canais de som em "Musica" e "Efeitos". Crie um menu com sliders de volume independentes que alterem a atenuação de decibéis de cada canal do AudioMixer em tempo real usando `AudioMixer.SetFloat()`.
26. **Mini-Mapa UI Dinâmico**: Crie um mapa do jogo no canto superior direito da tela. Configure uma câmera secundária apontada de cima e direcione a renderização dela para um componente do Canvas utilizando a tecnologia `RenderTexture`.
27. **FSM de Inteligência Artificial de Chefe (Boss FSM)**: Desenvolva a FSM de um Boss com 3 fases de combate baseadas em sua vida:
    - Fase 1 (Vida > 70%): Ataques normais lentos.
    - Fase 2 (Vida entre 30% e 70%): Aumenta velocidade e dispara projéteis.
    - Fase 3 (Vida < 30%): Modo fúria (dobra dano e altera o material visual para vermelho).
28. **Salvamento Criptografado de SaveGame**: Crie um utilitário de persistência JSON. Antes de gravar o JSON do jogo em formato de texto comum no disco do computador do jogador, aplique uma criptografia simétrica simples (como XOR ou AES) para impedir que o savegame seja adulterado.
29. **Grade de Loja Virtual do Jogo**: Crie um HUD de loja. Exiba itens, imagens e preços. Ao clicar no botão de comprar, valide se o jogador tem ouro suficiente salvo na persistência. Caso sim, reduza o ouro, salve o novo valor no disco e adicione o item ao inventário visual na tela.
30. **Efeito Sonoro Dinâmico por Passos de Terreno**: Desenvolva um script de passos do jogador. Lance um Raycast para baixo a cada intervalo de caminhada. Detecte se o chão sob os pés do jogador tem o material físico ou tag de `"Grama"`, `"Madeira"` ou `"Metal"`, e reproduza no `AudioSource` o som de passo exato correspondente ao tipo de solo.
