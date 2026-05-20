# Apostila Módulo 2: Física, Colisões e Gameplay 2D

Para criar jogos interativos, precisamos simular gravidade, colisões e ler comandos de teclas. Neste módulo, aprenderemos a utilizar o motor de física 2D da Unity (`Physics2D`) e a configurar ações com o **Novo Input System**.

---

## 1. Componentes Físicos: Rigidbody2D e Colliders 2D

### 1.1 Rigidbody2D
O componente `Rigidbody2D` coloca o GameObject sob o controle do motor de física da Unity. Ele reage à gravidade e forças aplicadas por código.
- **Tipos de Body (Body Type)**:
  - **Dynamic**: Reage a colisões e gravidade (ideal para o jogador e inimigos).
  - **Kinematic**: Não é afetado pela gravidade ou forças, mas pode ser movido via script e colidir com objetos dinâmicos (ideal para plataformas móveis).
  - **Static**: Totalmente imóvel. Consome menos processamento (ideal para o chão e paredes).

### 1.2 Colliders 2D (Colisores)
Definem a forma física invisível do objeto para detectar impactos:
- `BoxCollider2D` (retangular), `CircleCollider2D` (circular), `PolygonCollider2D` (formas complexas).

---

## 2. Detecção de Colisões e Triggers

Existem duas formas principais de interceptar contatos físicos via C#:

### 2.1 Colisão Sólida (`OnCollisionEnter2D`)
Ocorre quando dois corpos físicos sólidos se chocam e ricocheteiam (ex: jogador batendo na parede).
```csharp
private void OnCollisionEnter2D(Collision2D collision)
{
    // Verifica se o objeto colidido tem a tag "Obstaculo"
    if (collision.gameObject.CompareTag("Obstaculo"))
    {
        Debug.Log("O jogador bateu em um obstáculo!");
    }
}
```

### 2.2 Gatilhos / Sensores (`OnTriggerEnter2D`)
Ocorre quando marcamos a opção **Is Trigger** no Collider. Os objetos passam uns por dentro dos outros sem colidir fisicamente, disparando apenas um evento sensor (ex: coletar moedas, checkpoints).
```csharp
private void OnTriggerEnter2D(Collider2D other)
{
    if (other.CompareTag("Moeda"))
    {
        Debug.Log("Moeda coletada!");
        Destroy(other.gameObject); // Destrói a moeda da cena
    }
}
```

---

## 3. Novo Input System da Unity

O Novo Input System da Unity é baseado em ações configuráveis que abstraem os dispositivos de controle (teclado, gamepad, telas de toque).

### 3.1 Capturando Entradas por Eventos (Action-based)
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class MovimentoJogador2D : MonoBehaviour
{
    private Rigidbody2D _rb;
    private Vector2 _direcaoMovimento;
    [SerializeField] private float _velocidade = 5f;

    private void Start()
    {
        _rb = GetComponent<Rigidbody2D>();
    }

    // Método disparado pelo componente PlayerInput na Unity
    public void AoMover(InputAction.CallbackContext context)
    {
        // Lê um Vector2 (retorna valores de -1 a 1 para X e Y)
        _direcaoMovimento = context.ReadValue<Vector2>();
    }

    private void FixedUpdate()
    {
        // Aplica a velocidade diretamente na velocidade física do Rigidbody
        _rb.velocity = new Vector2(_direcaoMovimento.x * _velocidade, _rb.velocity.y);
    }
}
```
*Atenção: Sempre use `FixedUpdate` no lugar de `Update` para aplicar forças ou alterar a velocidade de componentes `Rigidbody` para manter a consistência da física estável independente das oscilações de FPS da tela.*
