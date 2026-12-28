# Máquina Virtual

Quando você cria uma máquina virtual dentro do computador físico, ela tem recursos virtuais e consome recursos da sua máquina real:
- CPU/processador: executa as instruções dos programas
- memória RAM: espaço de trabalho temporário, onde ficam os programas abertos e os dados em uso
- disco: armazenamento não volátil; dados continuam lá mesmo com o computador desligado
- placa de rede: para se conectar a uma rede e trocar dados com outros dispositivos, seja a rede de casa ou a internet

O software responsável por gerenciar esse processo é o hypervisor.

## Hypervisor
O hypervisor é o software que cria e executa máquinas virtuais, repartindo entre elas os recursos físicos do computador (o host). Cada máquina virtual é um convidado (guest), com seu próprio sistema operacional.

Ele cuida principalmente de:

- CPU: cada VM recebe processadores virtuais, e o hypervisor reveza o uso dos núcleos reais entre elas.
- Memória: traduz o que a VM considera RAM física para a RAM real.
- Dispositivos: discos e placas de rede virtuais. O disco da VM costuma ser apenas um arquivo no host.
- Isolamento: uma falha numa VM, em princípio, não afeta as outras.

Tipos:
- Tipo 1: roda direto sobre o hardware. É o comum em servidores e na nuvem. O hypervisor tipo 1 faz o papel de um sistema operacional, só que um bem pequeno e especializado. Ele não precisa de outro por baixo porque sabe conversar com o hardware. Exemplos: VMware ESXi, Xen e Hyper-V; a AWS usa a KVM.
```text
 VM (Ubuntu Server)   VM (Windows Server)   VM (Debian)    ← convidados
 ───────────────────────────────────────────────────────
         Hypervisor tipo 1
         (VMware ESXi, Xen ou Microsoft Hyper-V)
 ───────────────────────────────────────────────────────
         Hardware do servidor (CPU, RAM, disco, rede)
```
- Tipo 2: roda como um programa dentro do seu sistema, em cima de um sistema operacional já instalado. É o comum em computadores pessoais. Exemplos: VirtualBox e VMware Workstation.
```text
  VM (Ubuntu)     VM (Windows)     ← sistemas convidados
  ───────────────────────────
     Hypervisor (VirtualBox)
  ───────────────────────────
  Sistema operacional (do seu PC)    ← host
  ───────────────────────────
      Hardware do seu PC
```

## Acesso via SSH