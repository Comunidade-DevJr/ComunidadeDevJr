# Módulo 1 — Introdução e Scripting Unity
## Apostila Avançada 🔴

> **Pré-requisitos:** Apostila Intermediária. Familiaridade com generics, async/await e conceitos de performance.

---

## 1. Object Pooling — GenericPool\<T\>

Instanciar e destruir objetos frequentemente (balas, partículas, inimigos) é custoso. O **Object Pool** reutiliza objetos já criados.

```csharp
using System.Collections.Generic;
using UnityEngine;

/// <summary>
/// Pool genérico e thread-safe para qualquer componente MonoBehaviour.
/// Uso: var pool = new GenericPool<Bullet>(bulletPrefab, transform, 20);
/// </summary>
public class GenericPool<T> where T : MonoBehaviour
{
    private readonly T              _prefab;
    private readonly Transform      _parent;
    private readonly Queue<T>       _available = new Queue<T>();
    private readonly List<T>        _all       = new List<T>();

    public int TotalCriados   => _all.Count;
    public int TotalDisponiveis => _available.Count;

    public GenericPool(T prefab, Transform parent, int preAlocar = 10)
    {
        _prefab = prefab;
        _parent = parent;
        for (int i = 0; i < preAlocar; i++) CriarNovo();
    }

    private T CriarNovo()
    {
        T instancia = Object.Instantiate(_prefab, _parent);
        instancia.gameObject.SetActive(false);
        _available.Enqueue(instancia);
        _all.Add(instancia);
        return instancia;
    }

    /// <summary>Obtém um objeto do pool (ativa automaticamente).</summary>
    public T Obter(Vector3 posicao, Quaternion rotacao)
    {
        if (_available.Count == 0) CriarNovo();
        T obj = _available.Dequeue();
        obj.transform.SetPositionAndRotation(posicao, rotacao);
        obj.gameObject.SetActive(true);
        return obj;
    }

    /// <summary>Devolve o objeto ao pool (desativa automaticamente).</summary>
    public void Devolver(T obj)
    {
        obj.gameObject.SetActive(false);
        _available.Enqueue(obj);
    }

    /// <summary>Desativa e devolve todos os objetos ativos.</summary>
    public void DevolverTodos()
    {
        foreach (T obj in _all)
        {
            if (obj.gameObject.activeSelf) Devolver(obj);
        }
    }
}
```

```csharp
// Componente de bala que se auto-devolve ao pool
public class Bala : MonoBehaviour
{
    private GenericPool<Bala> _pool;
    private float _dano;

    public void Inicializar(GenericPool<Bala> pool, float dano)
    {
        _pool = pool;
        _dano = dano;
    }

    void OnEnable()
    {
        // Auto-devolução após 3 segundos
        CancelInvoke(nameof(DevolverAoPool));
        Invoke(nameof(DevolverAoPool), 3f);
    }

    void OnTriggerEnter(Collider other)
    {
        // Aplicar dano...
        DevolverAoPool();
    }

    private void DevolverAoPool() => _pool?.Devolver(this);
}

// Gerenciador de tiro usando o pool
public class Atirador : MonoBehaviour
{
    [SerializeField] private Bala balaPrefab;
    [SerializeField] private Transform pontoDeDisparo;
    [SerializeField] private float dano = 25f;

    private GenericPool<Bala> _poolDeBalas;

    void Awake()
    {
        _poolDeBalas = new GenericPool<Bala>(balaPrefab, transform, preAlocar: 20);
    }

    void Update()
    {
        if (Input.GetButtonDown("Fire1")) Atirar();
    }

    void Atirar()
    {
        Bala bala = _poolDeBalas.Obter(pontoDeDisparo.position, pontoDeDisparo.rotation);
        bala.Inicializar(_poolDeBalas, dano);
    }
}
```

---

## 2. Unity Job System — Paralelismo Real

O **Job System** permite rodar código C# em threads paralelas de forma segura, aproveitando todos os núcleos da CPU.

