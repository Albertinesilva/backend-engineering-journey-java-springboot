# 05 · Dockerfile

⬅️ Anterior: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Volumes](06-DOCKER-VOLUMES.md) ➡️

O que é o Dockerfile, as instruções mais usadas e a análise de exemplos, do mais simples ao de uma aplicação Java.

> **Em andamento.** O primeiro exemplo (a imagem de ferramentas `devops-tools:1.0`) já foi praticado; os demais tópicos serão preenchidos durante o estudo.

## Sumário

1. [O que é o Dockerfile](#1-o-que-é-o-dockerfile)
2. [Build: da receita à imagem](#2-build-da-receita-à-imagem)
3. [Instruções mais usadas](#3-instruções-mais-usadas)
4. [Camadas e cache de build](#4-camadas-e-cache-de-build)
5. [Exemplos analisados, do mais simples ao de uma aplicação Java](#5-exemplos-analisados-do-mais-simples-ao-de-uma-aplicação-java)
6. [O arquivo .dockerignore](#6-o-arquivo-dockerignore)
7. [Boas práticas](#7-boas-práticas)

## 1. O que é o Dockerfile

O **Dockerfile** é um arquivo de texto, chamado exatamente `Dockerfile` (sem extensão), com a **receita** de uma imagem: a imagem de partida, os comandos que instalam e configuram o que for preciso e o programa que o container vai rodar.

Cada linha começa com uma **instrução** em maiúsculas (`FROM`, `RUN`, `WORKDIR`...), seguida dos argumentos dela. Linhas que começam com `#` são comentários. Uma linha longa pode continuar na seguinte com uma barra invertida (`\`) no fim.

Com o Dockerfile, a imagem deixa de ser algo montado "na mão" dentro de um container: qualquer pessoa gera a mesma imagem a partir do mesmo arquivo, e o arquivo pode ser versionado no Git.

## 2. Build: da receita à imagem

O comando `docker build` lê o Dockerfile e gera a imagem. No PowerShell, **dentro da pasta onde está o Dockerfile**:

```powershell
docker build -t devops-tools:1.0 .
```

| Parte | O que faz |
| --- | --- |
| `docker build` | Constrói uma imagem a partir de um Dockerfile |
| `-t devops-tools:1.0` | *Tag*: dá à imagem o nome `devops-tools` e a tag `1.0`. Sem o `-t`, a imagem fica sem nome (aparece só pelo ID) |
| `.` | O **build context** (contexto de build): a pasta cujos arquivos são enviados ao Docker para o build. O ponto significa "a pasta atual". Por padrão, o Docker também procura o `Dockerfile` nessa pasta. **Não esqueça o ponto**: sem ele, o comando dá erro |

### Convenção de nome e tag

| Parte | Regra | Exemplo |
| --- | --- | --- |
| Nome | Descreve **o que a imagem é**, em minúsculas e com hífen | `devops-tools` |
| Tag | É a **versão** da imagem | `1.0`, `1.1`, `2.0` |

Uma forma simples de numerar as versões:

- `1.0` → `1.1`: mudança pequena e compatível, como acrescentar uma ferramenta;
- `1.x` → `2.0`: mudança grande, que pode quebrar quem usa a imagem, como trocar a imagem base.

**Evite a tag `latest`.** Ela é só um nome, e não significa "a versão mais nova": é a tag que o Docker usa quando nenhuma é informada. Com `latest`, não dá para saber qual versão está rodando, nem voltar para a anterior. O motivo é o mesmo explicado para as imagens do PostgreSQL em [04-DOCKER-CONTAINER-POSTGRES](04-DOCKER-CONTAINER-POSTGRES.md#4-por-que-não-usar-latest).

**Por que `devops-tools`, e não o nome de um projeto?** A imagem é uma **caixa de ferramentas reutilizável**: AWS CLI, SSH, `curl`, `ping` e `vim` servem para qualquer projeto, e não só para o ASJCatalog. Um nome ligado a um projeto daria a entender que a imagem só serve para ele, e induziria a criar uma cópia por projeto. A regra geral é que o nome diga **o que a imagem contém ou faz**.

## 3. Instruções mais usadas

Instruções já praticadas:

| Instrução | O que faz | Exemplo |
| --- | --- | --- |
| `FROM` | Define a **imagem base**, o ponto de partida. É a primeira instrução do Dockerfile | `FROM ubuntu:24.04` |
| `RUN` | Executa um comando **durante o build** e grava o resultado como uma nova camada da imagem | `RUN apt-get update && apt-get install -y curl` |
| `WORKDIR` | Define a pasta de trabalho para as instruções seguintes e para o container. Cria a pasta se ela não existir | `WORKDIR /work` |
| `CMD` | Define o **comando padrão** do container, executado quando ele inicia. Não roda no build. É substituído pelo comando passado depois da imagem no `docker run` | `CMD ["bash"]` |

### WORKDIR × VOLUME

As duas instruções falam de pastas, mas fazem coisas diferentes:

| | `WORKDIR` | `VOLUME` |
| --- | --- | --- |
| O que faz | Define **em que pasta** o container começa (e onde rodam os `RUN`, `COPY` e `CMD` seguintes) | Declara uma pasta cujos dados devem ficar **fora** da camada de escrita do container, num volume |
| Efeito no `docker run` | O terminal abre em `/work` (`root@<id>:/work#`) | Se nenhum `-v` for informado para essa pasta, o Docker cria um **volume anônimo** a cada container |
| Liga a uma pasta do Windows? | Não | Não. A ligação com uma pasta da sua máquina é feita no `docker run`, com `-v` (veja [06-DOCKER-VOLUMES](06-DOCKER-VOLUMES.md)) |

A imagem `devops-tools` usa só `WORKDIR /work`: o container começa em `/work`, e a pasta do Windows é ligada a ela no `docker run`, com `-v ${PWD}:/work`. Um `VOLUME /work` não seria necessário e criaria volumes anônimos sempre que o container rodasse sem `-v`.

> A preencher durante o estudo: `COPY`, `ADD`, `ENV`, `ARG`, `EXPOSE`, `USER`, `ENTRYPOINT`, `LABEL` e `HEALTHCHECK`, com a diferença entre `ENTRYPOINT` e `CMD`.

## 4. Camadas e cache de build

Cada `RUN` (e também cada `COPY` e `ADD`) gera uma **camada** da imagem. No build seguinte, o Docker reaproveita (usa do **cache**) as camadas cujas instruções não mudaram, e por isso o segundo build costuma ser bem mais rápido.

Duas consequências aparecem no exemplo `devops-tools` (seção 5):

- **Apagar arquivos numa camada posterior não diminui a imagem.** As camadas anteriores continuam guardadas. Por isso, a limpeza (`rm -rf /var/lib/apt/lists/*`) fica no **mesmo** `RUN` que criou os arquivos;
- **O cache pode guardar informação velha.** Se o `apt-get update` ficasse num `RUN` separado, a camada dele seria reaproveitada do cache por semanas, com a lista de pacotes antiga, enquanto o `RUN` do `install` mudasse. O resultado são versões antigas ou erros de pacote não encontrado. Com `update` e `install` no mesmo `RUN`, qualquer mudança na lista de pacotes refaz os dois juntos.

> A preencher durante o estudo: a ordem das instruções para aproveitar melhor o cache.

## 5. Exemplos analisados, do mais simples ao de uma aplicação Java

### Exemplo 1: imagem de ferramentas `devops-tools:1.0`

Imagem praticada numa pasta de laboratório chamada `devops-lab`, fora do repositório do projeto. Ela reúne as ferramentas de linha de comando usadas no capítulo (AWS CLI, SSH, `curl`, `ping` e `vim`), sem instalar nada no Windows.

```dockerfile
FROM ubuntu:24.04

# Atualiza a lista de pacotes e instala as ferramentas numa única camada,
# apagando a lista no final para a imagem ficar menor
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
       ca-certificates curl unzip iputils-ping vim openssh-client \
  && rm -rf /var/lib/apt/lists/*

# Instala a AWS CLI v2 e apaga os arquivos de instalação
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip \
  && unzip awscliv2.zip \
  && ./aws/install \
  && rm -rf aws awscliv2.zip

WORKDIR /work

CMD ["bash"]
```

Linha por linha:

| Linha | O que faz e por quê |
| --- | --- |
| `FROM ubuntu:24.04` | Parte do Ubuntu 24.04, uma versão LTS (*Long Term Support*, com suporte longo) e com versão fixa na tag, e não `latest` |
| `RUN apt-get update` | Baixa a lista atualizada de pacotes disponíveis. A imagem base vem **sem** essa lista, então sem o `update` o `install` não encontra os pacotes |
| `&& apt-get install -y` | Instala os pacotes. O `&&` só executa o comando seguinte se o anterior deu certo, e o `-y` responde "sim" às perguntas, porque não há ninguém para responder durante o build |
| `--no-install-recommends` | Instala só o necessário para cada pacote, sem os pacotes "recomendados" (opcionais). A imagem fica menor. Em troca, o que for preciso tem de ser pedido explicitamente, como o `ca-certificates` |
| `ca-certificates` | Certificados das autoridades certificadoras. Sem eles, o `curl` não consegue validar conexões HTTPS, como o download da AWS CLI. Sem o `--no-install-recommends`, ele viria como recomendado do `curl`; com a opção, precisa ser pedido |
| `curl` | Faz requisições HTTP pelo terminal. Aqui baixa a AWS CLI e serve para testar APIs |
| `unzip` | Descompacta o arquivo `.zip` da AWS CLI |
| `iputils-ping` | Pacote que fornece o comando `ping`, para testar se uma máquina responde na rede |
| `vim` | Editor de texto no terminal, para editar arquivos dentro do container |
| `openssh-client` | Fornece o comando `ssh`, para se conectar a servidores remotos (veja abaixo) |
| `&& rm -rf /var/lib/apt/lists/*` | Apaga a lista de pacotes baixada pelo `update`, que só servia para a instalação. Precisa estar no **mesmo** `RUN` para diminuir a imagem (seção 4) |
| `RUN curl ... -o awscliv2.zip` | Baixa o instalador oficial da AWS CLI v2 para Linux em processador x86_64 (Intel/AMD). Em processadores ARM, o arquivo é outro (`aarch64`) |
| `&& unzip awscliv2.zip` | Descompacta o instalador na pasta `aws` |
| `&& ./aws/install` | Executa o instalador, que coloca o comando `aws` no sistema |
| `&& rm -rf aws awscliv2.zip` | Apaga o `.zip` e a pasta descompactada, que não servem mais, no mesmo `RUN` |
| `WORKDIR /work` | Cria a pasta `/work` e faz o container começar nela. É o ponto onde a pasta do Windows será ligada com `-v` (seção 3) |
| `CMD ["bash"]` | O programa principal do container: o `bash`. Na forma de lista (`["bash"]`, chamada *exec form*), o programa roda diretamente, sem um shell intermediário |

**Por que `update` e `install` no mesmo `RUN`?** Pelos dois motivos da seção 4: evita que o cache reaproveite uma lista de pacotes velha e permite apagar a lista na mesma camada, deixando a imagem menor.

**Por que `openssh-client`, e não `openssh-server`?**

| | `openssh-client` | `openssh-server` |
| --- | --- | --- |
| Papel | Quem **inicia** a conexão: o comando `ssh` | Quem **recebe** a conexão: o serviço `sshd`, que fica esperando na porta 22 |
| Uso aqui | Conectar do container a um servidor remoto (por exemplo, uma máquina na nuvem) | Nenhum: ninguém precisa entrar **neste** container por SSH. Para entrar num container, existe o próprio Docker (`docker run -it`, `docker attach`, `docker exec`) |

O pacote `openssh-server` instala o cliente como dependência, então "funcionaria" para usar o `ssh`. Mas ele também instala e prepara um serviço que abre uma **porta de entrada** desnecessária. A regra é instalar só o que a imagem precisa: cada programa a mais é mais espaço ocupado e mais coisa que pode ter uma falha de segurança.

**Como usar.** No PowerShell, **dentro da pasta `devops-lab`** (onde está o Dockerfile):

```powershell
docker build -t devops-tools:1.0 .
docker run -it --rm -v ${PWD}:/work devops-tools:1.0
```

- `${PWD}` é a pasta atual do PowerShell. Por isso o comando deve ser executado dentro da `devops-lab`: é ela que aparece em `/work` dentro do container. Se o caminho da pasta tiver espaços, use aspas: `-v "${PWD}:/work"`;
- como o `CMD` é o `bash`, o terminal abre direto no *prompt* do container, em `/work`;
- os testes feitos dentro do container e as formas de sair estão em [03-DOCKER-COMANDOS](03-DOCKER-COMANDOS.md#7-dentro-do-container).

> A preencher durante o estudo: exemplos de uma aplicação Java (jar gerado antes do build e build em várias fases).

## 6. O arquivo .dockerignore

> A preencher: o que fica fora do *build context* e por quê.

## 7. Boas práticas

Já aplicadas no exemplo `devops-tools`:

- imagem base com **versão fixa** (`ubuntu:24.04`), e não `latest`;
- só os pacotes necessários (`--no-install-recommends`, `openssh-client` em vez de `openssh-server`);
- limpeza no mesmo `RUN` que criou os arquivos;
- nome que descreve a imagem e tag com a versão.

> A preencher durante o estudo: imagem base mínima, usuário sem privilégios (a `devops-tools` roda como `root`, o que é aceitável para uma caixa de ferramentas local, mas não para a imagem de uma aplicação) e segredos fora da imagem.

> **No ASJCatalog**
>
> O projeto ainda não tem Dockerfile. Ele será criado em `backend/`, junto com o `backend/.dockerignore`, porque o *build context* é o projeto Maven. As decisões (imagem base, build em várias fases, usuário sem privilégios e health check) serão tomadas e registradas nesta etapa. A imagem `devops-tools` não faz parte do projeto: é uma ferramenta de estudo, e o Dockerfile dela fica fora do repositório.

---

⬅️ Anterior: [Container do PostgreSQL](04-DOCKER-CONTAINER-POSTGRES.md) · [🏠 Índice DevOps](README.md) · Próximo: [Volumes](06-DOCKER-VOLUMES.md) ➡️
