# 06 · Volumes

⬅️ Anterior: [Dockerfile](05-DOCKERFILE.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Hub](07-DOCKER-HUB.md) ➡️

O que são volumes, como listar, inspecionar e remover, e por que os dados de um banco precisam de volume.

> **Planejado.** A estrutura está pronta; o conteúdo será preenchido durante o estudo.

## Sumário

1. [O problema: dados que somem com o container](#1-o-problema-dados-que-somem-com-o-container)
2. [O que é um volume](#2-o-que-é-um-volume)
3. [Volume com nome × bind mount](#3-volume-com-nome--bind-mount)
4. [Comandos de volume](#4-comandos-de-volume)
5. [Volume para o PostgreSQL](#5-volume-para-o-postgresql)
6. [Cuidados ao remover](#6-cuidados-ao-remover)

## 1. O problema: dados que somem com o container

> A preencher: a camada de escrita do container e o que acontece com ela no `docker rm`.

## 2. O que é um volume

> A preencher.

## 3. Volume com nome × bind mount

> A preencher: diferenças, quando usar cada um e o desempenho de pastas do Windows montadas no container.

## 4. Comandos de volume

> A preencher: `docker volume ls`, `docker volume inspect`, `docker volume rm`, `docker volume prune` e a opção `-v` do `docker run`. Os comandos também entram em [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md).

## 5. Volume para o PostgreSQL

> A preencher: o container de [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md) com um volume com nome.

## 6. Cuidados ao remover

> A preencher: `docker volume prune` e `docker system prune --volumes` apagam dados.

> **No ASJCatalog**
>
> O banco `asjcatalog` em container vai precisar de um volume com nome, para que os dados sobrevivam à remoção e à recriação do container. A definição final fica no Docker Compose ([08-DOCKER-COMPOSE](08-DOCKER-COMPOSE.md)).

---

⬅️ Anterior: [Dockerfile](05-DOCKERFILE.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Hub](07-DOCKER-HUB.md) ➡️
