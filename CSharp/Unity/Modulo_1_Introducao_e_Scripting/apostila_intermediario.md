# Módulo 1 — Introdução e Scripting Unity
## Apostila Intermediária 🟡

> **Pré-requisitos:** Apostila Iniciante concluída. Conforto com MonoBehaviour, Transform e Debug.

---

## 1. Coroutines — Executar Código ao Longo do Tempo

Coroutines permitem "pausar" a execução de um método e retomá-la depois, sem travar o jogo. São ideais para animações de UI, delays, sequências de eventos.

```csharp
using System.Collections;
using UnityEngine;

public class ExemploCoroutines : MonoBehaviour
{
    void Start()
    {
        // Inicia uma coroutine
        StartCoroutine(ContarAteCinco());

        // Guarde a referência para poder parar depois
        Coroutine minhaCR = StartCoroutine(EfeitoPiscar(0.3f));

        // Para a coroutine pelo nome (menos eficiente)
        StopCoroutine("ContarAteCinco");

        // Para pela referência (preferível)
        StopCoroutine(minhaCR);

        // Para TODAS as coroutines deste MonoBehaviour
        StopAllCoroutines();
    }

    // IEnumerator é o tipo de retorno de toda coroutine
    IEnumerator ContarAteCinco()
    {
        for (int i = 1; i <= 5; i++)
        {
            Debug.Log($"Contando: {i}");
            yield return new WaitForSeconds(1f); // pausa 1 segundo
        }
        Debug.Log("Contagem finalizada!");
    }

    // Coroutine que pisca o renderer indefinidamente
    IEnumerator EfeitoPiscar(float intervalo)
    {
        Renderer rend = GetComponent<Renderer>();
        while (true) // loop infinito — pare com StopCoroutine
        {
            rend.enabled = !rend.enabled;
            yield return new WaitForSeconds(intervalo);
        }
    }

    // Aguarda até uma condição ser verdadeira
    IEnumerator AguardarCondicao()
    {
        yield return new WaitUntil(() => Input.GetKeyDown(KeyCode.Space));
        Debug.Log("Espaço foi pressionado!");
    }

    // Aguarda o próximo FixedUpdate
    IEnumerator AguardarFisica()
    {
        yield return new WaitForFixedUpdate();
        Debug.Log("FixedUpdate executado!");
    }

    // Aguarda o fim do frame atual
    IEnumerator AguardarFimFrame()
    {
        yield return new WaitForEndOfFrame();
        // Bom para capturar screenshots ou ler pixels da tela
    }
}
```

### Coroutine para Fade de UI
```csharp
IEnumerator FadeCanvasGroup(CanvasGroup grupo, float inicio, float fim, float duracao)
{
    float tempo = 0f;
    grupo.alpha = inicio;

    while (tempo < duracao)
    {
        tempo += Time.deltaTime;
        grupo.alpha = Mathf.Lerp(inicio, fim, tempo / duracao);
        yield return null; // aguarda o próximo frame
    }

    grupo.alpha = fim; // garante valor exato ao final
}

// Uso:
// StartCoroutine(FadeCanvasGroup(meuCanvas, 1f, 0f, 0.5f)); // fade out em 0.5s
```

---

## 2. ScriptableObjects — Dados de Configuração Desacoplados

ScriptableObjects são assets que armazenam dados no Project (não na cena). Ideais para configurações de personagens, itens, fases, etc.

```csharp
using UnityEngine;

// CreateAssetMenu permite criar o asset pelo menu de contexto no Project
[CreateAssetMenu(fileName = "DadosPersonagem", menuName = "Jogo/Dados do Personagem")]
public class DadosPersonagem : ScriptableObject
{
    [Header("Informações Básicas")]
    public string nomePersonagem;
    public Sprite sprite;

    [Header("Atributos")]
    [Range(1, 100)] public int vidaMaxima  = 100;
    [Range(1, 50)]  public int ataque      = 10;
    [Range(1, 50)]  public int defesa      = 5;
    public float velocidadeBase            = 5f;

    [Header("Áudio")]
    public AudioClip somPulo;
    public AudioClip somAtaque;

    // Métodos podem existir em ScriptableObjects
    public int CalcularDanoRecebido(int danoEntrada)
    {
        return Mathf.Max(0, danoEntrada - defesa);
    }
}
```

```csharp
// Como usar o ScriptableObject em um MonoBehaviour:
public class Personagem : MonoBehaviour
{
    // Arraste o asset criado no Project para este campo no Inspector
    [SerializeField] private DadosPersonagem dados;

    private int vidaAtual;

    void Start()
    {
        vidaAtual = dados.vidaMaxima; // usa dados do SO
        Debug.Log($"Personagem {dados.nomePersonagem} iniciou com {vidaAtual} de vida!");
    }

    public void ReceberDano(int dano)
    {
        int danoReal = dados.CalcularDanoRecebido(dano);
        vidaAtual -= danoReal;
        Debug.Log($"Recebeu {danoReal} de dano! Vida atual: {vidaAtual}");
    }
}
```

> **Vantagens dos ScriptableObjects:**
> - Altere valores no Editor sem mudar código
> - Compartilhe dados entre múltiplas instâncias sem duplicar
> - Crie variações facilmente (ex: InimigoBásico, InimigoForte, InimigoBoss)

---

## 3. Singleton Pattern no Unity

O Singleton garante que exista apenas uma instância de um componente (ex: GameManager, AudioManager) e que ela seja acessível de qualquer lugar.

