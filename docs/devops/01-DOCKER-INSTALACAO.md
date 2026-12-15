# 01 · Instalação do Docker Desktop no Windows

[🏠 Índice DevOps](README.md) · Próximo: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) ➡️

Como instalar e conferir o Docker Desktop no Windows, o que é o backend WSL 2 e como mudar o local onde o Docker guarda os dados.

## Sumário

1. [O que é o Docker Desktop](#1-o-que-é-o-docker-desktop)
2. [Requisitos no Windows](#2-requisitos-no-windows)
3. [O backend WSL 2](#3-o-backend-wsl-2)
4. [Instalação e atualização](#4-instalação-e-atualização)
5. [Conferir a instalação](#5-conferir-a-instalação)
6. [Mudar o local dos dados (Disk image location)](#6-mudar-o-local-dos-dados-disk-image-location)
7. [Ambiente usado neste estudo](#7-ambiente-usado-neste-estudo)

## 1. O que é o Docker Desktop

O **Docker** é uma ferramenta para criar e rodar **containers**: pacotes isolados que levam a aplicação junto com tudo de que ela precisa para rodar (veja [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md)).

O **Docker Desktop** é o aplicativo que instala o Docker no Windows (e no macOS). Ele reúne:

- o **Docker Engine** (o *daemon*, ou serviço, que cria e roda os containers);
- a **CLI** (*command-line interface*, interface de linha de comando): o comando `docker` que você digita no terminal;
- o **Docker Compose**, para descrever vários containers num arquivo;
- uma interface gráfica para ver containers, imagens e volumes e mudar as configurações.

O Docker Desktop é gratuito para uso pessoal, educacional, em projetos open source e em empresas pequenas; empresas maiores precisam de assinatura paga.

## 2. Requisitos no Windows

- Windows 10 ou 11 de 64 bits;
- **virtualização** habilitada na BIOS/UEFI do computador (no Gerenciador de Tarefas, aba Desempenho → CPU, aparece "Virtualização: Habilitado");
- **WSL 2** instalado (o próprio instalador do Docker Desktop oferece a instalação).

## 3. O backend WSL 2

Os containers mais comuns são **containers Linux**: eles usam o *kernel* (o núcleo do sistema operacional) do Linux. O Windows não tem esse kernel, então o Docker precisa de uma máquina Linux por baixo.

O **WSL 2** (*Windows Subsystem for Linux*, versão 2) é o recurso do Windows que roda um kernel Linux de verdade, numa máquina virtual leve. O Docker Desktop usa o WSL 2 como **backend**: o Docker Engine roda dentro dessa máquina Linux, e o comando `docker` do Windows conversa com ele.

O Docker Desktop cria uma distribuição interna do WSL chamada **`docker-desktop`**. Ela aparece na lista do WSL, mas não é para uso direto:

```powershell
wsl -l -v
```

```text
  NAME              STATE           VERSION
* docker-desktop    Stopped         2
```

- `-l` lista as distribuições e `-v` mostra a versão do WSL de cada uma;
- `VERSION 2` confirma que é o WSL 2;
- `STATE` pode aparecer como `Stopped` quando o Docker Desktop está fechado ou ocioso.

Não é preciso instalar o Ubuntu nem outra distribuição para usar o Docker: a `docker-desktop` basta.

## 4. Instalação e atualização

1. Baixe o instalador na página oficial: https://docs.docker.com/desktop/setup/install/windows-install/
2. Na instalação, mantenha marcada a opção de usar o **WSL 2** (em vez do Hyper-V).
3. Reinicie o Windows se o instalador pedir.
4. Abra o Docker Desktop e aceite os termos de uso. O ícone da baleia na bandeja do sistema fica estável quando o Engine está rodando.

Para atualizar: no Docker Desktop, **Settings → Software updates** (ou o aviso de atualização na própria janela).

## 5. Conferir a instalação

No PowerShell:

```powershell
docker --version
docker compose version
docker run hello-world
```

| Comando | O que confere |
| --- | --- |
| `docker --version` | Que a CLI está instalada e no `PATH`. Mostra a versão da **CLI** do Docker (que acompanha a do Engine), e não a do Docker Desktop |
| `docker compose version` | Que o Docker Compose está instalado. Note o espaço: `docker compose` (o Compose como plugin do Docker), e não `docker-compose` (com hífen, o programa antigo) |
| `docker run hello-world` | Que **tudo** funciona: a CLI fala com o Engine, o Engine baixa uma imagem do Docker Hub e roda um container. A explicação da saída está em [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#4-o-que-o-hello-world-ensina) |

A versão do Docker Desktop (que é diferente da versão do Engine) aparece em **Settings → About** ou com:

```powershell
docker version
```

Na saída, a seção `Server` traz a linha `Docker Desktop <versão>` e a versão do Engine.

## 6. Mudar o local dos dados (Disk image location)

O Docker guarda imagens, containers e volumes num **disco virtual** (um arquivo `.vhdx`) que, por padrão, fica no disco do sistema (`C:`). Imagens ocupam vários GB, então vale mover esse arquivo para outra partição.

1. No Docker Desktop, abra **Settings → Resources** (em algumas versões, **VM resources**).
2. Em **Disk image location**, escolha a nova pasta.
3. Clique em **Apply & restart**. O Docker Desktop move o disco virtual e reinicia.

Depois da mudança, os comandos não mudam: o Docker continua guardando os dados em `/var/lib/docker` **dentro** da máquina Linux. Só o arquivo do disco virtual, visto pelo Windows, mudou de lugar.

## 7. Ambiente usado neste estudo

| Item | Valor |
| --- | --- |
| Sistema | Windows 11 |
| Docker Desktop | 4.102.0 |
| Docker Engine e CLI | 29.10.1 |
| Docker Compose | v5.8.1 |
| Backend | WSL 2, só com a distribuição interna `docker-desktop` (sem Ubuntu instalado) |
| Local dos dados | Uma pasta em outra partição, por exemplo `E:\Docker` (Disk image location) |
| Projetos | Partição `D:` |
| Conferência | `docker run hello-world` funcionou |

> **No ASJCatalog**
>
> O projeto ainda não tem arquivos de Docker. A partir daqui, todos os comandos `docker` dos guias e desta pasta supõem o Docker Desktop instalado e aberto. Os comandos do Maven (`.\mvnw`) continuam rodando direto na sua máquina, sem Docker, como descrito no [GETTING-STARTED](../guides/GETTING-STARTED.md).

---

[🏠 Índice DevOps](README.md) · Próximo: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) ➡️
