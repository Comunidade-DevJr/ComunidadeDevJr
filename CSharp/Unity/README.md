# Modelo de Estudos: Unity Engine (2D, 3D & Realidade Aumentada)

Bem-vindo à trilha de **Unity Engine**! Esta trilha é desenhada para guiar você desde a criação de pequenos scripts em C# para controle de objetos até o desenvolvimento de jogos tridimensionais completos e aplicações interativas móveis utilizando **Realidade Aumentada (AR)**.

## Objetivo
Ao final desta trilha, você dominará o ciclo de desenvolvimento da Unity: manipulação de física e colisões, criação de interfaces de usuário dinâmicas (UI), controle de animações tridimensionais e integração de sensores físicos de dispositivos móveis para posicionar objetos virtuais no mundo real através da tecnologia **AR Foundation**.

---

## Ferramentas Necessárias

Para realizar os exercícios e projetos desta trilha, instale em seu computador:
1. **Unity Hub**: O gerenciador de projetos e instalações da Unity.
2. **Unity Editor (Versão 2022.3 LTS ou superior)**: Ao instalar, certifique-se de adicionar os módulos de compilação:
   - *Android Build Support* (incluindo SDK/NDK).
   - *iOS Build Support* (se você estiver programando em um macOS).
3. **IDE (Visual Studio 2022 ou VS Code)**: Configurada com a extensão de depuração Unity para habilitar o auto-completar do C# com as classes da engine (`MonoBehaviour`).

---

## Estrutura do Curso

A trilha de Unity é composta por **5 Módulos Crescentes**:

### 1. Módulo 1: Interface do Editor e Game Loop (Scripting)
Entenda como a Unity organiza cenas e como o C# controla a lógica básica de atualização lógica.
* A interface do Unity Editor: Hierarquia, Inspetor, Projeto, Cena e Game View.
* O Game Loop: Métodos de ciclo de vida (`Awake`, `Start`, `Update`, `FixedUpdate`).
* Manipulação de GameObjects no espaço 3D usando a classe `Transform`.
* Instanciação e destruição dinâmica de objetos na cena (`Instantiate` e `Destroy`).

### 2. Módulo 2: Física, Colisões e Sistema de Input
Adicione realismo físico às suas cenas e configure a captação de comandos do teclado e gamepad.
* Utilização de `Rigidbody` e vetores de força.
* Colisores (`BoxCollider`, `SphereCollider`) e detecção de contato físico (`OnCollisionEnter` vs `OnTriggerEnter`).
* Implementação do **Novo Input System** da Unity (Action-based inputs).
* Movimentação de personagens baseada em física.

### 3. Módulo 3: Interfaces de Usuário (UI), Som e Máquina de Estados
Aprenda a comunicar dados visuais ao jogador (vida, pontos) e sonorizar ações.
* Criação de interfaces com Unity UI (`Canvas`, `Buttons`, `Texts` e `Sliders`).
* Gerenciamento de efeitos sonoros e trilhas com `AudioSource` e `AudioListener`.
* Arquitetura de código: Implementação de Máquina de Estados Finita (Finite State Machine - FSM) simples.
* Comunicação de eventos entre scripts sem acoplamento rígido.

### 4. Módulo 4: Unity 3D, Animações e Inteligência Artificial (AI)
Crie jogos e simuladores tridimensionais vivos e inteligentes.
* Importação e configuração de modelos 3D e materiais.
* Controle de estados de animação usando a ferramenta `Animator` e transições baseadas em parâmetros.
* Navegação autônoma de inimigos/agentes através de malhas de navegação (`NavMeshAgent`).
* Criação de câmeras inteligentes que seguem o jogador (Cinemachine).

### 5. Módulo 5: Desenvolvimento Mobile e Realidade Aumentada (AR)
Crie experiências interativas móveis de alta fidelidade que misturam o virtual e o real.
* Configurações de build e otimizações de performance para celulares (Android e iOS).
* Manipulação de toques múltiplos e gestos na tela (Touch Input).
* Introdução ao framework **AR Foundation**: Rastreamento de superfícies planas (Plane Detection) e posicionamento de objetos 3D no mundo real (Raycasting de AR).
* Acesso nativo a giroscópio e câmera do aparelho.

---

## Modelos de Projetos Finais
Na pasta `Modelos_de_Projetos`, você encontrará as especificações para desenvolver:
1. **MiniGame Survival 3D**: Um shooter de sobrevivência contra ondas de inimigos inteligentes (AI) com sistema de tiro, pontuação e som.
2. **Visualizador de Móveis em Realidade Aumentada**: Aplicativo mobile em AR que mapeia o chão e permite posicionar, girar e deletar móveis virtuais interativos no cômodo da casa do usuário.

Bons estudos e boa jornada como desenvolvedor de jogos!
