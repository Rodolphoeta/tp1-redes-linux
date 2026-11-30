# Exercício 1 — Runbook por camadas: Internet no Linux

## 1. Enlace

### Comando 1
* **Comando literal:** ip -br link show
* **Saída obtida:**

    lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
    ens33            UP             00:0c:29:4d:3e:6d <BROADCAST,MULTICAST,UP,LOWER_UP>
    docker0          DOWN           5e:ca:7c:96:32:6e <NO-CARRIER,BROADCAST,MULTICAST,UP>

* **Conclusão objetiva:** Evidência indica que a interface principal ens33 está fisicamente conectada e operacional (UP e LOWER_UP), com MAC 00:0c:29:4d:3e:6d válido, enquanto docker0 está sem portadora (DOWN).

### Comando 2
* **Comando literal:** ip neighbor show
* **Saída obtida:**

    192.168.244.2 dev ens33 lladdr 00:50:56:ff:08:be STALE
    192.168.244.254 dev ens33 lladdr 00:50:56:f8:a5:86 STALE

* **Conclusão objetiva:** Evidência indica que a resolução ARP na camada de enlace funciona localmente na interface ens33, mapeando o gateway 192.168.244.2 ao MAC 00:50:56:ff:08:be.

## 2. Rede (IP)

### Comando 1
* **Comando literal:** ip -4 -br addr show
* **Saída obtida:**

    lo               UNKNOWN        127.0.0.1/8
    ens33            UP             192.168.244.129/24
    docker0          DOWN           172.17.0.1/16

* **Conclusão objetiva:** Evidência indica que o host possui endereçamento IPv4 válido na sub-rede local (192.168.244.129/24) atribuído à interface ens33.

### Comando 2
* **Comando literal:** ip route show
* **Saída obtida:**

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100

* **Conclusão objetiva:** Evidência indica que existe rota padrão (default) via DHCP apontando para o gateway 192.168.244.2 pela interface ens33, permitindo acesso externo.

## 3. Transporte (TCP/UDP)

### Comando 1
* **Comando literal:** ss -tulpen
* **Saída obtida:**

    Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
    udp   UNCONN 0      0            0.0.0.0:5353       0.0.0.0:*    uid:103 ino:36348 sk:1 cgroup:/system.slice/avahi-daemon.service <->
    udp   UNCONN 0      0         127.0.0.54:53         0.0.0.0:*    uid:989 ino:17759 sk:2 cgroup:/system.slice/systemd-resolved.service <->
    udp   UNCONN 0      0      127.0.0.53%lo:53         0.0.0.0:*    uid:989 ino:17757 sk:3 cgroup:/system.slice/systemd-resolved.service <->
    udp   UNCONN 0      0          127.0.0.1:323        0.0.0.0:*    ino:34658 sk:4 cgroup:/system.slice/chrony.service <->
    tcp   LISTEN 0      4096       127.0.0.1:631        0.0.0.0:*    ino:62836 sk:7 cgroup:/system.slice/system-cups.slice/cups.service <->
    tcp   LISTEN 0      4096   127.0.0.53%lo:53         0.0.0.0:*    uid:989 ino:17758 sk:8 cgroup:/system.slice/systemd-resolved.service <->
    tcp   LISTEN 0      4096       127.0.0.1:42307      0.0.0.0:*    ino:38205 sk:a cgroup:/system.slice/containerd.service <->

* **Conclusão objetiva:** Evidência indica que a pilha TCP/UDP do kernel está operacional e que serviços locais (systemd-resolved na porta 53 e chrony na porta 323) estão em escuta.

### Comando 2
* **Comando literal:** ss -s
* **Saída obtida:**

    Total: 808
    TCP:   5 (estab 0, closed 0, orphaned 0, timewait 0)

    Transport Total     IP        IPv6
    RAW       1         0         1
    UDP       7         5         2
    TCP       5         4         1
    INET      13        9         4
    FRAG      0         0         0

* **Conclusão objetiva:** Evidência indica ausência de conexões órfãs ou em TIME-WAIT, confirmando estabilidade na alocação de sockets de transporte.

## 4. Resolução (DNS/hosts)

### Comando 1
* **Comando literal:** cat /etc/resolv.conf
* **Saída obtida:**

    nameserver 127.0.0.53
    options edns0 trust-ad
    search localdomain

* **Conclusão objetiva:** Evidência indica que o sistema delega consultas DNS ao resolvedor stub local 127.0.0.53 gerenciado pelo systemd-resolved.

### Comando 2
* **Comando literal:** getent hosts google.com
* **Saída obtida:**

    2800:3f0:4001:800::200e google.com

* **Conclusão objetiva:** Evidência indica que a cadeia de resolução de nomes está funcional e traduz domínios externos em endereços IP.

## 5. Aplicação

### Comando 1
* **Comando literal:** curl -I -s --max-time 5 https://example.com
* **Saída obtida:**

    HTTP/2 200
    date: Mon, 30 Nov 2026 00:15:10 GMT
    content-type: text/html; charset=utf-8
    server: cloudflare

* **Conclusão objetiva:** Evidência indica conectividade ponta a ponta até a camada de aplicação (HTTPS/TLS e HTTP/2), retornando status 200 OK.

### Comando 2
* **Comando literal:** systemctl list-units --type=service --state=running | head -n 15
* **Saída obtida:**

    UNIT                        LOAD   ACTIVE SUB     DESCRIPTION
    accounts-daemon.service     loaded active running Accounts Service
    avahi-daemon.service        loaded active running Avahi mDNS/DNS-SD Stack
    chrony.service              loaded active running chrony, an NTP client/server
    containerd.service          loaded active running containerd container runtime
    cron.service                loaded active running Regular background program processing daemon
    docker.service              loaded active running Docker Application Container Engine
    networkd-dispatcher.service loaded active running Dispatcher daemon for systemd-networkd

* **Conclusão objetiva:** Evidência indica que os daemons de rede e sistema essenciais estão ativos e em execução (active running).

## 6. Hipótese e verificação

### Hipótese 1 (Camada Baixa — Rede/Enlace): Falha de roteamento externo ou interface desconectada
* **Descrição:** Uma aplicação falha ao conectar externamente por perda de link na interface ou ausência de rota default.
* **Verificação pelas evidências:** Refutada. O comando ip -br link show mostra ens33 com estado UP e LOWER_UP, ip neighbor show confirma ARP ativo com o gateway 192.168.244.2 e ip route show comprova a rota default via 192.168.244.2 instalada.

### Hipótese 2 (Camada Alta — Resolução/Aplicação): Falha na resolução DNS ou bloqueio HTTP/HTTPS
* **Descrição:** O tráfego IP básico funciona, mas requisições web falham por erro no DNS local ou bloqueio na porta 443.
* **Verificação pelas evidências:** Refutada. O ss -tulpen confirma systemd-resolved escutando em 127.0.0.53:53, getent hosts google.com traduz o domínio e curl -I https://example.com retorna HTTP/2 200, validando DNS, TLS e HTTP.
