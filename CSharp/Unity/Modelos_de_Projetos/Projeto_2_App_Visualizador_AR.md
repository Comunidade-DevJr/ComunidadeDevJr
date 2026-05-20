# Projeto 2: Visualizador de Móveis em Realidade Aumentada (AR)

O objetivo deste projeto é construir uma aplicação móvel interativa de Realidade Aumentada (AR) utilizando o framework **AR Foundation** que permite projetar e dispor móveis virtuais (como cadeiras ou sofás 3D) sobre o chão físico da casa do usuário.

## Requisitos Core

### 1. Configuração de Escopo de AR (AR Foundation)
- Crie uma cena de AR contendo os objetos padrão `AR Session` e `AR Session Origin`.
- Configure os gerenciadores `ARPlaneManager` e `ARRaycastManager` no objeto de origem.
- Mapeie o plano físico de forma visual adicionando um Prefab padrão de plano de AR (`AR Default Plane`).

### 2. Seleção e Spawn de Móveis por Toque
- Desenvolva um menu simples no Canvas contendo botões ou ícones com fotos de móveis disponíveis (ex: Cadeira, Sofá, Mesa).
- Quando o usuário clicar em um móvel do menu superior, defina este móvel como o prefab ativo para o próximo spawn.
- Quando o usuário tocar em qualquer área da câmera sobre o chão real, execute um Raycast de AR. Se um plano horizontal for detectado, instancie o móvel 3D selecionado exatamente sobre o ponto físico correspondente.

### 3. Gestos de Interação (Girar e Redimensionar)
Implemente controle de gestos por toque na tela para manipular o móvel instanciado na cena:
- **Seleção**: Tocar com um único dedo diretamente sobre um móvel virtual já posicionado na cena deve selecioná-lo (exibindo um pequeno anel de seleção ao redor ou alterando sua cor de destaque).
- **Rotação**: Arrastar dois dedos na tela em movimento circular (gesto Twist) deve girar o móvel selecionado em seu próprio eixo vertical Y.
- **Redimensionamento**: Fazer o gesto de pinça com dois dedos (Pinch Zoom) deve redimensionar de forma suave a escala do móvel selecionado (variando de 0.5x a 1.5x do tamanho original).

### 4. Remoção de Itens (Limpeza de Cena)
- Adicione um botão flutuante com ícone de lixeira. Ao clicar, o script deve destruir da cena do jogo o móvel virtual que estiver atualmente selecionado na tela de AR.

---

## Dicas de Implementação
- **Mapeamento de Eixos**: Mantenha o pivô (Pivot) do modelo 3D do móvel exatamente na base inferior do modelo (no pé do móvel) para garantir que ele seja posicionado exatamente na altura correta sobre a mesa ou chão físico do cômodo real, evitando que a metade do móvel atravesse o chão virtualmente.
- **Compatibilidade**: Certifique-se de configurar as opções do Player Settings da Unity ativando o suporte nativo a ARCore (Android) ou ARKit (iOS) e marcando a câmera como obrigatória nas opções de build do projeto.
