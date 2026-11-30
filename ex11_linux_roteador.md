# Exercício 11 — Linux como roteador

## 1. Verificação do Estado Inicial (net.ipv4.ip_forward)

* **Comando executado:** sysctl net.ipv4.ip_forward
* **Evidência registrada:**

    net.ipv4.ip_forward = 1

* **Observação:** O parâmetro já encontrava-se habilitado (= 1) inicialmente porque o daemon do Docker (docker.service) ativa o encaminhamento IPv4 automaticamente para permitir a comunicação das redes de contêineres.

## 2. Habilitação Temporária e Comprovação

* **Comandos executados:**
  * sudo sysctl -w net.ipv4.ip_forward=1
  * sysctl net.ipv4.ip_forward
* **Evidência registrada:**

    net.ipv4.ip_forward = 1
    net.ipv4.ip_forward = 1

## 3. Explicação Técnica

* **a. O que ip_forward = 1 permite:** Permite que o subsistema de rede do kernel Linux atue na Camada 3 encaminhando pacotes IPv4 recebidos em uma interface de rede cujo endereço IP de destino não pertence ao próprio host, redirecionando-os para outra interface de saída de acordo com a tabela de roteamento (routing table) e decrementando o campo TTL.
* **b. O que ainda faltaria para "virar roteador" entre duas redes em cenário real:**
  1. **Múltiplas interfaces conectadas às respectivas sub-redes:** O host precisa de interfaces físicas ou VLANs distintas ligadas às redes A e B.
  2. **Rotas estáticas ou dinâmicas bidirecionais:** Tanto o host Linux quanto os dispositivos das redes internas precisam conhecer os caminhos de ida e volta (ou usar protocolos como OSPF/BGP).
  3. **Regras de firewall (FORWARD) e NAT/Masquerade:** É necessário liberar o tráfego na cadeia FORWARD do nftables/iptables e, caso uma das redes use IPs privados rumo à Internet, configurar SNAT/MASQUERADE na interface de saída.

## 4. Reversão (Desabilitando Forwarding) e Evidência

* **Comandos executados:**
  * sudo sysctl -w net.ipv4.ip_forward=0
  * sysctl net.ipv4.ip_forward
* **Evidência registrada:**

    net.ipv4.ip_forward = 0
    net.ipv4.ip_forward = 0

## 5. Riscos de Segurança de Manter Forwarding Habilitado sem Política

1. **Pivoting e movimentação lateral entre redes isoladas:** Um invasor que comprometa uma sub-rede de menor privilégio (como uma rede de visitantes ou contêineres) pode usar o host Linux como ponte para alcançar servidores internos restritos.
2. **Bypass de controles de perímetro e firewall:** Sem regras restritivas na cadeia FORWARD, o kernel encaminha pacotes indiscriminadamente entre interfaces, contornando segmentações de rede e políticas de controle de acesso.
3. **Uso indevido como ponto de reflexão ou roteamento assimétrico (IP Spoofing):** Interfaces expostas com encaminhamento aberto podem ser exploradas para rotear tráfego forjado ou criar caminhos não auditados, dificultando a rastreabilidade de incidentes.
