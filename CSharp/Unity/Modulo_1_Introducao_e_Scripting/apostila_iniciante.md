# Módulo 1 — Introdução e Scripting Unity
## Apostila Iniciante 🟢

> **Pré-requisitos:** Conhecimento básico de C# (variáveis, if/else, funções). Nenhuma experiência com Unity é necessária.

---

## 1. A Interface do Unity Editor

Ao abrir o Unity, você verá cinco janelas principais. Entendê-las é o primeiro passo!

```
┌──────────────────────────────────────────────────────────────┐
│  TOOLBAR  (Play ▶ / Pause ⏸ / Step ⏭)                       │
├─────────────┬──────────────────────────┬────────────────────┤
│  Hierarchy  │        Scene View        │     Inspector      │
│  (objetos   │    (visualizar cena)     │  (propriedades do  │
│   da cena)  │                          │   objeto selecionado)│
├─────────────┴──────────────────────────┴────────────────────┤
│              Project (seus arquivos)  │  Console (logs)     │
└─────────────────────────────────────────────────────────────┘
```

| Janela | O que faz | Atalho |
|--------|-----------|--------|
| **Hierarchy** | Lista todos os GameObjects da cena atual | — |
| **Scene View** | Onde você posiciona e visualiza objetos | `F` para focar seleção |
| **Inspector** | Mostra e edita propriedades do objeto selecionado | — |
| **Project** | Seus assets (scripts, texturas, prefabs, etc.) | `Ctrl+F` para buscar |
| **Console** | Exibe mensagens de Debug.Log e erros | `Ctrl+Shift+C` |

### Dica de Ouro 💡
> Arraste a janela **Game View** para ficar ao lado da **Scene View**. Assim você vê o jogo e a cena ao mesmo tempo!

---

## 2. Meu Primeiro Script — MonoBehaviour

Todo script Unity herda de `MonoBehaviour`. Quando você cria um script pelo menu *Assets → Create → C# Script*, o Unity já cria a estrutura básica:

```csharp
using UnityEngine; // Importa tudo do Unity (Transform, Vector3, etc.)

// O nome da classe DEVE ser igual ao nome do arquivo!
public class MeuPrimeiroScript : MonoBehaviour
{
    // === VARIÁVEIS (visíveis no Inspector) ===
    public float velocidade = 5f;   // public → aparece no Inspector
    private int vidas = 3;          // private → apenas no código

    // Awake() → chamado UMA VEZ, antes de tudo
    void Awake()
    {
        Debug.Log("Awake chamado! Objeto: " + gameObject.name);
    }

    // Start() → chamado UMA VEZ, quando o objeto aparece na cena
    void Start()
    {
        Debug.Log("Start chamado! Posição inicial: " + transform.position);
    }

    // Update() → chamado TODO FRAME (60x por segundo, ou mais)
    void Update()
    {
        // Aqui vai a lógica que precisa rodar constantemente
    }
}
```

### Como adicionar o script a um GameObject:
1. Crie um GameObject vazio: menu `GameObject → Create Empty`
2. Selecione o objeto na Hierarchy
3. No Inspector, clique em **Add Component**
4. Digite o nome do script e clique nele

---

## 3. Awake, Start e Update — Quando Usar Cada Um?

```csharp
public class ExemploOrdem : MonoBehaviour
{
    [Header("Configurações")] // Cria um título no Inspector
    public string nomeDoPersonagem = "Herói";

    // AWAKE: Use para inicializar referências internas
    // Roda ANTES do Start, mesmo se o componente estiver desabilitado
    void Awake()
    {
        // Exemplo: pegar componentes do próprio objeto
        Debug.Log($"Awake: {nomeDoPersonagem} está acordando!");
    }

    // START: Use para lógica de início que depende de outros objetos
    // Todos os Awake() já rodaram quando o Start é chamado
    void Start()
    {
        Debug.Log($"Start: {nomeDoPersonagem} está pronto para jogar!");
        Debug.Log($"Posição de início: {transform.position}");
    }

    // UPDATE: Use para input, movimento, lógica contínua
    // Roda a cada frame — NÃO coloque coisas pesadas aqui sem necessidade
    void Update()
    {
        // Detecta tecla pressionada
        if (Input.GetKeyDown(KeyCode.Espaco))
        {
            Debug.Log("Barra de espaço pressionada!");
        }
    }
}
```

> **Resumo visual:**
> ```
> Awake() → [todos os objetos] → Start() → Update() → Update() → Update() → ...
> ```

---

## 4. Transform — Movendo e Rotacionando Objetos

O componente `Transform` controla a **posição**, **rotação** e **escala** de todo GameObject.