```csharp
using Unity.Collections; // NativeArray
using Unity.Jobs;
using UnityEngine;

// IJob: um job que roda em uma única thread (mas liberando a main thread)
public struct JobCalcularDano : IJob
{
    // NativeArray é o tipo de dados seguro para Jobs (sem GC allocation)
    public NativeArray<float> vidas;
    public NativeArray<float> danos;
    public NativeArray<float> resultado;

    public void Execute()
    {
        for (int i = 0; i < vidas.Length; i++)
        {
            resultado[i] = Mathf.Max(0f, vidas[i] - danos[i]);
        }
    }
}

// IJobParallelFor: processa cada elemento em threads paralelas
public struct JobMoverParticulas : IJobParallelFor
{
    public NativeArray<Vector3> posicoes;
    [ReadOnly] public NativeArray<Vector3> velocidades; // ReadOnly = só leitura = mais seguro
    public float deltaTime;

    // Execute é chamado para cada índice, potencialmente em paralelo
    public void Execute(int index)
    {
        posicoes[index] += velocidades[index] * deltaTime;
    }
}

public class SistemaParticulas : MonoBehaviour
{
    private const int QUANTIDADE = 10000;
    private NativeArray<Vector3> _posicoes;
    private NativeArray<Vector3> _velocidades;

    void Awake()
    {
        // Allocator.Persistent: dura enquanto você não desalocar manualmente
        _posicoes    = new NativeArray<Vector3>(QUANTIDADE, Allocator.Persistent);
        _velocidades = new NativeArray<Vector3>(QUANTIDADE, Allocator.Persistent);

        // Inicializa com velocidades aleatórias
        for (int i = 0; i < QUANTIDADE; i++)
        {
            _posicoes[i]    = Vector3.zero;
            _velocidades[i] = Random.insideUnitSphere * 2f;
        }
    }

    JobHandle _handle; // guarda a handle para completar no LateUpdate

    void Update()
    {
        var job = new JobMoverParticulas
        {
            posicoes    = _posicoes,
            velocidades = _velocidades,
            deltaTime   = Time.deltaTime
        };

        // Schedule com batch size: Unity divide em grupos de 64 por thread
        _handle = job.Schedule(QUANTIDADE, 64);
    }

    void LateUpdate()
    {
        // Garante que o job finalizou antes de ler os dados
        _handle.Complete();

        // Aqui você pode usar _posicoes para atualizar transforms, GPU buffers, etc.
    }

    void OnDestroy()
    {
        _handle.Complete(); // sempre complete antes de desalocar
        // OBRIGATÓRIO: desalocar NativeArrays manualmente para evitar leak
        _posicoes.Dispose();
        _velocidades.Dispose();
    }
}
```

---

## 3. Burst Compiler — SIMD Automático

O **Burst Compiler** converte jobs em código nativo altamente otimizado (SIMD, vetorização automática). Basta adicionar `[BurstCompile]`.

```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Jobs;
using UnityEngine;

// [BurstCompile] faz o compilador gerar código nativo otimizado
// Pode ser 10-100x mais rápido que C# gerenciado para operações numéricas
[BurstCompile]
public struct JobPathfindingHeuristica : IJobParallelFor
{
    [ReadOnly] public NativeArray<Vector2> posicoes;
    [ReadOnly] public Vector2 destino;
    public NativeArray<float> heuristicas;

    public void Execute(int index)
    {
        // Com Burst, operações de float em NativeArray são vetorizadas automaticamente
        float dx = posicoes[index].x - destino.x;
        float dy = posicoes[index].y - destino.y;
        heuristicas[index] = math.sqrt(dx * dx + dy * dy); // Unity.Mathematics
    }
}
```

> **Restrições do Burst:**
> - Não pode usar classes gerenciadas (string, List\<T\>, etc.)
> - Não pode acessar campos estáticos (exceto constantes)
> - Use `Unity.Mathematics` em vez de `Mathf` para melhor performance

---

## 4. ECS/DOTS — Fundamentos

**ECS** = Entity Component System. Dados separados de lógica, cache-friendly.

