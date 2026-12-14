# 05 · Dockerfile

⬅️ Anterior: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Volumes](06-DOCKER-VOLUMES.md) ➡️

O que é o Dockerfile, as instruções mais usadas e a análise de exemplos, do mais simples ao de uma aplicação Java.

> **Planejado.** A estrutura está pronta; o conteúdo será preenchido durante o estudo.

## Sumário

1. [O que é o Dockerfile](#1-o-que-é-o-dockerfile)
2. [Build: da receita à imagem](#2-build-da-receita-à-imagem)
3. [Instruções mais usadas](#3-instruções-mais-usadas)
4. [Camadas e cache de build](#4-camadas-e-cache-de-build)
5. [Exemplos analisados, do mais simples ao de uma aplicação Java](#5-exemplos-analisados-do-mais-simples-ao-de-uma-aplicação-java)
6. [O arquivo .dockerignore](#6-o-arquivo-dockerignore)
7. [Boas práticas](#7-boas-práticas)

## 1. O que é o Dockerfile

> A preencher: o Dockerfile como a "receita" de uma imagem.

## 2. Build: da receita à imagem

> A preencher: `docker build`, o *build context* e as tags da imagem gerada.

## 3. Instruções mais usadas

> A preencher, em tabela (instrução | o que faz | exemplo): `FROM`, `WORKDIR`, `COPY`, `ADD`, `RUN`, `ENV`, `ARG`, `EXPOSE`, `USER`, `ENTRYPOINT`, `CMD`, `VOLUME`, `LABEL` e `HEALTHCHECK`, com a diferença entre `ENTRYPOINT` e `CMD`.

## 4. Camadas e cache de build

> A preencher: por que a ordem das instruções muda o tempo de build.

## 5. Exemplos analisados, do mais simples ao de uma aplicação Java

> A preencher: exemplos com análise linha a linha, terminando no de uma aplicação Java (jar gerado antes do build e build em várias fases).

## 6. O arquivo .dockerignore

> A preencher: o que fica fora do *build context* e por quê.

## 7. Boas práticas

> A preencher: imagem base mínima e com versão fixa, usuário sem privilégios e segredos fora da imagem.

> **No ASJCatalog**
>
> O projeto ainda não tem Dockerfile. Ele será criado em `backend/`, junto com o `backend/.dockerignore`, porque o *build context* é o projeto Maven. As decisões (imagem base, build em várias fases, usuário sem privilégios e health check) serão tomadas e registradas nesta etapa.

---

⬅️ Anterior: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Volumes](06-DOCKER-VOLUMES.md) ➡️
