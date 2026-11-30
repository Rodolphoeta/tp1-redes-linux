# Exercício 12 — Checklist de comissionamento de conectividade

## 1. Checklist Operacional de Comissionamento (10 Itens)

### Item 1 — Endereçamento IPv4 e Estado da Interface Principal
* **Objetivo:** Validar se a interface física/virtual principal está ativa e possui endereço IPv4 válido atribuído.
* **Comando:** ip -4 -br addr show
* **Evidência esperada:** Interface principal (ex.: ens33) com estado UP e endereço IPv4/prefixo válidos.
* **Critério Passou/Falhou:** Passou se estado for UP com IPv4 válido; Falhou se estiver DOWN ou sem endereço IP.

### Item 2 — Endereçamento IPv6 (Link-Local / Global)
* **Objetivo:** Validar a ativação da pilha IPv6 e o escopo dos endereços configurados na interface.
* **Comando:** ip -6 addr show ens33
* **Evidência esperada:** Presença de endereço link-local (fe80::/64) e, se aplicável ao ambiente, endereço Global (2000::/3) ou ULA (fc00::/7).
* **Critério Passou/Falhou:** Passou se existir ao menos fe80::/64 operacional (ou GUA quando exigido); Falhou se IPv6 estiver ausente.

### Item 3 — Rota Default IPv4
* **Objetivo:** Confirmar a existência de gateway padrão para encaminhamento de tráfego externo.
* **Comando:** ip route show default
* **Evidência esperada:** Linha iniciando com default via <IP_GATEWAY> dev <INTERFACE>.
* **Critério Passou/Falhou:** Passou se houver rota default apontando para gateway alcançável; Falhou se estiver ausente ou incorreta.

### Item 4 — Tabela de Rotas IPv6
* **Objetivo:** Verificar rotas IPv6 locais e existência de rota padrão IPv6 (::/0).
* **Comando:** ip -6 route show
* **Evidência esperada:** Presença do prefixo local fe80::/64 e rota default IPv6 caso o ambiente possua saída IPv6 externa.
* **Critério Passou/Falhou:** Passou se rotas coerentes com o escopo de rede do host estiverem presentes; Falhou se houver rota conflitante.

### Item 5 — Resolução de Nomes (DNS)
* **Objetivo:** Validar o funcionamento da cadeia de resolução DNS (stub resolver + servidor upstream).
* **Comando:** getent hosts example.com
* **Evidência esperada:** Retorno de um ou mais endereços IPv4/IPv6 válidos associados ao domínio consultado.
* **Critério Passou/Falhou:** Passou se resolver o domínio sem atraso; Falhou se retornar vazio ou erro de resolução.

### Item 6 — Integridade do Arquivo /etc/hosts
* **Objetivo:** Garantir que o loopback e o hostname local estejam mapeados e sem overrides indevidos de produção.
* **Comando:** grep -v '^#' /etc/hosts | grep -v '^$'
* **Evidência esperada:** Entradas padrão 127.0.0.1 localhost e 127.0.1.1 <hostname>, sem apontamentos manuais obsoletos.
* **Critério Passou/Falhou:** Passou se contiver apenas mapeamentos locais íntegros; Falhou se houver redirecionamentos suspeitos.

### Item 7 — Identidade Operacional (Hostname)
* **Objetivo:** Confirmar se o hostname configurado segue o padrão do ambiente para logs e monitoramento.
* **Comando:** hostname
* **Evidência esperada:** Nome do host conforme convenção definida (ex.: rfr-VM-Linux).
* **Critério Passou/Falhou:** Passou se corresponder ao inventário esperado; Falhou se estiver genérico ou inconsistente.

### Item 8 — Portas TCP em Escuta e Exposição
* **Objetivo:** Auditar serviços em escuta para evitar conflitos de porta e exposição indevida em 0.0.0.0.
* **Comando:** ss -tlpn
* **Evidência esperada:** Apenas serviços autorizados em estado LISTEN, preferencialmente vinculados a 127.0.0.1 quando locais.
* **Critério Passou/Falhou:** Passou se não houver portas não autorizadas expostas externamente; Falhou se houver serviço indevido em 0.0.0.0.

