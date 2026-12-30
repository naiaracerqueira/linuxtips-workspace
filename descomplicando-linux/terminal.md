# Terminal

1. [Comandos](#comandos)
2. [Atalhos](#atalhos)
3. [Manipulação de arquivos](#manipulação-de-arquivos)
4. [Manipulação de texto](#manipulação-de-texto)
5. [Administração de usuários](#administração-de-usuários)

## Comandos

- Caminho absoluto começa com "/", descrevendo o caminho desde a raiz, independente de onde se está agora. Caminho relativo não começa com "/" e parte do diretório atual.
- "." representa o diretório atual.
- ".." representa o diretório pai, um nível acima.
- ~/.bashrc é o arquivo de configuração personalizada do bash, lido toda nova sessão do bash. Para adicionar comandos ao bash sem editor de texto: `echo "alias ll='ls -lha'" >> ~/.bashrc`

| Comando | Obs |
| -- | -- |
| sudo | Permissões do root por tempo limitado |
| sudo su - | Assume como root |
| exit | Sai do root |
| clear | Apaga os comandos, *ctrl+l* |
| ls | Lista diretórios e arquivos |
| ls -l | "Large", mostra detalhes de tamanho e permissão |
| ls -a | "All", todos os arquivos, inclusive os ocultos |
| ls -h | "Human readable", formata tamanho |
| ls -R | Recursivo, mostra tudo que tem dentro |
| ls -d *diretorio* | Apenas o diretório |
| pwd | Mostra path |
| cd | "Change directory" |
| cd *dir* | Vai para diretório "dir" |
| cd .. | Caminho relativo: volta um nível de diretório |
| cd ../../ | Caminho relativo: volta dois níveis de diretório |
| cd - | Volta para o diretório anterior |
| echo | Imprime na tela o que eu mando |
| >> | Altera (sobrescreve) saída padrão para |
| > | Append |
| tree | Ver a estrturura de diretórios até o / |
| history | Ver histórico de comandos |
| ps -ef | Vê processos em execução e PIDs |
| alias | Lista todos os apelidos |
| alias *apelido*='*comando*' | Dá um apelido X para um comando na sessão atual. Ex: alias ll='ls -lha' |
| unalias *apelido* | Remove o apelido X de um comando |
| free -m | Mostra memória do computador em megas (ou -g em gigas) |
| *comando* --help | Documentação |
| man *comando* | Manual |
| history *n* | Histórico de comandos em ordem, que estão armazenados em ~/.bash_history. O número de comandos (n) é opcional |

O comando `ls -lha` retorna:
```bash
drwxr-xr-x   4 root root 4.0K Apr  2 14:44 boot
```
- d → significa que é um diretório
    - \- → arquivos de texto
    - l → link simbólico
    - b → dispositivo de bloco
    - c → dispositivo de caractere
    - s → socket
- rwxr-xr-x → permissões
- 4 → nível naquele arquivo ou diretório, arquivo = 1
- root → usuário dono do arquivo
- root → grupo dono do arquivo
- 4.0K → tamanho do arquivo diretório, originalmente em bytes (-h transforma)
- Apr  2 14:44 → data de criação
- boot → nome do diretório ou arquivo

Ou
```bash
lrwxrwxrwx  1 root root       22 Oct 24 03:46  zoom -> /opt/zoom/ZoomLauncher
```
- l → significa que é um link simbólico
- rwx → permissões do dono do arquivo: read, write, execute
- rwx → permissões do grupo do dono do arquivo: read, write, execute
- rwx → permissões dos outros: read, write, execute
- zoom -> /opt/zoom/ZoomLauncher → é o link simbólico que aponta para o opt/zoom/

## Atalhos

| Atalho | Obs |
| -- | -- |
| ctrl+l | Apaga os comandos |
| ctrl+r | Busca no histórico de comandos |
| ctrl+w | Remove ultimo bloco de comando de um comando já digitado |
| ctrl+d | Fecha o terminal |
| ctrl+a | Vai para início do comando |
| ctrl+e | Vai para final do comando |
| ctrl+c | Para comando que está rodando |
| ctrl+u | Apaga tudo do início da linha até o cursor |
| ctrl+y | Traz o texto apagado de volta |

## Manipulação de arquivos

| Comando | Obs |
| -- | -- |
| ls *.csv | Lista os arquivos com extensão .csv |
| ls arq-?.csv | Lista os arquivos com um caractere após 'arq-' no nome |
| ls arq-[1,2,3].csv | Lista os arquivos com nome arq-1.csv, arq-3.csv ou arq-3.csv |
| mkdir | "Make directory", cria diretório |
| mkdir -p /A/B/C/ | Cria diretório encadeado começando pelo diretório pai |
| cp *origem* *destino* | Copia arquivo |
| cp -r *origem* *destino* | Copia diretório |
| mv *origem* *destino* | Move arquivo |
| mv -r *origem* *destino* | Move diretório |
| mv *nome_inicial* *nome_final* | Renomeia arquivo |
| rm *nome_arquivo* | Remove arquivo, como o Linux não tem lixeira, ctrl+z não desfaz |
| rm *nome_diretorio/** | Remove tudo dentro do diretório, mas não o diretório |
| rm -r *nome_diretorio* | Remove diretório de forma recursiva |
| rm -f *nome_diretorio* | Força remoção de diretório (sem perguntar 'yes' no meio do caminho) |
| touch | Cria arquivo vazio, apesar do comando existir para atualizar o timestamp do arquivo |
| touch arq-{1..10}.txt | Cria arquivos com nome arq-1.txt até o arq-10.txt |
| find *diretorio* -name *nome* -type *tipo* | Encontra aquivo dentro do diretório de tipo diretorio (d), arquivo (f) |
| find *diretorio* -type *tipo* -size *{+,-}tamanho* | Encontra aquivo de tamanho X (exemplo, +10k, para maiores de 10k) |
| find *diretorio* -mtime *{+,-}dias* | Encontra aquivos modificados a X dias (exemplo, +20, para mais de 20 dias) |
| find *diretorio* -iname *nome* -delete | Encontra aquivo com nome ignorando o case sensitive e o remove |
| find *diretorio* -name *nome* -exec ls -lha | Encontra aquivo e executa o ls -lha |
| source | Aplica as alterações do bashrc ou de qualquer arquivo com comandos do shell |
| echo $HOME | Exibe frase ou valor de variável na tela |
| echo 'frase' > arquivo.txt | Sobrescreve tudo no arquivo pela frase |
| echo 'frase' >> arquivo.txt | Acrescenta frase na última linha do arquivo |
| dd if=/dev/zero of=*arquivo_a_ser_criado* bs=10M count=10 | Cria um arquivo com 10 blocos de 10M cada, totalizando 100M |

- if=/dev/zero (input file): a origem, um arquivo especial que fornece zeros sem fim.
- of=giropops (output file): o arquivo a ser criado.
- bs=10M (block size): o tamanho de cada bloco.
- count=10: quantos blocos copiar.

`mkdir -p projeto-devops/{app/{src,config},infra/{terraform,ansible},logs,docs}` cria a estrutura completa:

```text
projeto-devops/
├── app/
│   ├── src/
│   └── config/
├── infra/
│   ├── terraform/
│   └── ansible/
├── logs/
└── docs/
```

### Empacotar e compactar

- Empacotar: juntar vários arquivos e diretórios em um único arquivo, o tamanho se mantém
- Compactar: colocar no pacote e comprimir, para ocupar menos espaço em disco
- Tarball: arquivo *.tar.gz

| Comando | Obs |
| -- | -- |
| tar -c | Cria um pacote *.tar |
| tar -z | Compacta em formato *.gz (gzip) |
| tar -f | Indica o arquivo que será criado. Fica sempre no final |
| tar -t | Visualiza conteúdo do pacote |
| tar -x | Descompacta |
| tar -C | Controla o diretório de destino ao sair |
| tar -v | Verboso |
| tar -czf *path_arquivo.tar.gz* *diretorio_a_ser_compactado* | Empacota e compacta o diretório |
| tar -tzf *arquivo.tar.gz* | Ver conteúdo de arquivo compactado |
| tar -xzf *arquivo.tar.gz* | Descompacta o arquivo |
| gzip | Compacta projetos |
| gzip -d | Descompata projetos |


## Manipulação de texto
Obs: nunca editar um arquivo de configuração sem antes fazer um backup.
```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo vim /etc/ssh/sshd_config
```

Se algo der errado, dá para restaurar o original:
```bash
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
```

| Ferramenta | Obs |
| -- | -- |
| wc | É um programa pequeno, que tem a tarefa de contar o que há em um texto |
| cat | Mostra o conteúdo de arquivos no terminal, sem abrir nada para alterar |
| more | Mostra o conteúdo de arquivos no terminal, faz paginação |
| less | Mostra o conteúdo de arquivos no terminal, faz paginação, permite o uso da seta para cima e para baixo e buscas com o / |
| head | Mostra as primeiras linhas do arquivo |
| tail | Mostra as últimas linhas do arquivo |
| diff | Mostra a diferença entre arquivos |
| vi | Editor clássico do Unix |
| vim | **V**i **IM**proved é uma versão melhorada do vi |
| nano | É outro editor, mais simples e sem modos: você abre e já sai digitando |

### Comandos
| Comando | Obs |
| -- | -- |
| echo "bom dia mundo" \| wc -w | Conta quantas palavras tem na frase |
| wc -l *arquivo* | Visualizar quantas linhas tem o arquivo |
| wc -w *arquivo* | Visualizar quantas palavras tem o arquivo |
| wc -m *arquivo* | Visualizar quantos caracteres tem o arquivo |
| wc -c *arquivo* | Visualizar quantos bytes (se tem acento, faz diferença nos caracteres) tem o arquivo |
| cat *arquivo* | Visualizar o conteúdo do arquivo |
| cat *arquivo1* *arquivo2* | Visualizar o conteúdo dos arquivos concatenados |
| cat -n *arquivo* | Numera as linhas |
| cat > *arquivo* | Cria/Substitui ao arquivo com o texto que você digitar depois |
| cat >> *arquivo* | Adiciona ao arquivo o texto que você digitar depois |
| more *arquivo* | Visualizar o conteúdo do arquivo paginado |
| less *arquivo* | Visualizar o conteúdo do arquivo paginado |
| tail *arquivo* | Mostra as ultimas 10 linhas do arquivo |
| tail -n 50 *arquivo* | Mostra as ultimas 50 linhas do arquivo |
| tail -f *arquivo* | Com -f (follow), ele continua aberto e exibe as linhas novas assim que são escritas |
| diff *arquivo1* *arquivo2* | Mostra a diferença entre os dois arquivos |
| diff -u *arquivo1* *arquivo2* | Mostra as diferenças no formato unificado, com linhas de contexto |

### Regex
| Comando | Obs |
| -- | -- |
| grep *palavra* auth.log | Busca a palavra no arquivo auth.log |
| zgrep "*palavra*" auth.log | Busca a palavra no arquivo auth.log |
| grep -E '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' auth.log | Ativa expressões regulares |
| egrep '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' auth.log | Ativa expressões regulares |
| grep -v '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' auth.log | Mostra as linhas que não contêm o padrão |
| sed 's/gato/cachorro/g' arquivo.txt | Edita texto sem abrir um editor: lê linha por linha, aplica o comando e mostra o resultado |
| sed -i 's/gato/cachorro/g' arquivo.txt | Com o -i, salva o resultado. Com -i.bak salva o backup antes de aplicar |

- s: substituir
- gato: o que procurar
- cachorro: o que colocar no lugar
- g: todas as ocorrências da linha (sem ele, só a primeira)

### Vim
| Comando | Modo |
| -- | -- |
| ESC | Modo de comandos |
| i | Inserção |
| yy | Copia a frase inteira |
| y2y | Copia duas frases |
| yw | Copia a palavra, de onde está o cursor até o fim dela |
| dd | Remove (recorta, pois a ultima fica salva na) a linha |
| d3w | Remove 3 palavras |
| p | Cola (Paste) na linha de baixo do cursor |
| o | Entra no modo de inserção na linha de baixo |
| O | Entra no modo de inserção na linha de cima (shift+o ou O) |
| A | Entra no modo de inserção no final da linha (shift+a ou A) |
| v | Visual, andar com o cursor seleciona os caracteres. É possível copiar partes específicas do texto (y) |
| V | Visual line, andar com o cursor seleciona as linhas. É possível copiar partes específicas do texto (y) |
| u | Undo, desfazer |
| crtl+r | Redo, refaz depois de desfazer |
| :47 | Vai para a linha 47 |
| :w | Salva o arquivo |
| :w *arquivo.txt* | Salva o arquivo com o nome x |
| :q | Sai do Vim |
| :q! | Sai do Vim sem salvar |
| :split *arquivo2.txt* | Abre outro arquivo em paralelo, ctrl+ww para navegar entre eles |
| :e *arquivo2.txt* | Abre outro arquivo |
| :o *arquivo2.txt* | Adiciona o conteúdo de outro arquivo no atual |
| vim .vimrc | Configurações, personalizações |
| :%s/192\.168\.1\.100/192.168.1.200/g | Substitui o valor '192.168.1.100' pelo '192.168.1.200' |

## Administração de usuários

Cria usuário e grupo, e adiciona usuário a grupo
```bash
sudo adduser estudante
sudo addgroup devops
sudo usermod -aG devops estudante
id estudante
```

Cria diretório de projeto, arquivo de configuração e altera proprietário
```bash
mkdir /opt/projeto
touch /opt/projeto/config.yml
chmod 750 /opt/projeto
chown -R estudante:devops /opt/projeto
```
