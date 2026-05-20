# Módulo 1: Introdução ao Unity Editor e Scripting - Exercícios

Todos os exercícios de Unity devem ser desenvolvidos escrevendo scripts em C# herdando de `MonoBehaviour` e anexados a `GameObjects` em cenas de teste no Unity Editor.

---

## Nível Iniciante (Dificuldade 1)

**Objetivo:** Compreender a estrutura básica do MonoBehaviour, mensagens de Debug e controle do componente Transform.

1. **Hello Unity**: Crie um script chamado `HelloWorld` que exiba no painel Console a mensagem `"Olá, Unity! Pronto para começar!"` assim que a cena do jogo iniciar.
2. **Ciclo de Inicialização**: Crie um script que implemente os métodos `Awake()`, `Start()`, `OnEnable()` e `OnDisable()`, imprimindo mensagens no console para entender a ordem de execução de cada um deles.
3. **Mover Objeto Manual**: Desenvolva um script que, ao iniciar (`Start`), teletransporte o GameObject atual para as coordenadas $X=0, Y=5, Z=0$ no espaço do jogo.
4. **Campo Serializado**: Crie uma variável float chamada `velocidade` visível no painel Inspector usando o atributo `[SerializeField]`. Altere o valor no Inspetor e imprima o valor no console no `Start`.
5. **Movimentação Lateral Contínua**: No método `Update()`, mova o GameObject continuamente para a direita (eixo X positivo) usando `transform.Translate` multiplicado por `Time.deltaTime` para regular a velocidade.
6. **Rotacionar Moeda**: Crie um script `Rotador` que rotacione continuamente um GameObject no eixo Y (como uma moeda girando) a uma taxa de 90 graus por segundo.
7. **Destruir em Segundos**: Desenvolva um script que destrua o GameObject ao qual ele está anexado exatamente 5 segundos após a inicialização da cena.
8. **Alterar Escala Dinâmica**: Escreva um script que, ao ser carregado, multiplique o tamanho do GameObject (sua escala) por 3 nos eixos X, Y e Z.
9. **Leitor de Posição**: Crie um script que exiba continuamente no console a posição atual do GameObject no espaço 3D usando `Debug.Log`.
10. **Ativar/Desativar GameObject**: Crie um script que desative o seu próprio GameObject (`gameObject.SetActive(false)`) se uma propriedade booleana declarada e editável no Inspector estiver marcada como verdadeira.

---

## Nível Intermediário (Dificuldade 2)

**Objetivo:** Trabalhar com entrada básica de teclado (Input clássico), manipulação vetorial (`Vector3`) e instanciação de Prefabs.

11. **Movimentação por Teclado Clássica**: Crie um comportamento de movimento. Se o usuário segurar as setas direcionais ou teclas WASD, o personagem deve se mover na tela correspondente usando `Input.GetAxis("Horizontal")` e `Input.GetAxis("Vertical")`.
12. **Girar para Olhar (LookAt)**: Crie uma propriedade `public Transform alvo;` para receber outro objeto da cena. No `Update`, rotacione o GameObject atual para que ele aponte/olhe sempre na direção do alvo usando `transform.LookAt(alvo)`.
13. **Spawneador Simples (Spawner)**: Crie um script Spawner. Crie um campo `public GameObject prefabInimigo;`. No método `Start`, instancie (`Instantiate`) 5 inimigos em posições ligeiramente aleatórias ao redor do spawner.
14. **Destruição por Proximidade**: Escreva um comportamento onde o script calcule a distância entre si mesmo e outro GameObject alvo na cena (`Vector3.Distance`). Se a distância for menor que 2 unidades, destrua a si mesmo.
15. **Instanciação com Tecla**: Desenvolva um script que, toda vez que o usuário pressionar a tecla `Espaço`, crie uma esfera de um Prefab na posição atual do emissor.
16. **Salto de Personagem (Jump Click)**: Faça um script de pulo visual. Ao clicar com o botão esquerdo do mouse na tela, mova a posição vertical (Y) do objeto instantaneamente em 2 unidades para cima, retornando-o lentamente para a posição original no Update.
17. **Ping-Pong de Posição**: Faça um GameObject mover-se de forma contínua para frente e para trás entre os eixos $X = -5$ e $X = 5$ de forma suave usando `Mathf.PingPong`.
18. **Escala Pulsante**: Crie um script que faça um objeto aumentar e diminuir de tamanho continuamente como se estivesse "pulsando" (utilizando a função `Mathf.Sin` associada a `Time.time`).
19. **Busca de GameObject por Código**: Crie um script que localize automaticamente um GameObject na cena que tenha a tag `"Player"` usando `GameObject.FindWithTag` e imprima o nome dele no console durante o `Start`.
20. **Limitador de Posição (Clamping)**: Crie uma mecânica que impeça a coordenada X do jogador de sair dos limites entre -10 e 10, travando o valor usando `Mathf.Clamp`.

