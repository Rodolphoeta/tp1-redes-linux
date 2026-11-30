# Exercício 3 — IPv4 vs IPv6: inventário e prontidão operacional

## 1. Evidências Coletadas

### Endereçamento IPv4 (ip -4 addr)
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        inet 127.0.0.1/8 scope host lo
    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        inet 192.168.244.129/24 brd 192.168.244.255 scope global dynamic noprefixroute ens33
    3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
        inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0

### Endereçamento IPv6 (ip -6 addr)
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 state UNKNOWN qlen 1000
        inet6 ::1/128 scope host noprefixroute
    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP qlen 1000
        inet6 fe80::20c:29ff:fe4d:3e6d/64 scope link noprefixroute

### Rotas IPv4 (ip -4 route)
    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100

### Rotas IPv6 (ip -6 route)
    fe80::/64 dev ens33 proto kernel metric 1024 pref medium

### Resolução de Nomes (getent ahosts example.com)
    172.66.147.243  STREAM example.com
    104.20.23.154   STREAM
    2606:4700:10::6814:179a STREAM
    2606:4700:10::ac42:93f3 STREAM

## 2. Análise do Inventário

* **a. IPv4 principal e prefixo:** O endereço IPv4 principal é 192.168.244.129 com prefixo /24 (máscara 255.255.255.0), atribuído dinamicamente via DHCP na interface ens33.
* **b. IPv6 link-local (fe80::/10):** Sim. Existe o endereço fe80::20c:29ff:fe4d:3e6d/64 configurado na interface ens33 com escopo restrito ao enlace (scope link).
* **c. IPv6 Global ou ULA:** Não. Nenhuma interface de rede possui endereço IPv6 Global (2000::/3) ou Unique Local Address — ULA (fc00::/7).
* **d. Rota default IPv4 e IPv6:** Existe rota default IPv4 apontando para o gateway 192.168.244.2 via ens33. Já para IPv6, não existe rota default (há apenas a rota de enlace local fe80::/64).

## 3. Conclusão de Prontidão IPv6

**Meu host está operacionalmente pronto para IPv6?**
**Não.** O host possui pilha IPv6 habilitada apenas para comunicação local no mesmo segmento de rede (L2), mas não está operacionalmente pronto para tráfego IPv6 externo ou na Internet.

**Evidências objetivas:**
1. **Ausência de endereço roteável:** O comando ip -6 addr comprova que a interface ativa ens33 possui somente o endereço link-local fe80::20c:29ff:fe4d:3e6d/64, sem qualquer endereço Global (GUA) ou ULA atribuído.
2. **Ausência de gateway/rota padrão IPv6:** O comando ip -6 route mostra apenas o prefixo local fe80::/64 dev ens33, sem rota default (::/0) para encaminhar pacotes fora da sub-rede local.
3. **Resolução AAAA sem caminho de transporte:** Embora getent ahosts example.com retorne endereços IPv6 públicos (2606:4700:10::6814:179a), aplicações que tentarem conectar via IPv6 falharão imediatamente por falta de rota de saída (Network is unreachable), dependendo de fallback para IPv4.
