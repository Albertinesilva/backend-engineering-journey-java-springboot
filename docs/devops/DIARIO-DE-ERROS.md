# Diário de erros

[🏠 Índice DevOps](README.md)

Erros encontrados durante o estudo, com a causa, a solução e a lição. Um erro registrado com a mensagem exata é encontrado depois por busca, e a lição evita que ele se repita.

Nunca registre aqui senhas, tokens ou outros segredos: troque-os por `<senha>` ou `<token>` antes de colar um comando ou uma mensagem.

## Modelo de registro

Copie o bloco abaixo para o fim da seção "Registros", do mais antigo para o mais recente:

```markdown
### AAAA-MM-DD · Título curto do erro

| Campo | Registro |
| --- | --- |
| Data | AAAA-MM-DD |
| O que eu fazia | O objetivo naquele momento |
| Comando | `o comando exato` |
| Erro exato | `a mensagem de erro, copiada do terminal` |
| Causa | Por que o erro aconteceu |
| Solução | O que resolveu |
| Lição | O que fazer diferente da próxima vez |
```

## Registros

### 2026-12-15 · `docker rmi` com o começo do ID: "No such image"

| Campo | Registro |
| --- | --- |
| Data | 2026-12-15 |
| O que eu fazia | Remover uma imagem pelo começo do ID, como se faz com containers |
| Comando | `docker rmi aab` |
| Erro exato | `No such image: aab:latest` |
| Causa | `aab` também é um nome válido de imagem. O Docker leu o argumento como **nome** e, como nenhuma tag foi informada, completou com `latest`: procurou a imagem `aab:latest`, que não existe. Neste ambiente (Docker Engine 29, com o armazenamento de imagens do containerd), o pedaço curto do ID não foi reconhecido como ID |
| Solução | Usar o nome com a tag, como aparece na coluna `IMAGE` do `docker images` (por exemplo, `docker rmi ubuntu:18.04`), ou o ID completo da coluna `ID` |
| Lição | Para imagens, usar sempre `nome:tag`. O `:latest` na mensagem é a pista de que o Docker entendeu o argumento como nome, e não como ID |

### 2026-12-15 · Imagem em uso (`U`) não pode ser removida

| Campo | Registro |
| --- | --- |
| Data | 2026-12-15 |
| O que eu fazia | Remover uma imagem que aparecia com `U` na coluna `EXTRA` do `docker images` |
| Comando | `docker rmi <imagem>` |
| Erro exato | Não registrado no momento. O Docker recusa a remoção com um erro de conflito (`conflict`) que cita o container que usa a imagem. Na próxima vez, copie o texto do terminal |
| Causa | Um container, mesmo **parado**, depende das camadas da imagem de onde foi criado (pode voltar a rodar com `docker start`). Enquanto ele existir, a imagem fica marcada como em uso (`U`, *In Use*) e não pode ser apagada |
| Solução | Achar o container com `docker ps -a` (coluna `IMAGE`), removê-lo com `docker rm <nome-ou-id>` e, depois, remover a imagem com `docker rmi <nome:tag>` |
| Lição | A ordem é sempre container primeiro, imagem depois. Para testes rápidos, usar `docker run --rm`, que não deixa container parado prendendo a imagem. Explicação em [02-DOCKER-FUNDAMENTOS](02-DOCKER-FUNDAMENTOS.md#6-imagem-em-uso-e-status-de-saída) |

### 2026-12-15 · `docker inspect` com o ID digitado errado: "no such object"

| Campo | Registro |
| --- | --- |
| Data | 2026-12-15 |
| O que eu fazia | Inspecionar um container pelo começo do ID |
| Comando | `docker inspect 339` |
| Erro exato | `error: no such object: 339` |
| Causa | Erro de digitação no início do ID: o ID do container começava com `399`, e não com `339`. Nenhum objeto do Docker (container, imagem ou volume) tinha um ID ou nome começando com `339` |
| Solução | Usar o início certo do ID (`399`) ou, melhor, o nome do container |
| Lição | Preferir o **nome** do container (coluna `NAMES` do `docker ps -a`), que é mais fácil de ler e de digitar que o ID. Ver a [dica da tecla Tab](03-DOCKER-COMANDOS.md#10-dica-completar-com-a-tecla-tab) |

### 2026-12-15 · `docker volume inspec`: "unknown command"

| Campo | Registro |
| --- | --- |
| Data | 2026-12-15 |
| O que eu fazia | Ver os detalhes de um volume |
| Comando | `docker volume inspec <volume>` |
| Erro exato | `docker: unknown command: docker volume inspec` |
| Causa | Erro de digitação no subcomando: faltou o `t` de `inspect` |
| Solução | Digitar o subcomando completo: `docker volume inspect <volume>` |
| Lição | Usar a tecla **Tab** para completar comandos e nomes. No PowerShell, completar subcomandos do Docker exige carregar o autocompletar do Docker (veja a [dica da tecla Tab](03-DOCKER-COMANDOS.md#10-dica-completar-com-a-tecla-tab)) |

### 2026-12-15 · `docker push` com nome diferente do `docker tag`: "tag does not exist"

| Campo | Registro |
| --- | --- |
| Data | 2026-12-15 |
| O que eu fazia | Publicar a imagem de ferramentas no Docker Hub |
| Comando | `docker push albertinesilva/devops-tools:1.0` |
| Erro exato | `tag does not exist: albertinesilva/devops-tools:1.0` |
| Causa | O `docker tag` tinha sido feito com outro usuário (`albertsilva/devops-tools:1.0`). O nome do `push` não existia na máquina, porque o `push` procura a imagem **pelo nome exato** |
| Solução | Criar o nome com o usuário correto, `docker tag devops-tools:1.0 albertinesilva/devops-tools:1.0`, e remover o nome errado com `docker rmi albertsilva/devops-tools:1.0`. Esse `rmi` remove **só o nome**: a resposta é `Untagged`, e a imagem continua existindo com os outros nomes |
| Lição | O nome no `docker push` precisa ser **exatamente igual** ao criado no `docker tag`, a começar pelo usuário do Docker Hub. Antes do `push`, conferir o nome no `docker images`. Explicação em [07-DOCKER-HUB](07-DOCKER-HUB.md#4-docker-tag-dar-o-nome-de-publicação) |

---

[🏠 Índice DevOps](README.md)
