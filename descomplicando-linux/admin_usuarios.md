# Administração de usuários

No Linux, as permissões são atreladas ao usuário. São três tipos de usuário:
- root
- usuários de sistema, que é responsável pela execução de algum serviço; todo serviço tem seu usuário
- usuário normal, que opera um sistema

## Usuários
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
| sudo addgroup devops | Cria o grupo 'devops' |
| sudo usermod -aG devops estudante | Adiciona o usuário ao grupo 'devops', mantendo os outros grupos |
| sudo userdel estudante | Deleta o usuário |
| id estudante | Mostra UID, GID e grupos do usuário |
| su - estudante | Muda para o usuário 'estudante', carregando o ambiente dele |
| sudo cat /etc/shadow | Mostra os hashes das senhas e as regras de expiração |


## Permissões
Cria diretório de projeto, arquivo de configuração e altera proprietário
```bash
mkdir /opt/projeto
touch /opt/projeto/config.yml
chmod 750 /opt/projeto
chown -R estudante:devops /opt/projeto
```
