# CLAUDE.md — ASJCatalog (backend)

Este arquivo dá ao Claude Code o contexto e as regras do projeto. Ele é versionado e vale para qualquer pessoa que use a ferramenta neste repositório. Leia-o inteiro antes de qualquer tarefa e siga as regras mesmo que o pedido não as repita.

Ele é um **mapa**: traz só as regras e os fatos que valem para toda tarefa. Os detalhes ficam nos guias listados na [seção 13](#13-índice-da-documentação).

---

## 1. O projeto

- **ASJCatalog**: API REST de um catálogo de produtos, em Java e Spring Boot. O nome vem das iniciais de **Albert Silva de Jesus**.
- Nasceu da base do **DSCatalog**, do curso DevSuperior, e evoluiu de forma independente; hoje é praticamente outro projeto.
- **Open source e sem fins comerciais**: laboratório de aprendizado, fonte de consulta futura e material para ajudar desenvolvedores júnior.
- A evolução é contada em **capítulos**, um por branch, cada um publicado no LinkedIn.
- Frontend independente, em outro repositório: https://github.com/Albertinesilva/asjcatalog-frontend (documentação própria em [`docs/`](https://github.com/Albertinesilva/asjcatalog-frontend/tree/main/docs)).
- O projeto **recebe contribuições externas por Pull Request** (por exemplo, o #42). O guia de contribuição e os modelos de issue e de PR ficam na branch `main`: [`CONTRIBUTING.md`](https://github.com/Albertinesilva/backend-engineering-journey-java-springboot/blob/main/CONTRIBUTING.md), `CODE_OF_CONDUCT.md` e `.github/`.

## 2. Repositório e pastas

- GitHub: `Albertinesilva/backend-engineering-journey-java-springboot`
- Os caminhos deste arquivo partem da **raiz do repositório clonado**: a pasta criada pelo `git clone` (por exemplo, `backend-engineering-journey-java-springboot/`).

```
<raiz do repositório>/          ← comandos Git aqui
├── README.md                   ← README do capítulo (na main, página de entrada)
├── LICENSE                     ← MIT
├── CLAUDE.md
├── .github/workflows/ci.yml    ← pipeline de CI (seção 5)
├── docs/                       ← documentação técnica
│   ├── HOME.md                 ← índice
│   ├── REFERENCES.md
│   ├── SECURITY-CONTRACT.md
│   ├── guides/*.md             ← guias técnicos
│   ├── devops/*.md             ← estudo de DevOps do capítulo 06 (Docker, AWS, CI/CD)
│   ├── audits/*.md             ← registros históricos (não alterar)
│   └── assets/imgs/
└── backend/                    ← projeto Maven: comandos Maven aqui
    ├── pom.xml
    ├── mvnw / mvnw.cmd
    └── src/main/{java,resources}, src/test/java
```

- **Comandos do Maven**: sempre dentro de `backend/`, com o wrapper (`./mvnw` ou `.\mvnw`), nunca `mvn`.
- **Comandos do Git**: sempre na raiz. `git add .` dentro de `backend/` deixa de fora `docs/` e o `README.md`.
- Pacote base: `com.albertsilva.dev.asjcatalog`.

## 3. Stack

- Java 17, Spring Boot 3.5, Maven Wrapper.
- Spring Data JPA com Hibernate 6.6; PostgreSQL (`dev` e `prod`); H2 (só no perfil `test`).
- Flyway 11.7, com migrations em `backend/src/main/resources/db/migration/{schema,reference,data}`.
- Spring Security 6.5, Spring Authorization Server 1.5 e Resource Server: JWT (RS256), `grant_type=password` customizado, refresh token com rotação, roles `ROLE_OPERATOR` e `ROLE_ADMIN`.
- Bean Validation com validadores customizados.
- Internacionalização: `messages_pt_BR`, `messages_en` e `messages_es`, configurada em `config/i18n/MessageSourceConfig.java`.
- Spring Mail com Thymeleaf. O envio é síncrono: os métodos têm `@Async`, mas o projeto não tem `@EnableAsync`.
- springdoc-openapi 2.8: Swagger em `/docs-asjcatalog.html` (perfis `dev` e `test`).
- Spring Boot DevTools: reinicia a aplicação quando o código muda, e **cada reinício invalida todos os tokens**, porque a chave RSA e as autorizações ficam só em memória.
- Testes: JUnit 5, Mockito, MockMvc e AssertJ; Surefire e Failsafe; JaCoCo 0.8.
- As versões exatas estão no `backend/pom.xml` (as gerenciadas pelo Spring Boot vêm do parent `spring-boot-starter-parent`).

## 4. Perfis

| Perfil | Banco | O que lembrar |
|---|---|---|
| `dev` (padrão, `APP_PROFILE`) | PostgreSQL local `asjcatalog` | `POSTGRES_DATASOURCE_USER` e `POSTGRES_DATASOURCE_PASSWORD` obrigatórias. A subida testa o SMTP: sem `MAIL_USERNAME` e `MAIL_PASSWORD` válidas, suba com `--spring.mail.test-connection=false` |
| `test` | H2 em memória | Flyway desligado; tabelas criadas pelo Hibernate e dados do `import.sql`; sem teste de SMTP |
| `prod` | PostgreSQL por variáveis | Fail fast: segredos, credenciais e URLs sem valor padrão. Não roda a pasta `data`; `ddl-auto=validate`; Swagger e console do H2 desligados |

- Usuários de exemplo (só `dev` e `test`): `albert@gmail.com` (OPERATOR) e `maria@gmail.com` (OPERATOR + ADMIN), senha `123456`; cliente OAuth2 `myclientid` / `myclientsecret`.
- O banco `asjcatalog` tem o mesmo nome em todos os capítulos, mas estrutura diferente: ao alternar entre branches, recrie-o vazio ([DATABASE-MIGRATIONS.md, seção 7](docs/guides/DATABASE-MIGRATIONS.md#7-recriar-o-banco-de-dev-do-zero)).
- Todas as variáveis de ambiente: [CONFIGURATION.md](docs/guides/CONFIGURATION.md).

## 5. Testes, cobertura e CI

- `*Test` e `*Tests`: testes de unidade, executados pelo **Surefire** (`./mvnw test`).
- `*IT`: testes de integração, executados pelo **Failsafe** (`./mvnw verify`, que roda os dois).
- **Sempre** rode `./mvnw clean verify` em `backend/` depois de alterar código ou configuração.
- O JaCoCo gera três relatórios em `backend/target/site/`: `jacoco/` (unidade), `jacoco-it/` (integração) e `jacoco-merged/` (consolidado, o principal).
- **CI:** `.github/workflows/ci.yml` roda `./mvnw -B verify` (JDK 17 Temurin, `ubuntu-24.04`) em todo push e Pull Request para a `develop`.
- Os testes não dependem de DNS: a consulta MX do `@ValidEmail` fica no `MxRecordLookup` (`validation.user.dns`) e é substituída nos testes pelo `MxRecordLookupTestConfig` (#20). O `JndiMxRecordLookupDnsTest`, que usa o DNS real, tem a tag `dns` e fica fora do build padrão (`-Dsurefire.excludedGroups=none` para rodá-lo).
- Se o primeiro build falhar logo depois de mover muitos arquivos, pode ser a extensão Java do VS Code recompilando ao mesmo tempo, ou o Surefire com a pasta temporária em outro disco. Rode de novo antes de concluir que há erro.
- Comandos, infraestrutura de teste (`AbstractIT`, `TokenUtil`, fábricas) e o que cada grupo cobre: [TESTING.md](docs/guides/TESTING.md).

## 6. Princípios de arquitetura (não quebrar)

- **Camadas:** `web.controller` → `service` → `repository` → `domain`. Controllers não têm regra de negócio e **nunca recebem nem devolvem entidades**: entre as camadas circulam DTOs (`record`), convertidos pelos mappers de `mapper.<assunto>`.
- **Transações só nos services** (`@Transactional`). Com `spring.jpa.open-in-view=false`, tudo o que a resposta precisa é carregado dentro do service; acessar um relacionamento *lazy* fora da transação gera `LazyInitializationException`.
- **Exceções de negócio** (`service.exception`, todas `RuntimeException`) carregam a **chave** da mensagem, e não o texto; o `ControllerExceptionHandler` traduz.
- **Formato de erro próprio:** a classe `ProblemDetails` do projeto (não segue a RFC 7807); erros de validação (422) usam `ValidationError`, com `fieldErrors`. O campo `code` (enum `ApiErrorCode`) é estável e não muda com o idioma.
- **Validadores customizados tratam `null` como válido.** A obrigatoriedade vem de `@NotBlank`, `@NotEmpty` ou `@NotNull`.
- **Mensagens:** toda chave nova entra nos três arquivos `messages_*.properties`. Títulos (`*.title`) usam capitalização de frase e não têm ponto final; as demais mensagens terminam com um único ponto final. O `MessagesPropertiesTest` confere chaves, placeholders e pontuação.
- **Idioma:** nomes no código, nos testes e nos `@DisplayName` em inglês; JavaDoc, comentários, logs, documentação e commits em português.
- **JavaDoc** descreve o comportamento real, inclusive as limitações. Ao mudar um comportamento, atualize o JavaDoc junto.
- **Testes:** nome `<método>Should<resultado>When<condição>` com `@DisplayName` equivalente, `@Nested` por método ou endpoint, Arrange/Act/Assert, dados das fábricas do pacote `factory`, AssertJ nos testes novos e retrabalhados (sem misturar estilos na mesma classe) e `@ActiveProfiles("test")` nas classes que sobem o contexto. Cenários sem teste por issue aberta ficam na seção "Cenários pendentes" do JavaDoc do `@Nested` (ou da classe de teste), e testes ligados a issue têm um comentário citando-a. Se uma asserção afirma um valor que a issue diz estar errado, ela é removida e o cenário vai para "Cenários pendentes". Padrão completo e checklist: [TESTING.md, seção 7](docs/guides/TESTING.md#7-padrão-de-qualidade-dos-testes).
- Detalhes: [ARCHITECTURE.md](docs/guides/ARCHITECTURE.md), [CONVENTIONS.md](docs/guides/CONVENTIONS.md) e [DESIGN-DECISIONS.md](docs/guides/DESIGN-DECISIONS.md).

## 7. Segurança

- O [SECURITY-CONTRACT.md](docs/SECURITY-CONTRACT.md) registra o comportamento atual e funciona como contrato. Leia-o antes de qualquer tarefa que toque `security/`, regras de acesso ou tokens.
- Não mudam sem análise (seção 20 do contrato): `grant_type=password`, autenticação do cliente, `RegisteredClient`, `TokenSettings`, `tokenCustomizer` e os claims `authorities`, `userId` e `username`, refresh token, `OAuth2AuthorizationService`, `SecurityFilterChain`, `@PreAuthorize`, CORS e endpoints públicos.
- **Não corrija automaticamente um risco de segurança identificado** (seção 24 do contrato): ele vira issue e, quando for corrigido, a mudança é deliberada, isolada e testada.

## 8. Armadilhas conhecidas

- **SMTP no `dev`:** sem credenciais de e-mail válidas, a aplicação não sobe (seção 4).
- **DNS no `@ValidEmail`:** em produção, ele consulta o registro MX, e uma falha de DNS recusa e-mails válidos. Um `@WebMvcTest` que valide `@ValidEmail` precisa importar o `MxRecordLookupTestConfig`, porque o `@WebMvcTest` não carrega o `JndiMxRecordLookup`.
- **Tokens se perdem ao reiniciar**, inclusive nos reinícios do DevTools: é preciso fazer login de novo.
- **`POST /oauth2/token`** responde no formato do OAuth2, com mensagens fixas em inglês, e não com `ProblemDetails` (#32). O 401 do Resource Server vem sem corpo (#22).
- **`spring.messages.*` e `spring.web.locale*` não têm efeito:** a configuração de idioma está em `MessageSourceConfig`.
- **`import.sql` é mantido à mão** e precisa continuar igual às pastas `data` e `reference`. Os vínculos usam ids fixos, e as fábricas de teste supõem totais fixos do seed (#21).
- **Flyway desligado nos testes:** um erro numa migration só aparece ao subir em `dev` ou `prod` (#19).
- **Exceções do Spring MVC sem handler** (verbo HTTP não suportado, JSON malformado, parâmetro ausente, tipo errado na URL) respondem 500 (#36).
- **`GET /products?sort=price` responde 500:** a listagem só ordena por `id` e `name` (#3).
- **A atualização de categoria é `PATCH`**; a de produto e a de usuário são `PUT` (#28).
- **PowerShell:** argumentos `-D` com ponto no nome entre aspas simples (`'-Dspring.profiles.active=test'`), `curl.exe` em vez de `curl`, e JSON no corpo por `Invoke-RestMethod` ou por arquivo (`-d '@arquivo.json'`).

## 9. Branches e Pull Requests

| Branch | Papel | Regra |
|---|---|---|
| `chapter-01-crud` a `chapter-05-jacoco` | Registro histórico de cada capítulo publicado | Não recebem código novo nem PR. Não apagar |
| `develop` | Projeto completo e atualizado | Destino de todos os Pull Requests |
| `main` | Branch padrão e página de entrada (README, CONTRIBUTING, CODE_OF_CONDUCT, modelos em `.github/`) | Não recebe código do projeto até o deploy final |

- O capítulo 06, **Docker, implantação e CI/CD**, está em andamento na branch `chapter-06-docker-cicd` (seção 16). É o último capítulo. Não existe capítulo de "Consultas".
- **Pull Requests de contribuição:** partem da `develop`, voltam para ela e entram por **squash**. Se resolvem uma issue, o número vai no nome da branch (por exemplo, `fix/31-padroniza-mensagens`).
- **Integração de um capítulo na `develop`:** por Pull Request, com **merge commit** (`gh pr merge --merge`), nunca squash nem rebase. Se houver conflito, use uma branch temporária `integracao/<capitulo>-develop` para não alterar a branch do capítulo.

## 10. Regras de trabalho (obrigatórias)

1. **O Claude Code não faz commit nem push**: quem usa a ferramenta faz os commits. Ao fim de cada etapa, pare e sugira a mensagem de commit.
2. **Plano antes de agir.** Em tarefas com várias mudanças, mostre o plano e espere o "ok". Em auditorias, não altere nada.
3. **Não corrija bugs nem implemente melhorias enquanto valer a regra do capítulo atual** (seção 16). Tudo o que faltar para a produção vira uma issue (seção 12). Mostre a proposta da issue antes de criar.
4. **Não invente.** Toda afirmação sobre o código precisa ser conferida no código. Cite arquivo e linha. Se não conseguir confirmar, diga que é dúvida.
5. **Não escreva testes que congelem um comportamento errado** nem testes que dependam de um bug estar corrigido.
6. **Preserve os finais de linha.** A maioria dos arquivos usa CRLF; o `backend/.gitattributes` fixa `backend/mvnw` em LF e os `*.cmd` em CRLF. Ferramentas como `sed` convertem para LF; confira com `git ls-files --eol`.
7. **Renomeações e movimentações com `git mv`**, para preservar o histórico. O `git mv` já coloca a renomeação na área de commit, mas as edições de conteúdo não: avise para usar `git add .` na raiz.
8. **Migrations aplicadas nunca são alteradas** (o Flyway guarda o checksum). Migration nova usa a maior versão existente + 1, qualquer que seja a pasta (hoje a próxima é a V107). Não usar `outOfOrder`.
9. **Não altere as URLs externas** `devsuperior/dscatalog-resources` (imagens do seed) até a #29 ser resolvida, nem os arquivos de `docs/audits/`.
10. **Ao subir a aplicação**, use uma porta diferente de 8080 e encerre apenas os processos que você iniciou, conferindo a porta antes.
11. **Arquivos temporários** (corpos de issue, scripts) ficam fora do repositório e são apagados ao final.
12. **Nunca exponha segredos** (senhas reais, tokens, valores de variáveis de ambiente) em arquivos, issues ou respostas.
13. **Mudanças em segurança** seguem a seção 7.
14. **Nunca crie recursos pagos na nuvem (AWS ou outra) nem publique imagens (Docker Hub ou outro registry) sem pedido explícito.** Ao fim de cada prática na nuvem, lembre o checklist de remoção dos recursos ([09-AWS-CONTA-E-CUSTOS.md](docs/devops/09-AWS-CONTA-E-CUSTOS.md)).

## 11. Commits (para sugerir)

- Formato: `tipo(escopo): descrição`, em português, minúsculas, verbo no presente da 3ª pessoa, sem ponto final.
- Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `build` e `ci`.
- Exemplos: `test: adiciona ITs dos fluxos de conta`, `fix(i18n): alinha chaves entre idiomas`, `ci: adiciona workflow de build e testes`.
- **Sem linha `Co-Authored-By` (nem outra atribuição) de ferramentas de IA.** A regra vale para qualquer pessoa que use a ferramenta.
- Ao resolver uma issue, cite o número (`Refs #44`). O fechamento automático só acontece na branch padrão (`main`), então as issues são fechadas manualmente.

## 12. Issues

- Sempre use `--repo Albertinesilva/backend-engineering-journey-java-springboot` nos comandos `gh`.
- Antes de criar, confira se já existe uma issue igual (`gh issue list --state all`).
- Corpo em português, em markdown, com as seções:
  - `## Contexto`: o problema, com arquivo e linha;
  - `## O que fazer`: quando houver um caminho claro;
  - `## Impacto no frontend`: **obrigatória** quando a mudança exigir alteração ou verificação no `asjcatalog-frontend` (contrato da API, status HTTP, formato de erro, autenticação, tokens, filtros, fluxos de conta);
  - `## Critérios de aceite`: checklist com `- [ ]`. Quando houver impacto no frontend, inclua um item de verificação do frontend.
- **Links para o código:** permalinks com o SHA do commit (`.../blob/<sha>/backend/...#L10-L20`), para que a linha citada não mude.
- Passe o corpo por arquivo (`--body-file`), com o arquivo temporário fora do repositório.
- Labels: `bug`, `security`, `enhancement`, `tests`, `tech-debt`, `i18n`, `documentation`, `production-readiness`, `good first issue` e **`frontend`** (obrigatória quando houver impacto no frontend).
- Milestone **"Pronto para produção"** para o que precisa estar resolvido antes do deploy.

## 13. Índice da documentação

| Assunto | Onde |
|---|---|
| Índice geral e ordem de leitura | [docs/HOME.md](docs/HOME.md) |
| Ambiente, primeira subida, SMTP e problemas comuns | [docs/guides/GETTING-STARTED.md](docs/guides/GETTING-STARTED.md) |
| Perfis, variáveis de ambiente e fail fast | [docs/guides/CONFIGURATION.md](docs/guides/CONFIGURATION.md) |
| Camadas, pacotes e services | [docs/guides/ARCHITECTURE.md](docs/guides/ARCHITECTURE.md) |
| Entidades, relacionamentos e regras do domínio | [docs/guides/DOMAIN-MODEL.md](docs/guides/DOMAIN-MODEL.md) |
| Repositórios, consultas nativas, N+1, paginação e transações | [docs/guides/DATA-ACCESS.md](docs/guides/DATA-ACCESS.md) |
| Flyway, pastas, numeração, `import.sql` e recriação do banco | [docs/guides/DATABASE-MIGRATIONS.md](docs/guides/DATABASE-MIGRATIONS.md) |
| Endpoints, permissões, corpos e respostas | [docs/guides/API-ENDPOINTS.md](docs/guides/API-ENDPOINTS.md) |
| Regras de validação, senha forte e e-mail (MX) | [docs/guides/VALIDATION.md](docs/guides/VALIDATION.md) |
| Formato de erro, `ApiErrorCode` e status HTTP | [docs/guides/ERROR-HANDLING.md](docs/guides/ERROR-HANDLING.md) |
| Idiomas, arquivos de mensagens e como adicionar uma chave | [docs/guides/INTERNATIONALIZATION.md](docs/guides/INTERNATIONALIZATION.md) |
| Login, JWT, refresh token, roles, 401 e 403 | [docs/guides/AUTHENTICATION.md](docs/guides/AUTHENTICATION.md) |
| Cadastro, ativação, recuperação de senha e e-mails | [docs/guides/ACCOUNT-FLOWS.md](docs/guides/ACCOUNT-FLOWS.md) |
| Testes: tipos, comandos, infraestrutura e cobertura | [docs/guides/TESTING.md](docs/guides/TESTING.md) |
| Convenções de código, commits, branches e migrations | [docs/guides/CONVENTIONS.md](docs/guides/CONVENTIONS.md) |
| Decisões técnicas e trade-offs | [docs/guides/DESIGN-DECISIONS.md](docs/guides/DESIGN-DECISIONS.md) |
| Contrato de segurança | [docs/SECURITY-CONTRACT.md](docs/SECURITY-CONTRACT.md) |
| Referências oficiais e livros | [docs/REFERENCES.md](docs/REFERENCES.md) |
| Estudo de DevOps (capítulo 06): Docker, AWS e CI/CD, com índice, situação de cada arquivo, glossário e diário de erros | [docs/devops/README.md](docs/devops/README.md) |
| Histórico de auditorias (não alterar) | [docs/audits/](docs/audits/) |
| Como contribuir | [CONTRIBUTING.md](https://github.com/Albertinesilva/backend-engineering-journey-java-springboot/blob/main/CONTRIBUTING.md) (branch `main`) |
| Documentação do frontend | [asjcatalog-frontend/docs](https://github.com/Albertinesilva/asjcatalog-frontend/tree/main/docs) |

## 14. Escrita da documentação

- Público: desenvolvedor júnior. Explique cada termo técnico na primeira vez que aparecer.
- Guias em `docs/guides/`: formato técnico e enxuto, em português, sem badges, sem introdução em inglês e sem Autor/Contato. Título, uma frase de propósito e sumário se tiver mais de quatro seções.
- Cada guia tem uma linha de navegação no topo e no fim (`⬅️ Anterior · 🏠 Índice · Próximo ➡️`), na ordem de leitura definida em `docs/HOME.md`. Guia novo exige atualizar a navegação dos vizinhos e a tabela do `HOME.md`.
- Os guias que descrevem comportamento terminam com **"Limitações conhecidas"**, com o comportamento real e, quando for o caso, o capítulo em que o problema foi resolvido.
- `docs/guides/DESIGN-DECISIONS.md`: decisões no formato contexto → decisão → por quê → alternativas possíveis → consequências. Os campos **"a preencher pelo autor"** são respondidos só pelo mantenedor do projeto (#33): não deduza nem preencha.
- Comandos de exemplo para PowerShell e, quando diferente, para bash, um comando por linha (regras do PowerShell na seção 8).
- Links relativos dentro de `docs/`; links absolutos do GitHub quando o arquivo não existir na branch atual. Confira que todos os links e âncoras resolvem antes de concluir.
- README dos capítulos: preserve o padrão (título h1 centralizado, intro em inglês, badges terminando em `License` e `last-commit`, parágrafo em pt-BR, Sumário em tabela, seções de abertura e de fechamento, "🚀 Como Executar" e "📖 Documentação Técnica"). Badges só de tecnologias que existem na branch.

## 15. Comunicação

- Responda em português do Brasil, de forma clara e didática.
- Ao terminar uma etapa, mostre: o que mudou, o resultado do `./mvnw clean verify` (quando aplicável), o `git status` e a sugestão de commit.

## 16. Estado atual (atualizar a cada etapa)

Atualizado em 13/12/2026.

- **Capítulo 06 em andamento:** branch `chapter-06-docker-cicd`, criada a partir da `develop` em `18ebc59`. Tema: Docker, implantação na AWS e CI/CD. O material de estudo fica em `docs/devops/`, separado dos guias do projeto; o índice e a situação de cada arquivo (concluído, em andamento ou planejado) estão no [docs/devops/README.md](docs/devops/README.md).
- **Regra do capítulo 06:**
  - o capítulo segue o ritmo de estudo do autor: primeiro ele pratica e tira as dúvidas; só depois o conteúdo e as mudanças entram no projeto, **um assunto por commit**, com parada para o autor commitar;
  - o Claude Code não se adianta ao estudo: explica, revisa a prática e só altera arquivos depois do "ok" de cada etapa;
  - **foco atual: só Docker** (Parte 1). Testcontainers, RDS, AWS, CI/CD e a decisão da #17 ficam para depois: não avançar nesses assuntos, só manter a estrutura pronta em `docs/devops/`;
  - o projeto usa as práticas atuais; os arquivos não citam fontes de estudo externas. Cada arquivo de `docs/devops/` tem título, objetivo, sumário (ou tópicos previstos), linha de navegação (`⬅️ · 🏠 Índice DevOps · ➡️`) e termina com a caixa **"No ASJCatalog"**;
  - erros da prática vão para o [DIARIO-DE-ERROS.md](docs/devops/DIARIO-DE-ERROS.md), sem segredos; termos novos vão para o [GLOSSARIO.md](docs/devops/GLOSSARIO.md);
  - PostgreSQL do projeto: versão principal **15**. As decisões de compose e de outros ambientes são tomadas na etapa de cada um;
  - correções em `src/main` fora do tema do capítulo continuam virando issue (regra 3 da seção 10).
- Plano do capítulo 06:
  - Parte 1: Docker (instalação, fundamentos, comandos, container do PostgreSQL, Dockerfile, volumes, Docker Hub e Docker Compose). **Em andamento.**
    - Etapa 1: estrutura de `docs/devops/` para todas as partes; conteúdo do que já foi praticado em 01 (Docker Desktop 4.102.0, Engine e CLI 29.10.1, Compose v5.8.1, WSL 2 só com a distribuição `docker-desktop`, dados em `E:\Docker\DockerDesktopWSL`), 02 e 03 (`hello-world` e os primeiros comandos); comando do PostgreSQL 15 explicado em 04, ainda não executado; seção no `docs/HOME.md`; regra do capítulo neste arquivo. **Concluída**, aguardando commit.
  - Parte 2: implantação manual na AWS. **Planejada.**
  - Parte 3: CI/CD com GitHub Actions (evolução do `ci.yml` e #35, #19, relatório do JaCoCo publicado, badge de cobertura, imagem no CI e homologação). **Planejada.**
  - Parte 4: documentação do projeto e README do capítulo. **Planejada.**
- Capítulo 05: branch `chapter-05-jacoco`, criada a partir da `develop`, parada em `dc545b6` como registro histórico. **Não reescrever** (sem rebase nem force push): os SHAs citados no README, nos guias e no relatório do Netlify (`48ba709`) dependem dela.
- Capítulo 05 **integrado na `develop`** em 06/11/2026, pelo PR #52 (merge commit `f7703cf`), a partir da branch `integracao/chapter-05-develop` (seção 9). A `integracao/chapter-05-develop` e a cópia `backup/chapter-05-jacoco` (`dc545b6`) já cumpriram o papel e podem ser apagadas quando o autor decidir.
- Correção da #44 **integrada na `develop`** em 06/11/2026, pelo PR #53 (squash `ad9b5b7`); a branch `fix/44-validacao-preco` foi apagada (veja "Correção da #44", abaixo).
- **Regra do capítulo 05: encerrada** com a integração pelo PR #52. Ela proibia correções de bugs e melhorias até o fim dos estudos de JaCoCo (regra 3 da seção 10), com exceção da infraestrutura de testes, como a #20. A partir de agora, correções em `src/main` são permitidas, começando pela #44.
- Plano do capítulo 05:
  - Etapa 1: JaCoCo 0.8.15 com relatórios de unidade, integração e consolidado, e exclusões. **Concluída** (`b1cb5cf`). Depois do item 11 da Etapa 3b, o `sessionId` passou a ser fixo (`asjcatalog-unit` no `prepare-agent` e `asjcatalog-it` no `prepare-agent-integration`), para que a página Sessions dos relatórios não mostre o nome da máquina.
  - Etapa 2: limite mínimo de cobertura (`check`) com 0,85 de linhas e 0,68 de branches no BUNDLE, sobre o consolidado (limites elevados no item 11 da Etapa 3b). **Concluída.** Execução `check-merged` na fase `verify`; os limites ficam nas propriedades `jacoco.minimum.line.coverage` e `jacoco.minimum.branch.coverage` do `pom.xml` e podem ser trocados por `-D` na linha de comando. Medição nesta data: 0,89 de linhas (1417/1592) e 0,72 de branches (327/454); 314 testes de unidade e 150 de integração.
  - Etapa 3a: issue #20 (dependência de DNS nos testes), por ser infraestrutura de testes e pré-requisito do CI. **Concluída.** A consulta MX saiu do `ValidEmailValidator` para o `MxRecordLookup`/`JndiMxRecordLookup` (`validation.user.dns`), sem mudar o comportamento em produção. Com o DNS simulado fora do ar (`-Djava.naming.provider.url=dns://127.0.0.1:9`), 19 testes falhavam antes e nenhum falha depois. Medição nesta data: 0,89 de linhas (1429/1600) e 0,73 de branches (331/454); 321 testes de unidade e 150 de integração. A #20 foi fechada em 06/11/2026, depois do merge do PR #52.
  - Etapa 3b: qualidade dos testes existentes e lacunas de cobertura. **Concluída.** Auditoria feita e plano aprovado, com uma parada para commit por item:
    - item 0: padrão de qualidade dos testes ([TESTING.md, seção 7](docs/guides/TESTING.md#7-padrão-de-qualidade-dos-testes)). **Concluído.**
    - item 1: `ControllerExceptionHandlerTest` reescrito com o `MessageSource` real (10 testes; handler de 57% para 80% de linhas). Sem teste: `DatabaseException` e `DataIntegrityViolationException` (#5), `DisabledException` (#25) e o `message != null` falso, fora do contrato do `MessageSource`. **Concluído.**
    - item 2: `CategoryServiceTest` (18 testes) e `ProductServiceTest` (20 testes) reescritos em AssertJ, com `@Mock CategoryRepository` e fluxo real de categorias no produto; `UserServiceTest` migrado para AssertJ; cenários pendentes registrados (#4, #14, #28 e #36) e comentário da #25 no delete com violação de integridade; JavaDoc de cenários pendentes também no `ControllerExceptionHandlerTest` (#5 e #25). **Concluído.**
    - item 3: `AccountServiceTest` (17 testes, um `@Nested` por método), `TokenServiceTest` (validade por intervalo) e `EmailServiceTest` reescritos em AssertJ, com a nova `TokenFactory`; do `EmailServiceTest` saíram as asserções que congelavam a #46 (link de recuperação) e a #26 (`sender`, `content`, `status` e o `never()` no `save` quando o envio falha), registradas como pendentes; pendentes também #9, #11 e #13, e comentário da #12; `CategoryFactory.OTHER_ID` no lugar do `NON_DEPENDENT_ID` no `ProductServiceTest`. **Concluído.**
    - item 4: `CustomPasswordAuthenticationProviderTest` (18 testes, com `RegisteredClient` e `OAuth2ClientAuthenticationToken` reais; conta bloqueada, expirada e com credenciais expiradas, `server_error`, principal de outro tipo e a ordem senha antes do status) e `CustomPasswordAuthenticationConverterTest` (primeiro `@ParameterizedTest` do projeto); escopos autorizados pendentes (#39); SECURITY-CONTRACT atualizado (16.3 e 19). **Concluído.**
    - item 5: os quatro `@WebMvcTest` (`Category`, `Product`, `User` e `Account`) com um `@Nested` por endpoint (`"<VERBO> <rota>"`), `Location` exata, `verify` com o request, erros conferidos pelo `code` com o novo `utils/ErrorResponseAssertions`, `activate`/`deactivate` de categoria e produto no nível web; pendentes #3, #8, #9, #10, #28, #36 e #44, e comentários da #12 e da #28 (formato do `Page`). **Concluído.**
    - item 6: `CategoryMapperTest` (10 testes), `ProductMapperTest` (9) e `UserMapperTest` (12), novos, de unidade pura; pendentes #11, #25 (item 2 e `toResponsePage`), #28 e #44; os testes de `roles` nulas no `UserMapper` conferem só a robustez do mapper, e não a regra da #14. **Concluído.**
    - item 7: os dez testes de validador reescritos (um `@Nested` `IsValid Operations` por classe, sem `lenient()`, parametrizados nas regras de senha forte, de formato de e-mail e de dados pessoais) e o novo `UniqueEmailForAuthenticatedUserValidatorTest`; removido o teste que congelava o `NullPointerException` do `UserUpdateValidator`; os ramos que restam na deduplicação de erros de senha (`PasswordPersonalDataValidator` e `UserUpdateValidator`) são inalcançáveis e estão registrados no item 11 da #25 ([comentário](https://github.com/Albertinesilva/backend-engineering-journey-java-springboot/issues/25#issuecomment-6620385478)); comentário da #14 no `ValidRolesValidatorTest` e pendente #36 nos validadores de update; nomes únicos nos dois testes de roles nulas do `UserMapperTest`. A limitação do `@UserUpdateValid` (comparar com os dados enviados) foi avaliada e não abre risco real, porque o `PUT /users/{id}` exige e grava os mesmos nome, sobrenome e e-mail que o validador confere. **Concluído.**
    - item 8: novo `EntityIdentityContractTest`, com o contrato de `equals`/`hashCode` parametrizado pelas seis entidades (42 casos, com o nome da entidade em cada caso); novos `TokenTest` (`validate(TokenType)`, `isExpired` e `disable`, sem o `isValid()`), `EmailTest` e `RoleTest`; `CategoryTest`, `ProductTest` e `UserTest` reescritos em AssertJ, sem os três testes triviais; pendentes #7, #25, #26 e a nova #51 (entidades não salvas iguais entre si), também citada no DOMAIN-MODEL.md. **Concluído.**
    - item 9: os seis testes de repositório com nomes `<métodoDoRepositório>Should…When…` e `@DisplayName` "Tests for <Repositório>"; removidos os três testes que só repetiam a exclusão com `count()`; corrigidas a ordenação de categorias (que comparava a página com ela mesma) e as asserções fracas; constantes para as roles do teste; comentário no `Thread.sleep` (exceção da seção 7.6 do TESTING.md); pendentes #11, #14 e #26 (saiu a asserção do `PENDING`). Os repositórios são interfaces e não entram na cobertura do JaCoCo. **Concluído.**
    - item 10: ITs, em duas partes com um commit cada. **Parte 1 concluída:** os ITs de service e de controller (`Category`, `Product` e `User`) em AssertJ, com um `@Nested` por método no service e `"<VERBO> <rota>"` nos de controller (sem o nível "READ Operations"); chave conferida nos `ResourceNotFoundException`; `Location` exata e dados gravados conferidos no `POST`/`PUT`/`PATCH`; 404 e 422 pelo `ErrorResponseAssertions`; filtros por nome com dados criados no próprio teste; `UserFactory.ADMIN_USER_ID` e `SEED_PASSWORD` no lugar dos literais; aviso da #21 no JavaDoc das classes, comentário da #5 no delete com produtos e da #25 (item 2) no teste das datas de auditoria. **Parte 2 concluída:** `ResourceServerAuthorizationIT` com AAA e um `@Nested` por endpoint, `403` conferido pelo `code` e pendente #22 (corpo do 401); `CatalogWriteAuthorizationIT` com nomes únicos por recurso (`createCategory…`/`createProduct…`), porque os nomes repetidos nas duas `@Nested` faziam o XML do Failsafe informar `tests="10"` para 20 casos; `OAuth2TokenIT` com `When…` nos nomes e `authorities` exatas (nomes atualizados no SECURITY-CONTRACT, 14.6 e 15.2); `AccountFlowIT` em AssertJ, JavaDoc do MX corrigido (#20) e pendentes #10, #26 e #46; `UserFactory.OPERATOR_EMAIL`; nomes do `CorsIT` e exemplo do CONVENTIONS.md ajustados. **Concluído.**
    - item 11: medição final de 0,96 de linhas (1539/1600) e 0,93 de branches (421/454) no consolidado, com 453 testes de unidade e 150 de integração; limites do `check` elevados para 0,93 de linhas e 0,89 de branches (medido menos 0,03, arredondado para baixo), nas mesmas propriedades do `pom.xml`. Demonstração: `-Djacoco.minimum.line.coverage=0.97` e `-Djacoco.minimum.branch.coverage=0.95` fazem o build falhar no `check-merged`. **Concluído.**
    - Decisões: AssertJ nos testes novos e em cada classe retrabalhada, sem misturar estilos na mesma classe e sem migração em massa; o `andExpect` do MockMvc continua nos testes HTTP.
    - Trechos sem teste por terem issue aberta: #4, #5, #9, #13, #14, #25, #28, #36 e #39 (lista por classe na auditoria). A #44 também estava nessa lista ao fim do capítulo; os testes dela entraram com a correção, pelo PR #53. O código sem uso encontrado na auditoria (`Token.isValid()`, `ProductMapper.toResponsePage`, construtores com id de `Product` e `Category` e `Category.getProducts()`) foi registrado num [comentário da #25](https://github.com/Albertinesilva/backend-engineering-journey-java-springboot/issues/25#issuecomment-6614166933) e não recebe teste: a decisão de remover ou documentar fica para a #25.
  - Etapa 4: documentação e README do capítulo 05. **Concluída** (`dc545b6`):
    - TESTING: nova seção 9 (cobertura com JaCoCo: relatórios, colunas, exclusões, limites, `check` e relatório publicado), "Limitações conhecidas" na seção 10 e contagens atualizadas;
    - DESIGN-DECISIONS: D-20 a D-23 (JaCoCo e limite sobre o consolidado; limites no BUNDLE, exclusões e folga; `MxRecordLookup`; padrão de qualidade), com os motivos informados pelo autor;
    - HOME (capítulo 05 e "Falta um capítulo"), CONVENTIONS (branch do capítulo 05, tipo `ci` e escopos), GETTING-STARTED (`git checkout` do capítulo), REFERENCES (JaCoCo, AssertJ e testes parametrizados, com as versões) e o exemplo de 404 do API-ENDPOINTS com o ponto final da #31;
    - README do capítulo 05, com os prints de `docs/assets/imgs/` (`jacoco-report.png`, `jacoco-class-userservice.png` e `jacoco-class-detail.png`) e o link do relatório publicado em https://asjcatalog-jacoco.netlify.app/ (consolidado, retrato fixo do commit `48ba709`).
    - Medição do início do capítulo, no commit `b1cb5cf` (worktree temporária, já apagada): 301 testes de unidade e 150 de integração; consolidado com 88,7% de linhas (1411/1591) e 71,1% de branches (323/454); unidade com 79,0% e 64,1%; integração com 76,6% e 44,3%; mappers com 2,2% a 4,8% de linhas no relatório de unidade e 81,0% a 89,5% no consolidado. Igual à auditoria do início do capítulo.
  - Integração na `develop`, na `integracao/chapter-05-develop`. **Concluída** (PR #52, merge commit `f7703cf`):
    - merge da `develop` com o PR #50 (`475b07c`, BigDecimal no preço e V106), em `5592dcb`: conflitos em `ProductFactory`, `ProductCreateValidatorTest`, `ProductUpdateValidatorTest`, `ProductControllerTest` e `DOMAIN-MODEL.md`, resolvidos com a versão do capítulo e o `BigDecimal` do PR; `ProductTest` e `ProductControllerIT` adaptados (`comparesEqualTo` no `$.price`);
    - depois do merge: comparações de preço independentes da escala nos ITs (`isEqualByComparingTo` e `usingComparatorForType`); teste de preço 0 e -1 (422) no `POST` e no `PUT` do `ProductControllerTest`; cenários pendentes da #44 atualizados para o `NOT NULL` da V106; documentação atualizada (V106 e V107 nas regras de migration, trade-off do `Double` removido);
    - comportamento de `POST /products` sem preço depois da V106 confirmado: 409 `CONFLICT` genérico, sem gravar nada; na #44, foi publicado um comentário de atualização (tabela antes/depois da V106 e escopo ampliado) e o corpo da issue foi atualizado;
    - PR #52 da `integracao/chapter-05-develop` para a `develop`, com o CI `build` passando, integrado com merge commit em 06/11/2026 (`f7703cf`, pais `475b07c` e `461ea61`), pelo bypass do autor no ruleset `protect-develop` (que exige histórico linear e só permite squash). Medição no `461ea61`: 457 testes de unidade e 150 de integração; consolidado com 96,2% de linhas (1539/1600) e 92,7% de branches (421/454).
  - Correção da #44, depois da integração. **Concluída** (PR #53, da `fix/44-validacao-preco` para a `develop`, com o CI `build` passando, integrado por squash em 06/11/2026 no `ad9b5b7`; a branch foi apagada). Não foi criada issue nova para casas decimais e limite: decisão do autor. O PR teve três commits, que o squash juntou no `ad9b5b7`:
    - código e testes: `@NotNull` e `@Digits(integer = 8, fraction = 2)` no `price` dos dois DTOs, com `product.price.notNull` e `product.price.digits` (placeholders `{integer}` e `{fraction}`) nos três idiomas (81 chaves). `POST` e `PUT` sem preço, com `"price": null` ou `""`, com mais de 2 casas decimais ou acima de 99.999.999,99 respondem 422 com erro no campo `price` (antes, 409 no `POST` e 200 no `PUT`). Testes escritos antes da correção (TDD) no `ProductControllerTest` e no `ProductControllerIT`, com o novo `utils/JsonBodies` (campo nulo, ausente ou string vazia); JavaDoc dos DTOs, do `ProductController`, do `ProductMapper.updateEntity` e do `Product` atualizado; cenários pendentes da #44 removidos.
    - guias: VALIDATION (regra do preço e a limitação dos zeros à direita: `10.000` é recusado, e o frontend deve arredondar para 2 casas), INTERNATIONALIZATION (81 chaves), DATABASE-MIGRATIONS (verificação de preços nulos antes da V106 e o erro do PostgreSQL), TESTING (contagens e limitação) e README (lição e lista de issues);
    - CLAUDE.md: estado atual.
    - Medição com o código do `ad9b5b7`, antes do squash: 471 testes de unidade e 165 de integração; consolidado com 96,2% de linhas (1539/1600) e 92,7% de branches (421/454), sem mudança, porque as anotações não geram linhas executáveis.
    - Comportamento conferido no Hibernate Validator 8.0.3: o `@Digits` não remove os zeros à direita (`10.000` tem escala 3 e é recusado); `0.01` e `99999999.99` são aceitos.
- Fora do plano, já na branch:
  - `ea58b16`: torna o `mvnw` executável;
  - `cedeba7` e `dd40232`: pipeline de CI;
  - `f35bfe5`: PR #42, contribuição externa;
  - `d998792`: PR #43, que padronizou as mensagens (#31);
  - `dbc15f4`: PR #49, que corrigiu o parágrafo vazio no e-mail de recuperação de senha (#38);
  - `475b07c`: PR #50, contribuição externa de `joaoszs`, que trocou o preço para `BigDecimal` e criou a V106 (`NUMERIC(10,2) NOT NULL`), Refs #6 e #45. Chegou à branch de integração pelo merge `5592dcb`;
  - `5711fd0`: amplia a cobertura e corrige os testes do `UserService` (98,8% de linhas e 90,9% de branches na classe). O caso de `roleIds` nulo ou vazio ficou sem teste até a decisão da #14.
- Issues abertas nesta etapa:
  - #44 (validação do preço nos DTOs; label `frontend`): **resolvida no código** pelo PR #53, já na `develop` (a API responde 422 com erro no campo `price`), mas **continua aberta**: falta a verificação do frontend (critério de aceite da issue: a edição envia o preço sempre, os formulários limitam a 2 casas decimais e a 99.999.999,99, e a criação e a edição exibem o erro do campo `price`). Fechar manualmente depois dessa verificação;
  - #45 (coluna `price` NOT NULL): **fechada** em 06/11/2026, resolvida pelo PR #50; a documentação da V106 foi transferida para a #44;
  - #6 (preço em `BigDecimal`): resolvida no código pelo PR #50, mas **continua aberta** até a verificação do frontend (critério de aceite da issue). Fechar manualmente depois dessa verificação;
  - #20 (dependência de DNS nos testes): **fechada** em 06/11/2026, depois do merge do PR #52.
  - A label `frontend` foi criada e aplicada às issues com impacto no frontend.
- PUT × PATCH de categoria: o frontend enviava `PUT` para `/api/v1/categories/{id}`, que só aceita `PATCH`. O problema está sendo corrigido diretamente no repositório do frontend, sem issue. No backend, fica o 405 que vira 500, registrado como cenário da #36.
- Confira no `git log` qual etapa já foi commitada antes de continuar.
