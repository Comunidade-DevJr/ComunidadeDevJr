# Módulo 2 — Física e Colisões 2D
## Apostila Iniciante 🟢

> **Pré-requisitos:** Módulo 1 concluído. Entende MonoBehaviour e ciclo de vida básico.

---

## 1. Rigidbody2D — O Corpo Físico do Objeto

O `Rigidbody2D` é o componente que faz o Unity tratar seu objeto com física real (gravidade, forças, velocidade).

```csharp
using UnityEngine;

public class ExemploRigidbody2D : MonoBehaviour
{
    private Rigidbody2D rb;

    void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Start()
    {
        // === TIPOS DE BODY TYPE (configure no Inspector) ===
        // Dynamic   → afetado por física (gravidade, forças) — personagem, inimigo
        // Kinematic → movido por script (não responde a forças) — plataformas móveis
        // Static    → não se move nunca — chão, paredes

        // Configurações comuns no código:
        rb.gravityScale = 2f;     // 2x a gravidade padrão (1 = padrão, 0 = sem gravidade)
        rb.mass = 1f;             // Massa em kg
        rb.linearDamping = 0.5f; // Resistência ao movimento (0 = sem atrito)
        rb.angularDamping = 0.2f;// Resistência à rotação
        rb.freezeRotation = true; // Impede o personagem de tombar (muito útil!)
    }
}
```

### Body Types — Quando Usar Cada Um?

| Body Type | Afetado por física | Move via | Uso típico |
|-----------|-------------------|---------|------------|
| **Dynamic** | ✅ Sim | Forças / velocidade | Personagem, inimigo, objetos físicos |
| **Kinematic** | ❌ Não | `MovePosition()` no script | Plataformas, projéteis controlados |
| **Static** | ❌ Não | Nunca | Chão, paredes, obstáculos fixos |

---

## 2. Colliders 2D — As Formas de Colisão

O **Collider** define a forma que o Unity usa para detectar colisões (não precisa ser igual à sprite!).

```csharp
using UnityEngine;

public class ExemploColliders : MonoBehaviour
{
    // BoxCollider2D: retângulo — ideal para caixas, plataformas, salas
    // CircleCollider2D: círculo — ideal para personagens, moedas, bolas
    // CapsuleCollider2D: cápsula — ótimo para personagens (cabeça arredondada + corpo)
    // PolygonCollider2D: forma livre — para sprites com formato irregular

    void Start()
    {
        // Acessando o BoxCollider2D
        BoxCollider2D box = GetComponent<BoxCollider2D>();
        box.size   = new Vector2(1f, 2f); // largura, altura
        box.offset = new Vector2(0f, 1f); // deslocamento do centro

        // Acessando o CircleCollider2D
        CircleCollider2D circle = GetComponent<CircleCollider2D>();
        circle.radius = 0.5f;

        // Marcar como Trigger: detecta sobreposição SEM reagir fisicamente
        box.isTrigger = true;
    }
}
```

---

## 3. OnCollisionEnter2D vs OnTriggerEnter2D

```csharp
using UnityEngine;

public class DeteccaoDeColisao : MonoBehaviour
{
    // === COLLISION (colisão física — objects que colidem de verdade) ===
    // Requer: ambos têm Collider2D, pelo menos um tem Rigidbody2D, isTrigger = FALSE

    void OnCollisionEnter2D(Collision2D colisao)
    {
        // chamado quando COMEÇA a colisão
        Debug.Log($"Colidiu com: {colisao.gameObject.name}");
        Debug.Log($"Velocidade do impacto: {colisao.relativeVelocity.magnitude}");

        // Obtém o ponto de contato
        ContactPoint2D contato = colisao.GetContact(0);
        Debug.Log($"Ponto de contato: {contato.point}");
        Debug.Log($"Normal da colisão: {contato.normal}");
    }

    void OnCollisionStay2D(Collision2D colisao)
    {
        // chamado ENQUANTO está em contato
    }

    void OnCollisionExit2D(Collision2D colisao)
    {
        // chamado quando a colisão TERMINA
        Debug.Log("Separou de: " + colisao.gameObject.name);
    }

    // === TRIGGER (área de detecção — atravessa objetos) ===
    // Requer: pelo menos um Collider2D com isTrigger = TRUE

    void OnTriggerEnter2D(Collider2D outro)
    {
        // chamado quando ENTRA na área trigger
        if (outro.CompareTag("Moeda"))
        {
            Debug.Log("Coletou uma moeda!");
            Destroy(outro.gameObject);
        }
    }

    void OnTriggerStay2D(Collider2D outro)
    {
        // chamado ENQUANTO está dentro da área trigger
    }

    void OnTriggerExit2D(Collider2D outro)
    {
        // chamado quando SAI da área trigger
    }
}
```

