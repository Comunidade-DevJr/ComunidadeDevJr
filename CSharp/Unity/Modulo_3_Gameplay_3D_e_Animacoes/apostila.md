# Apostila Módulo 3: Gameplay 3D, Animações e Inteligência Artificial (NavMesh)

Neste módulo, daremos o salto do desenvolvimento bidimensional para o **espaço 3D**, aprendendo a controlar a física tridimensional, a gerenciar o sistema de animações de personagens de forma profissional e a fazer inimigos se moverem de forma inteligente pelo cenário.

---

## 1. Movimentação Física 3D (`Rigidbody`)

No espaço 3D, as forças atuam nos eixos X, Y e Z. Usamos a classe `Rigidbody` juntamente com vetores bidimensionais ou tridimensionais para controlar a locomoção.

```csharp
using UnityEngine;

public class MovimentoJogador3D : MonoBehaviour
{
    private Rigidbody _rb;
    [SerializeField] private float _velocidade = 6f;
    private float _eixoX;
    private float _eixoZ;

    private void Start()
    {
        _rb = GetComponent<Rigidbody>();
    }

    private void Update()
    {
        // Lê inputs do teclado clássico
        _eixoX = Input.GetAxis("Horizontal");
        _eixoZ = Input.GetAxis("Vertical");
    }

    private void FixedUpdate()
    {
        // Cria um vetor de direção no plano horizontal
        Vector3 direcao = new Vector3(_eixoX, 0, _eixoZ).normalized;
        
        // Aplica a velocidade mantendo a velocidade vertical atual (da gravidade)
        _rb.velocity = new Vector3(direcao.x * _velocidade, _rb.velocity.y, direcao.z * _velocidade);
    }
}
```

---

## 2. O Sistema de Animações (`Animator`)

O componente `Animator` gerencia as transições entre estados de animação (Idle, Run, Jump) através de uma máquina de estados visual na Unity.
- **Parâmetros**: Criamos parâmetros no Animator (como float `Velocidade` ou trigger `Atacar`) para que o script C# controle quando mudar de animação.

```csharp
public class AnimadorJogador : MonoBehaviour
{
    private Animator _animator;
    private Rigidbody _rb;

    private void Start()
    {
        _animator = GetComponent<Animator>();
        _rb = GetComponent<Rigidbody>();
    }

    private void Update()
    {
        // Obtém a velocidade horizontal atual
        float velocidadeHorizontal = new Vector3(_rb.velocity.x, 0, _rb.velocity.z).magnitude;

        // Atualiza a transição de Idle para Correr com base na velocidade
        _animator.SetFloat("Velocidade", velocidadeHorizontal);

        if (Input.GetKeyDown(KeyCode.E))
        {
            // Ativa o gatilho da animação de ataque
            _animator.SetTrigger("Atacar");
        }
    }
}
```

---

## 3. Navegação Inteligente com IA (`NavMesh`)

A Unity possui uma solução nativa de busca de caminhos (Pathfinding) para inteligência artificial chamada **NavMesh**.
1. **NavMesh**: Mapeia as superfícies transitáveis do cenário. Para criá-la, selecionamos os objetos estáticos do cenário e fazemos o processo de assar a malha (Bake).
2. **NavMeshAgent**: Componente adicionado ao inimigo que calcula o caminho mais curto e evita obstáculos automaticamente.

```csharp
using UnityEngine;
using UnityEngine.AI; // Necessário importar namespace

public class InimigoSeguidor : MonoBehaviour
{
    public Transform alvoJogador;
    private NavMeshAgent _agent;

    private void Start()
    {
        _agent = GetComponent<NavMeshAgent>();
    }

    private void Update()
    {
        if (alvoJogador != null)
        {
            // Define o destino do inimigo na posição do jogador a cada frame
            _agent.SetDestination(alvoJogador.position);
        }
    }
}
```
*Dica: Você pode alterar dinamicamente a velocidade do inimigo pelo código acessando `_agent.speed = 3.5f;`.*
