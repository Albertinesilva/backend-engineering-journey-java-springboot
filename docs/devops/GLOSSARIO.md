# Glossário

[🏠 Índice DevOps](README.md)

Termos técnicos do capítulo, em ordem alfabética. Cada termo novo entra aqui na primeira vez que aparece nos estudos.

| Termo | Significado | Onde aparece |
| --- | --- | --- |
| **Backend WSL 2** | Modo em que o Docker Desktop roda o Docker Engine dentro de uma máquina Linux leve do WSL 2 | [01](01-DOCKER-INSTALACAO.md#3-o-backend-wsl-2) |
| **Camada (*layer*)** | Cada parte empilhada que forma uma imagem. Camadas iguais são reaproveitadas entre imagens e entre builds | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **CLI** | *Command-line interface*: programa usado pelo terminal. A CLI do Docker é o comando `docker` | [01](01-DOCKER-INSTALACAO.md#1-o-que-é-o-docker-desktop) |
| **Container** | Instância em execução (ou parada) de uma imagem: um processo isolado, com sistema de arquivos, rede e processos próprios | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **Daemon (Docker Engine)** | Serviço que roda em segundo plano e faz o trabalho do Docker: baixa imagens e cria, inicia e para containers | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **Dangling image** | Imagem sem nome nem tag (aparece como `<none>`), em geral sobra de builds antigos. O `docker system prune` remove | [03](03-DOCKER-COMANDOS.md#5-limpeza-e-espaço-em-disco) |
| **Detached (`-d`)** | Modo em que o container roda em segundo plano, sem prender o terminal | [04](04-DOCKER-CONTAINER-POSTGRES.md#2-o-comando-parte-por-parte) |
| **Docker Compose** | Ferramenta para descrever e rodar vários containers a partir de um arquivo | [08](08-DOCKER-COMPOSE.md) |
| **Docker Desktop** | Aplicativo que instala e gerencia o Docker no Windows e no macOS | [01](01-DOCKER-INSTALACAO.md#1-o-que-é-o-docker-desktop) |
| **Docker Hub** | Registry público padrão do Docker | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **Imagem** | Modelo somente leitura, formado por camadas, a partir do qual os containers são criados | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **Kernel** | Núcleo do sistema operacional. Os containers Linux usam o kernel do Linux do hospedeiro | [01](01-DOCKER-INSTALACAO.md#3-o-backend-wsl-2) |
| **Publicar porta (`-p`)** | Ligar uma porta da sua máquina a uma porta do container, no formato `máquina:container` | [04](04-DOCKER-CONTAINER-POSTGRES.md#2-o-comando-parte-por-parte) |
| **Pull** | Baixar uma imagem de um registry | [02](02-DOCKER-FUNDAMENTOS.md#4-o-que-o-hello-world-ensina) |
| **Registry** | Servidor que guarda e distribui imagens | [02](02-DOCKER-FUNDAMENTOS.md#3-as-peças-do-docker) |
| **Tag** | Rótulo que identifica uma variante de uma imagem, depois dos dois-pontos (`postgres:15-alpine`). Sem tag, o Docker usa `latest` | [04](04-DOCKER-CONTAINER-POSTGRES.md#3-como-ler-as-tags-de-uma-imagem) |
| **Volume** | Área de armazenamento gerenciada pelo Docker, fora do container, para que os dados sobrevivam à remoção dele | [06](06-DOCKER-VOLUMES.md) |
| **WSL 2** | *Windows Subsystem for Linux*, versão 2: recurso do Windows que roda um kernel Linux numa máquina virtual leve | [01](01-DOCKER-INSTALACAO.md#3-o-backend-wsl-2) |

---

[🏠 Índice DevOps](README.md)
