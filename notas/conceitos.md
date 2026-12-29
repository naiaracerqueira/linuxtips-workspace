# Conceitos

- Kernel: comunicação entre o hardware e o software/sistema/programas, é a espinha dorsal: gerencia memória, processos, dispositivos, arquivos e rede.
- Sistema operacional: conjunto que torna o computador utilizável. Kernel + ferramentas + bibliotecas essenciais + shell para interação. No caso do Linux, muitas dessas peças vêm do projeto GNU, por isso algumas pessoas chamam o sistema de GNU/Linux.
- Distribuição (ou "distro"): sistema operacional completo, montado e mantido por uma comunidade ou empresa a partir do kernel Linux, com escolhas próprias sobre:
    - Gerenciador de pacotes: apt no Debian e Ubuntu, dnf no Fedora, pacman no Arch.
    - Interface gráfica: GNOME, KDE Plasma, XFCE ou nenhuma, como é comum em servidores.
    - Programas pré-instalados e configurações padrão.
    - Ciclo de atualização: versões fixas (Debian, Ubuntu) ou atualização contínua (Arch).
    - Suporte: comunitário ou comercial (como o do Red Hat Enterprise Linux).
- Unix: família de sistemas operativos multitarefa e multiutilizador desenvolvida originalmente na década de 1960/1970.
- LTS: release de "long term support".
- Arquitetura do processador: é o "idioma" que o processador entende: o conjunto de instruções que ele sabe executar, como somar, copiar um dado ou pular para outra parte do programa. Quando um programa é compilado, ele é traduzido para um desses idiomas. Por isso um programa feito para x86 não roda diretamente num processador ARM, e vice-versa. A principal diferença está no estilo das instruções:
    - x86 segue a linha CISC (conjunto complexo): tem muitas instruções, de tamanhos variados, e algumas fazem várias coisas de uma vez, como buscar um número na memória e já somá-lo.
    - ARM segue a linha RISC (conjunto reduzido): as instruções são mais simples e padronizadas. Para somar um número que está na memória, primeiro se carrega o valor e depois se soma.

| | x86-64 | ARM64 |
|---|---|---|
| Quem faz chips | Principalmente Intel e AMD | Apple, Qualcomm e muitos outros, sob licença da Arm |
| Onde domina | PCs e boa parte dos servidores | Celulares e tablets |
| Ponto forte | Compatibilidade com programas existentes | Eficiência de energia |


---
- O terminal é a janela, e o shell é o programa que roda dentro dela e interpreta seus comandos. Outros nomes para terminal: linha de comando, cmd, console, prompt. Exemplo de terminal: GNOME Terminal.
- Shell: interpretador de comandos que recebe o que você digita, conversa com o kernel e retorna o resultado. Exemplos de shell:
    - Bash
    - ZSH
    - Ohmyzsh

---
- SSH (Secure Shell): protocolo de rede criptográfico projetado para permitir acesso remoto seguro e execução de comandos em servidores através de redes não confiáveis. Criptografia de chave pública e privada.
- Redes de computadores: um ou mais dispositivos conectados, ex: internet; dispositivos em um mesmo wifi; etc.
- DNS: traduz nomes legíveis das urls (google.com) em endereços IP (endereço real do servidor que está hospedando a página).
- IP: endereço de um dispositivo em rede.
- Porta: identifica o serviço dentro de um IP; como se fosse o número do apartamento.
    - HTTP / Porta de um servidor web: 80
    - SSH: 22
- Rede NAT x Bridged: no bridged o roteador da sua rede entrega um IP para a VM como se ela fosse qualquer dispositivo (laptop, celular, servidor) da rede local.

---
- Filesystem: "software" que organiza e controla como os arquivos são guardados na partição. Ex: EXT4 (padrão linux), XFS, VFAT, NTFS (Windows).
- FHS: Filesystem Hierarchy Standard, que define a hierarquia padrão de diretórios que você encontra em praticamente todas as distribuições Linux.
- Logical volume manager (LVM): para instalar o Linux você precisa dividir o disco/HD em partições, uma delas é a / (raiz). Sem LVM, uma partição tem tamanho fixo definido na instalação. O LVM é usado em servidores onde alguns diretórios crescem sem parar (como o /var).
- Montar: disponibilizar para uso.
- PID: Process identification, id de cada processo em execução.
- Máquina virtual: consome recursos da minha máquina; sem usar interface gráfica, consome menos.

---
- Link simbólico: como se fosse um atalho. Um arquivo *b* que é uma referência, um link, para um arquivo *a*. Se apaga o link simbólico, nada acontece com o original; se apaga o original, o link para de funcionar; se modifica o atalho, altera o original.
- Hard link: é o mesmo arquivo, com outra referência. Se o arquivo *a* está ocupando o inode 200, o arquivo *b* aponta para o mesmo inode.
- Inode: divisão lógica do disco, com bloquinhos (os inodes). É possivel lotar o disco, mesmo quando ainda existe espaço livre (em gigas). `ls -lhai` o `i` mostra o inode.