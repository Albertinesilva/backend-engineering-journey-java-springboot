# 06 · Volumes

⬅️ Anterior: [Dockerfile](05-DOCKERFILE.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Hub](07-DOCKER-HUB.md) ➡️

O que são volumes, como listar, inspecionar e remover, e por que os dados de um banco precisam de volume.

> **Em andamento.** A diferença entre bind mount e volume está descrita, e o exercício da seção 3 ainda será praticado; os demais tópicos serão preenchidos durante o estudo.

## Sumário

1. [O problema: dados que somem com o container](#1-o-problema-dados-que-somem-com-o-container)
2. [O que é um volume](#2-o-que-é-um-volume)
3. [Volume com nome × bind mount](#3-volume-com-nome--bind-mount)
4. [Comandos de volume](#4-comandos-de-volume)
5. [Volume para o PostgreSQL](#5-volume-para-o-postgresql)
6. [Cuidados ao remover](#6-cuidados-ao-remover)

## 1. O problema: dados que somem com o container

Tudo o que um container grava fica na **camada de escrita** dele, por cima das camadas da imagem. Essa camada sobrevive a `docker stop` e `docker start`, mas é **apagada junto com o container** no `docker rm` (ou na saída, com `--rm`). Os detalhes estão em [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#7-vida-e-estado-de-um-container).

Para dados que precisam durar mais que o container (o banco de dados, por exemplo), o Docker oferece duas formas de guardar os arquivos **fora** dessa camada: o **bind mount** e o **volume** (seção 3).

## 2. O que é um volume

Um **volume** é uma área de armazenamento **gerenciada pelo Docker**, guardada no disco do próprio Docker (no Windows, dentro do disco virtual do Docker Desktop, veja [01-DOCKER-INSTALACAO](01-DOCKER-INSTALACAO.md#6-mudar-o-local-dos-dados-disk-image-location)). Ele é ligado a uma pasta do container e continua existindo quando o container é apagado.

> A preencher durante o estudo: criação, nomes e uso de volumes.

## 3. Volume com nome × bind mount

| | Bind mount | Volume |
| --- | --- | --- |
| O que liga | Uma **pasta da sua máquina** (do Windows) a uma pasta do container | Um **volume do Docker** a uma pasta do container |
| Onde os dados ficam | Na pasta do Windows, visível **nos dois lados**: no Explorador de Arquivos e dentro do container | No disco do Docker. Não aparece como pasta comum no Windows |
| Exemplo | `-v ${PWD}:/work` (o lado esquerdo é um caminho) | `-v dados-pg:/var/lib/postgresql/data` (o lado esquerdo é um nome) |
| Quem gerencia | Você | O Docker (`docker volume ls`, `inspect`, `rm`) |
| Uso típico | Trocar arquivos entre a sua máquina e o container: código, scripts, arquivos de configuração | Dados que só o container usa e que precisam durar: o banco de dados |
| Desempenho no Windows | Mais lento: os arquivos atravessam a camada que liga o Windows à máquina Linux do Docker | Mais rápido: os arquivos ficam no próprio Linux do Docker |

No `-v origem:destino`, o Docker decide pelo lado esquerdo: um **caminho** (como `${PWD}` ou `C:\caminho\da\pasta`) faz um bind mount; um **nome** simples faz um volume.

A imagem de ferramentas de [05-DOCKERFILE](05-DOCKERFILE.md#exemplo-1-imagem-de-ferramentas-devops-tools10) usa um **bind mount**: a pasta `devops-lab` aparece em `/work` dentro do container.

### Exercício a praticar: o arquivo sobrevive ao container

> **Ainda não praticado.** Registrar o resultado aqui depois da prática (e no [diário de erros](DIARIO-DE-ERROS.md), se algo der errado).

Objetivo: ver que, com bind mount, um arquivo criado **dentro** do container fica na pasta do Windows, mesmo depois que o container é apagado.

1. No PowerShell, **dentro da pasta `devops-lab`**, suba o container com a pasta atual ligada a `/work`:

   ```powershell
   docker run -it --rm -v ${PWD}:/work devops-tools:1.0
   ```

2. Dentro do container (bash), crie um arquivo em `/work` e confira:

   ```bash
   echo "criado dentro do container" > teste.txt
   ls
   ```

3. Saia com `exit`. Como o container foi criado com `--rm`, ele é apagado.
4. De volta ao PowerShell, na mesma pasta, confira que o arquivo continua lá:

   ```powershell
   Get-Content teste.txt
   ```

Resultado esperado: o PowerShell mostra `criado dentro do container`. O container não existe mais, mas o arquivo ficou, porque foi gravado na pasta do Windows, e não na camada de escrita do container. Para comparar, repita o passo 2 numa pasta **fora** de `/work` (por exemplo, `/tmp`): depois do `exit`, esse arquivo some com o container.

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
