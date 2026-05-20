# Apostila Avançada — Módulo 2: Física 2D Avançada Unity

> 🔴 **Nível Avançado** — Physics2D.Simulate, Custom Effectors, Layer Matrix, physics queries sem alocação e simulação preditiva.

---

## 1. `Physics2D.Simulate()` — Física Preditiva

Permite simular o mundo físico sem avançar o tempo real. Ideal para prever trajetórias de projéteis antes de lançar.

```csharp
using UnityEngine;

public class PrevisaoTrajetoria : MonoBehaviour
{
    public LineRenderer linhaPrevisao;
    public GameObject prefabProjetil;
    public int pontosPrevisao = 30;
    public float passoSimulacao = 0.02f;

    private void Update()
    {
        if (Input.GetMouseButton(0))
            DesenharTrajetoriaPreview();
    }

    private void DesenharTrajetoriaPreview()
    {
        // Salvar estado atual da física
        Physics2D.autoSimulation = false;

        // Criar objeto temporário para simular
        GameObject ghost = Instantiate(prefabProjetil, transform.position, Quaternion.identity);
        ghost.GetComponent<Rigidbody2D>().velocity = CalcularVelocidadeDisparo();

        Vector3[] pontos = new Vector3[pontosPrevisao];

        for (int i = 0; i < pontosPrevisao; i++)
        {
            Physics2D.Simulate(passoSimulacao);
            pontos[i] = ghost.transform.position;
        }

        Destroy(ghost);
        Physics2D.autoSimulation = true;

        linhaPrevisao.positionCount = pontosPrevisao;
        linhaPrevisao.SetPositions(pontos);
    }

    private Vector2 CalcularVelocidadeDisparo()
    {
        Vector2 mouse = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        return (mouse - (Vector2)transform.position).normalized * 15f;
    }
}
```

---

## 2. Queries sem Alocação — `RaycastNonAlloc` e `OverlapCircleNonAlloc`

Métodos convencionais (`Physics2D.RaycastAll`) alocam arrays novos a cada frame. As versões `NonAlloc` reutilizam um buffer.

```csharp
public class SensorInimigo : MonoBehaviour
{
    [SerializeField] private float raioDeteccao = 5f;
    [SerializeField] private LayerMask camadaJogador;

    // Buffer pré-alocado — reutilizado a cada frame
    private readonly Collider2D[] _buffer = new Collider2D[10];
    private readonly RaycastHit2D[] _hitsBuffer = new RaycastHit2D[5];

    private void FixedUpdate()
    {
        // Sem alocação — retorna contagem, preenche _buffer
        int quantidade = Physics2D.OverlapCircleNonAlloc(
            transform.position, raioDeteccao, _buffer, camadaJogador);

        for (int i = 0; i < quantidade; i++)
        {
            if (_buffer[i].CompareTag("Player"))
            {
                Debug.Log($"Jogador detectado: {_buffer[i].name}");
            }
        }

        // Raycast multi-hit sem alocação
        int hits = Physics2D.RaycastNonAlloc(
            transform.position, Vector2.right, _hitsBuffer, 10f, camadaJogador);

        for (int i = 0; i < hits; i++)
            Debug.DrawLine(transform.position, _hitsBuffer[i].point, Color.red);
    }
}
```

---

## 3. `ContactFilter2D` — Filtragem Avançada de Colisões

```csharp
public class SensorContato : MonoBehaviour
{
    private Collider2D _col;
    private readonly Collider2D[] _resultados = new Collider2D[20];

    private void Start() => _col = GetComponent<Collider2D>();

    private void FixedUpdate()
    {
        var filtro = new ContactFilter2D
        {
            useTriggers = false,           // ignorar triggers
            useLayerMask = true,
            layerMask = LayerMask.GetMask("Inimigo", "Obstáculo"),
            useDepth = true,               // filtrar por profundidade Z
            minDepth = -1f,
            maxDepth = 1f,
            useNormalAngle = true,         // apenas colisões de cima
            minNormalAngle = 45f,
            maxNormalAngle = 135f
        };

        int count = _col.OverlapCollider(filtro, _resultados);

        for (int i = 0; i < count; i++)
            Debug.Log($"Contato filtrado: {_resultados[i].name}");
    }
}
```

---

## 4. Custom `PhysicsShape2D` — Colisores Procedurais

Criar colisores dinamicamente em runtime, útil para terrenos gerados proceduralmente.

