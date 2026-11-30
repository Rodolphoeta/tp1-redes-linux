# Exercício 5 — Configuração IPv6

## 1. Evidências Coletadas

### Endereçamento IPv6 (ip -6 addr show)
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 state UNKNOWN qlen 1000
        inet6 ::1/128 scope host noprefixroute
           valid_lft forever preferred_lft forever
    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP qlen 1000
        inet6 fe80::20c:29ff:fe4d:3e6d/64 scope link noprefixroute
           valid_lft forever preferred_lft forever

### Tabela de Rotas IPv6 (ip -6 route show)
    fe80::/64 dev ens33 proto kernel metric 1024 pref medium

## 2. Classificação dos Endereços IPv6 por Interface

* **Interface lo (Loopback):** Possui apenas o endereço ::1/128 com escopo de host (scope host), utilizado exclusivamente para comunicação interna da própria máquina. Não possui endereço link-local nem global/ULA.
* **Interface ens33 (Principal):** Possui apenas o endereço link-local fe80::20c:29ff:fe4d:3e6d/64 (scope link), gerado automaticamente via EUI-64 a partir do endereço MAC da placa. Não há endereços IPv6 Globais (2000::/3) ou ULA (fc00::/7) configurados.

## 3. Verificação da Rota Default IPv6 e Impacto

* **Status:** Não existe rota default IPv6 (::/0) na tabela de rotas; consta apenas a rota de enlace local fe80::/64 dev ens33.
* **Impacto operacional:** Sem rota default IPv6, o kernel não sabe para qual roteador (gateway) encaminhar pacotes destinados a redes IPv6 externas. Como resultado, qualquer tentativa de conexão IPv6 fora da sub-rede local falha imediatamente, obrigando o sistema operacional e as aplicações a utilizarem IPv4 (via mecanismo Happy Eyeballs ou fallback). Caso a rota default existisse acompanhada de um endereço global, o host teria conectividade IPv6 ponta a ponta na Internet.

## 4. Comparação entre Interfaces (ens33 vs. docker0)

* **Endereços IPv6 listados:**
  * **ens33:** fe80::20c:29ff:fe4d:3e6d/64 (link-local ativo).
  * **docker0:** Nenhum endereço IPv6 exibido na saída de ip -6 addr show.
* **Por que diferem:** A interface ens33 está com o estado físico UP e LOWER_UP, o que faz o kernel Linux ativar automaticamente o protocolo IPv6 e atribuir um endereço link-local (fe80::/64). Já a interface virtual bridge docker0 encontra-se sem contêineres ativos e com portadora desligada (DOWN / NO-CARRIER), além de o daemon do Docker operar por padrão apenas com pilha IPv4 (172.17.0.1/16) até que o suporte IPv6 seja explicitamente habilitado.

## 5. Três Causas Prováveis para Ter Link-Local sem Conectividade IPv6 Global

1. **Roteador da rede local não envia Router Advertisements (RA) com prefixo global:** O gateway ou hipervisor (VMware NAT/Host-Only) está configurado apenas com IPv4 e não anuncia prefixos IPv6 (SLAAC) nem disponibiliza servidor DHCPv6 na sub-rede.
2. **Provedor de Internet (ISP) ou rede corporativa sem entrega de IPv6:** A infraestrutura upstream fornece apenas conectividade IPv4 nativa, fazendo com que o host mantenha apenas o endereço link-local gerado automaticamente pelo próprio kernel Linux.
3. **Bloqueio de mensagens ICMPv6 (Neighbor Discovery / RA) por firewall:** Regras restritivas de firewall no host ou na rede bloqueiam pacotes ICMPv6 essenciais (tipos 133 e 134), impedindo a descoberta automática de roteadores e a configuração de endereço global e rota padrão.
