# Administração de usuários

1. [Usuários](#usuarios)
2. [Grupos](#grupos)
3. [Gerenciar contas](#gerenciar-contas)
4. [Sudo](#sudo)
5. [Permissões](#permissões)
6. [Permissões especiais](#permissões-especiais)

No Linux, as permissões são atreladas ao usuário. São três tipos de usuário:
- root
- usuários de sistema, que é responsável pela execução de algum serviço; todo serviço tem seu usuário
- usuário normal, que opera um sistema

## Usuários
Um usuário no Linux é, na essência, três coisas: uma entrada no arquivo /etc/passwd, uma senha criptografada no /etc/shadow e um diretório em /home. Quando um processo roda, ele roda em nome de um usuário. É esse usuário que determina o que o processo pode ou não pode acessar.

O usuários tem identificações: uid (*user identification*).
- Para o root, o uid = 0
- Usuário normal = 1000, 1001, 1002...
- Usuários do sistema = de 1 a 999

Para ver os usuários: `cat /etc/passwd`

| Comando | Obs |
| -- | -- |
| sudo useradd estudante | Cria o usuário 'estudante' com o básico (no Ubuntu, por padrão, sem diretório home) |
| sudo useradd -m -u 1234 -g 0 -d /tmp/girus -s /bin/sh estudante | Cria o usuário com UID, grupo primário, diretório home e shell definidos |
| sudo passwd estudante | Define ou altera a senha do usuário |
| sudo adduser estudante | Cria o usuário de forma interativa, com home, senha e dados |
| sudo userdel estudante | Deleta o usuário |
| id estudante | Mostra UID, GID e grupos do usuário |
| su - estudante | Muda para o usuário 'estudante', carregando o ambiente dele |
| sudo cat /etc/passwd | Mostra todos os usuários |
| sudo cat /etc/shadow | Mostra os hashes das senhas e as regras de expiração |

O comando `tail -1 /etc/passwd`, para validar a criação do usuário, retorna: `estudante:x:1001:1001:,,,:/home/estudante:/bin/bash`
- estudante: nome do usuário
- x: indica que a senha está armazenada no /etc/shadow
- 1001: UID (id do usuário)
- 1001: GID (id do grupo)
- ,,,: informações pessoais como nome, telefone e email
- /home/estudante: diretório home do usuário
- /bin/bash: shell que o usuário recebe ao logar

Para ver a identidade completa do usuário, o comando `id estudante` retorna algo como: `uid=1001(estudante) gid=1001(estudante) groups=1001(estudante)`. Groups representa todos os grupos secundários aos quais o usuário pertence.

## Grupos
Grupos servem para organizar permissões em escala.

| Comando | Obs |
| -- | -- |
| sudo addgroup devops | Cria o grupo 'devops' |
| sudo cat /etc/group | Vê os grupos e seus usuários |
| sudo usermod -aG devops estudante | Adiciona o usuário ao grupo 'devops', mantendo os outros grupos. `a` significa append e `G` grupo; ou seja, adicionar uma pessoa ao grupo sem removê-la dos grupos atuais |
| id estudante | Validar se funcionou |
| getent group devops | Ver quais usuários fazem parte do grupo 'devops' |
| sudo deluser estudante devops | Remove 'estudante' do grupo 'devops' |
| sudo gpasswd -d estudante devops | Remove 'estudante' do grupo 'devops' |

## Gerenciar contas
| Comando | Obs |
| -- | -- |
| sudo passwd -l estudante | Bloqueia uma conta, sem deletá-la. Coloca um '!' na frente do hash da senha |
| sudo passwd -u estudante | Desbloqueia |
| sudo userdel -r deployer | Deleta o usuário e tudo que é dele (inclusive o home, sem o -r o home se mantém) |
| sudo chage -l deployer | Verifica última alteração da senha, quando expira e quando a conta expira |

## Sudo
No Windows, você tem o Administrador. No Linux, você tem o Root. O Root (UID 0) é deus. Ele pode ler qualquer arquivo, parar qualquer processo, formatar qualquer disco, mudar qualquer configuração. O Root pode deletar o próprio kernel enquanto o sistema roda (não tente isso). O Linux não pergunta "tem certeza?" para o Root. Ele assume que o Root sabe o que está fazendo. Por causa desse poder absoluto, a regra de ouro número um é: **você nunca loga como root**. Se você loga como root, qualquer comando errado tem potencial catastrófico. Lembra do rm -rf / que discutimos no Capítulo 2? Como usuário comum, ele falha com "Permission denied". Como root, o servidor desaparece. Além disso, se você usa root para tudo, você perde a rastreabilidade. Quem deletou o banco de dados? "Foi o root". Sim, mas qual pessoa física logada como root? Impossível saber. Os logs mostram apenas root, não quem estava por trás.

O modelo correto, usado em toda empresa séria, é criar usuários comuns para as tarefas do dia a dia e elevar privilégios apenas quando estritamente necessário. É o **Princípio do Menor Privilégio**: cada pessoa e cada processo devem ter apenas as permissões necessárias para fazer seu trabalho, nada mais.

O root é um usuário: a conta com UID 0, que pode fazer praticamente tudo no sistema. O sudo é um comando que permite que um usuário comum execute algo como root (ou como outro usuário), se as regras do /etc/sudoers permitirem. O usuário da instalação já vem com permissão de executar comandos sudo (validar com 'id' que o usuário está no grupo 27(sudo)). Os outros não.

`sudo vim /etc/sudoers` é o arquivo de configuração do sudo. Dá pra editar ele com `sudo visudo` de forma mais segura, já que ele valida sintaxe. Nesse arquivo tem:
```text
# User privilege specification
root    ALL=(ALL:ALL) ALL
strigus ALL=(ALL:ALL) /usr/bin/apt

# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL
```
Explicação:
| Campo | Exemplo | Significado |
|---|---|---|
| Usuário ou grupo (%) | `root` ou `%sudo` | Quem essa regra se aplica |
| Host | `ALL` | Em quais máquinas a regra é válida |
| Usuário de execução | `(ALL` | Com qual usuário o comando será executado |
| Grupo de execução | `:ALL)` | Com qual grupo o comando será executado |
| Comando | `ALL` | Quais comandos podem ser executados |

Isso significa que o usuário root pode executar todos os comandos. Mas o usuário strigus vai poder executar apenas apt (/usr/bin/apt, mas não suas dependências) como sudo, que normalmente não é permitido a usuários comuns.

O % indica que é um grupo. Ou seja: quem é membro do grupo sudo pode usar o comando sudo para executar qualquer coisa.

```bash
sudo usermod -aG sudo estudante    # dá acesso
sudo gpasswd -d estudante sudo     # remove o acesso
sudo cat /etc/group | grep sudo    # valida alteração
```

## Permissões
O comando `umask` mostra a máscara que define quais permissões são **retiradas** dos arquivos e diretórios novos. Podemos alterá-la, por exemplo, com `umask 0022`.

Como funciona?

Permissão base:
- arquivo comum: 0666
- diretório: 0777

Com umask 0002:
- arquivo: 0666 - 0002 = 0664 (rw-rw-r--)
- diretório: 0777 - 0002 = 0775 (rwxrwxr-x)

Com umask 0022:
- arquivo: 0666 - 0022 = 0644 (rw-r--r--)
- diretório: 0777 - 0022 = 0755 (rwxr-xr-x)

A mudança feita com umask 0022 vale só para aquele shell e para o que for criado a partir dali. Arquivos já existentes não mudam. Para definir permanentemente um novo valor de máscara `sudo vim /etc/login.defs` ou no `sudo vim ~/.bashrc`.


O comando `ls -lha` retorna as permissões em modo simbólico (r, w ou x)
```bash
-rw-r--r--
```
- primeiro caractere → qual o tipo do arquivo
    - \- → arquivos de texto
    - l → link simbólico
    - d → diretório
    - b → dispositivo de bloco
    - c → dispositivo de caractere
    - s → socket
- primeiro bloco: permissões do dono do arquivo
    - r → permissão de leitura
    - w → permissão de escrita
    - x → permissão de execução
    - \- → sem permissão na posição (r, w ou x)
- segundo bloco: permissões do grupo dono do arquivo
    - rw- → apenas ler e escrever, não executar
    - rwx → read, write, execute
- terceiro bloco: permissões dos outros

Cada letra possui um valor:
- r → 4
- w → 2
- x → 1
- \- → 0

Ex: uma permissão 777 (modo octal)
    - primeiro 7 = permissões do dono do arquivo = 4+2+1 = rwx
    - primeiro 7 = permissões do grupo dono = 4+2+1 = rwx
    - primeiro 7 = permissões dos outros = 4+2+1 = rwx

```text
modo simbolico: - rw- r-- r--
modo octal:       420 400 400
                   6   4   4
```

Em detalhes:
```bash
lrwxrwxrwx  1 root root       22 Oct 24 03:46  zoom -> /opt/zoom/ZoomLauncher
```
- l → significa que é um link simbólico
- rwx → permissões do dono do arquivo: read, write, execute
- rwx → permissões do grupo do dono do arquivo: read, write, execute
- rwx → permissões dos outros: read, write, execute
- zoom -> /opt/zoom/ZoomLauncher → é o link simbólico que aponta para o opt/zoom/

Para alterar as permissões, usar o comando `chmod`
    - u: dono do arquivo
    - g: grupo dono do arquivo
    - o: outros
    - a: all
    operações:
    - \+ adiciona permissão
    - \- remove permissão
    - = deixa igual ao pedido

| Comando | Obs |
| -- | -- |
| chmod o+w <arquivo> | Adiciona escrita aos 'outros' |
| chmod a=rwx <arquivo> | Adiciona todas as permissões (rwx) a todos |
| chmod a-x <arquivo> | Remove execução para todos |
| chmod ug=rw <arquivo> | Adiciona leitura e escrita ao usuário e grupo |
| chmod 750 <diretorio> | Adiciona as permissões: rwx, r-x, --- ao diretório |
| chmod -R 750 <diretorio> | Adiciona as permissões: rwx, r-x, --- ao diretório e tudo dentro dele |

Para mudar o dono do arquivo/diretório: `chwon`
| Comando | Obs |
| -- | -- |
| sudo chown estudante <diretorio> | Altera o dono para estudante |
| sudo chown -R estudante:devops <diretorio> | Altera os donos para estudante e grupo devops de forma recursiva |
| sudo chown -R :devops <diretorio> | Altera o grupo para devops de forma recursiva |

Para mudar apenas o grupo dono do arquivo/diretório: `chgrp`
| Comando | Obs |
| -- | -- |
| chgrp devops <diretorio> | Altera o dono para devops |


Cria diretório de projeto, arquivo de configuração e altera proprietário.
```bash
mkdir /opt/projeto
touch /opt/projeto/config.yml
chmod 750 /opt/projeto
chown -R estudante:devops /opt/projeto
```

## Permissões especiais
- SUID: Set User ID, só funciona para executáveis. Com o SUID, o programa roda com os privilégios do usuário dono do arquivo, e não de quem o executou. O valor dele no octal é 4 e a letra é 's'.
Exemplo:
```bash
ls -lha /etc/passwd
-rw-r--r-- 1 root root 1.9K May 14 08:13 /etc/passwd

whereis passwd
passwd: /usr/bin/passwd /etc/passwd /usr/share/man/man5/passwd.5.gz[...]usr/share/man/man1/passwd.1ssl.gz

ls -lha /usr/bin/passwd
-rwsr-xr-x 1 root root 140K Sep  6  2025 /usr/bin/passwd
```

- SGID: Set Group ID. O valor dele no octal é 2 e a letra é 's'.
  - Em arquivos executáveis: o programa roda com os privilégios do grupo dono do arquivo.
  - Em diretórios: arquivos e pastas criados dentro dele herdam o grupo do diretório.

Exemplo:
```bash
mkdir projeto
chmod 2775 projeto

ls -ld projeto
drwxrwsr-x 2 naiara naiara 4096 Dec 31 13:51 projeto
```

- Sticky bit: usado em diretórios. O valor dele no octal é 1 e a letra é 't'. Um arquivo dentro do diretório só pode ser deletado ou renomeado pelo dono do arquivo, pelo dono do diretório ou pelo root, mesmo com permissão 777.

Exemplo:
```bash
ls -ld /tmp
drwxrwxrwt 16 root root 340 Dec 30 09:11 /tmp

mkdir teste
chmod 1777 teste

ls -ld teste
drwxrwxrwt 2 naiara naiara 4096 Dec 30 09:59 teste
```

Em resumo (diretórios):
| Comando | Resultado |
| -- | -- |
| chmod 4775 | d rws rwx r-x (SUID) |
| chmod 2775 | d rwx rws r-x (SGID) |
| chmod 1775 | d rwx rwx r-t (sticky) |
| chmod 3775 | d rwx rws r-t (SGID e sticky) |
| chmod 7775 | d rws rws r-t (SUID, SGID e sticky) |

## Permissões com ACL
Uma ACL (Access Control List, lista de controle de acesso) permite dar permissões a usuários e grupos específicos, além do trio dono, grupo e outros.

Para visualizar as informações:
```bash
getfacl strigus
# file: strigus
# owner: naiara
# group: naiara
user::rw-
group::rw-
other::rw-
```

| Comando | O que faz |
|---|---|
| setfacl -m u:estudante:rw arquivo | Dá rw ao usuário estudante |
| setfacl -m g:devops:r arquivo | Dá leitura ao grupo devops |
| setfacl -x u:estudante arquivo | Remove a regra do estudante |
| setfacl -b arquivo | Remove todas as ACLs extras |
| getfacl arquivo | Mostra as permissões |