```csharp
// NOTA: Requer packages: com.unity.entities, com.unity.physics
using Unity.Entities;
using Unity.Transforms;
using Unity.Mathematics;
using Unity.Burst;

// Componente ECS: apenas dados, sem lógica
public struct ComponenteVida : IComponentData
{
    public float valorAtual;
    public float valorMaximo;
}

public struct ComponenteVelocidade : IComponentData
{
    public float3 valor;
}

// Sistema ECS: apenas lógica, sem dados (usa Burst automaticamente)
[BurstCompile]
public partial struct SistemaMovimento : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime;

        // Itera sobre TODAS as entidades que têm LocalTransform + ComponenteVelocidade
        foreach (var (transform, vel) in
                 SystemAPI.Query<RefRW<LocalTransform>, RefRO<ComponenteVelocidade>>())
        {
            transform.ValueRW.Position += vel.ValueRO.valor * dt;
        }
    }
}
```

---

## 5. Native Arrays e Memory Profiler

```csharp
using Unity.Collections;
using UnityEngine;

public class ExemploNativeCollections : MonoBehaviour
{
    void Start()
    {
        // Allocator.Temp:      frame único (mais rápido, automático)
        // Allocator.TempJob:   até 4 frames (para jobs curtos)
        // Allocator.Persistent: indefinido (você desaloca)

        using var arrayTemp = new NativeArray<int>(100, Allocator.Temp);

        // NativeList: equivalente a List<T> para jobs
        using var lista = new NativeList<float>(50, Allocator.TempJob);

        // NativeHashMap: dicionário para jobs
        using var mapa = new NativeHashMap<int, float>(100, Allocator.Temp);

        // Ler e escrever
        for (int i = 0; i < 100; i++) arrayTemp[i] = i * 2;
        mapa.Add(42, 3.14f);

        // using garante Dispose automático (evita memory leak)
    }
}
```

> **Memory Profiler:** Window → Analysis → Memory Profiler
> - Capture snapshots para ver alocações GC
> - Compare snapshots para detectar memory leaks
> - Filtre por tipo: NativeArray, Texture2D, AudioClip

---

## 6. Addressable Assets System — Visão Geral

```csharp
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

public class CarregadorAddressables : MonoBehaviour
{
    // Em vez de referência direta, use AssetReference
    [SerializeField] private AssetReference referenciaInimigo;
    [SerializeField] private AssetReferenceGameObject referenciaPrefab;

    async void Start()
    {
        // Carregamento assíncrono (não trava o jogo)
        AsyncOperationHandle<GameObject> handle =
            Addressables.LoadAssetAsync<GameObject>("Inimigos/GoblinPrefab");

        await handle.Task; // aguarda sem coroutine

        if (handle.Status == AsyncOperationStatus.Succeeded)
        {
            GameObject prefab = handle.Result;
            Instantiate(prefab, Vector3.zero, Quaternion.identity);
        }
        else
        {
            Debug.LogError("Falha ao carregar asset!");
        }

        // IMPORTANTE: libere handles quando não precisar mais
        // Addressables.Release(handle);
    }

    // Instanciar diretamente (gerencia o ciclo de vida automaticamente)
    async void InstanciarDiretamente()
    {
        var handle = Addressables.InstantiateAsync("Inimigos/GoblinPrefab",
                                                   Vector3.zero,
                                                   Quaternion.identity);
        await handle.Task;
        // Para destruir: Addressables.ReleaseInstance(instancia);
    }
}
```

---

## ✅ Checklist — O que você aprendeu neste módulo

- [ ] Implementar `GenericPool<T>` para reutilização eficiente de objetos
- [ ] Criar jobs com `IJob` e `IJobParallelFor`, usando `NativeArray`
- [ ] Aplicar `[BurstCompile]` para otimização nativa automática
- [ ] Compreender a separação Entity/Component/System do ECS
- [ ] Escolher o `Allocator` correto (Temp, TempJob, Persistent)
- [ ] Usar Addressables para carregamento assíncrono de assets

## 🎯 Parabéns!
Você dominou o Módulo 1! Siga para o **[Módulo 2 — Física e Colisões 2D](../Modulo_2_Fisica_e_Colisoes_2D/apostila.md)**.
