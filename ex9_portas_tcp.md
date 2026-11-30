# Exercício 9 — Portas TCP

## 1. Portas TCP em Escuta no Sistema (ss -tlpen)

    State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
    LISTEN  0       4096        127.0.0.1:631          0.0.0.0:*    ino:62836 sk:7 cgroup:/system.slice/system-cups.slice/cups.service
    LISTEN  0       4096    127.0.0.53%lo:53           0.0.0.0:*    uid:989 ino:17758 sk:8 cgroup:/system.slice/systemd-resolved.service
    LISTEN  0       4096       127.0.0.54:53           0.0.0.0:*    uid:989 ino:17760 sk:9 cgroup:/system.slice/systemd-resolved.service
    LISTEN  0       4096        127.0.0.1:42307        0.0.0.0:*    ino:38205 sk:a cgroup:/system.slice/containerd.service
    LISTEN  0       4096            [::1]:631             [::]:*    ino:62835 sk:b cgroup:/system.slice/system-cups.slice/cups.service

## 2. Seleção e Análise de Portas

* **a. Porta comum verificada (Portas 22, 80 e 443):**
  * **Comando:** ss -tlpn | grep -E ':(22|80|443)\b'
  * **Resultado:** Nenhuma dessas portas está em uso no momento (todas livres, sem processos SSH ou servidores web HTTP/HTTPS ativos em escuta).
* **b. Porta alta escolhida para novo serviço (Porta 55000):**
  * **Justificativa:** A porta 55000 pertence à faixa de portas dinâmicas/privadas (acima de 1024 até 65535). Por não ser uma porta privilegiada (well-known ports 0–1023), permite que processos de usuários comuns realizem o bind sem necessidade de privilégios de superusuário (root), além de evitar conflitos com serviços padronizados pela IANA.

## 3. Demonstração de Ocupação e Conflito de Porta (55000)

* **a. Inicialização do processo na porta 55000:**
  * **Comando:** python3 -m http.server 55000 >/dev/null 2>&1 &
* **b. Comprovação de ocupação e identificação do PID:**
  * **Comando:** ss -tlpn | grep 55000
  * **Evidência registrada:**

    LISTEN 0      5            0.0.0.0:55000        0.0.0.0:*    users:(("python3",pid=9406,fd=3))

  * **Análise:** A porta TCP 55000 entrou em estado LISTEN vinculada ao processo python3 com PID 9406. Qualquer tentativa de iniciar outro serviço nessa mesma porta falharia com erro de endereço já em uso (Address already in use).
* **c. Encerramento do processo e comprovação de liberação:**
  * **Comandos:** kill %1 e ss -tlpn | grep 55000 || echo "Porta 55000 liberada"
  * **Evidência registrada:**

    [1]+  Terminado               python3 -m http.server 55000 > /dev/null 2>&1
    Porta 55000 liberada

## 4. Risco de Escutar em 0.0.0.0 vs. 127.0.0.1

Quando um serviço faz bind em 127.0.0.1 (interface de loopback), ele aceita conexões exclusivamente de processos locais da própria máquina, ficando isolado da rede externa. Já o bind em 0.0.0.0 instrui o kernel a aceitar conexões em todas as interfaces IPv4 ativas do host (incluindo ens33 e redes externas). Expor serviços internos, bancos de dados ou painéis administrativos em 0.0.0.0 amplia drasticamente a superfície de ataque, permitindo que qualquer dispositivo na LAN ou na Internet alcance a porta caso não exista um firewall bloqueando o acesso. Em produção, serviços locais devem sempre escutar em 127.0.0.1.
