# 11 · CI com GitHub Actions

⬅️ Anterior: [AWS: implantação manual](10-AWS-DEPLOY-MANUAL.md) · [🏠 Índice DevOps](README.md) · Próximo: [CD: homologação e deploy](12-CD-HOMOLOGACAO-DEPLOY.md) ➡️

Integração contínua (CI): como o GitHub Actions compila, testa e gera a imagem a cada mudança.

> **Planejado.** Só a estrutura; o conteúdo será escrito na Parte 3 do capítulo.

## Tópicos previstos

1. Conceitos: workflow, evento, job, step, runner e action
2. O workflow atual do projeto
3. Cache de dependências do Maven
4. Artefatos: relatórios de teste e de cobertura
5. Publicação automática do relatório do JaCoCo e badge de cobertura
6. Build e publicação da imagem Docker
7. Migrations testadas num PostgreSQL real (#19)

> **No ASJCatalog**
>
> O workflow atual está em [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml): roda `./mvnw -B verify` em todo push e Pull Request para a `develop`. A evolução dele será definida na Parte 3.

---

⬅️ Anterior: [AWS: implantação manual](10-AWS-DEPLOY-MANUAL.md) · [🏠 Índice DevOps](README.md) · Próximo: [CD: homologação e deploy](12-CD-HOMOLOGACAO-DEPLOY.md) ➡️
