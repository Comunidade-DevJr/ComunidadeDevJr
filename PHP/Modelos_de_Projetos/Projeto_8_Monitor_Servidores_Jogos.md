# Projeto 8: Monitor de Servidores de Jogos (Sockets TCP/UDP)

O PHP é frequentemente utilizado para gerenciar painéis e sistemas de controle de jogos. Neste projeto, você criará um monitor (dashboard web) que interage via sockets de rede (TCP/UDP) para verificar o status em tempo real, latência (ping) e número de jogadores ativos em servidores de jogos (como Minecraft, GTA SA-MP ou servidores Web normais).

## Requisitos Core

### 1. Classe de Query (Sockets)
Crie uma classe orientada a objetos `GameServerQuery`:
-   O construtor deve receber o `ip` (ou domínio) e a `porta` do servidor.
-   Deve conter um método público `ping(): array` que tenta abrir uma conexão socket de baixo nível usando a função do PHP `fsockopen()` ou `stream_socket_client()`.
-   Defina um timeout curto (ex: 2 segundos) para que a página não fique travada esperando servidores offline responderem.

### 2. Painel Web Dinâmico
-   Crie uma tela que exibe uma lista de servidores cadastrados em um array ou banco de dados SQLite.
-   Para cada servidor na lista, exiba:
    -   Nome do Servidor / Jogo.
    -   Endereço (IP:Porta).
    -   Status: Um indicador visual verde "ONLINE" ou vermelho "OFFLINE".
    -   Latência (Ping) em milissegundos (calculada descobrindo a diferença de tempo antes e depois da tentativa de conexão com o socket).

### 3. Integração de Protocolo Simples (Opcional Avançado)
-   Se o servidor estiver online, tente enviar uma cadeia de bytes específica (dependente do jogo, como a consulta UDP simples do SA-MP ou consulta JSON do Minecraft na porta de Query) para obter e exibir dinamicamente a contagem de jogadores online e o mapa atual.

---

## Exemplo de Lógica de Conexão com Sockets
Aqui está um exemplo simples de como o PHP pode testar a existência de um serviço aberto em uma porta de rede e calcular o tempo de resposta:

```php
$inicio = microtime(true);
// Tenta conectar via TCP na porta informada
$socket = @fsockopen($ip, $porta, $codigo_erro, $mensagem_erro, 2.0);
$fim = microtime(true);

if ($socket) {
    $ping = round(($fim - $inicio) * 1000); // Latência em milissegundos
    fclose($socket);
    // Servidor Online
} else {
    // Servidor Offline
}
```
