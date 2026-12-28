# Linux

1. [História](#história)
2. [Instalação](#instalação)
3. [Diretórios](#diretórios)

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

Interface gráfica:
- GNOME
- KDE

## Instalação

- Ir no [ubuntu.com](https://ubuntu.com/)
- Products -> Ubuntu OS:
    - Ubuntu Desktop: com ambiente gráfico
    - Ubuntu Server: utilizado em clouds
    - Ubunu Pro: para empresas
    - Ubuntu Core: embedados

## Diretórios

No Linux, tudo é arquivo. O disco rígido vai ser apresentado por um arquivo em /dev; a placa de rede também aparece como um arquivo; configurações do sistema são arquivos de texto.

**Organização por níveis**

No Linux, existe apenas uma raiz ("/"). Todos os discos, partições ou dispositivos são montados em algum ponto dentro dessa árvore. Essa estrutura segue o FHS.

| Exemplo | Nível |
| -- | -- |
| /	| primeiro nível |
| /var | segundo nível |
| /var/log | terceiro nível |

**Principais diretórios**

| Diretórios | Obs |
| -- | -- |
| /	| Diretório raiz |
| /root	| Diretório do usuário administrador do sistema (root) |
| /home	| Diretório dos outros usuários |
| /bin	| Binários: executáveis (verde) e link simbolicos / atalhos (azul claro) |
| /boot	| Arquivos de inicialização do sistema |
| /dev	| Dispositivos que podem ser de caractere (transferem informações) ou de bloco (armazenam informações) e diretório |
| /etc	| "Editable text configuration": configurações do sistema |
| /lib	| Bibliotecas do sistema (*.so) |
| /lib/modules | Módulos do kernel |
| /media | Mídia removível, tipo USB, CD-ROM |
| /mnt | Pontos de montagem temporários |
| /opt | Instalações que não fazem parte da distribuição por default |
| /proc | Processos e infos do kernel; diretórios numéricas se referem aos PIDs |
| /run | Informações sobre processos em execução (runtime) |
| /sbin | Binários que somente o root (s = super) pode usar |
| /srv | Dados de serviços |
| /sys | Informações dinâmicas sobre o kernel |
| /tmp | Diretório temporário (apaga no boot) |
| /usr | Diretório com diretórios similares ao do raiz, mas de uso universal (todos os usuários) |
| /var	| Dados variáveis como logs, mensagens, impressão, cache, etc. |
| /var/log | Arquivos de log do sistema |
