# Exercício 7 — Rotas manuais

## 1. Estado Inicial da Tabela de Rotas (ip route)

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100

## 2. Adição da Rota Manual (/32) e Evidência

* **Comando executado:** `sudo ip route add 198.51.100.10/32 via 192.168.244.2 dev ens33`
* **Evidência registrada (ip route):**

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100
    198.51.100.10 via 192.168.244.2 dev ens33

* **O que mudou:** Foi adicionada uma rota estática de host (/32) no final da tabela principal do kernel, instruindo que qualquer pacote destinado exclusivamente ao IP 198.51.100.10 seja encaminhado ao gateway 192.168.244.2 pela interface ens33, sem alterar a rota default nem as rotas conectadas existentes.

## 3. Justificativa Técnica: Prefixo /32 vs. Prefixos Maiores

Utilizar o prefixo **/32** (rota de host único) é a prática mais segura em diagnósticos, migrações e contingências porque restringe o impacto da alteração a um único endereço IP de destino. Pelo princípio de Longest Prefix Match, essa entrada tem precedência máxima apenas para aquele alvo específico, preservando o restante do tráfego do servidor. Em contrapartida, adicionar um prefixo maior (como /24, /16 ou /8) captura milhares ou milhões de endereços simultaneamente, podendo sequestrar tráfego de redes produtivas, gerar roteamento assimétrico, causar loops de encaminhamento ou derrubar conexões de gerenciamento (SSH) caso o bloco inclua o IP do administrador.

## 4. Remoção da Rota e Comprovação

* **Comando executado:** `sudo ip route del 198.51.100.10/32 via 192.168.244.2 dev ens33`
* **Evidência registrada (ip route):**

    default via 192.168.244.2 dev ens33 proto dhcp src 192.168.244.129 metric 100
    172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
    192.168.244.0/24 dev ens33 proto kernel scope link src 192.168.244.129 metric 100

## 5. Plano de Rollback (3 Passos em Caso de Perda de Conectividade)

1. **Acesso fora de banda (Out-of-Band):** Caso o acesso SSH remoto seja perdido após a alteração, acessar o console local da máquina virtual diretamente pelo hipervisor (console gráfico do VMware Workstation/Player) ou via IPMI/iLO em servidores físicos.
2. **Remoção da rota problemática ou restauração da tabela:** No console local, remover a entrada recém-adicionada com `sudo ip route del <prefixo>` (ou, se a rota default foi apagada, restaurá-la imediatamente com `sudo ip route add default via 192.168.244.2 dev ens33`).
3. **Reinicialização controlada da pilha de rede e validação:** Caso múltiplas rotas tenham sido alteradas e o estado esteja inconsistente, reiniciar o gerenciador de rede (`sudo systemctl restart NetworkManager` ou `sudo netplan apply`) para recarregar as configurações persistentes originais e validar a conectividade com `ip route` e `ping -c 2 192.168.244.2`.
