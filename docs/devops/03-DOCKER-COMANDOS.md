# 03 · Comandos do Docker

⬅️ Anterior: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) ➡️

Catálogo dos comandos do Docker mais usados no dia a dia, agrupados por assunto. Ele cresce a cada estudo: comando novo entra na tabela do grupo certo.

Todos os exemplos rodam no **PowerShell** (veja [README, seção 5](README.md#5-em-que-terminal-rodar-cada-comando)), exceto os da [seção 7](#7-dentro-do-container), que rodam **dentro** de um container Linux. Nos exemplos:

- `<container>` aceita o **nome** (coluna `NAMES` do `docker ps -a`) ou o **ID** do container (bastam os primeiros caracteres do ID, desde que não sejam ambíguos);
- `<imagem>` aceita `nome:tag` (coluna `IMAGE` do `docker images`) ou o **ID completo** mostrado na coluna `ID`. Um pedaço curto do ID de uma imagem pode ser lido como **nome** de imagem (veja o [diário de erros](DIARIO-DE-ERROS.md)).

## Sumário

1. [Instalação e informações](#1-instalação-e-informações)
2. [Imagens](#2-imagens)
3. [Containers: criar e executar](#3-containers-criar-e-executar)
4. [Containers: listar, parar e remover](#4-containers-listar-parar-e-remover)
5. [Limpeza e espaço em disco](#5-limpeza-e-espaço-em-disco)
6. [Opções mais usadas do docker run](#6-opções-mais-usadas-do-docker-run)
7. [Dentro do container](#7-dentro-do-container)
8. [Cuidados](#8-cuidados)

## 1. Instalação e informações

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker --version` | Mostra a versão da CLI do Docker | `docker --version` | Conferir a instalação |
| `docker compose version` | Mostra a versão do Docker Compose | `docker compose version` | Conferir se o Compose está instalado |
| `docker version` | Mostra as versões em duas partes: **`Client`** (a CLI, o comando `docker` da sua máquina) e **`Server`** (o Docker Engine, com a linha `Docker Desktop <versão>`) | `docker version` | Conferir se a CLI consegue falar com o Engine e saber a versão do Docker Desktop |

Como ler o `docker version`:

- a parte `Client` sempre aparece, porque é só o programa instalado no Windows;
- a parte `Server` só aparece se o daemon estiver rodando. Com o Docker Desktop fechado, a CLI mostra a parte `Client` e, no lugar da parte `Server`, um erro de conexão: é o sinal de que o problema está no Engine, e não na CLI;
- o `docker --version` mostra só a versão da CLI, sem consultar o Engine.

## 2. Imagens

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker images` | Lista as imagens que estão na máquina. Nesta instalação, as colunas são `IMAGE` (`nome:tag`), `ID`, `DISK USAGE`, `CONTENT SIZE` e `EXTRA` (a letra `U` indica imagem em uso, veja [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#6-imagem-em-uso-e-status-de-saída)) | `docker images` | Ver o que já foi baixado ou construído e o que está em uso |
| `docker build -t nome:tag .` | Constrói uma imagem a partir do `Dockerfile` da pasta atual. O `-t` dá o nome e a tag; o ponto no final é o *build context*, a pasta enviada ao Docker (veja [05-DOCKERFILE](05-DOCKERFILE.md#2-build-da-receita-à-imagem)) | `docker build -t devops-tools:1.0 .` | Criar a sua própria imagem. Execute na pasta onde está o `Dockerfile` e não esqueça o ponto |
| `docker pull` | Baixa uma imagem do registry sem criar container | `docker pull postgres:15-alpine` | Deixar a imagem pronta antes de usá-la |
| `docker rmi` | Remove uma ou mais imagens da máquina. Aceita várias imagens no mesmo comando, separadas por espaço | `docker rmi hello-world ubuntu:18.04` | Liberar espaço. Falha se algum container, mesmo parado, usar a imagem: remova o container antes |

## 3. Containers: criar e executar

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker run` | Cria **e** inicia um container novo a partir de uma imagem. Se a imagem não existir na máquina, baixa antes | `docker run hello-world` | Rodar algo pela primeira vez. Cada execução cria um container **novo** |
| `docker run --rm` | Igual ao `run`, mas remove o container quando ele termina | `docker run --rm hello-world` | Testes rápidos e programas que rodam e terminam, para não acumular containers parados |
| `docker run -it --rm` | Cria um container **interativo**: o seu terminal passa a ser o terminal do programa que roda dentro dele. Ao sair, o container é removido | `docker run -it --rm ubuntu:18.04 bash` | Explorar uma imagem por dentro, testar comandos Linux ou depurar |
| `docker run -v` | Cria um container com uma **pasta do Windows** ligada a uma pasta do container (*bind mount*): o que um lado grava, o outro vê | `docker run -it --rm -v ${PWD}:/work devops-tools:1.0` | Usar dentro do container arquivos da sua máquina, ou guardar na sua máquina o que o container produz |
| `docker start` | Inicia um container que já existe e está parado | `docker start asjcatalog-pg15` | Voltar a usar um container, com os dados que ele já tinha |
| `docker start -ai` | Inicia um container parado **e liga o seu terminal a ele**, como no `run -it` | `docker start -ai <container>` | Voltar a um container interativo (criado com `-it` e sem `--rm`) com os arquivos que ele já tinha |

O comando `docker run -it --rm ubuntu:18.04 bash`, parte por parte:

| Parte | O que faz |
| --- | --- |
| `-i` | *Interactive*: mantém a entrada do container aberta, para que o que você digita chegue ao programa |
| `-t` | *TTY*: cria um terminal dentro do container, com o *prompt* (`root@<id>:/#`) e a formatação de um terminal de verdade |
| `-it` | As duas opções juntas, a forma usual de abrir um terminal num container. Só com `-i`, os comandos funcionam, mas sem *prompt*; só com `-t`, o *prompt* aparece, mas o que você digita não chega ao programa |
| `--rm` | Remove o container quando o programa termina (no `exit`) |
| `ubuntu:18.04` | A imagem: Ubuntu na versão 18.04 |
| `bash` | O **programa** a executar dentro do container. Tudo o que vem **depois** da imagem é o comando do container, e não uma opção do Docker. Ele substitui o comando padrão da imagem |

O Ubuntu 18.04 já está fora do suporte padrão da Canonical: serve para praticar comandos, mas não deve ser base de imagens novas. Para isso, use uma versão com suporte, como a 24.04.

O comando `docker run -it --rm -v ${PWD}:/work devops-tools:1.0`, parte por parte. Execute-o no PowerShell, **dentro da pasta `devops-lab`**, porque é a pasta atual que aparece no container:

| Parte | O que faz |
| --- | --- |
| `-it --rm` | Terminal interativo, e o container é removido ao sair (veja a tabela anterior) |
| `-v ${PWD}:/work` | Liga uma pasta da sua máquina (à esquerda dos dois-pontos) a uma pasta do container (à direita). `${PWD}` é a **pasta atual** do PowerShell, e `/work` é a pasta de trabalho da imagem. Se o caminho tiver espaços, use aspas: `-v "${PWD}:/work"`. Mais detalhes em [06-DOCKER-VOLUMES](06-DOCKER-VOLUMES.md#3-volume-com-nome--bind-mount) |
| `devops-tools:1.0` | A imagem de ferramentas, criada com `docker build` (veja [05-DOCKERFILE](05-DOCKERFILE.md#exemplo-1-imagem-de-ferramentas-devops-tools10)) |
| (sem comando no fim) | Nenhum programa depois da imagem: vale o padrão dela, o `CMD ["bash"]` |

### `docker run` × `docker start`

| | `docker run` | `docker start` |
| --- | --- | --- |
| O que faz | **Cria** um container novo a partir de uma imagem e o inicia | **Inicia** um container que já existe |
| Recebe | Uma **imagem** | Um **container** (nome ou ID) |
| Arquivos | Começa limpo, só com o conteúdo da imagem | Continua com os arquivos que o container já tinha |
| Opções | Aceita `-it`, `-v`, `-p`, `-e`... | Usa as opções definidas quando o container foi criado; aceita só opções próprias, como `-a` e `-i` |

No `docker start -ai`:

- `-a` (*attach*): liga a **saída** do container ao seu terminal, para você ver o que o programa escreve;
- `-i` (*interactive*): liga a **entrada**, para o que você digita chegar ao programa.

Sem o `-ai`, o `docker start` inicia o container em segundo plano e devolve o terminal na hora. Um container criado com `--rm` não pode ser religado: ele foi apagado ao terminar.

## 4. Containers: listar, parar e remover

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker ps` | Lista **só** os containers **em execução** (status `Up`) | `docker ps` | Ver o que está rodando agora, com portas e nomes |
| `docker ps -a` | Lista **todos** os containers, inclusive os parados (`-a` = *all*), com o status `Exited (<código>)` | `docker ps -a` | Encontrar containers parados, como os do `hello-world` (`Exited (0)`), para religar (`docker start`) ou remover (`docker rm`) |
| `docker attach` | Liga o seu terminal a um container **em execução**, de volta ao programa principal dele | `docker attach <container>` | Voltar a um container de que você saiu com `Ctrl+P` `Ctrl+Q` (veja a [seção 7](#sair-do-container)). Depois do `attach`, tecle Enter para o *prompt* aparecer |
| `docker stop` | Para um container em execução, pedindo que o processo termine de forma limpa. Se o container foi criado com `--rm`, ele também é removido | `docker stop asjcatalog-pg15` | Desligar um container sem entrar nele |
| `docker rm` | Remove um ou mais containers parados. Aceita o nome do container, que aparece na coluna `NAMES` do `docker ps -a` (sem `--name`, o Docker inventa um nome no formato `adjetivo_sobrenome`) | `docker rm <nome-da-coluna-NAMES>` | Apagar containers que não serão mais usados. Um container em execução precisa ser parado antes (ou removido com `-f`, que força) |

## 5. Limpeza e espaço em disco

| Comando | O que faz | Exemplo | Quando usar |
| --- | --- | --- | --- |
| `docker system df` | Mostra quanto espaço imagens, containers, volumes e cache de build ocupam, e quanto pode ser liberado (`RECLAIMABLE`) | `docker system df` | Antes de limpar, para saber o que ocupa espaço |
| `docker system prune` | Remove **containers parados**, redes sem uso, imagens sem nome (*dangling*) e o cache de build. Pede confirmação | `docker system prune` | Faxina geral. Leia a [seção 8](#8-cuidados) antes |
| `docker image prune -a` | Remove **todas** as imagens que nenhum container usa (nem parado), e não só as sem nome. Pede confirmação. Sem o `-a`, remove só as imagens sem nome | `docker image prune -a` | Liberar o espaço das imagens antigas de uma vez. Leia a [seção 8](#8-cuidados) antes |

## 6. Opções mais usadas do docker run

As opções vêm **antes** do nome da imagem: `docker run [opções] <imagem> [comando]`. O que vier depois da imagem é o comando executado dentro do container.

| Opção | O que faz | Exemplo |
| --- | --- | --- |
| `--rm` | Remove o container quando ele termina | `docker run --rm hello-world` |
| `-i` | Mantém a entrada do container aberta (modo interativo) | Usada junto com `-t` |
| `-t` | Cria um terminal dentro do container | Usada junto com `-i` |
| `-it` | Abre um terminal interativo no container | `docker run -it --rm ubuntu:18.04 bash` |
| `-v origem:destino` | Liga uma pasta da sua máquina (ou um volume) a uma pasta do container | `docker run -it --rm -v ${PWD}:/work devops-tools:1.0` |

As demais opções (`-d`, `-p`, `--name` e `-e`) estão explicadas no exemplo do PostgreSQL, em [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md#2-o-comando-parte-por-parte), e entram nesta tabela quando forem praticadas.

## 7. Dentro do container

Depois do `docker run -it --rm ubuntu:18.04 bash` (seção 3), o terminal mostra o *prompt* do container, e os comandos são do **bash do Linux**, e não do PowerShell:

| Comando | O que faz | O que mostra no container |
| --- | --- | --- |
| `cat /etc/os-release` | Mostra o conteúdo do arquivo com a identificação do sistema operacional | Que o sistema é o Ubuntu 18.04, embora a sua máquina seja Windows: o container tem o próprio sistema de arquivos, vindo da imagem |
| `ls /` | Lista as pastas da raiz (`/`) do sistema de arquivos | As pastas padrão do Linux (`bin`, `etc`, `home`, `root`, `usr`, `var`...), que pertencem ao container |
| `whoami` | Mostra o usuário atual | `root`: por padrão, o programa do container roda como administrador. Por isso, nas imagens da aplicação, a boa prática é criar um usuário sem privilégios (assunto do [05-DOCKERFILE](05-DOCKERFILE.md)) |
| `hostname` | Mostra o nome da máquina | Um código de 12 caracteres: por padrão, o nome da máquina dentro do container é o início do ID do container, o mesmo que aparece no `docker ps` |
| `exit` | Encerra o `bash` | Como o `bash` era o programa principal do container, o container termina junto, e o `--rm` o remove. O terminal volta a ser o PowerShell |

Testes feitos dentro do container da imagem `devops-tools:1.0`, para conferir as ferramentas instaladas:

| Comando | O que faz | O que confere |
| --- | --- | --- |
| `aws --version` | Mostra a versão da AWS CLI | Que a AWS CLI v2 foi instalada. A saída também mostra o sistema e o kernel (`Linux/...-microsoft-standard-WSL2`), explicado em [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#na-prática-o-container-usa-o-kernel-da-máquina) |
| `ping -c 3 google.com` | Envia 3 pacotes de teste a um endereço e mostra o tempo de resposta | Que o container tem acesso à rede e resolve nomes. O `-c 3` (*count*) limita a 3 pacotes: **sem ele, o `ping` do Linux não para sozinho**, e é preciso interromper com `Ctrl+C` (diferente do `ping` do Windows, que para depois de 4) |
| `ssh -V` | Mostra a versão do cliente SSH (o `V` é maiúsculo) | Que o `openssh-client` foi instalado |
| `vim --version` | Mostra a versão do editor e os recursos compilados | Que o `vim` foi instalado |
| `ls` | Lista os arquivos da pasta atual | Que o container começa em `/work` (o `WORKDIR` da imagem) e que, com `-v ${PWD}:/work`, os arquivos da pasta do Windows aparecem ali |

### Sair do container

| Forma | O que acontece com o programa principal | O que acontece com o container | Como voltar |
| --- | --- | --- | --- |
| `exit` | O `bash` termina | **Para**. Se foi criado com `--rm`, também é **apagado** | Sem `--rm`: `docker start -ai <container>`. Com `--rm`: não há como; crie outro com `docker run` |
| `Ctrl+D` | Igual ao `exit`: avisa ao `bash` que a entrada acabou, e ele termina | Igual ao `exit` | Igual ao `exit` |
| `Ctrl+P` seguido de `Ctrl+Q` | **Continua rodando**: você só desliga o seu terminal dele (*detach*) | **Continua rodando** em segundo plano e aparece no `docker ps` | `docker attach <container>` |

Depois de sair com `Ctrl+P` `Ctrl+Q`, o container continua ligado até alguém pará-lo:

- para voltar a ele: `docker attach <container>`;
- para pará-lo sem entrar: `docker stop <container>` (com `--rm`, ele também é apagado).

A sequência `Ctrl+P` `Ctrl+Q` só funciona em containers iniciados com `-it`. Em alguns terminais, o `Ctrl+P` é capturado pelo próprio programa antes de chegar ao Docker: no terminal integrado do VS Code, por exemplo, ele pode abrir a busca de arquivos. Se isso acontecer, a alternativa é usar o PowerShell fora do VS Code (ou o Windows Terminal).

## 8. Cuidados

- **`docker system prune` apaga containers parados.** Um container parado pode ter dados que você ainda quer (por exemplo, um banco de testes criado sem volume). Antes de rodar, confira com `docker ps -a`. O `prune` simples **não** remove volumes; com `--volumes`, remove também os volumes sem uso, e os dados de bancos podem ser perdidos.
- **`docker image prune -a` apaga todas as imagens sem container.** Qualquer imagem que nenhum container use, mesmo uma que você baixou de propósito e ainda vai usar, é removida e terá de ser baixada de novo (o que custa tempo e consome o limite de downloads do Docker Hub). Antes de rodar, confira com `docker images`: só as imagens com `U` na coluna `EXTRA` ficam.
- **`docker run` sempre cria um container novo.** Para voltar a um container que já existe, use `docker start`. Rodar `docker run` de novo com o mesmo `--name` dá erro de nome em uso.
- **`docker rmi` não apaga imagem em uso.** Remova antes os containers que usam a imagem (`docker ps -a` mostra a coluna `IMAGE`). Veja o [diário de erros](DIARIO-DE-ERROS.md).
- **Para remover uma imagem, prefira `nome:tag`.** Um pedaço curto do ID pode ser lido como nome de imagem e dar `No such image` (veja o [diário de erros](DIARIO-DE-ERROS.md)).

> **No ASJCatalog**
>
> Os nomes de container dos exemplos (`asjcatalog-pg15`) seguem o padrão `asjcatalog-<serviço>`, que será usado em todo o capítulo. O `docker build` já foi praticado com a imagem de ferramentas, fora do projeto; a imagem da API do ASJCatalog será construída na etapa do Dockerfile do projeto. Os comandos de publicação (`docker tag` e `docker push`) entram aqui quando forem estudados, em [07-DOCKER-HUB](07-DOCKER-HUB.md).

---

⬅️ Anterior: [Fundamentos do Docker](02-DOCKER-FUNDAMENTOS.md) · [🏠 Índice DevOps](README.md) · Próximo: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) ➡️
