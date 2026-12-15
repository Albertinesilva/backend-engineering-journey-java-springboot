# 06 · Volumes

⬅️ Anterior: [Dockerfile](05-DOCKERFILE.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Hub](07-DOCKER-HUB.md) ➡️

O que são volumes, como listar, inspecionar e remover, e por que os dados de um banco precisam de volume.

> **Em andamento.** Já descritos: onde os volumes ficam, como ver o conteúdo deles, volumes anônimos e a limpeza praticada, e a diferença entre bind mount e volume. O exercício da seção 3 ainda será praticado; os demais tópicos serão preenchidos durante o estudo.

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

### Onde os volumes ficam no Windows

No Docker Desktop, os volumes ficam **dentro do disco virtual do Docker**, na máquina Linux que roda o Docker Engine, na pasta `/var/lib/docker/volumes`. Cada volume tem uma subpasta com o nome dele, e os arquivos ficam em `_data`.

Não existe uma pasta do Windows correspondente: o volume **não aparece no Explorador de Arquivos**. Mudar o *Disk image location* ([01-DOCKER-INSTALACAO](01-DOCKER-INSTALACAO.md#6-mudar-o-local-dos-dados-disk-image-location)) muda onde fica o arquivo do disco virtual, e não cria uma pasta visível para os volumes.

### Três formas de ver o conteúdo de um volume

| Forma | Como | O que mostra |
| --- | --- | --- |
| Docker Desktop | Aba **Volumes**, clicando no volume | Os arquivos do volume e os containers que o usam, sem digitar comandos |
| `docker volume inspect <volume>` | No PowerShell | Os **dados sobre** o volume (driver, data de criação e `Mountpoint`), e não os arquivos. O `Mountpoint` é um caminho **dentro da máquina Linux do Docker**, e não do Windows: colá-lo no Explorador não funciona |
| Container temporário | `docker run -it --rm -v nome-do-volume:/dados devops-tools:1.0` | Os arquivos do volume em `/dados`, dentro de um container descartável: `ls /dados` lista e `cat` mostra o conteúdo. O `--rm` apaga o container ao sair, e o volume continua intacto |

No `-v origem:destino`, o lado esquerdo decide o tipo: um **nome** (como `nome-do-volume`) indica um **volume**; um **caminho** (como `${PWD}`) indica um **bind mount** (seção 3). Por isso, um erro de digitação no nome do volume não dá erro: o Docker cria um volume novo e vazio com o nome digitado.

### Volumes anônimos e dangling

| Termo | O que é |
| --- | --- |
| **Volume com nome** | Criado com um nome escolhido por você, por exemplo `-v dados-pg:/var/lib/postgresql/data`. Fácil de reconhecer e de reutilizar num container novo |
| **Volume anônimo** | Criado pelo Docker sem nome escolhido. Recebe um identificador de 64 caracteres, impossível de reconhecer |
| **Volume dangling** (abandonado) | Um volume que **nenhum container** usa, nem parado. O filtro `docker volume ls -f dangling=true` lista esses volumes |

**De onde vêm os volumes anônimos.** Quando uma imagem tem a instrução `VOLUME` no Dockerfile ([05-DOCKERFILE](05-DOCKERFILE.md#workdir--volume)), o Docker cria um volume anônimo para **cada container** criado sem um `-v` para aquela pasta. Exemplo real: a imagem `rabbitmq:3-management` declara `VOLUME /var/lib/rabbitmq`, e o container `rabbitmq` desta máquina ganhou um volume anônimo ligado a essa pasta (o `docker inspect rabbitmq` mostra isso no campo `Mounts`).

**Por que ficam para trás.** O `docker rm` **sem `-v`** apaga o container, mas não os volumes anônimos dele. Eles viram volumes *dangling*: ocupam espaço e não têm mais dono. O `docker rm -v` remove o container junto com os volumes anônimos dele, e o `docker volume prune` limpa os que já ficaram para trás (veja [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md#9-volumes-listar-inspecionar-e-remover)).

**Por que usar volume com nome para dados importantes**, como os de um banco:

- o nome deixa claro de quem são os dados, e é fácil ligar o mesmo volume a um container novo (ao trocar a versão da imagem, por exemplo);
- o `docker volume prune` sem `-a` e o `docker rm -v` **não apagam** volumes com nome, e um engano na limpeza não leva os dados junto;
- um volume anônimo é indistinguível dos outros: depois que o container é removido, não há como saber o que ele guardava.

### Na prática: limpeza de volumes abandonados

Situação encontrada nesta máquina:

1. `docker volume ls -f dangling=true` listou **2 volumes anônimos abandonados**, sobras de containers já removidos sem `-v`;
2. `docker volume prune` removeu os dois e informou **99,81 MB** liberados;
3. o volume anônimo do container `rabbitmq` **ficou**: o container está parado, mas ainda existe e usa o volume, então ele não é *dangling*.

A lição é a mesma das imagens em uso ([02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#6-imagem-em-uso-e-status-de-saída)): enquanto um container existir, mesmo parado, o que ele usa fica protegido.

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

Os comandos `docker volume ls`, `docker volume inspect`, `docker volume rm`, `docker volume prune` e `docker rm -v`, com a comparação entre eles, estão em [03-DOCKER-COMANDOS, seção 9](03-DOCKER-COMANDOS.md#9-volumes-listar-inspecionar-e-remover).

> A preencher durante o estudo: `docker volume create` e o uso de volumes com nome no `docker run`.

## 5. Volume para o PostgreSQL

> A preencher: o container de [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md) com um volume com nome.

## 6. Cuidados ao remover

- `docker volume prune -a` e `docker system prune --volumes` também apagam volumes **com nome** sem uso. Um volume sem uso pode ser o banco de um container removido de propósito para ser recriado;
- antes de limpar, liste com `docker volume ls -f dangling=true` e confira cada volume com `docker volume inspect` ou com um container temporário (seção 2);
- `docker volume rm` só apaga um volume que nenhum container usa: remova o container antes, ou use `docker rm -v` para os volumes anônimos.

> A preencher durante o estudo: cópia de segurança (*backup*) de um volume.

> **No ASJCatalog**
>
> O banco `asjcatalog` em container vai precisar de um volume com nome, para que os dados sobrevivam à remoção e à recriação do container. A definição final fica no Docker Compose ([08-DOCKER-COMPOSE](08-DOCKER-COMPOSE.md)).

---

⬅️ Anterior: [Dockerfile](05-DOCKERFILE.md) · [🏠 Índice DevOps](README.md) · Próximo: [Docker Hub](07-DOCKER-HUB.md) ➡️
