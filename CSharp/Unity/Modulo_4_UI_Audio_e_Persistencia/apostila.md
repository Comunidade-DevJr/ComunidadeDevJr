# Apostila Módulo 4: UI (Interface), Áudio, FSM e Persistência de Dados

Jogos completos necessitam de menus, efeitos sonoros, lógicas de estado limpas e salvamento de progresso do jogador. Neste módulo, dominaremos a criação de interfaces de usuário com Canvas, a reprodução de áudio, a estruturação de Máquinas de Estados e a persistência local com `PlayerPrefs`.

---

## 1. Criação de Interfaces de Usuário (Unity UI)

A interface gráfica de um jogo roda sob um componente especial chamado **Canvas** (Tela).
- **TextMeshPro (TMP)**: O componente oficial moderno para renderizar textos de alta definição baseados em vetores na Unity.
- **Sliders e Buttons**: Usados para criar barras de vida deslizantes e menus interativos.

```csharp
using UnityEngine;
using TMPro; // Namespace necessário para TextMeshPro
using UnityEngine.UI; // Namespace necessário para Sliders/Buttons

public class GerenciadorInterface : MonoBehaviour
{
    public TMP_Text textoPontuacao;
    public Slider barraVida;
    private int _pontos = 0;

    public void IncrementarPontos()
    {
        _pontos += 10;
        textoPontuacao.text = $"Score: {_pontos}";
    }

    public void AtualizarVidaUI(float vidaAtual, float vidaMaxima)
    {
        barraVida.value = vidaAtual / vidaMaxima; // Retorna valor entre 0 e 1
    }
}
```

---

## 2. Reprodução de Som (`AudioSource`)

Para sonorizar o jogo, precisamos de dois componentes fundamentais:
1. **AudioListener**: O "ouvido" do jogo (geralmente anexado à Câmera Principal). Só pode existir um ativo por cena.
2. **AudioSource**: A "caixa de som" que emite o áudio de um objeto.

```csharp
public class EfeitosSonoros : MonoBehaviour
{
    private AudioSource _audioSource;
    public AudioClip somPulo;
    public AudioClip somDano;

    private void Start()
    {
        _rb = GetComponent<Rigidbody>();
        _audioSource = GetComponent<AudioSource>();
    }

    public void TocarSomPulo()
    {
        // Toca o som uma única vez sem interromper músicas de fundo do canal
        _audioSource.PlayOneShot(somPulo);
    }
}
```

---

## 3. Máquina de Estados Finita (FSM - Finite State Machine)

Utilizar múltiplos booleanos (`isPatrolling`, `isChasing`, `isAttacking`) torna o código complexo e difícil de manter. Uma máquina de estados organiza as lógicas em um Enum de estados e um bloco switch simples.

```csharp
public class InimigoFSM : MonoBehaviour
{
    public enum EstadoInimigo { Patrulha, Persegue, Ataque }
    public EstadoInimigo estadoAtual = EstadoInimigo.Patrulha;

    private void Update()
    {
        switch (estadoAtual)
        {
            case EstadoInimigo.Patrulha:
                LógicaPatrulha();
                break;
            case EstadoInimigo.Persegue:
                LógicaPersegue();
                break;
            case EstadoInimigo.Ataque:
                LógicaAtaque();
                break;
        }
    }

    private void LógicaPatrulha() { /* ... */ }
    private void LógicaPersegue() { /* ... */ }
    private void LógicaAtaque() { /* ... */ }
}
```

---

## 4. Persistência de Dados Local (`PlayerPrefs`)

Para salvar configurações do jogador (ex: volume) ou pontuações máximas (Highscore) entre diferentes sessões do jogo, usamos a classe estática `PlayerPrefs` que grava chaves simples no registro do sistema operacional.

```csharp
// 4.1 Gravando Dados
int scoreMaximo = 5000;
PlayerPrefs.SetInt("Highscore", scoreMaximo);
PlayerPrefs.SetFloat("VolumeMusica", 0.8f);
PlayerPrefs.SetString("NomeJogador", "Sérgio");
PlayerPrefs.Save(); // Escreve fisicamente no disco

// 4.2 Lendo Dados
if (PlayerPrefs.HasKey("Highscore"))
{
    // O segundo parâmetro é o valor padrão de retorno caso a chave não exista
    int recordeSalvo = PlayerPrefs.GetInt("Highscore", 0);
    Debug.Log($"Recorde do Jogo: {recordeSalvo}");
}
```
*Atenção: `PlayerPrefs` não é recomendado para salvar inventários complexos ou dados de progresso crítico contra trapaças, pois os arquivos de salvamento podem ser editados facilmente pelo usuário no Windows. Para dados complexos, prefira serialização de classes em JSON salva em arquivos físicos.*
