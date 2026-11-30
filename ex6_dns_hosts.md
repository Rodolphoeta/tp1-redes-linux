# Exercício 6 — DNS e hosts

## 1. Evidências do Estado Inicial

### Entradas úteis em /etc/hosts
    127.0.0.1 localhost
    127.0.1.1 rfr-VM-Linux
    ::1     ip6-localhost ip6-loopback
    fe00::0 ip6-localnet
    ff00::0 ip6-mcastprefix
    ff02::1 ip6-allnodes
    ff02::2 ip6-allrouters

### Configuração do Resolvedor (/etc/resolv.conf)
    nameserver 127.0.0.53
    options edns0 trust-ad
    search localdomain

## 2. Teste de Override Local e Reversão

### Adição e Validação da Entrada Fictícia
* **Comandos executados:**
  * `echo "127.0.0.1 servico-interno.local" | sudo tee -a /etc/hosts`
  * `getent hosts servico-interno.local`
* **Evidência registrada:**

    127.0.0.1 servico-interno.local
    127.0.0.1       servico-interno.local

### Remoção e Comprovação da Reversão
* **Comandos executados:**
  * `sudo sed -i '/servico-interno.local/d' /etc/hosts`
  * `getent hosts servico-interno.local || echo "Entrada removida com sucesso"`
* **Evidência registrada:**

    Entrada removida com sucesso

## 3. Diferença Prática entre /etc/hosts e DNS

O arquivo `/etc/hosts` é um mapeamento estático e local armazenado no próprio sistema de arquivos do host, consultado antes de qualquer requisição de rede (conforme definido na ordem `files dns` do `/etc/nsswitch.conf`). Ele funciona sem depender de conectividade externa ou serviços de rede, mas aplica-se exclusivamente àquela máquina e exige edição manual. Já o DNS (Domain Name System) é um serviço distribuído, hierárquico e dinâmico consultado via rede (no caso, encaminhado pelo stub resolver local `127.0.0.53`). O DNS permite centralizar alterações, aplicar balanceamento de carga, usar registros variados (A, AAAA, CNAME, SRV) e propagar atualizações automaticamente para milhares de clientes usando controle de cache (TTL).

## 4. Riscos de Usar /etc/hosts como Solução Permanente em Produção

1. **Inconsistência e falha de escala entre servidores (Configuration Drift):** Em ambientes com múltiplos nós ou contêineres, manter arquivos `/etc/hosts` atualizados manualmente gera divergências entre máquinas; quando o IP de um serviço muda, os hosts desatualizados passam a apontar para destinos inválidos ou inativos.
2. **Dificuldade de diagnóstico e mascaramento de falhas de infraestrutura:** Como o `/etc/hosts` tem precedência sobre o DNS, entradas esquecidas mascaram problemas reais de resolução ou redirecionam tráfego silenciosamente para ambientes errados (como homologação ou loopback), dificultando a auditoria e o troubleshooting em incidentes.
