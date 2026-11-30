# Exercício 8 — Hostnames

## 1. Evidências do Estado Inicial

* **Comando:** `hostname`
  * **Saída:** `rfr-VM-Linux`
* **Comando:** `hostnamectl`
  * **Saída:**

    Static hostname: rfr-VM-Linux
    Icon name: computer-vm
    Chassis: vm
    Virtualization: vmware
    Operating System: Ubuntu 26.04 LTS
    Kernel: Linux 7.0.0-34-generic
    Architecture: x86-64

## 2. Convenção de Hostname e Justificativa

* **Convenção adotada:** `dr4-<usuario>-<papel>` -> `dr4-rodolpho-vm`
* **Justificativa técnica:** A padronização no formato `dr4-rodolpho-vm` identifica imediatamente a disciplina/bloco (`dr4`), o responsável pelo recurso (`rodolpho`) e a função ou natureza do nó (`vm`). Em ambientes distribuídos e sistemas de monitoramento, uma nomenclatura previsível evita colisões entre instâncias, facilita a filtragem e correlação de logs centralizados, simplifica inventários automatizados e garante rastreabilidade operacional durante auditorias ou incidentes.

## 3. Aplicação Persistente e Comprovação

* **Comando executado:** `sudo hostnamectl set-hostname dr4-rodolpho-vm`
* **Evidência registrada (`hostnamectl`):**

    Static hostname: dr4-rodolpho-vm
    Icon name: computer-vm
    Chassis: vm
    Virtualization: vmware
    Operating System: Ubuntu 26.04 LTS

## 4. Verificação do /etc/hosts

* **Comando executado:** `grep -E '127\.0\.' /etc/hosts`
* **Evidência registrada:**

    127.0.0.1 localhost
    127.0.1.1 rfr-VM-Linux

* **Registro da ação:** O arquivo `/etc/hosts` mantém a entrada `127.0.1.1 rfr-VM-Linux` mapeando o hostname original ao loopback. Em uma mudança definitiva, essa linha deveria ser atualizada para `127.0.1.1 dr4-rodolpho-vm` para evitar atrasos de resolução local e alertas do comando `sudo`. Como a alteração foi apenas temporária para teste e revertida na etapa seguinte, a entrada original foi preservada.

## 5. Reversão ao Hostname Original e Comprovação

* **Comando executado:** `sudo hostnamectl set-hostname rfr-VM-Linux`
* **Evidências registradas (`hostname` e `hostnamectl`):**

    rfr-VM-Linux

    Static hostname: rfr-VM-Linux
    Icon name: computer-vm
    Chassis: vm
    Virtualization: vmware
    Operating System: Ubuntu 26.04 LTS
