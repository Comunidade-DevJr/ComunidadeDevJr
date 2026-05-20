# Apostila Módulo 5: Desenvolvimento Mobile e Realidade Aumentada (AR)

O desenvolvimento móvel exige otimização rígida devido a restrições de hardware e baterias dos smartphones. A Realidade Aumentada (AR) expande o escopo ao misturar o mundo físico com renderizações digitais usando a câmera do telefone através do pacote **AR Foundation** da Unity.

---

## 1. Controles de Toque (Touch Input)

Em smartphones, substituímos teclado e mouse pela detecção de toques físicos múltiplos (dedos) na tela através da API `Input.touches` (ou a nova biblioteca do Input System).

```csharp
using UnityEngine;

public class ToqueNativo : MonoBehaviour
{
    private void Update()
    {
        // 1.1 Verifica se há pelo menos um toque ativo na tela
        if (Input.touchCount > 0)
        {
            Touch toque = Input.GetTouch(0); // Pega o primeiro toque

            // 1.2 Identifica a fase do toque
            if (toque.phase == TouchPhase.Began)
            {
                Debug.Log($"Toque iniciado nas coordenadas: {toque.position}");
            }
            else if (toque.phase == TouchPhase.Moved)
            {
                // Toque se movendo (arrastar o dedo)
                Vector2 deslocamento = toque.deltaPosition;
                Debug.Log($"Deslocamento do arrasto: {deslocamento}");
            }
        }
    }
}
```

---

## 2. Otimizações de Desempenho para Celular

Para evitar que seu jogo drene a bateria do celular ou trave nas animações, aplique boas práticas:
- **Taxa de Quadros Limite (Frame Rate Target)**: Por padrão, a Unity tenta rodar na velocidade máxima do hardware móvel. Force a taxa estável de 60 ou 30 frames por segundo no script principal para economizar bateria:
  ```csharp
  private void Start()
  {
      Application.targetFrameRate = 60; // Trava o jogo a 60 FPS estáveis
  }
  ```
- **Redução de Draw Calls**: Agrupe materiais e use o mesmo Atlas de Sprites para que a placa gráfica desenhe múltiplos objetos na tela em uma única chamada.

---

## 3. Introdução ao AR Foundation (Realidade Aumentada)

O **AR Foundation** unifica o desenvolvimento de AR da Unity chamando internamente os SDKs nativos **ARCore** (Android) e **ARKit** (iOS).
- **AR Session**: Gerencia o ciclo de vida do rastreamento de AR do celular.
- **AR Session Origin**: Contém a câmera de AR e mapeia as coordenadas do mundo virtual para o espaço físico real do cômodo.

---

## 4. Detecção de Planos e Raycasting Físico de AR

No desenvolvimento de AR, usamos a detecção de planos para encontrar o chão ou mesas, e lançamos um Raycast de AR para posicionar objetos 3D virtuais sobre essas superfícies físicas.

```csharp
using UnityEngine;
using UnityEngine.XR.ARFoundation; // Namespaces de AR
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;

public class PosicionadorObjetosAR : MonoBehaviour
{
    public GameObject prefabParaSpawn;
    private ARRaycastManager _arRaycastManager;
    private List<ARRaycastHit> _colisoesAR = new List<ARRaycastHit>();

    private void Start()
    {
        // Obtém o componente gerenciador de Raycast do AR Session Origin
        _arRaycastManager = GetComponent<ARRaycastManager>();
    }

    private void Update()
    {
        if (Input.touchCount == 0) return;

        Touch toque = Input.GetTouch(0);

        if (toque.phase == TouchPhase.Began)
        {
            // Lança um raio a partir da câmera do celular na coordenada de toque da tela
            // Procura por planos físicos detectados (TrackableType.PlaneWithinPolygon)
            if (_arRaycastManager.Raycast(toque.position, _colisoesAR, TrackableType.PlaneWithinPolygon))
            {
                // Pega a pose (posição e rotação) do primeiro ponto de colisão no plano físico
                Pose poseColisao = _colisoesAR[0].pose;

                // Instancia o objeto 3D virtual exatamente sobre a mesa/chão físico detectado
                Instantiate(prefabParaSpawn, poseColisao.position, poseColisao.rotation);
            }
        }
    }
}
```
*Dica de Configuração: Para que a detecção de planos funcione, adicione o componente `ARPlaneManager` ao objeto AR Session Origin da cena.*
