# 03 · Comandos do Docker

⬅️ Anterior: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) ➡️

Catálogo dos comandos do Docker mais usados no dia a dia, agrupados por assunto. Ele cresce a cada estudo: comando novo entra na tabela do grupo certo.

Todos os exemplos rodam no **PowerShell** (veja [README, seção 5](README.md#5-em-que-terminal-rodar-cada-comando)). Nos exemplos, `<container>` aceita o **nome** ou o **ID** do container (bastam os primeiros caracteres do ID, desde que não sejam ambíguos), e `<imagem>` aceita `nome:tag` ou o ID da imagem.

## Sumário

1. [Instalação e informações](#1-instalação-e-informações)
2. [Imagens](#2-imagens)
3. [Containers: criar e executar](#3-containers-criar-e-executar)
4. [Containers: listar, parar e remover](#4-containers-listar-parar-e-remover)
5. [Limpeza e espaço em disco](#5-limpeza-e-espaço-em-disco)
6. [Opções mais usadas do docker run](#6-opções-mais-usadas-do-docker-run)
7. [Cuidados](#7-cuidados)

## 1. Instalação e informações

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker --version` | Mostra a versão da CLI do Docker | `docker --version` | Conferir a instalação |
| `docker compose version` | Mostra a versão do Docker Compose | `docker compose version` | Conferir se o Compose está instalado |
| `docker version` | Mostra as versões do cliente e do servidor (Engine), inclusive a do Docker Desktop | `docker version` | Conferir se a CLI consegue falar com o Engine e saber a versão do Docker Desktop |

## 2. Imagens

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker images` | Lista as imagens que estão na máquina, com repositório, tag, ID e tamanho | `docker images` | Ver o que já foi baixado ou construído |
| `docker pull` | Baixa uma imagem do registry sem criar container | `docker pull postgres:15-alpine` | Deixar a imagem pronta antes de usá-la |
| `docker rmi` | Remove uma ou mais imagens da máquina | `docker rmi hello-world` | Liberar espaço. Falha se algum container, mesmo parado, usar a imagem: remova o container antes |

## 3. Containers: criar e executar

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker run` | Cria **e** inicia um container novo a partir de uma imagem. Se a imagem não existir na máquina, baixa antes | `docker run hello-world` | Rodar algo pela primeira vez. Cada execução cria um container **novo** |
| `docker run --rm` | Igual ao `run`, mas remove o container quando ele termina | `docker run --rm hello-world` | Testes rápidos e programas que rodam e terminam, para não acumular containers parados |
| `docker start` | Inicia um container que já existe e está parado | `docker start asjcatalog-pg15` | Voltar a usar um container, com os dados que ele já tinha |

## 4. Containers: listar, parar e remover

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker ps` | Lista os containers **em execução** | `docker ps` | Ver o que está rodando agora, com portas e nomes |
| `docker ps -a` | Lista **todos** os containers, inclusive os parados (`-a` = *all*) | `docker ps -a` | Encontrar containers parados, como os do `hello-world` (`Exited (0)`) |
| `docker stop` | Para um container em execução, pedindo que o processo termine de forma limpa | `docker stop asjcatalog-pg15` | Desligar um container sem perder o que está nele |
| `docker rm` | Remove um ou mais containers parados | `docker rm <container>` | Apagar containers que não serão mais usados. Um container em execução precisa ser parado antes (ou removido com `-f`, que força) |

## 5. Limpeza e espaço em disco

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker system df` | Mostra quanto espaço imagens, containers, volumes e cache de build ocupam, e quanto pode ser liberado (`RECLAIMABLE`) | `docker system df` | Antes de limpar, para saber o que ocupa espaço |
| `docker system prune` | Remove **containers parados**, redes sem uso, imagens sem nome (*dangling*) e o cache de build. Pede confirmação | `docker system prune` | Faxina geral. Leia o aviso da seção 7 antes |

## 6. Opções mais usadas do docker run

As opções vêm **antes** do nome da imagem: `docker run [opções] <imagem>`.

| Opção | O que faz | Exemplo |
| --- | --- | --- |
| `--rm` | Remove o container quando ele termina | `docker run --rm hello-world` |

As demais opções (`-d`, `-p`, `--name` e `-e`) estão explicadas no exemplo do PostgreSQL, em [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md#2-o-comando-parte-por-parte), e entram nesta tabela quando forem praticadas.

## 7. Cuidados

- **`docker system prune` apaga containers parados.** Um container parado pode ter dados que você ainda quer (por exemplo, um banco de testes criado sem volume). Antes de rodar, confira com `docker ps -a`. O `prune` simples **não** remove volumes; com `--volumes`, remove também os volumes sem uso, e os dados de bancos podem ser perdidos.
- **`docker run` sempre cria um container novo.** Para voltar a um container que já existe, use `docker start`. Rodar `docker run` de novo com o mesmo `--name` dá erro de nome em uso.
- **`docker rmi` não apaga imagem em uso.** Remova antes os containers que usam a imagem (`docker ps -a` mostra a coluna `IMAGE`).

> **No ASJCatalog**
>
> Os nomes de container dos exemplos (`asjcatalog-pg15`) seguem o padrão `asjcatalog-<serviço>`, que será usado em todo o capítulo. Os comandos de build e de publicação da imagem da API (`docker build`, `docker tag`, `docker push`) entram aqui quando forem estudados, em [05-DOCKERFILE](05-DOCKERFILE.md) e [07-DOCKER-HUB](07-DOCKER-HUB.md).

---

⬅️ Anterior: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) ➡️
