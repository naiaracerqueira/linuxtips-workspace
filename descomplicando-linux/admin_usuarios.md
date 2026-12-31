# Administração de usuários

1. [Usuários](#usuarios)
2. [Grupos](#grupos)
3. [Gerenciar contas](#gerenciar-contas)
4. [Permissões](#permissões)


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
| sudo passwd estudante | Define a senha do usuário |
| sudo adduser estudante | Cria o usuário de forma interativa, com home, senha e dados |
| sudo userdel estudante | Deleta o usuário |
| id estudante | Mostra UID, GID e grupos do usuário |
| su - estudante | Muda para o usuário 'estudante', carregando o ambiente dele |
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
| sudo usermod -aG devops estudante | Adiciona o usuário ao grupo 'devops', mantendo os outros grupos. `a` significa append e `G` grupo; ou seja, adicionar uma pessoa ao grupo sem removê-la dos grupos atuais |
| id estudante | Validar se funcionou |

## Gerenciar contas
| Comando | Obs |
| -- | -- |
| sudo passwd -l estudante | Bloqueia uma conta, sem deletá-la. Coloca um '!' na frente do hash da senha |
| sudo passwd -u estudante | Desbloqueia |
| sudo userdel -r deployer | Deleta o usuário e tudo que é dele (inclusive o home, sem o -r o home se mantém) |
| sudo chage -l deployer | Verifica última alteração da senha, quando expira e quando a conta expira |

## Permissões
No Windows, você tem o Administrador. No Linux, você tem o Root. O Root (UID 0) é deus. Ele pode ler qualquer arquivo, parar qualquer processo, formatar qualquer disco, mudar qualquer configuração. O Root pode deletar o próprio kernel enquanto o sistema roda (não tente isso). O Linux não pergunta "tem certeza?" para o Root. Ele assume que o Root sabe o que está fazendo. Por causa desse poder absoluto, a regra de ouro número um é: **você nunca loga como root**. Se você loga como root, qualquer comando errado tem potencial catastrófico. Lembra do rm -rf / que discutimos no Capítulo 2? Como usuário comum, ele falha com "Permission denied". Como root, o servidor desaparece. Além disso, se você usa root para tudo, você perde a rastreabilidade. Quem deletou o banco de dados? "Foi o root". Sim, mas qual pessoa física logada como root? Impossível saber. Os logs mostram apenas root, não quem estava por trás.

O modelo correto, usado em toda empresa séria, é criar usuários comuns para as tarefas do dia a dia e elevar privilégios apenas quando estritamente necessário. É o **Princípio do Menor Privilégio**: cada pessoa e cada processo devem ter apenas as permissões necessárias para fazer seu trabalho, nada mais.


O comando `ls -lha` retorna:
```bash
lrwxrwxrwx  1 root root       22 Oct 24 03:46  zoom -> /opt/zoom/ZoomLauncher
```
- l → significa que é um link simbólico
- rwx → permissões do dono do arquivo: read, write, execute
- rwx → permissões do grupo do dono do arquivo: read, write, execute
- rwx → permissões dos outros: read, write, execute
- zoom -> /opt/zoom/ZoomLauncher → é o link simbólico que aponta para o opt/zoom/


Cria diretório de projeto, arquivo de configuração e altera proprietário.
```bash
mkdir /opt/projeto
touch /opt/projeto/config.yml
chmod 750 /opt/projeto
chown -R estudante:devops /opt/projeto
```
