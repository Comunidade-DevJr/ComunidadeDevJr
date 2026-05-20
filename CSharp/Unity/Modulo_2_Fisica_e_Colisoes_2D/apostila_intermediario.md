# Módulo 2 — Física e Colisões 2D
## Apostila Intermediária 🟡

> **Pré-requisitos:** Apostila Iniciante de Física 2D. Sabe usar Rigidbody2D e Colliders básicos.

---

## 1. CompositeCollider2D — Otimizando Tilemaps

O `CompositeCollider2D` combina múltiplos colliders em um único contorno, eliminando bordas internas que causam "travamentos" em tilemaps.

```csharp
using UnityEngine;

// Configuração via código (normalmente feita pelo Inspector):
public class ConfigurarTilemapCollider : MonoBehaviour
{
    void Awake()
    {
        // TilemapCollider2D → adiciona collider em cada tile
        TilemapCollider2D tilemapCollider = GetComponent<TilemapCollider2D>();
        tilemapCollider.usedByComposite = true; // ESSENCIAL: permite a composição

        // CompositeCollider2D → une todos os tiles em uma forma só
        CompositeCollider2D composite = GetComponent<CompositeCollider2D>();
        composite.geometryType = CompositeCollider2D.GeometryType.Polygons;
        // Polygons → mais preciso | Outlines → apenas bordas (mais leve)

        // O Rigidbody2D é obrigatório com CompositeCollider2D
        // Defina-o como Static para o chão não cair pela gravidade
        GetComponent<Rigidbody2D>().bodyType = RigidbodyType2D.Static;
    }
}
```

> **Por que usar CompositeCollider2D?**
> Sem ele, um personagem rolando sobre tiles adjacentes bate nas bordas internas
> de cada tile e "trava". O CompositeCollider une tudo em uma superfície contínua.

---

## 2. PhysicsMaterial2D — Fricção e Ricochete

```csharp
using UnityEngine;

public class ConfigurarMaterial2D : MonoBehaviour
{
    [SerializeField] private PhysicsMaterial2D materialBola;
    [SerializeField] private PhysicsMaterial2D materialGelo;

    void Start()
    {
        // Criação por código (normalmente cria-se como asset no Project)
        PhysicsMaterial2D superBouncy = new PhysicsMaterial2D("SuperBouncy");
        superBouncy.friction    = 0f;  // Sem atrito
        superBouncy.bounciness  = 1f;  // Ricochete total (0 = sem ricochete)

        PhysicsMaterial2D gelado = new PhysicsMaterial2D("Gelo");
        gelado.friction   = 0.05f; // Quase sem atrito — escorrega!
        gelado.bounciness = 0f;    // Não pula

        // Aplicar ao collider
        GetComponent<Collider2D>().sharedMaterial = superBouncy;

        // Dica: para parar um personagem no ar, use material com friction = 0
        // na plataforma e friction alta no chão, ou congele o Rigidbody2D
    }
}
```

---

## 3. OverlapCircle e OverlapBox — Ground Checks Precisos

Em vez de raycast, `OverlapCircle` verifica se há qualquer collider dentro de uma área circular — ideal para ground check:

```csharp
using UnityEngine;

public class GroundCheck : MonoBehaviour
{
    [Header("Ground Check")]
    [SerializeField] private Transform pontoChao;      // objeto filho na base do personagem
    [SerializeField] private float     raioCheck = 0.2f;
    [SerializeField] private LayerMask layerChao;

    [Header("Wall Check")]
    [SerializeField] private Transform pontoParede;
    [SerializeField] private Vector2   tamanhoCheck = new Vector2(0.1f, 0.8f);

    private Rigidbody2D rb;
    public bool EstaNoChao { get; private set; }
    public bool EstaEmParede { get; private set; }

    void Awake() => rb = GetComponent<Rigidbody2D>();

    void FixedUpdate()
    {
        // OverlapCircle: retorna true se há collider no raio, na layer especificada
        EstaNoChao = Physics2D.OverlapCircle(
            pontoChao.position,
            raioCheck,
            layerChao
        );

        // OverlapBox: verifica caixa retangular (ótimo para paredes)
        EstaEmParede = Physics2D.OverlapBox(
            pontoParede.position,
            tamanhoCheck,
            0f,       // ângulo de rotação
            layerChao
        );
    }

    // Visualiza os checks na Scene View
    void OnDrawGizmosSelected()
    {
        if (pontoChao != null)
        {
            Gizmos.color = EstaNoChao ? Color.green : Color.red;
            Gizmos.DrawWireSphere(pontoChao.position, raioCheck);
        }

        if (pontoParede != null)
        {
            Gizmos.color = EstaEmParede ? Color.green : Color.red;
            Gizmos.DrawWireCube(pontoParede.position, tamanhoCheck);
        }
    }
}
```

