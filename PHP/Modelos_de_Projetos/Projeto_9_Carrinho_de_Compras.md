# Projeto 9: Carrinho de Compras (E-Commerce com Sessão)

A gestão de estado em aplicações sem estado (Stateless) como HTTP é um conceito essencial. Neste projeto, você criará um e-commerce simplificado focando 100% na lógica de manipulação do estado da sessão do PHP (`$_SESSION`) para adicionar, remover e calcular quantidades de itens em um carrinho de compras de forma dinâmica.

## Requisitos Core

### 1. Catálogo de Produtos Estático
-   Carregue uma lista de produtos a partir de um array estruturado no próprio PHP (ex: id, nome, preço, imagem_url, descrição). Não é obrigatório o uso de banco de dados neste projeto para manter o foco na lógica do carrinho em si.

### 2. Ações do Carrinho (Manipulação da Sessão)
Crie um script controller `carrinho-acao.php` que responde a ações enviadas via formulário HTTP ou GET:
-   `adicionar`: Adiciona um item ao carrinho. Se o item já existir no carrinho, incrementa sua quantidade.
-   `remover`: Remove um item do carrinho completamente.
-   `atualizar`: Altera a quantidade de um produto de forma direta.
-   **Estrutura de Armazenamento:** Salve os itens do carrinho na sessão do PHP de forma estruturada:
    ```php
    $_SESSION['carrinho'] = [
        $produto_id => [
            'nome' => 'Nome do Produto',
            'preco' => 49.90,
            'quantidade' => 2
        ]
    ];
    ```

### 3. Exibição e Cálculo de Valores
Crie a tela `carrinho.php`:
-   Liste todos os produtos contidos na sessão.
-   Para cada item, exiba a quantidade atual com botões de "+" e "-" para ajuste de quantidade.
-   Calcule e exiba o subtotal de cada item (quantidade * preço).
-   Calcule o valor total da compra.
-   **Simulação de Checkout:** Um botão "Finalizar Pedido" que limpa a sessão do carrinho e exibe uma mensagem de sucesso para o cliente.

---

## Dicas de Implementação
-   Lembre-se de iniciar a sessão chamando `session_start();` logo na primeira linha de qualquer arquivo que leia ou escreva dados no carrinho.
-   Valide sempre se os dados enviados pelo usuário existem (ex: validar se o ID do produto existe no array estático antes de adicioná-lo ao carrinho).
