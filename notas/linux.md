# Linux

1. [Conceitos](#conceitos)
2. [História](#história)
3. [Instalação](#instalação)
4. [Diretórios](#diretórios)

## Conceitos
- Kernel: comunicação entre o hardware e o sistema, é a espinha dorsal: gerencia memória, processos, dispositivos, arquivos e rede.
- Sistema operacional: conjunto que torna o computador utilizável: o kernel mais as ferramentas e bibliotecas essenciais, o shell e os serviços básicos. No caso do Linux, muitas dessas peças vêm do projeto GNU, por isso algumas pessoas chamam o sistema de GNU/Linux.
- Distribuição (ou "distro"): sistema operacional completo, montado e mantido por uma comunidade ou empresa a partir do kernel Linux, com escolhas próprias sobre:
    - Gerenciador de pacotes: apt no Debian e Ubuntu, dnf no Fedora, pacman no Arch
    - Interface gráfica: GNOME, KDE Plasma, XFCE ou nenhuma, como é comum em servidores
    - Programas pré-instalados e configurações padrão
    - Ciclo de atualização: versões fixas (Debian, Ubuntu) ou atualização contínua (Arch)
    - Suporte: comunitário ou comercial (como o do Red Hat Enterprise Linux)
- Unix: família de sistemas operativos multitarefa e multiutilizador desenvolvida originalmente na década de 1960/1970
- LTS: release de "long term support"
- SSH (Secure Shell): protocolo de rede criptográfico projetado para permitir acesso remoto seguro e execução de comandos em servidores através de redes não confiáveis. Criptografia de chave pública e privada.
- DNS: traduz nomes legíveis (google.com) em endereços IP.
- IP: endereço de um dispositivo em rede.
- Porta: identifica o serviço dentro de um IP (SSH usa porta 22, HTTP usa porta 80)

## História
1983 - Richard Stallman - Criação do projeto GNU (GNU's not UNIX), com objetivo de ser um SO livre. O projeto começou a desenvolver todos os componentes necessários: compilador (GCC), editor de texto (Emacs), shell (Bash) e várias bibliotecas essenciais.
Fundou também o Free Software Foundation (software livre, não referente a gratis) e a licença GPL, que define algumas liberdades:
- Executar o programa
- Estudar e modificar o código-fonte
- Redistribuir cópias
- Distribuir as versões modificadas

90's - No início dos anos 90, o Projeto GNU tinha quase todos os componentes necessários para um sistema operacional completo - exceto um kernel funcional.

1991 - Linus Torvalds - Começou a desenvolver um kernel como hobby, inspirado pelo sistema operacional educacional MINIX (que iria virar proprietário). Kernel é a espinha dorsal do sistema operacional, é o responsável pela comunicação entre o sistema e o hardware, é nele que temos os drives/módulos.

1992 - O kernel Linux foi combinado com os utilitários e programas do Projeto GNU, criando o que tecnicamente deveria ser chamado de "GNU/Linux" - um sistema operacional completo e livre.

Quando você pensa em servidores, cloud, containers, IoT, smartphones (Android) e supercomputadores, está pensando em Linux - mesmo que não saiba disso. Mais de 90% da infraestrutura da internet roda Linux. Quase 100% das empresas Fortune 500 usam Linux nos seus ambientes. E tem mais: 100% dos supercomputadores do TOP500 rodam Linux!

Linus também criou o git, para gerenciar o Kernel Linux, sendo desenvolvido por mais de 1000 pessoas no mundo todo.

Distribuições: Linux + bibliotecas + ferramentas em um instalador.
- Ubuntu Server: servidores como, VM, EC2, módulo Kubernets
- Debian: mais estáveis, com softwares mais testados (mas mais antigos)
- Alpine: para rodar containers (é mais enxuta)
- Chainguard Wolfi: undistro para rodar containers (é mais enxuta)
- RedHat: enterprise, ambiente de produção corporativo
- Amazon Linux: para AWS

## Instalação

- Ir no [ubuntu.com](https://ubuntu.com/)
- Products -> Ubuntu OS:
    - Ubuntu Desktop: com ambiente gráfico
    - Ubuntu Server: utilizado em clouds
    - Ubunu Pro: para empresas
    - Ubuntu Core: embedados

## Diretórios

**Organização por níveis**

| Exemplo | Nível |
| -- | -- |
| /	| primeiro nível |
| /var | segundo nível |
| /var/log | terceiro nível |

**Principais diretórios**

| Diretórios | Obs |
| -- | -- |
| /	| Diretório raiz |
| /bin	| Binários: executáveis (verde) e link simbolicos / atalhos (azul claro) |
| /boot	| Arquivos de inicialização do sistema |
| /dev	| Dispositivos que podem ser de caractere (transferem informações) ou de bloco (armazenam informações) e diretório |
| /etc	| "Editable text configuration": configurações do sistema |
| /home	| Diretório dos outros usuários |
| /lib	| Bibliotecas do sistema (*.so) |
| /lib/modules | Módulos do kernel |
| /media | Mídia removível, tipo USB, CD-ROM |
| /mnt | Pontos de montagem temporários |
| /opt | Instalações que não fazem parte da distribuição por default |
| /proc | Processos e infos do kernel; diretórios numéricas se referem aos PIDs |
| /root	| Diretório do usuário administrador do sistema (root) |
| /run | Informações sobre processos em execução (runtime) |
| /sbin | Binários que somente o root (s = super) pode usar |
| /srv | Dados de serviços |
| /sys | Informações dinâmicas sobre o kernel |
| /tmp | Diretório temporário (apaga no boot) |
| /usr | Diretório com diretórios similares ao do raiz, mas de uso universal (todos os usuários) |
| /var	| Dados variáveis como logs, mensagens, impressão, cache, etc. |
| /var/log | Arquivos de log do sistema |