---

## 4. LayerMask em Raycasts — Filtragem Precisa

```csharp
using UnityEngine;

public class RaycastComLayers : MonoBehaviour
{
    // Configure no Inspector — permite selecionar múltiplas layers
    [SerializeField] private LayerMask layersDetectaveis;

    void Update()
    {
        // Raycast único
        RaycastHit2D hit = Physics2D.Raycast(
            transform.position,
            Vector2.right,
            10f,
            layersDetectaveis
        );

        // Múltiplos resultados (CircleCast)
        RaycastHit2D[] resultados = Physics2D.CircleCastAll(
            transform.position,
            0.5f,       // raio do círculo
            Vector2.up, // direção
            5f,         // distância
            layersDetectaveis
        );

        foreach (RaycastHit2D r in resultados)
        {
            Debug.Log($"Detectou: {r.collider.name} a {r.distance:F2} unidades");
        }

        // Criar LayerMask por código (combinar layers com bitwise OR):
        int layerChao    = LayerMask.NameToLayer("Chao");
        int layerInimigo = LayerMask.NameToLayer("Inimigo");
        LayerMask maskCombinada = (1 << layerChao) | (1 << layerInimigo);

        // Inverter (detectar tudo EXCETO uma layer):
        LayerMask tudoExcetoPlayer = ~LayerMask.GetMask("Player");
    }
}
```

---

## 5. RaycastHit2D — Extraindo Informações Completas

```csharp
using UnityEngine;

public class InfoRaycastHit2D : MonoBehaviour
{
    void Update()
    {
        Vector2 direcao = transform.right;
        RaycastHit2D hit = Physics2D.Raycast(transform.position, direcao, 10f);

        if (hit) // implicitamente true se hit.collider != null
        {
            // Todas as informações disponíveis em RaycastHit2D:
            Debug.Log($"Collider: {hit.collider.name}");
            Debug.Log($"Rigidbody: {hit.rigidbody?.name ?? "nenhum"}");
            Debug.Log($"Transform: {hit.transform.position}");
            Debug.Log($"Ponto de impacto: {hit.point}");
            Debug.Log($"Normal da superfície: {hit.normal}");
            Debug.Log($"Distância: {hit.distance}");
            Debug.Log($"Fração do ray: {hit.fraction}"); // 0 a 1
            Debug.Log($"Centroid: {hit.centroid}");

            // Usando a normal para reflexo (ex: bala ricocheteando):
            Vector2 direcaoRefletida = Vector2.Reflect(direcao, hit.normal);
        }
    }
}
```

---

## 6. PolygonCollider2D com Sprites e ContactFilter2D

```csharp
using UnityEngine;

public class PoligonoEFiltro : MonoBehaviour
{
    void Start()
    {
        // PolygonCollider2D pode gerar pontos automático da sprite alpha
        // (enable "Used By Sprite" no component, sem código necessário)
        // Mas podemos definir pontos manualmente:
        PolygonCollider2D poli = GetComponent<PolygonCollider2D>();
        poli.SetPath(0, new Vector2[]
        {
            new Vector2(-0.5f, -0.5f),
            new Vector2( 0.5f, -0.5f),
            new Vector2( 0f,    0.5f)
        }); // triângulo
    }

    void Update()
    {
        // ContactFilter2D: filtra resultados de queries de física
        ContactFilter2D filtro = new ContactFilter2D();
        filtro.SetLayerMask(LayerMask.GetMask("Inimigo", "Chao"));
        filtro.SetDepth(-1f, 1f);    // filtra por Z (depth)
        filtro.SetNormalAngle(45f, 135f); // só normais entre 45° e 135°
        filtro.useTriggers = false;  // ignora triggers

        Collider2D[] resultados = new Collider2D[10];
        int quantidade = Physics2D.OverlapCircle(
            transform.position,
            2f,
            filtro,
            resultados
        );

        for (int i = 0; i < quantidade; i++)
        {
            Debug.Log($"Detectado (filtrado): {resultados[i].name}");
        }
    }
}
```

---

## ✅ Checklist — O que você aprendeu neste módulo

- [ ] Configurar `CompositeCollider2D` para tilemaps sem "travamentos"
- [ ] Criar e aplicar `PhysicsMaterial2D` com friction e bounciness
- [ ] Implementar ground check com `Physics2D.OverlapCircle` + Gizmos
- [ ] Filtrar raycasts por `LayerMask` e criar máscaras por código
- [ ] Extrair informações de `RaycastHit2D` (ponto, normal, distância)
- [ ] Usar `ContactFilter2D` para filtragem avançada de queries

## 🎯 Próximo Passo
Veja a **[Apostila Avançada](apostila_avancado.md)** para física preditiva, custom effectors e zero-alloc queries!