```csharp
using UnityEngine;

public class ColisoresProcedurais : MonoBehaviour
{
    private PolygonCollider2D _poliCollider;

    private void Start()
    {
        _poliCollider = gameObject.AddComponent<PolygonCollider2D>();
        GerarFormaEstrela(5, 1.5f, 0.7f);
    }

    private void GerarFormaEstrela(int pontas, float raioExterno, float raioInterno)
    {
        var vertices = new Vector2[pontas * 2];
        float anguloPasso = Mathf.PI / pontas;

        for (int i = 0; i < pontas * 2; i++)
        {
            float angulo = i * anguloPasso - Mathf.PI / 2f;
            float raio = (i % 2 == 0) ? raioExterno : raioInterno;
            vertices[i] = new Vector2(Mathf.Cos(angulo) * raio, Mathf.Sin(angulo) * raio);
        }

        _poliCollider.SetPath(0, vertices);
    }
}
```

---

## 5. Matrix de Camadas — Configuração de Colisões por Layer

Configurar via código quais layers colidem entre si (útil para setup de testes automatizados).

```csharp
public class ConfigurarFisicaLayers : MonoBehaviour
{
    private void Start()
    {
        // Layers específicas
        int layerJogador  = LayerMask.NameToLayer("Jogador");
        int layerInimigo  = LayerMask.NameToLayer("Inimigo");
        int layerProjetil = LayerMask.NameToLayer("Projetil");
        int layerChao     = LayerMask.NameToLayer("Chao");

        // Jogador NÃO colide com outros jogadores
        Physics2D.IgnoreLayerCollision(layerJogador, layerJogador, true);

        // Projéteis NÃO colidem entre si
        Physics2D.IgnoreLayerCollision(layerProjetil, layerProjetil, true);

        // Projéteis do jogador NÃO atingem o próprio jogador
        Physics2D.IgnoreLayerCollision(layerProjetil, layerJogador, true);

        // Inimigos NÃO colidem entre si (atravessam uns aos outros)
        Physics2D.IgnoreLayerCollision(layerInimigo, layerInimigo, true);

        // Verificar configuração atual
        bool inimigoVsChao = !Physics2D.GetIgnoreLayerCollision(layerInimigo, layerChao);
        Debug.Log($"Inimigo colide com Chão: {inimigoVsChao}");
    }
}
```

---

## 6. `DistanceJoint2D` Dinâmico — Gancho (Grappling Hook)

```csharp
public class GanchoGrapplingHook : MonoBehaviour
{
    [SerializeField] private float alcanceMaximo = 15f;
    [SerializeField] private LayerMask camadaGancavel;

    private DistanceJoint2D _joint;
    private LineRenderer _corda;
    private Rigidbody2D _rb;

    private void Start()
    {
        _rb = GetComponent<Rigidbody2D>();
        _corda = GetComponent<LineRenderer>();
    }

    private void Update()
    {
        if (Input.GetMouseButtonDown(0)) LancarGancho();
        if (Input.GetMouseButtonUp(0))   SoltarGancho();

        if (_joint != null)
        {
            // Encurtar corda ao segurar W
            if (Input.GetKey(KeyCode.W))
                _joint.distance = Mathf.Max(0.5f, _joint.distance - 3f * Time.deltaTime);

            // Desenhar corda
            _corda.SetPosition(0, transform.position);
            _corda.SetPosition(1, _joint.connectedAnchor);
        }
    }

    private void LancarGancho()
    {
        Vector2 alvo = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        RaycastHit2D hit = Physics2D.Raycast(transform.position,
            alvo - (Vector2)transform.position, alcanceMaximo, camadaGancavel);

        if (hit.collider != null)
        {
            _joint = gameObject.AddComponent<DistanceJoint2D>();
            _joint.connectedAnchor = hit.point;
            _joint.autoConfigureDistance = false;
            _joint.distance = Vector2.Distance(transform.position, hit.point);
            _joint.enableCollision = true;
            _corda.enabled = true;
            _corda.positionCount = 2;
        }
    }

    private void SoltarGancho()
    {
        if (_joint != null)
        {
            Destroy(_joint);
            _joint = null;
            _corda.enabled = false;
        }
    }
}
```

---

## 7. `SubstepSimulation` — Física a Alta Velocidade

Objetos rápidos (balas) podem atravessar colisores finos. Substepping resolve isso.

```csharp
// Em ProjectSettings/Physics2D: aumentar Simulation Layers Substep Count
// OU via script para objetos específicos:

public class BalaRapida : MonoBehaviour
{
    private Rigidbody2D _rb;

    private void Start()
    {
        _rb = GetComponent<Rigidbody2D>();
        // Collision Detection Mode: Continuous para Rigidbody2D rápidos
        _rb.collisionDetectionMode = CollisionDetectionMode2D.Continuous;
        // Interpolação suave entre physics steps
        _rb.interpolation = RigidbodyInterpolation2D.Interpolate;
    }
}

// Configuração global de substeps via código
// (Unity 2022.2+)
// Physics2D.simulationMode = SimulationMode2D.FixedUpdate;
```
