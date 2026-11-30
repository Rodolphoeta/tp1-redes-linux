# Exercício 10 — DHCP

## 1. Identificação do Uso de DHCP na Interface Ativa

* **Comando executado:** ip -4 addr show ens33
* **Evidência registrada:**

    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        inet 192.168.244.129/24 brd 192.168.244.255 scope global dynamic noprefixroute ens33
           valid_lft 1626sec preferred_lft 1626sec

* **Conclusão:** A flag dynamic e os temporizadores finitos de validade (valid_lft 1626sec) confirmam que o endereço IPv4 da interface ens33 foi obtido dinamicamente via DHCP.

## 2. Evidências do Lease DHCP nos Logs do Gerenciador de Rede

* **Comando executado:** journalctl -u NetworkManager --no-pager | grep -iE "dhcp|lease" | tail -n 10
* **Evidência registrada:**

    nov 29 23:25:35 rfr-VM-Linux NetworkManager[1564]: <info>  [1796005535.0976] dhcp4 (ens33): state changed new lease, address=192.168.244.129
    nov 29 23:40:35 rfr-VM-Linux NetworkManager[1564]: <info>  [1796006435.0974] dhcp4 (ens33): state changed new lease, address=192.168.244.129
    nov 29 23:55:35 rfr-VM-Linux NetworkManager[1564]: <info>  [1796007335.0975] dhcp4 (ens33): state changed new lease, address=192.168.244.129
    nov 30 00:10:35 rfr-VM-Linux NetworkManager[1564]: <info>  [1796008235.0987] dhcp4 (ens33): state changed new lease, address=192.168.244.129

## 3. Parâmetros Extraídos da Concessão (nmcli device show ens33)

* **IP concedido:** 192.168.244.129/24 (máscara 255.255.255.0)
* **Gateway padrão (routers):** 192.168.244.2
* **Servidor DNS (domain_name_servers):** 192.168.244.2 (com domínio de busca localdomain)
* **Servidor DHCP (dhcp_server_identifier):** 192.168.244.254
* **Tempo de lease e renovação:** Lease total de 1800 segundos (30 minutos), com renovação automática (T1) ocorrendo a cada 900 segundos (15 minutos), conforme comprovado pelos timestamps do journalctl.

## 4. Análise Técnica de Cenários de Falha DHCP

* **a. DHCP entrega DNS vazio ou incorreto:** O host recebe endereço IP e rota default normalmente, mantendo conectividade IP pura (por exemplo, ping 8.8.8.8 funciona). Porém, qualquer acesso por nome de domínio falha com erro de resolução (Temporary failure in name resolution), impedindo navegação web, chamadas a APIs por URL e instalação de pacotes.
* **b. DHCP não entrega gateway:** O host consegue comunicar-se apenas com dispositivos da mesma sub-rede local (192.168.244.0/24) via ARP. Como não há rota default instalada na tabela de roteamento, todo tráfego destinado à Internet ou a outras sub-redes falha imediatamente com erro Network is unreachable.
* **c. Lease expira e não renova:** Ao atingir o tempo limite de validade (valid_lft = 0) sem resposta do servidor DHCP, o gerenciador de rede remove o endereço IPv4 e as rotas associadas da interface ens33. O host perde completamente a conectividade IPv4 local e externa (mantendo apenas o endereço IPv6 link-local fe80::/64).

## 5. Ações de Contingência para Operar sem DHCP

1. **Configuração estática temporária em memória via iproute2:** Atribuir manualmente o endereço IP, a máscara e a rota padrão na interface utilizando os comandos `sudo ip addr add 192.168.244.129/24 dev ens33` e `sudo ip route add default via 192.168.244.2`, complementando com um servidor DNS público (ex.: nameserver 8.8.8.8) no resolvedor.
2. **Definição de perfil estático persistente no gerenciador de rede:** Alterar o método IPv4 da conexão no NetworkManager (via nmcli ou Netplan) de auto (DHCP) para manual, fixando endereço IP fora da faixa dinâmica do pool, gateway e servidores DNS para garantir continuidade mesmo após reinicializações.
