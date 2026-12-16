# Estudo de DevOps: Docker, implantação e CI/CD

[🏠 Índice da documentação](../HOME.md)

Material de estudo e consulta do capítulo 06 do ASJCatalog: como empacotar a aplicação em containers, implantá-la na nuvem e automatizar build, testes e entrega.

Esta pasta é diferente de [`docs/guides/`](../guides/): os guias descrevem **o projeto**; os arquivos daqui explicam **as ferramentas**, com exemplos, comandos e erros encontrados durante o estudo. Cada arquivo termina com a caixa **"No ASJCatalog"**, que liga o assunto ao que existe (ou vai existir) no projeto.

## Sumário

1. [Objetivo do capítulo](#1-objetivo-do-capítulo)
2. [Partes do capítulo](#2-partes-do-capítulo)
3. [Índice e ordem de estudo](#3-índice-e-ordem-de-estudo)
4. [Pré-requisitos](#4-pré-requisitos)
5. [Em que terminal rodar cada comando](#5-em-que-terminal-rodar-cada-comando)
6. [Modo de trabalho](#6-modo-de-trabalho)

## 1. Objetivo do capítulo

Levar o ASJCatalog da máquina do desenvolvedor para um ambiente real, de forma repetível:

- **Docker:** empacotar a aplicação e o banco em containers, para que rodem igual em qualquer máquina;
- **Implantação:** publicar a aplicação na nuvem (AWS), com cuidado de custo e de segurança;
- **CI/CD:** fazer o GitHub Actions testar, gerar a imagem e entregar a aplicação a cada mudança.

## 2. Partes do capítulo

| Parte | Assunto | Situação |
| --- | --- | --- |
| 1 | Docker: instalação, conceitos, comandos, imagens, Dockerfile, volumes, Docker Hub e Docker Compose | Em andamento |
| 2 | Implantação manual na AWS | Planejada |
| 3 | CI/CD com GitHub Actions e homologação | Planejada |
| 4 | Documentação do projeto e README do capítulo | Planejada |

## 3. Índice e ordem de estudo

A ordem da tabela é a ordem de estudo. Situação: **concluído** (conteúdo completo), **em andamento** (conteúdo parcial, cresce a cada estudo) ou **planejado** (só a estrutura).

| Arquivo | Conteúdo | Situação |
| --- | --- | --- |
| [01-DOCKER-INSTALACAO](01-DOCKER-INSTALACAO.md) | Docker Desktop no Windows, backend WSL 2, conferência da instalação e local dos dados. | Concluído |
| [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md) | O que são containers, imagem, container, registry, cliente e daemon. | Em andamento |
| [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md) | Catálogo dos comandos mais usados, em tabela. Cresce a cada estudo. | Em andamento |
| [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md) | Como criar um container do PostgreSQL, parte por parte, e como ler as tags de uma imagem. | Em andamento |
| [05-DOCKERFILE](05-DOCKERFILE.md) | O que é o Dockerfile, as instruções mais usadas e exemplos, do mais simples ao de uma aplicação Java. | Em andamento |
| [06-DOCKER-VOLUMES](06-DOCKER-VOLUMES.md) | Volumes: listar, inspecionar, remover e por que um banco precisa de volume. | Em andamento |
| [07-DOCKER-HUB](07-DOCKER-HUB.md) | Registry, tags, login com token de acesso, push e pull. | Em andamento |
| [08-DOCKER-COMPOSE](08-DOCKER-COMPOSE.md) | Vários containers descritos num arquivo: aplicação e banco juntos. | Planejado |
| [09-AWS-CONTA-E-CUSTOS](09-AWS-CONTA-E-CUSTOS.md) | Segurança da conta, nível gratuito, alertas de gasto e remoção dos recursos. | Planejado |
| [10-AWS-DEPLOY-MANUAL](10-AWS-DEPLOY-MANUAL.md) | Implantação manual com EC2 e RDS e conexão remota. | Planejado |
| [11-CI-GITHUB-ACTIONS](11-CI-GITHUB-ACTIONS.md) | Integração contínua: workflow, cache, artefatos, cobertura e imagem. | Planejado |
| [12-CD-HOMOLOGACAO-DEPLOY](12-CD-HOMOLOGACAO-DEPLOY.md) | Entrega contínua: ambiente de homologação e deploy automático. | Planejado |

Arquivos de consulta permanente, sem ordem de estudo:

| Arquivo | Conteúdo | Situação |
| --- | --- | --- |
| [GLOSSARIO](GLOSSARIO.md) | Termos técnicos do capítulo, em ordem alfabética. | Em andamento |
| [DIARIO-DE-ERROS](DIARIO-DE-ERROS.md) | Erros encontrados durante o estudo, com causa, solução e lição. | Em andamento |

## 4. Pré-requisitos

| Item | Para qual parte | Situação |
| --- | --- | --- |
| Docker Desktop com backend WSL 2 | Parte 1 | Instalado ([01](01-DOCKER-INSTALACAO.md)) |
| Git para Windows (inclui o Git Bash) | Todas | Instalado |
| Conta no Docker Hub e token de acesso | Parte 1 ([07](07-DOCKER-HUB.md)) | Conta criada; o token será criado no estudo do Docker Hub |
| Conta na AWS, com MFA, usuário administrativo e alerta de gastos | Parte 2 | Conta criada; o restante será definido na Parte 2 |
| Cliente SSH, AWS CLI ou AWS CloudShell | Partes 2 e 3 | Será definido na Parte 2 |

## 5. Em que terminal rodar cada comando

| Terminal | Comandos | Por quê |
| --- | --- | --- |
| **PowerShell** | `docker`, `docker compose`, `.\mvnw`, `git`, `gh` e `curl.exe` na sua máquina | É o terminal padrão do Windows e o usado em toda a documentação do projeto |
| **bash** | Comandos **dentro** de um container (`docker exec -it <container> sh`), dentro de um servidor Linux na nuvem e nos passos `run:` do GitHub Actions | Esses ambientes são Linux |
| **Git Bash** | Pode rodar `docker`, mas com cuidado | Ele converte caminhos que começam com `/` em caminhos do Windows (por exemplo, `/app` vira `C:/Program Files/Git/app`). Prefira o PowerShell para o `docker` |

Diferenças do PowerShell que aparecem nos exemplos:

- para quebrar um comando longo em várias linhas, o PowerShell usa a crase (`` ` ``) no fim da linha, e o bash usa a barra invertida (`\`). Nesta pasta, os comandos ficam numa linha só sempre que possível;
- use `curl.exe`, e não `curl`, que no PowerShell é um apelido de outro comando.

## 6. Modo de trabalho

O capítulo segue o ritmo do estudo do autor: primeiro ele pratica e tira as dúvidas, depois o conteúdo e as mudanças entram no projeto, um assunto por commit. Os arquivos "em andamento" crescem a cada estudo, e os erros encontrados vão para o [diário de erros](DIARIO-DE-ERROS.md).

---

[🏠 Índice da documentação](../HOME.md)
