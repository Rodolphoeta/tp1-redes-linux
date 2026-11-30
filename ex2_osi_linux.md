# Exercício 2 — OSI aplicado

## 1. Tabela Operacional OSI para Linux (Camadas 2 a 7)

| Camada OSI | Conceitos-chave | Comandos Linux | Evidência esperada |
| :--- | :--- | :--- | :--- |
| Camada 2 — Enlace | Endereço MAC, quadros Ethernet, MTU, ARP, estado físico do link | ip -s link show ens33 / ip neighbor | Interface UP/LOWER_UP, endereço MAC válido, contadores RX/TX sem erros |
| Camada 3 — Rede | Endereçamento lógico IPv4/IPv6, sub-redes, roteamento, gateway, TTL | ip route get 8.8.8.8 / ip addr | Decisão de próximo salto (gateway), interface de saída e IP de origem |
| Camada 4 — Transporte | Portas TCP/UDP, sockets, estados de conexão (LISTEN, ESTAB), multiplexing | ss -tuln / ss -s | Sockets ativos vinculados a portas locais e protocolos TCP/UDP |
| Camada 5 — Sessão | Estabelecimento, manutenção e encerramento de sessões entre processos | ss -tnp / loginctl | Conexões persistentes associadas a PIDs/processos específicos |
| Camada 6 — Apresentação | Codificação de dados, compressão e criptografia/TLS (certificados, ciphers) | openssl s_client -connect example.com:443 | Negociação de protocolo TLS, versão de cifra e validação de certificado |
| Camada 7 — Aplicação | Protocolos de usuário (HTTP, DNS, SSH, NTP) e respostas de serviço | curl -I https://example.com / getent hosts | Cabeçalhos HTTP (ex.: HTTP/2 200) ou resolução de nomes de domínio |

## 2. Validação Prática (3 Camadas)

### Camada 2 — Enlace (ip -s link show ens33)
* **Evidência registrada:**

    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
        link/ether 00:0c:29:4d:3e:6d brd ff:ff:ff:ff:ff:ff
        RX: bytes  packets errors dropped  missed   mcast
        300371394   203889      0       0       0       0
        TX: bytes  packets errors dropped carrier collsns
          1828575    28325      0       0       0       0

* **Justificativa técnica:** O comando inspeciona diretamente a interface de rede no nível de quadro (frame) e controle de acesso ao meio (MAC). Ele exibe o endereço físico Ethernet (00:0c:29:4d:3e:6d), o endereço de broadcast (ff:ff:ff:ff:ff:ff), o MTU (1500 bytes) e o estado físico da portadora (LOWER_UP). Além disso, contabiliza quadros recebidos/transmitidos (RX/TX) e erros físicos ou colisões antes de qualquer encapsulamento IP.

### Camada 3 — Rede (ip route get 8.8.8.8)
* **Evidência registrada:**

    8.8.8.8 via 192.168.244.2 dev ens33 src 192.168.244.129 uid 1000
        cache

* **Justificativa técnica:** Este comando consulta a tabela de roteamento do kernel Linux para determinar o caminho lógico até um endereço IP de destino (8.8.8.8). A resposta revela o próximo salto (gateway 192.168.244.2), a interface de saída (ens33) e o endereço IPv4 de origem selecionado (192.168.244.129). Como a decisão baseia-se exclusivamente em endereçamento lógico IP e sub-redes, sem envolver portas ou dados de aplicação, representa puramente a Camada 3.

### Camada 4 — Transporte (ss -tuln)
* **Evidência registrada:**

    Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port
    udp   UNCONN 0      0      127.0.0.53%lo:53         0.0.0.0:*
    udp   UNCONN 0      0          127.0.0.1:323        0.0.0.0:*
    tcp   LISTEN 0      4096       127.0.0.1:631        0.0.0.0:*
    tcp   LISTEN 0      4096   127.0.0.53%lo:53         0.0.0.0:*

* **Justificativa técnica:** O utilitário ss inspeciona os sockets da pilha de transporte do kernel, filtrando protocolos orientados e não orientados a conexão (TCP e UDP). Ele evidencia os estados de controle de comunicação (LISTEN para TCP e UNCONN para UDP), filas de recepção/envio (Recv-Q/Send-Q) e a multiplexação por portas locais (como 53, 323 e 631). Essa abstração de comunicação processo-a-processo via portas define a Camada 4.

## 3. Ambiguidade e limites

1. **Sobreposição entre as Camadas 5, 6 e 7 na prática (Pilha TCP/IP):** No Linux, funções de Sessão (L5), Apresentação (L6, como criptografia TLS) e Aplicação (L7, como HTTP) são implementadas dentro do próprio processo da aplicação em espaço de usuário. As ferramentas nativas do kernel não enxergam fronteiras separadas entre essas três camadas.
2. **Túneis, VPNs e Redes Overlay (Containers):** Tecnologias como Docker (docker0), WireGuard ou VXLAN encapsulam quadros L2 ou pacotes L3 dentro de datagramas UDP (L4). Uma falha de MTU ou roteamento dentro do túnel gera sintomas simultâneos de enlace, rede e transporte, tornando o isolamento em uma única camada ambíguo.
3. **Filtragem no Kernel e Offloading de Hardware:** Regras de firewall (nftables/iptables) e eBPF inspecionam e modificam simultaneamente cabeçalhos L2, L3, L4 (NAT) e payload L7. Além disso, placas de rede modernas executam segmentação TCP (TSO) em hardware, borrando a divisão teórica entre as camadas baixas.