```csharp
using UnityEngine;

public class GameManager : MonoBehaviour
{
    // Instância estática — acessível por GameManager.Instancia
    public static GameManager Instancia { get; private set; }

    [Header("Estado do Jogo")]
    public int pontosAtuais = 0;
    public int vidasRestantes = 3;
    public bool jogoAtivo = false;

    void Awake()
    {
        // Implementação segura do Singleton:
        if (Instancia != null && Instancia != this)
        {
            // Se já existe uma instância, destrói esta
            Debug.LogWarning("GameManager duplicado encontrado! Destruindo.");
            Destroy(gameObject);
            return;
        }

        Instancia = this;

        // Persiste entre cenas (opcional — remova se não precisar)
        DontDestroyOnLoad(gameObject);
    }

    public void AdicionarPontos(int quantidade)
    {
        pontosAtuais += quantidade;
        Debug.Log($"Pontos: {pontosAtuais}");
    }

    public void PerderVida()
    {
        vidasRestantes--;
        if (vidasRestantes <= 0)
        {
            Debug.Log("Game Over!");
        }
    }
}
```

```csharp
// Usando o Singleton de qualquer outro script:
public class Moeda : MonoBehaviour
{
    [SerializeField] private int valorDaMoeda = 10;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            // Acesso direto via Instancia estática
            GameManager.Instancia.AdicionarPontos(valorDaMoeda);
            Destroy(gameObject);
        }
    }
}
```

---

## 4. Time.deltaTime vs Time.fixedDeltaTime

```csharp
public class ExemploTime : MonoBehaviour
{
    public float velocidade = 5f;
    private Rigidbody rb;

    void Awake()
    {
        rb = GetComponent<Rigidbody>();
    }

    // Update roda a cada FRAME (variável — 60fps, 120fps, etc.)
    void Update()
    {
        // Time.deltaTime = tempo desde o último frame
        // Use em Update() para movimento baseado em Transform
        transform.Translate(Vector3.forward * velocidade * Time.deltaTime);

        // Time.time = tempo total desde o início do jogo
        float senoOndulante = Mathf.Sin(Time.time * 2f);

        // Time.timeScale = velocidade do tempo (0 = pausado, 1 = normal)
        if (Input.GetKeyDown(KeyCode.P))
        {
            Time.timeScale = Time.timeScale == 0f ? 1f : 0f;
        }
    }

    // FixedUpdate roda em intervalo FIXO (padrão: 50x/segundo = 0.02s)
    void FixedUpdate()
    {
        // Time.fixedDeltaTime = intervalo fixo (0.02s por padrão)
        // Use em FixedUpdate() para física com Rigidbody
        rb.MovePosition(rb.position + Vector3.forward * velocidade * Time.fixedDeltaTime);
    }
}
```

| | `Time.deltaTime` | `Time.fixedDeltaTime` |
|--|--|--|
| **Onde usar** | `Update()`, `LateUpdate()` | `FixedUpdate()` |
| **Valor** | Varia (depende do FPS) | Fixo (0.02s padrão) |
| **Ideal para** | Transform, UI, câmera | Rigidbody, física |

---

## 5. RequireComponent e ExecuteInEditMode

```csharp
using UnityEngine;

// Força o objeto a ter Rigidbody quando este script é adicionado
// Impede que o desenvolvedor remova acidentalmente o Rigidbody
[RequireComponent(typeof(Rigidbody))]
[RequireComponent(typeof(Collider))]
public class MovimentoFisico : MonoBehaviour
{
    private Rigidbody rb;

    void Awake()
    {
        // GetComponent é seguro aqui porque RequireComponent garante existência
        rb = GetComponent<Rigidbody>();
    }
}
```

```csharp
using UnityEngine;

// ExecuteInEditMode: o script roda no Editor, mesmo fora do Play Mode
// Útil para previews visuais de ferramentas customizadas
[ExecuteInEditMode]
public class PreviewGridAlinhamento : MonoBehaviour
{
    public float tamanhoCelula = 1f;
    public Color corGrade = Color.cyan;

    // Roda no Editor quando o objeto é movido!
    void Update()
    {
        // Alinha o objeto à grade sem precisar dar Play
        Vector3 pos = transform.position;
        pos.x = Mathf.Round(pos.x / tamanhoCelula) * tamanhoCelula;
        pos.z = Mathf.Round(pos.z / tamanhoCelula) * tamanhoCelula;
        transform.position = pos;
    }

    // Desenha gizmos na Scene View
    void OnDrawGizmos()
    {
        Gizmos.color = corGrade;
        for (int x = -5; x <= 5; x++)
        {
            for (int z = -5; z <= 5; z++)
            {
                Gizmos.DrawWireCube(
                    new Vector3(x * tamanhoCelula, 0, z * tamanhoCelula),
                    Vector3.one * tamanhoCelula
                );
            }
        }
    }
}
```

---

## ✅ Checklist — O que você aprendeu neste módulo

- [ ] Criar e iniciar/parar Coroutines com `StartCoroutine` / `StopCoroutine`
- [ ] Usar `WaitForSeconds`, `WaitUntil`, `yield return null`
- [ ] Criar ScriptableObjects com `[CreateAssetMenu]`
- [ ] Implementar o padrão Singleton com segurança (verificação de duplicata)
- [ ] Entender a diferença entre `Time.deltaTime` e `Time.fixedDeltaTime`
- [ ] Usar `[RequireComponent]` e `[ExecuteInEditMode]`

## 🎯 Próximo Passo
Pronto para arquitetura avançada? Veja a **[Apostila Avançada](apostila_avancado.md)** sobre Object Pooling, Job System e ECS!
