# 07 · Docker Hub

⬅️ Anterior: [Volumes](06-DOCKER-VOLUMES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Compose](08-DOCKER-COMPOSE.md) ➡️

O que é um registry, como nomear e marcar imagens com tags e como publicar (*push*) e baixar (*pull*) imagens no Docker Hub.

> **Em andamento.** A publicação da imagem `albertinesilva/devops-tools:1.0` já foi praticada; a seção 9 será preenchida durante o estudo.

## Sumário

1. [Registry e repositório](#1-registry-e-repositório)
2. [Nome completo de uma imagem](#2-nome-completo-de-uma-imagem)
3. [Criar o repositório no Docker Hub](#3-criar-o-repositório-no-docker-hub)
4. [docker tag: dar o nome de publicação](#4-docker-tag-dar-o-nome-de-publicação)
5. [Login com token de acesso](#5-login-com-token-de-acesso)
6. [docker push: publicar](#6-docker-push-publicar)
7. [docker pull e o teste da imagem publicada](#7-docker-pull-e-o-teste-da-imagem-publicada)
8. [Nunca coloque credenciais numa imagem](#8-nunca-coloque-credenciais-numa-imagem)
9. [Imagens oficiais e limites de download](#9-imagens-oficiais-e-limites-de-download)

## 1. Registry e repositório

| Termo | O que é | Exemplo |
| --- | --- | --- |
| **Registry** | Um servidor que guarda e distribui imagens. O Docker Hub é o registry público padrão do Docker | `docker.io` (o Docker Hub) |
| **Repositório** | Um espaço dentro do registry para **uma imagem**, que guarda **várias tags** (versões) dela | `albertinesilva/devops-tools`, com as tags `1.0`, `1.1`... |
| **Tag** | Uma versão específica da imagem dentro do repositório | `1.0` |

A relação lembra a do Git com o GitHub: o registry é o "GitHub das imagens", o repositório é o projeto, e as tags são as versões publicadas.

## 2. Nome completo de uma imagem

O nome completo de uma imagem tem até quatro partes:

```text
docker.io/albertinesilva/devops-tools:1.0
└─ registry ─┘└─ usuário ─┘└ repositório ┘└tag┘
```

| Parte | Se for omitida |
| --- | --- |
| Registry (`docker.io`) | O Docker supõe o Docker Hub. Por isso, `albertinesilva/devops-tools:1.0` basta |
| Usuário (`albertinesilva`) | O Docker supõe `library`, o espaço das **imagens oficiais**: `ubuntu:24.04` é, na verdade, `docker.io/library/ubuntu:24.04` |
| Tag (`1.0`) | O Docker supõe `latest` |

**Por que o nome precisa começar com o usuário do Docker Hub.** No `docker push`, o Docker usa o **nome da imagem** para saber **para onde** enviá-la. Um nome sem usuário, como `devops-tools:1.0`, apontaria para `docker.io/library/devops-tools`, o espaço das imagens oficiais, onde ninguém pode publicar. Com o usuário no começo, a imagem vai para o seu espaço, onde só você tem permissão de escrita. Por isso, uma imagem construída com um nome local (`devops-tools:1.0`) precisa ganhar o nome de publicação com `docker tag` (seção 4).

## 3. Criar o repositório no Docker Hub

No site do Docker Hub, já com a conta aberta:

1. **Create a repository** (Repositories → Create);
2. **Nome do repositório**: o mesmo usado na imagem (`devops-tools`). O endereço final fica `<usuário>/devops-tools`;
3. **Short description** (descrição curta): uma frase que aparece na busca e na lista de repositórios, com **limite de 100 caracteres**;
4. **Visibilidade**: pública (qualquer pessoa pode baixar) ou privada;
5. depois de criado, a aba **Overview** aceita um texto em **Markdown**, como um README: o que a imagem contém, como usar e quais tags existem.

O `docker push` também cria o repositório automaticamente se ele não existir, mas criar antes pelo site permite escolher a visibilidade e escrever a descrição.

## 4. docker tag: dar o nome de publicação

```powershell
docker tag devops-tools:1.0 albertinesilva/devops-tools:1.0
```

| Parte | O que é |
| --- | --- |
| `devops-tools:1.0` | A imagem que já existe (origem) |
| `albertinesilva/devops-tools:1.0` | O **nome novo**, com o usuário do Docker Hub (destino) |

O `docker tag` **não copia** a imagem: ele dá **mais um nome** à mesma imagem. Depois dele, o `docker images` mostra duas linhas com o **mesmo ID**:

```text
IMAGE                             ID             DISK USAGE   CONTENT SIZE   EXTRA
albertinesilva/devops-tools:1.0   91f8d47e80cf        634MB          138MB   U
devops-tools:1.0                  91f8d47e80cf        634MB          138MB   U
```

São dois nomes para o mesmo conteúdo, e o espaço em disco não dobra. Remover um dos nomes com `docker rmi` só tira o nome (a resposta é `Untagged`), e a imagem continua existindo enquanto tiver outro nome (veja o [diário de erros](DIARIO-DE-ERROS.md)).

## 5. Login com token de acesso

Para publicar, o Docker precisa saber **quem** está enviando:

```powershell
docker login docker.io
```

- se já existem credenciais salvas, o login é feito sem perguntar nada. Foi o que aconteceu nesta prática: o Docker Desktop, que já estava conectado à conta, guarda as credenciais no gerenciador de credenciais do Windows, e o `docker login` as reutilizou;
- sem credenciais salvas, o comando pede o usuário e a senha.

**Use um token de acesso pessoal, e não a senha da conta.** No Docker Hub, em **Account settings → Personal access tokens**, gere um token com a permissão mínima necessária (por exemplo, *Read & Write* para publicar). No `docker login`, informe o usuário e, no lugar da senha, cole o token.

| | Senha da conta | Token de acesso pessoal |
| --- | --- | --- |
| Alcance | Tudo: a conta inteira, inclusive mudar senha e apagar repositórios | Só o que foi permitido na criação do token (por exemplo, ler e publicar imagens) |
| Se vazar | É preciso trocar a senha da conta | Basta **revogar** aquele token; os outros acessos continuam funcionando |
| Uso por máquina ou ferramenta | Uma senha para tudo | Um token para cada uso (esta máquina, o CI...), revogável separadamente |

O token é um segredo: nunca deve ser escrito em arquivos do repositório, em Dockerfiles nem em mensagens. Em pipelines de CI, ele fica guardado como *secret* (assunto da Parte 3 do capítulo).

## 6. docker push: publicar

```powershell
docker push albertinesilva/devops-tools:1.0
```

Como ler a saída:

| O que aparece | O que significa |
| --- | --- |
| Uma linha por camada, terminando em `Pushed` | A camada foi **enviada**. Cada linha corresponde a uma camada da imagem (veja [05-DOCKERFILE](05-DOCKERFILE.md#4-camadas-e-cache-de-build)) |
| Camadas que não aparecem como enviadas, ou aparecem como já existentes | Camadas que **já existem** no Docker Hub não são enviadas de novo. Num segundo push, só as camadas que mudaram sobem, e o push é bem mais rápido |
| `digest: sha256:91f8d47e80cf...` | A **impressão digital** da imagem publicada |

O **digest** é um código calculado a partir do conteúdo da imagem: qualquer mudança no conteúdo gera outro digest. Por isso, ele identifica **exatamente** uma versão:

- a tag `1.0` é um **apelido**, que pode ser movido para outra imagem num push futuro;
- o digest **nunca muda** para o mesmo conteúdo. Quem precisa da garantia de baixar sempre os mesmos bytes pode usar `albertinesilva/devops-tools@sha256:<digest>`.

Nesta instalação, o digest começa igual ao ID mostrado no `docker images` (`91f8d47e80cf`): com o armazenamento de imagens do containerd, o ID da imagem é o próprio digest, encurtado para 12 caracteres.

## 7. docker pull e o teste da imagem publicada

Para baixar a imagem publicada, em qualquer máquina com Docker:

```powershell
docker pull albertinesilva/devops-tools:1.0
```

Teste rápido, que baixa a imagem (se ainda não estiver na máquina), roda um comando e apaga o container:

```powershell
docker run --rm albertinesilva/devops-tools:1.0 aws --version
```

O `aws --version` no fim **substitui o `CMD` do Dockerfile**. A imagem tem `CMD ["bash"]` (veja [05-DOCKERFILE](05-DOCKERFILE.md#exemplo-1-imagem-de-ferramentas-devops-tools10)), e sem nada depois do nome da imagem o container abriria o `bash`. Com `aws --version`, o container roda só esse comando, mostra a versão e termina. Por isso não é preciso `-it`: não há interação.

## 8. Nunca coloque credenciais numa imagem

Uma imagem pública pode ser baixada por **qualquer pessoa**, e tudo o que está nela pode ser lido. Nunca coloque numa imagem:

- senhas, tokens ou chaves de acesso (por exemplo, as credenciais da AWS ou o token do Docker Hub) em `ENV`, `ARG` ou arquivos copiados com `COPY`;
- arquivos como `.env`, `~/.aws/credentials` ou chaves SSH privadas.

Apagar o arquivo num `RUN` posterior **não resolve**: ele continua guardado na camada anterior (veja [05-DOCKERFILE](05-DOCKERFILE.md#4-camadas-e-cache-de-build)), e o `docker history` e o `docker inspect` mostram os valores de `ENV`. As credenciais devem ser passadas **na hora de rodar** o container (por variáveis de ambiente no `docker run` ou por um bind mount), e nunca no build.

A imagem `devops-tools` segue essa regra: ela tem a AWS CLI **instalada**, mas nenhuma credencial. Quem a usa informa as próprias credenciais ao rodar o container.

## 9. Imagens oficiais e limites de download

> A preencher durante o estudo.

> **No ASJCatalog**
>
> A imagem de ferramentas está publicada como **`albertinesilva/devops-tools:1.0`**, num repositório público do Docker Hub, e pode ser baixada com `docker pull albertinesilva/devops-tools:1.0`. Ela não faz parte do código do projeto: é a caixa de ferramentas usada no capítulo.
>
> Mais adiante, a imagem da API do ASJCatalog seguirá o mesmo caminho: `docker build` com o Dockerfile do projeto ([05-DOCKERFILE](05-DOCKERFILE.md)), `docker tag` com o usuário do Docker Hub, `docker push` e, na Parte 3, a publicação automática pelo CI, com o token guardado como *secret*. O nome do repositório e a convenção de tags da imagem da API serão definidos nessa etapa.

---

⬅️ Anterior: [Volumes](06-DOCKER-VOLUMES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Compose](08-DOCKER-COMPOSE.md) ➡️