### Item 9 — Parâmetros e Validade da Concessão DHCP
* **Objetivo:** Verificar se a interface dinâmica possui lease ativo e parâmetros (gateway/DNS) válidos.
* **Comando:** nmcli -f GENERAL.DEVICE,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,DHCP4 device show ens33
* **Evidência esperada:** Campos IP4.ADDRESS, IP4.GATEWAY, IP4.DNS preenchidos e dhcp_lease_time ativo.
* **Critério Passou/Falhou:** Passou se todos os parâmetros essenciais estiverem concedidos; Falhou se faltar gateway/DNS ou lease expirado.

### Item 10 — Estado de Encaminhamento IPv4 (Forwarding)
* **Objetivo:** Validar se o roteamento entre interfaces (ip_forward) está conforme o papel do host.
* **Comando:** sysctl net.ipv4.ip_forward
* **Evidência esperada:** net.ipv4.ip_forward = 0 para hosts finais/clientes (ou = 1 apenas quando atuar como roteador/gateway).
* **Critério Passou/Falhou:** Passou se o valor corresponder à política de segurança do nó; Falhou se estiver habilitado sem necessidade.

---

## 2. Evidências Reais Executadas no Sistema (6 Itens)

### Evidência 1 — Item 1 (Endereçamento IPv4)
* **Comando:** ip -4 -br addr show
* **Saída obtida:**

    lo               UNKNOWN        127.0.0.1/8
    ens33            UP             192.168.244.129/24
    docker0          DOWN           172.17.0.1/16

* **Resultado:** **PASSOU** — Interface ens33 ativa (UP) com IPv4 192.168.244.129/24.

### Evidência 2 — Item 2 (Endereçamento IPv6)
* **Comando:** ip -6 addr show ens33
* **Saída obtida:**

    2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        inet6 fe80::20c:29ff:fe4d:3e6d/64 scope link noprefixroute
           valid_lft forever preferred_lft forever

* **Resultado:** **PASSOU** — Pilha IPv6 ativa na interface ens33 com endereço link-local fe80::20c:29ff:fe4d:3e6d/64 operacional (sem endereço global configurado na rede local).

### Evidência 3 — Item 3 (Rota Default IPv4)
* **Comando:** ip route show default
* **Saída obtida:**

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100

* **Resultado:** **PASSOU** — Rota padrão instalada via DHCP apontando para o gateway 192.168.244.2.

### Evidência 4 — Item 5 (Resolução DNS)
* **Comando:** getent hosts example.com
* **Saída obtida:**

    2606:4700:10::6814:179a example.com
    2606:4700:10::ac42:93f3 example.com

* **Resultado:** **PASSOU** — Resolução externa de nomes concluída com sucesso.

### Evidência 5 — Item 7 (Hostname)
* **Comando:** hostname
* **Saída obtida:**

    rfr-VM-Linux

* **Resultado:** **PASSOU** — Identidade do host confirmada e consistente com /etc/hosts.

### Evidência 6 — Item 10 (Forwarding IPv4)
* **Comando:** sysctl net.ipv4.ip_forward
* **Saída obtida:**

    net.ipv4.ip_forward = 0

* **Resultado:** **PASSOU** — Encaminhamento entre interfaces desabilitado (= 0), adequado para um host final sem função de roteamento.

---

## 3. Decisões Técnicas

### a. Justificativa sobre Rotas (Por que e como alterar uma rota em caso de falha)
Em cenários de indisponibilidade do gateway principal, assimetria de tráfego ou queda de um enlace primário, alterar a tabela de roteamento permite redirecionar pacotes críticos para um caminho alternativo sem reiniciar serviços. Operacionalmente, a mudança deve ser feita de forma cirúrgica: utiliza-se um prefixo específico (/32 para um único destino ou sub-rede restrita) em vez de substituir toda a rota default de imediato, ou ajusta-se a métrica (metric) da rota de contingência via comando ip route replace/add. Isso preserva conexões administrativas ativas (como SSH) e permite rollback instantâneo com ip route del caso o novo caminho não responda.

### b. Justificativa sobre Resolução de Nomes (Quando usar /etc/hosts e quando não usar)
O arquivo /etc/hosts deve ser usado apenas para mapeamentos estáticos essenciais ao próprio sistema operacional (como localhost e o hostname local), durante testes isolados de desenvolvimento ou como mitigação emergencial temporária e documentada enquanto um servidor DNS está indisponível. Não se deve usar /etc/hosts como solução permanente em ambientes de produção com múltiplos servidores ou serviços dinâmicos, pois não escala, exige manutenção manual sujeita a erro humano (configuration drift), ignora TTL/balanceamento de carga e mascara falhas reais da infraestrutura de DNS durante incidentes.