---

## Nível Avançado (Dificuldade 3)

**Objetivo:** Desenvolver rotinas assíncronas (Coroutines), manipular vetores avançados de física (Raycasting básico) e criar gerenciadores de estado e fluxo de GameObjects dinâmicos.

21. **Spawner por Ondas com Coroutines**: Crie um spawner de inimigos que utilize uma Coroutine (`IEnumerator`). O spawner deve criar 1 inimigo a cada 2 segundos, parando temporariamente após instanciar 10 inimigos e aguardando 5 segundos antes de iniciar a próxima onda de spawns.
22. **Seguidor Suave (Smooth Damp / LERP)**: Crie um script de câmera ou seguidor. Faça um GameObject seguir a posição de outro de forma suave e com amortecimento de atraso usando a função `Vector3.Lerp` ou `Vector3.SmoothDamp`.
23. **Raycast para Seleção de Cliques**: Desenvolva um script de Raycast. Quando o jogador clicar com o botão esquerdo do mouse em qualquer ponto da tela, lance um raio de colisão invisível a partir da câmera (`Camera.main.ScreenPointToRay`). Se o raio colidir com um objeto, mude a cor desse objeto para vermelho.
24. **Contador de Vida e UI de Texto**: Crie um script contendo a vida de um personagem. Ao clicar em um botão na tela ou sofrer "dano fictício" com uma tecla, atualize um texto no console e destrua o personagem caso a vida chegue a 0.
25. **Instanciador Circular**: Escreva um algoritmo que instancie 12 cópias de um Prefab dispostas em círculo ao redor de um ponto central da cena, calculando os pontos de spawn usando funções trigonométricas (`Mathf.Cos` e `Mathf.Sin`).
26. **Rotador de Câmera Orbital**: Crie um script de órbita. Faça uma câmera girar suavemente ao redor de um objeto central na cena mantendo a mesma distância fixa quando o jogador mover o mouse mantendo o botão direito pressionado.
27. **Fade Out com Coroutine**: Crie um comportamento que reduza suavemente o canal Alfa da cor do material de um GameObject (transparência) até 0 ao longo de 3 segundos, e destrua o GameObject após sumir da tela.
28. **Gerenciador de Prefabs em Lista**: Crie uma lista pública de Prefabs no script. Ao pressionar uma tecla numérica (1, 2 ou 3), spawne o Prefab correspondente da lista na posição do jogador.
29. **Calculadora de Distância Bidirecional**: Escreva um script anexado a um objeto A. Ele deve monitorar todos os objetos na cena que tenham a tag `"Inimigo"`. Exiba no console uma lista atualizada indicando a distância de A para cada um dos inimigos ordenados do mais próximo ao mais distante.
30. **Manipulador de Direção de Movimento**: Crie um script que mova o jogador na direção exata para onde a câmera principal está olhando, projetando o vetor de direção da câmera no plano horizontal (eixo Y zerado) e normalizando o vetor para evitar acelerações diagonais.
