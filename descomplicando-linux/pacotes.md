# Pacotes e SystemD

1. [Systemd](#systemd)
2. [Gerenciador de pacotes](#gerenciador-de-pacotes)
3. [Comandos](#comandos)

## Systemd

O systemd é o sistema de inicialização e **gerenciador de serviços** da maioria das distribuições Linux atuais (Ubuntu, Debian, Fedora, RHEL, Arch).

Ele é o primeiro processo que o kernel inicia (PID 1) e, a partir dele:

- inicia o sistema no boot, respeitando as dependências entre serviços;
- liga, desliga e reinicia serviços (como SSH, Nginx ou Docker);
- reinicia serviços que falham, se configurado para isso;
- centraliza os logs, consultados com journalctl;
- agenda tarefas com timers, uma alternativa ao cron.

## Gerenciador de pacotes

Um servidor Linux sem serviços rodando é apenas um aquecedor de ambiente muito caro. A função de um servidor é servir: uma página web, uma API, um banco de dados, um cache. Para servir com confiança, você precisa dominar duas habilidades fundamentais: instalar software de forma rastreável e garantir que ele continue rodando, não importa o que aconteça.

O **apt** (Advanced Package Tool) é o gerenciador de pacotes mais comum no sistemas Linux. Pacotes .deb são gerenciados pelo apt (Debian), pacotes .rpm são gerenciados pelo yum ou dnf (RedHat). Gerenciadores tornam o pacote rastreável, diferente de binários rodando manualmente no terminal (tar.gz ou zip + make install).

`sudo apt install nome_do_pacote.deb`

Obs: apt-get é mais antigo, apt é a mesma coisa, com algumas diferenças, mas tem mesmo efeito.

Obs2: na instalação, nomes que começam com lib são bibliotecas: código reutilizado por outros programas.

### Repositórios

O gerenciador de pacotes consulta a lista de endereços confiáveis, ou **repositórios**, configurados na sua máquina, para instalação. O processo é: vai até um repositório confiável, busca o pacote que você pediu, verifica a autenticidade, resolve dependências e instala tudo. O APT lê a lista de dois lugares:

- `/etc/apt/sources.list`: arquivo principal, presente em versões mais antigas do Ubuntu e do Debian.
- `/etc/apt/sources.list.d/`: diretório com arquivos adicionais, um por repositório extra, podendo ter extensão `.list` ou `.sources`.
    - `/etc/apt/sources.list.d/ubuntu.sources`: a partir do Ubuntu 24.04, os repositórios padrão da distribuição ficam aqui, usando o formato deb822 (chave: valor).

No Ubuntu 24.04 ou mais recente, o `sources.list` costuma estar vazio. No 22.04 ou anterior, ele ainda é o arquivo principal, com uma entrada por linha. Nos dois casos, o APT lê o `sources.list` e os arquivos de `sources.list.d/`.

Um repositório é um servidor (ou espelho) que hospeda pacotes prontos para download. O Ubuntu não coloca tudo num repositório único; ele divide os pacotes em quatro componentes com critérios bem definidos:

- Main, o core do sistema: kernel, systemd, bash, coreutils e tudo que a Canonical mantém oficialmente. Em versões LTS (Long Term Support), você recebe atualizações de segurança desses pacotes por 5 anos a partir do lançamento da versão.

- Restricted: drivers proprietários que a Canonical suporta, mas cujo código-fonte é fechado. Exemplos: driver da NVIDIA, driver Wi-Fi da Broadcom. Estão aqui porque o hardware precisa deles para funcionar, mesmo que a licença não seja aberta.

- Universe: mantido pela comunidade, não pela Canonical. Contém milhares de pacotes open source: Nginx, Docker, Node.js e muitos outros. Se houver um bug, quem corrige é a comunidade, não a empresa. Quando você tenta instalar um pacote e recebe "Package not found" num servidor mínimo, muitas vezes é porque o componente `universe` não está habilitado.

- Multiverse: softwares com licenças restritivas ou problemáticas. Use com cuidado e leia as licenças antes de colocar qualquer coisa daqui em produção.

Além dos quatro componentes oficiais, existe o conceito de **PPA (Personal Package Archive)**. Um PPA é um repositório mantido por um terceiro: um desenvolvedor, um projeto, uma empresa. O Launchpad da Canonical é a plataforma mais comum para hospedar PPAs do Ubuntu. Para adicionar um PPA:

`sudo add-apt-repository ppa:nginx/stable`

Obs: `apt update` X `apt upgrade`: `apt update` só atualiza o índice local de pacotes disponíveis. `apt upgrade` instala as versões mais novas dos pacotes já instalados.

### Codenames

Cada versão da distribuição tem um apelido, usado na configuração dos repositórios, para que a máquina baixe os pacotes feitos para a versão dela:

| Distribuição | Versão | Codename |
|---|---|---|
| Ubuntu | 22.04 LTS | `jammy` |
| Ubuntu | 24.04 LTS | `noble` |
| Ubuntu | 26.04 LTS | `resolute` |
| Debian | 12 | `bookworm` |
| Debian | 13 | `trixie` |

Para ver o da máquina: `cat /etc/os-release`

### Canais

Canal (também chamado de suite) é uma divisão dentro de uma versão, que separa os pacotes pelo momento e pelo motivo da publicação.

| Canal | Conteúdo |
|---|---|
| `resolute` | pacotes do lançamento da versão |
| `resolute-security` | correções de segurança |
| `resolute-updates` | correções e atualizações recomendadas |
| `resolute-backports` | versões mais novas portadas para esta versão (opcionais) |
| `resolute-proposed` | atualizações em teste (evitar em produção) |

### Estágios

- `stable`: versão oficial atual, indicada para produção
- `testing`: próxima versão em preparação
- `unstable` (`sid`): desenvolvimento contínuo

### GPC

É uma ferramenta de criptografia e assinatura digital. No APT, ela serve para garantir que os pacotes vieram mesmo de quem diz ter publicado e não foram alterados no caminho.

Nos repositórios fica em **signed-by** e aponta para o keyrings: /etc/apt/keyrings/docker.gpg

Funciona com um par de chaves: por exemplo, o Docker assina o repositório com a chave privada, que só ele tem. Eu instalo a chave pública na minha máquina. No apt update, o APT confere a assinatura com essa chave. Se não bater, ele recusa o repositório ou avisa.

## Comandos

| Comando | Obs |
| -- | -- |
| ls /etc/apt/sources.list.d/ | Ver o que estpa configurado hoje, cada arquivo dentro desse diretório representa um repositório |
| cat /etc/apt/sources.list.d/ubuntu.sources | Configuração do Ubuntu |
| sudo add-apt-repository ppa:nginx/stable | Adiciona repositório |


Comandos com apt:

| Comando | Obs |
| -- | -- |
| sudo apt update | Baixa os índices/catálogos dos repositórios configurados |
| sudo apt upgrade | Compara as versões disponíveis com as versões instaladas no sistema e baixa os mais recentes |
| sudo apt update && sudo apt upgrade -y | É bom rodar os dois juntos para sempre usar os índices mais recentes |
| sudo apt install <pacote> | Instala um pacote |
| sudo apt --fix-broken install | Baixa dependências quebradas |
| sudo apt remove <pacote> | Desinstala um pacote |
| sudo apt autoremove | Remove as dependências não mais utilizadas |
| sudo apt clean | Remove arquivos deb já instalados que ficam em cache |

Ao instalar um pacote:
```text
┌─────────────────────────────────────────────────────────┐
│                    Seu Servidor                         │
│                                                         │
│  1. apt update                                          │
│     ┌──────────┐    ┌──────────────────┐                │
│     │sources.  │───>│  Baixa Índices   │                │
│     │list      │    │  (catálogos)     │                │
│     └──────────┘    └───────┬──────────┘                │
│                             │                           │
│  2. apt install nginx       │                           │
│     ┌──────────────────┐    │                           │
│     │ Consulta Índices │<───┘                           │
│     │ "nginx precisa   │                                │
│     │  de libc, zlib,  │                                │
│     │  libpcre..."     │                                │
│     └────────┬─────────┘                                │
│              │                                          │
│     ┌────────▼─────────┐                                │
│     │ Baixa .deb dos   │                                │
│     │ repositórios     │──> /var/cache/apt/archives/    │
│     └────────┬─────────┘                                │
│              │                                          │
│     ┌────────▼─────────┐                                │
│     │ Verifica GPG     │                                │
│     │ Instala via dpkg │──> Binários em /usr/sbin/      │
│     │ Configura        │──> Configs em /etc/nginx/      │
│     └──────────────────┘──> Serviço no Systemd          │
└─────────────────────────────────────────────────────────┘
```