```csharp
public class ManipulandoTransform : MonoBehaviour
{
    public float velocidade = 3f;
    public float rotacaoVelocidade = 90f; // graus por segundo

    void Start()
    {
        // === POSIÇÃO ===
        transform.position = new Vector3(0f, 1f, 0f); // Define posição no mundo
        transform.localPosition = new Vector3(0f, 0f, 0f); // Posição relativa ao pai

        // === ROTAÇÃO ===
        transform.rotation = Quaternion.identity; // Sem rotação
        transform.eulerAngles = new Vector3(0f, 45f, 0f); // 45° no eixo Y

        // === ESCALA ===
        transform.localScale = new Vector3(1f, 1f, 1f);    // Tamanho normal
        transform.localScale = new Vector3(2f, 2f, 2f);    // Dobro do tamanho
    }

    void Update()
    {
        // MOVER para frente (direção local do objeto)
        transform.Translate(Vector3.forward * velocidade * Time.deltaTime);

        // ROTACIONAR suavemente no eixo Y
        transform.Rotate(0f, rotacaoVelocidade * Time.deltaTime, 0f);

        // MOVER com teclas WASD
        float horizontal = Input.GetAxis("Horizontal"); // A/D ou ←/→
        float vertical   = Input.GetAxis("Vertical");   // W/S ou ↑/↓

        Vector3 movimento = new Vector3(horizontal, 0f, vertical);
        transform.Translate(movimento * velocidade * Time.deltaTime);
    }
}
```

> **Por que `Time.deltaTime`?**
> Multiplicar pelo `deltaTime` (tempo do último frame) garante que o movimento seja **igual independente do FPS**. Sem ele, o objeto se move mais rápido em máquinas potentes!

---

## 5. Debug — Seus Melhores Amigos no Console

```csharp
public class ExemploDebug : MonoBehaviour
{
    void Start()
    {
        // Log normal (texto branco no Console)
        Debug.Log("Informação: jogo iniciado!");

        // Aviso (texto amarelo) — algo suspeito, mas não crítico
        Debug.LogWarning("Atenção: arquivo de save não encontrado, criando novo.");

        // Erro (texto vermelho) — algo deu errado
        Debug.LogError("ERRO: Prefab do inimigo não foi atribuído no Inspector!");

        // Log com formatação (muito útil para ver valores)
        int pontos = 150;
        float vida = 75.5f;
        Debug.Log($"Pontos: {pontos} | Vida: {vida:F1}"); // F1 = 1 casa decimal

        // Desenha uma linha na Scene View (ótimo para debug visual)
        Debug.DrawRay(transform.position, Vector3.up * 2f, Color.green, 1f);
    }
}
```

### Dica: Logs Condicionais 💡
```csharp
// Só loga em modo DEBUG (não aparece em builds finais)
[System.Diagnostics.Conditional("UNITY_EDITOR")]
void LogDebug(string mensagem)
{
    Debug.Log($"[DEBUG] {mensagem}");
}
```

---

## 6. GetComponent\<T\>() — Acessando Outros Componentes

```csharp
using UnityEngine;

public class AcessandoComponentes : MonoBehaviour
{
    // Referências declaradas como variáveis
    private Rigidbody   meuRigidbody;
    private Renderer    meuRenderer;
    private Animator    meuAnimator;

    void Awake()
    {
        // GetComponent busca no MESMO GameObject
        meuRigidbody = GetComponent<Rigidbody>();
        meuRenderer  = GetComponent<Renderer>();

        // Se não encontrar, GetComponent retorna null — verifique!
        meuAnimator = GetComponent<Animator>();
        if (meuAnimator == null)
        {
            Debug.LogError("Animator não encontrado! Adicione ao objeto.");
        }
    }

    void Start()
    {
        // Usando os componentes obtidos
        if (meuRenderer != null)
        {
            // Muda a cor do material
            meuRenderer.material.color = Color.red;
        }

        if (meuRigidbody != null)
        {
            // Desabilita gravidade via código
            meuRigidbody.useGravity = false;
        }
    }

    void Update()
    {
        // EVITE usar GetComponent dentro do Update!
        // É caro processamento — sempre guarde em variável no Awake/Start
    }
}
```

### Variações de GetComponent:
```csharp
// No próprio objeto
Rigidbody rb = GetComponent<Rigidbody>();

// Em objetos filhos (incluindo o próprio)
Renderer[] renderers = GetComponentsInChildren<Renderer>();

// Em objetos pai
Canvas canvas = GetComponentInParent<Canvas>();

// Usando referência pública (mais performático — arraste no Inspector)
public Rigidbody rbPublico; // Arraste o objeto no Inspector → sem GetComponent!
```

---

## ✅ Checklist — O que você aprendeu neste módulo

- [ ] Identificar as 5 janelas principais do Unity Editor
- [ ] Criar e adicionar um script MonoBehaviour a um GameObject
- [ ] Entender a ordem de execução: `Awake → Start → Update`
- [ ] Usar `transform.position`, `transform.Rotate()` e `transform.Translate()`
- [ ] Usar `Debug.Log`, `Debug.LogWarning` e `Debug.LogError`
- [ ] Usar `GetComponent<T>()` para acessar outros componentes

## 🎯 Próximo Passo
Quando se sentir confortável com estes conceitos, avance para a **[Apostila Intermediária](apostila_intermediario.md)** para aprender Coroutines e ScriptableObjects!
