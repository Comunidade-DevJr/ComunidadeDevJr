# Módulo 1 — Introdução e Scripting Unity
## Índice de Navegação 📚

> **Objetivo do Módulo:** Compreender a arquitetura de scripts no Unity, dominar o ciclo de vida do MonoBehaviour e progredir de scripts simples até sistemas de alta performance com Job System e ECS.

---

## 🗺️ Diagrama do Ciclo de Vida do MonoBehaviour

```
Objeto criado / cena carregada
         │
         ▼
      Awake()          ← sempre chamado, mesmo se desabilitado
         │
         ▼
    OnEnable()         ← chamado ao habilitar o componente
         │
         ▼
      Start()          ← chamado apenas uma vez, antes do 1º Update
         │
         ▼
  ┌──────────────┐
  │FixedUpdate() │←── física, Rigidbody (intervalo fixo: 0.02s)
  └──────┬───────┘
         │
  ┌──────▼───────┐
  │  Update()    │←── lógica principal (1x por frame)
  └──────┬───────┘
         │
  ┌──────▼───────┐
  │LateUpdate()  │←── câmera, pós-processamento (após todos os Updates)
  └──────┬───────┘
         │
       [...]
         │
   OnDisable()         ← componente desabilitado
         │
         ▼
    OnDestroy()        ← objeto destruído
```

---

## 📋 Tabela de Métodos Especiais Unity

| Método | Quando é Chamado | Quando Usar |
|--------|-----------------|-------------|
| `Awake()` | 1x ao criar o objeto (mesmo desabilitado) | Inicializar referências internas, Singleton |
| `OnEnable()` | Toda vez que o componente é habilitado | Registrar eventos, reset de estado |
| `Start()` | 1x antes do primeiro frame ativo | Lógica que depende de outros objetos |
| `Update()` | Todo frame | Input, movimento por Transform, lógica geral |
| `FixedUpdate()` | Intervalo fixo (0.02s) | Física, Rigidbody, forças |
| `LateUpdate()` | Após todos os Updates do frame | Câmera seguindo personagem |
| `OnDisable()` | Componente desabilitado | Cancelar coroutines, des-registrar eventos |
| `OnDestroy()` | Objeto destruído | Liberar recursos (NativeArrays, handles) |
| `OnCollisionEnter()` | Início de colisão física | Reagir a impactos |
| `OnTriggerEnter()` | Entrada em trigger | Áreas de detecção, coleta de itens |
| `OnDrawGizmos()` | Sempre na Scene View | Debug visual (não aparece no jogo) |
| `OnApplicationPause(bool)` | App em background/foreground | Salvar estado, pausar audio (mobile) |

---

## 📁 Níveis de Aprendizado

### 🟢 [Apostila Iniciante](apostila_iniciante.md)
- Interface do Unity Editor (5 janelas principais)
- MonoBehaviour básico — estrutura e herança
- `Awake()`, `Start()` e `Update()` com exemplos visuais
- `transform.position`, `transform.Rotate()`, `transform.localScale`
- `Debug.Log` / `Debug.LogWarning` / `Debug.LogError`
- `GetComponent<T>()` e variações

### 🟡 [Apostila Intermediária](apostila_intermediario.md)
- Coroutines: `IEnumerator`, `WaitForSeconds`, `StartCoroutine`/`StopCoroutine`
- ScriptableObjects para dados de configuração e itens
- Padrão Singleton seguro no Unity com `DontDestroyOnLoad`
- `Time.deltaTime` vs `Time.fixedDeltaTime` — qual usar e onde
- `[RequireComponent]` para dependências automáticas
- `[ExecuteInEditMode]` para ferramentas de editor

### 🔴 [Apostila Avançada](apostila_avancado.md)
- Object Pooling com `GenericPool<T>` (generic e reutilizável)
- Unity Job System: `IJob` e `IJobParallelFor` com `NativeArray`
- Burst Compiler: `[BurstCompile]` para código nativo
- ECS/DOTS: separação de dados e lógica, `IComponentData`, `ISystem`
- NativeCollections e gerenciamento de memória (`Allocator`)
- Addressable Assets System para carregamento assíncrono

---

## 🎯 Quando Usar Cada Nível

| Situação | Nível Recomendado |
|----------|-------------------|
| Primeiro projeto Unity, vindo só de C# | 🟢 Iniciante |
| Jogo pequeno/médio funcional | 🟡 Intermediário |
| Jogos mobile com 1000+ entidades | 🔴 Avançado |
| Protótipo rápido de game jam | 🟢 Iniciante + partes do 🟡 |
| Jogo multiplayer ou com DLC/updates | 🔴 Avançado (Addressables) |

---

## 🗝️ Conceitos-Chave

| Conceito | O que é | Exemplo de uso |
|----------|---------|----------------|
| `MonoBehaviour` | Classe base de todos os scripts Unity | Qualquer script atachado a GameObject |
| `ScriptableObject` | Asset de dados sem cena | Configuração de personagens, itens |
| `Coroutine` | Execução ao longo do tempo | Fade, delay, sequências |
| `Singleton` | Instância única global | GameManager, AudioManager |
| `Object Pool` | Reutilização de objetos | Balas, inimigos, partículas |
| `Job System` | Threads paralelas seguras | IA, pathfinding, simulações |
| `ECS` | Dados separados da lógica | Jogos com 10.000+ entidades |
| `Addressables` | Carregamento assíncrono de assets | DLC, content updates |

---

## ✅ Checklist de Boas Práticas de Scripting Unity

- [ ] **Nunca** use `GetComponent<T>()` dentro de `Update()` — faça no `Awake()`
- [ ] Prefira `[SerializeField] private` a campos `public` no Inspector
- [ ] Use `CompareTag("Tag")` em vez de `gameObject.tag == "Tag"` (alocação de string)
- [ ] Declare `WaitForSeconds` como variável privada para não alocar todo frame
- [ ] Sempre chame `StopCoroutine` antes de `StartCoroutine` se puder restartar
- [ ] Desaloque `NativeArray` e similares no `OnDestroy()`
- [ ] Use `[Header("")]` e `[Tooltip("")]` para documentar o Inspector
- [ ] Prefira `TryGetComponent<T>(out T comp)` a `GetComponent` + null check

---

*Módulo 1 de 6 — Trilha Unity Engine | ComunidadeDevJr*
