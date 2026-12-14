# 08 · Docker Compose

⬅️ Anterior: [Docker Hub](07-DOCKER-HUB.md) · [🏠 Índice DevOps](README.md) · Próximo: [AWS: conta e custos](09-AWS-CONTA-E-CUSTOS.md) ➡️

Como descrever vários containers num único arquivo e subir a aplicação e o banco com um comando.

> **Planejado.** Só a estrutura; o conteúdo será escrito na etapa do Docker Compose.

## Tópicos previstos

1. O que o Compose resolve em relação a vários `docker run`
2. Estrutura do arquivo `compose.yaml`: serviços, portas, variáveis, volumes e redes
3. Variáveis de ambiente e o arquivo `.env` (fora do Git)
4. Ordem de subida e health check do banco (`depends_on`)
5. Comandos: `docker compose up`, `down`, `ps`, `logs` e `exec`
6. A API e o PostgreSQL 15 juntos

> **No ASJCatalog**
>
> A definição do compose do projeto (local do arquivo, perfil, portas e variáveis) será feita nesta etapa.

---

⬅️ Anterior: [Docker Hub](07-DOCKER-HUB.md) · [🏠 Índice DevOps](README.md) · Próximo: [AWS: conta e custos](09-AWS-CONTA-E-CUSTOS.md) ➡️
