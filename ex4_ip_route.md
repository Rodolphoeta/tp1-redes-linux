# Exercício 4 — Routing table com ip route

## 1. Evidência da Tabela de Rotas (ip route)

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100

## 2. Identificação das Entradas Principais

* **a. Rota default:**
  * **Gateway:** 192.168.244.2
  * **Interface de saída:** ens33
  * **Métrica:** 100 (aprendida dinamicamente via DHCP, utilizando o IP de origem 192.168.244.129).
* **b. Duas rotas conectadas (escopo de enlace local):**
  * **Rota conectada 1:** Prefixo 192.168.244.0/24 na interface ens33 (sub-rede local da VM, métrica 100).
  * **Rota conectada 2:** Prefixo 172.17.0.0/16 na interface docker0 (rede bridge interna do Docker, atualmente marcada como linkdown).

## 3. Simulação de Decisões de Roteamento do Kernel

### Destino 1 — Local na LAN (192.168.244.2)
* **Saída obtida:** `192.168.244.2 dev ens33 src 192.168.244.129 uid 1000`
* **Entrada vencedora:** `192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100`
* **Justificativa:** Pelo critério de maior especificidade (Longest Prefix Match), o prefixo /24 é mais específico que a rota default (/0). Como o destino pertence à mesma sub-rede conectada diretamente (scope link), o kernel envia o pacote direto pela interface ens33 via ARP, sem utilizar gateway.

### Destino 2 — Público na Internet (8.8.8.8)
* **Saída obtida:** `8.8.8.8 via 192.168.244.2 dev ens33 src 192.168.244.129 uid 1000`
* **Entrada vencedora:** `default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100`
* **Justificativa:** O endereço 8.8.8.8 não corresponde a nenhuma das rotas conectadas (/24 ou /16). Assim, o kernel aplica a rota de último recurso (default / 0.0.0.0/0), encaminhando o tráfego ao próximo salto (gateway 192.168.244.2) através da interface ens33.

### Destino 3 — Rede Privada fora da LAN (10.10.10.1)
* **Saída obtida:** `10.10.10.1 via 192.168.244.2 dev ens33 src 192.168.244.129 uid 1000`
* **Entrada vencedora:** `default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100`
* **Justificativa:** Apesar de ser um IP privado (RFC 1918), o host não possui rota específica para a rede 10.0.0.0/8 ou 10.10.10.0/24. Por exclusão, a rota default (/0) vence e encaminha os pacotes para o gateway 192.168.244.2 (que descartará ou aplicará NAT caso não conheça essa rede interna).

## 4. Riscos de uma Rota Default Incorreta

1. **Perda total de conectividade externa (Blackhole):** Se o gateway configurado na rota default estiver inativo ou não existir na sub-rede local, todo tráfego destinado à Internet ou a outras redes será descartado por falha na resolução ARP do próximo salto.
2. **Interrupção de acesso remoto e gerenciamento:** Em servidores acessados via SSH ou VPN, alterar ou apontar a rota default para uma interface secundária sem retorno simétrico derruba imediatamente a sessão administrativa e bloqueia o acesso externo ao host.
3. **Vazamento de tráfego e quebra de políticas de segurança (Bypass de Firewall/VPN):** Caso uma rota default com métrica menor (maior prioridade) aponte para uma interface não controlada (como Wi-Fi ou rede secundária), o tráfego corporativo contorna o firewall ou o túnel VPN, expondo dados internos.
