# 02 · Fundamentos do Docker

⬅️ Anterior: [Instalação do Docker Desktop](01-DOCKER-INSTALACAO.md) · [🏠 Índice DevOps](README.md) · Próximo: [Comandos do Docker](03-DOCKER-COMANDOS.md) ➡️

O que é um container, qual problema o Docker resolve e as quatro peças básicas: imagem, container, registry e a dupla cliente e daemon.

## Sumário

1. [O problema que o Docker resolve](#1-o-problema-que-o-docker-resolve)
2. [Container × máquina virtual](#2-container--máquina-virtual)
3. [As peças do Docker](#3-as-peças-do-docker)
4. [O que o hello-world ensina](#4-o-que-o-hello-world-ensina)
5. [Ciclo de vida de um container](#5-ciclo-de-vida-de-um-container)

## 1. O problema que o Docker resolve

Para rodar o ASJCatalog numa máquina nova, hoje é preciso instalar o Java 17, o PostgreSQL na versão certa, criar o banco, configurar variáveis de ambiente... e torcer para que nada seja diferente da máquina de quem escreveu o código. É o clássico "na minha máquina funciona".

Um **container** empacota a aplicação **junto com tudo de que ela precisa** (o Java, as bibliotecas, os arquivos de configuração) num formato que roda igual em qualquer máquina que tenha Docker: no notebook, no servidor do CI ou na nuvem.

## 2. Container × máquina virtual

| | Máquina virtual (VM) | Container |
| --- | --- | --- |
| O que isola | Um computador inteiro, com sistema operacional próprio | Um processo (a aplicação), que usa o kernel do sistema hospedeiro |
| Tamanho | GBs | MBs a centenas de MBs |
| Tempo para subir | Minutos | Segundos |
| Uso típico | Rodar sistemas operacionais diferentes | Rodar aplicações isoladas e repetíveis |

Um container não é uma VM pequena: é um processo comum do Linux, isolado pelo kernel (ele "enxerga" só os próprios arquivos, a própria rede e os próprios processos). No Windows, esse kernel Linux vem do WSL 2 (veja [01-DOCKER-INSTALACAO](01-DOCKER-INSTALACAO.md#3-o-backend-wsl-2)).

## 3. As peças do Docker

| Peça | O que é | Analogia |
| --- | --- | --- |
| **Imagem** | Um modelo **somente leitura** com o sistema de arquivos e a configuração necessários para rodar algo (por exemplo, `postgres:15-alpine`). É formada por **camadas** empilhadas | A **classe**, em Java |
| **Container** | Uma **instância em execução** (ou parada) de uma imagem. Tem uma camada própria de escrita por cima da imagem; o que muda dentro dele não altera a imagem | O **objeto** criado com `new` |
| **Registry** | Um servidor que guarda e distribui imagens. O **Docker Hub** é o registry público padrão | O Maven Central, para dependências Java |
| **Cliente (CLI)** | O comando `docker` que você digita. Ele não roda containers: só envia pedidos ao daemon | O navegador, que pede páginas a um servidor |
| **Daemon (Docker Engine)** | O serviço que fica rodando em segundo plano e faz o trabalho: baixa imagens, cria e para containers | O servidor que atende os pedidos |

De uma mesma imagem saem quantos containers você quiser, e cada um tem os próprios dados de escrita.

## 4. O que o hello-world ensina

```powershell
docker run hello-world
```

A própria saída do `hello-world` explica o que aconteceu, em quatro passos:

1. **O cliente contatou o daemon.** O `docker` do terminal enviou o pedido "rode a imagem `hello-world`" ao Docker Engine.
2. **O daemon baixou a imagem do Docker Hub.** Como a imagem não existia na máquina, ela foi baixada (*pull*) do registry. A linha `Unable to find image 'hello-world:latest' locally` mostra isso, e a tag `latest` foi usada porque nenhuma tag foi informada.
3. **O daemon criou um container a partir da imagem** e executou o programa dela, que escreve a mensagem.
4. **O daemon enviou a saída ao cliente**, que a mostrou no terminal.

Depois disso, o programa terminou, e o container **parou, mas continuou existindo**: aparece em `docker ps -a` com o status `Exited (0)`. Rodar `docker run hello-world` de novo **não baixa a imagem outra vez** (ela já está na máquina), mas **cria outro container**. Para não acumular containers parados, use `docker run --rm hello-world`, que remove o container quando ele termina. Os comandos estão em [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md).

## 5. Ciclo de vida de um container

```text
docker pull           docker run (= create + start)
imagem no registry ──► imagem local ──────────────────► container rodando
                                                            │   ▲
                                              docker stop   │   │ docker start
                                                            ▼   │
                                                        container parado
                                                            │
                                                docker rm   ▼
                                                        container removido
```

- `docker run` cria **e** inicia um container novo a cada execução;
- `docker start` reinicia um container que já existe, com os dados que ele tinha;
- `docker rm` apaga o container (e a camada de escrita dele). A imagem continua na máquina até um `docker rmi`.

> **No ASJCatalog**
>
> Na Parte 1 do capítulo, o projeto vai usar duas imagens: a do **PostgreSQL** (pronta, baixada do Docker Hub, veja [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md)) e a da **própria API**, que será construída a partir de um Dockerfile (veja [05-DOCKERFILE](05-DOCKERFILE.md)) e publicada no Docker Hub (veja [07-DOCKER-HUB](07-DOCKER-HUB.md)).

---

⬅️ Anterior: [Instalação do Docker Desktop](01-DOCKER-INSTALACAO.md) · [🏠 Índice DevOps](README.md) · Próximo: [Comandos do Docker](03-DOCKER-COMANDOS.md) ➡️
