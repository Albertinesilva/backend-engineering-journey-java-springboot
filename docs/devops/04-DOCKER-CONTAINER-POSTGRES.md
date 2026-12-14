# 04 · Container do PostgreSQL

⬅️ Anterior: [Comandos do Docker](03-DOCKER-COMANDOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Dockerfile](05-DOCKERFILE.md) ➡️

Como criar um container do PostgreSQL a partir da imagem oficial, o que significa cada parte do comando e como escolher a tag certa da imagem.

## Sumário

1. [O comando](#1-o-comando)
2. [O comando parte por parte](#2-o-comando-parte-por-parte)
3. [Como ler as tags de uma imagem](#3-como-ler-as-tags-de-uma-imagem)
4. [Por que não usar latest](#4-por-que-não-usar-latest)
5. [Conferir e conectar](#5-conferir-e-conectar)
6. [E os dados?](#6-e-os-dados)

## 1. O comando

> Comando planejado: ainda **não foi executado**. Ele será praticado no estudo de containers, e o resultado entra nas seções 5 e 6.

```powershell
docker run -d -p 5433:5432 --name asjcatalog-pg15 -e POSTGRES_PASSWORD=<senha> -e POSTGRES_DB=asjcatalog postgres:15-alpine
```

Troque `<senha>` por uma senha de sua escolha. Ela não deve ser escrita em nenhum arquivo do repositório.

## 2. O comando parte por parte

| Parte | O que faz |
| --- | --- |
| `docker run` | Cria e inicia um container novo (veja [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md#3-containers-criar-e-executar)) |
| `-d` | *Detached*: roda em segundo plano e devolve o terminal. Sem ele, o terminal fica preso mostrando os logs do PostgreSQL |
| `-p 5433:5432` | Publica uma porta, no formato `porta-da-sua-máquina:porta-do-container`. O PostgreSQL escuta na 5432 **dentro** do container; na sua máquina, ele fica acessível pela **5433**, porque a 5432 já é usada pelo PostgreSQL instalado no Windows. Duas aplicações não podem usar a mesma porta da máquina |
| `--name asjcatalog-pg15` | Dá um nome ao container. Sem ele, o Docker inventa um nome aleatório. Com o nome, os próximos comandos ficam legíveis: `docker stop asjcatalog-pg15` |
| `-e POSTGRES_PASSWORD=<senha>` | Define uma **variável de ambiente** dentro do container. A imagem oficial do PostgreSQL **exige** essa variável: é a senha do superusuário `postgres`. Sem ela, o container para logo depois de iniciar |
| `-e POSTGRES_DB=asjcatalog` | Cria um banco com esse nome na primeira inicialização. Sem ela, só existe o banco padrão `postgres` |
| `postgres:15-alpine` | A **imagem** (`postgres`) e a **tag** (`15-alpine`): PostgreSQL da versão principal 15, sobre o Alpine Linux. Fica sempre **por último**: o que vier depois da imagem é passado ao programa do container, e não ao Docker |

O usuário não foi informado, então é o padrão da imagem: `postgres`. Ele pode ser trocado com `-e POSTGRES_USER=<usuário>`.

## 3. Como ler as tags de uma imagem

O nome completo de uma imagem é `repositório:tag`. A **tag** identifica uma variante da imagem. Na imagem oficial do PostgreSQL, ela combina a **versão** e a **base** (o sistema operacional por baixo):

| Tag | Versão | Base |
| --- | --- | --- |
| `15` | A mais recente da versão principal 15 (por exemplo, 15.x) | Debian, na versão estável atual da imagem |
| `15.14` | Exatamente a 15.14 (exemplo de número) | Debian |
| `15-trixie` | Versão principal 15 | Debian 13 ("trixie") |
| `15-bookworm` | Versão principal 15 | Debian 12 ("bookworm") |
| `15-alpine` | Versão principal 15 | Alpine Linux (versão atual da imagem) |

As variantes e os números exatos mudam com o tempo: confira a lista atual na página da imagem no Docker Hub (https://hub.docker.com/_/postgres).

**Versão:**

- `15` acompanha as correções da versão 15 (15.13, 15.14...), sem mudar para a 16. As correções de versão menor do PostgreSQL não mudam o formato dos dados;
- `15.14` fixa a versão exata: a imagem é sempre a mesma, mas não recebe correções.

**Base:**

- **Debian** (`trixie`, `bookworm`): imagem maior, com mais ferramentas, e a escolha mais comum;
- **Alpine**: distribuição Linux mínima, com imagem bem menor (dezenas de MB a menos). Usa outra biblioteca C (a *musl*, em vez da *glibc*), e por isso a ordenação de texto com acentos pode diferir da do Debian. Para estudo e desenvolvimento, a diferença não costuma importar.

## 4. Por que não usar latest

Sem tag (`postgres`), o Docker usa a tag `latest`, que aponta para **a versão mais nova** no momento do `pull`. Isso traz três problemas:

- **Não é repetível:** duas pessoas (ou o CI e a sua máquina) podem baixar versões diferentes com o mesmo comando;
- **Pode quebrar os dados:** os arquivos de dados de um PostgreSQL de uma versão principal não abrem numa versão principal diferente. Um `latest` que pula da 15 para a 18 faz o container não subir com os dados antigos;
- **Esconde a versão:** olhando o comando, ninguém sabe qual versão está rodando.

Regra prática: **sempre informe ao menos a versão principal** (`15`), igual à usada pelo projeto nos outros ambientes.

## 5. Conferir e conectar

> A preencher depois da prática: `docker ps`, `docker logs`, conexão pelo DBeaver ou pgAdmin na porta 5433 e `docker exec` com o `psql`.

## 6. E os dados?

> A preencher depois da prática. Antecipação: a imagem do PostgreSQL guarda os dados em `/var/lib/postgresql/data` dentro do container. Sem um volume com nome, esses dados ficam presos ao container. O assunto está em [06-DOCKER-VOLUMES](06-DOCKER-VOLUMES.md).

> **No ASJCatalog**
>
> O projeto usa o **PostgreSQL 15** e o banco `asjcatalog` (perfil `dev`, [CONFIGURATION](../guides/CONFIGURATION.md)). Hoje, o perfil `dev` conecta em `localhost:5432` ([application-dev.properties](../../backend/src/main/resources/application-dev.properties)), o PostgreSQL instalado no Windows. O container deste exemplo, na porta 5433, é um banco separado para estudo. Usá-lo com a aplicação exige mudar a URL de conexão, o que será decidido na etapa do Docker Compose ([08-DOCKER-COMPOSE](08-DOCKER-COMPOSE.md)).

---

⬅️ Anterior: [Comandos do Docker](03-DOCKER-COMANDOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Dockerfile](05-DOCKERFILE.md) ➡️