---

## 4. AddForce vs Velocidade Direta

```csharp
using UnityEngine;

public class MovimentoPersonagem2D : MonoBehaviour
{
    [SerializeField] private float velocidadeMovimento = 5f;
    [SerializeField] private float forcaPulo = 10f;
    private Rigidbody2D rb;

    void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void FixedUpdate()
    {
        float horizontal = Input.GetAxisRaw("Horizontal"); // -1, 0 ou 1 (sem suavização)

        // OPÇÃO 1: Velocity direta — controle imediato, ignora física
        // Ideal para plataformers com sensação "tight"
        rb.linearVelocity = new Vector2(horizontal * velocidadeMovimento, rb.linearVelocity.y);
        //                                                                 ↑ preserva gravidade!

        // OPÇÃO 2: AddForce — mais realista, inércia natural
        // ForceMode2D.Force:    força contínua (use em FixedUpdate)
        // ForceMode2D.Impulse:  força instantânea (use para pulo)
        rb.AddForce(new Vector2(horizontal * velocidadeMovimento, 0f), ForceMode2D.Force);
    }

    // Pulo — melhor no Update para não perder o input
    void Update()
    {
        if (Input.GetButtonDown("Jump"))
        {
            // Zera velocidade Y antes de pular para pulos consistentes
            rb.linearVelocity = new Vector2(rb.linearVelocity.x, 0f);
            rb.AddForce(Vector2.up * forcaPulo, ForceMode2D.Impulse);
        }
    }
}
```

---

## 5. GravityScale — Controlando a Gravidade

```csharp
using UnityEngine;

public class GravityController : MonoBehaviour
{
    private Rigidbody2D rb;

    void Awake() => rb = GetComponent<Rigidbody2D>();

    // Simula queda mais rápida ao soltar o botão de pulo (feel melhor)
    void Update()
    {
        if (rb.linearVelocity.y < 0) // caindo
        {
            rb.gravityScale = 3f; // cai mais rápido
        }
        else if (rb.linearVelocity.y > 0 && !Input.GetButton("Jump")) // subindo sem botão
        {
            rb.gravityScale = 2f; // arco mais curto
        }
        else
        {
            rb.gravityScale = 1f; // subindo com botão — arco completo
        }
    }
}
```

---

## 6. Physics2D.Raycast — Detectar Objetos na Linha de Visão

```csharp
using UnityEngine;

public class DeteccaoRaycast2D : MonoBehaviour
{
    [SerializeField] private LayerMask camadaChao; // Configure no Inspector

    void Update()
    {
        // Raycast básico: origem, direção, distância máxima, máscara de layer
        RaycastHit2D hit = Physics2D.Raycast(
            transform.position, // ponto de origem
            Vector2.down,       // direção (para baixo)
            1f,                 // distância de 1 unidade
            camadaChao          // só detecta a layer "Chao"
        );

        // Debug visual na Scene View (não aparece no jogo)
        Debug.DrawRay(transform.position, Vector2.down * 1f, Color.red);

        if (hit.collider != null) // encontrou algo
        {
            Debug.Log($"Chão detectado a {hit.distance} unidades!");
            Debug.Log($"Objeto: {hit.collider.gameObject.name}");
            Debug.Log($"Ponto de impacto: {hit.point}");
        }
        else
        {
            Debug.Log("Sem chão abaixo!");
        }
    }

    // Verificação simples de "está no chão?"
    public bool EstaNoChao()
    {
        return Physics2D.Raycast(transform.position, Vector2.down, 0.1f, camadaChao);
    }
}
```

---

## ✅ Checklist — O que você aprendeu neste módulo

- [ ] Diferença entre Rigidbody2D Dynamic, Kinematic e Static
- [ ] Usar BoxCollider2D e CircleCollider2D, ajustando size e offset
- [ ] Implementar `OnCollisionEnter2D` e `OnTriggerEnter2D`
- [ ] Mover com `velocity` direto vs `AddForce`
- [ ] Controlar `gravityScale` para feel de pulo melhorado
- [ ] Fazer um `Physics2D.Raycast` básico com LayerMask

## 🎯 Próximo Passo
Avance para a **[Apostila Intermediária](apostila_intermediario.md)** para aprender CompositeCollider2D, PhysicsMaterial2D e técnicas avançadas de ground check!
