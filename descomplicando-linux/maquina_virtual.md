# Máquina Virtual

1. [Hypervisor](#hypervisor)
2. [Rede](#rede)
3. [Acesso via SSH](#acesso-via-ssh)
4. [Comandos](#comandos)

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

## Rede
Se criada como tipo Bridge, a VM pode ser um device como qualquer outro numa rede, ou seja, mais um aparelho ligado ao roteador.
Para validar se a VM está realmente com acesso à internet, basta digitar `ping 8.8.8.8`

## Acesso via SSH
O SSH serve para usar o terminal de um computador estando em outro:
- Servidores de verdade ficam longe, num datacenter ou na nuvem, sem tela nem teclado. O SSH é a forma usual de administrá-los.
- Além disso, é mais confortável: no terminal do host, dá para copiar e colar, rolar a tela e redimensionar a janela.
Para não ter que ficar digitando o ip no ssh, podemos criar apelidos para a VM:
```bash
nano .ssh/config
```
```text
Host vm
    HostName <ip>
    User <username>
    IdentityFile <path_para_chave_ssh>
```

Assim, para se conectar à VM:
```bash
ssh vm
```

Também é possível se conectar via SSH pelo VS Code também: instalar a extensão **REMOTE - SSH**, dar ctrl+shit+p, digitar 'remote - ssh', 'connect to host'.
Ele vai abrir uma nova janela do VS Code conectada à VM.


## Comandos
| Comando | Obs |
| -- | -- |
| ip a	| Mostra as interfaces de rede e seus IPs |
| ip route | Mostra as rotas; a linha *default* indica a saída para outras redes |
| ping 8.8.8.8	| Testa se a máquina alcança a internet |
| ping -c 4 google.com | Para enviar só 4 pacotes |
| ssh *usuário*@*ip* | Acessar via SSH |
| df -h | Verifica espaço usado e livre nos sistemas de arquivos montados. `df` vem de disk free, e o `-h` de human-readable |
| sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv | Aumenta a fatia (volume lógico) com todo o espaço livre do grupo |
| sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv | Faz o sistema de arquivos ocupar a fatia aumentada |
| scp *arquivo* *máquina_virtual*:*path_de_destino* | Faz uma cópia de um arquivo para a VM |
| scp *máquina_virtual*:*path_de_origem/arquivo* . | Faz uma cópia de um arquivo na VM para o diretório atual |
| scp -r *diretório* *máquina_virtual*:*path_de_destino* | Faz uma cópia de um diretório para a VM |
| rsync -avz --progress *diretório* *máquina_virtual*:*path_de_destino* | Copia apenas o que mudou, não tudo novamente. `z` compacta |
| rsync -avz --progress --delete *diretório* *máquina_virtual*:*path_de_destino* | Deleta tudo do diretório |
| ln -s *destino* *nome_do_atalho* | Cria um link simbólico |
| ln *destino* *nome_do_atalho* | Cria um hard link |
