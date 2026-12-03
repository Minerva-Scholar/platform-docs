# ADR-0008: Nomenclatura de Repositórios, Serviços e Pacotes

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-03 | Padronizada a nomenclatura de migrations Flyway com timestamp (`VYYYYMMDDHHMM__<descricao>.sql`), desvinculando-a da versão da API e evitando colisões entre branches paralelos. |
| 2026-12-03 | Adicionados os repositórios de frontend (`web-platform`, `web-ui`, `web-contracts`, `web-shell` e `<modulo>-web`, sem mapeamento 1:1 obrigatório com serviços backend) e definido que `platform/` permanece exclusivo da API/infraestrutura backend, enquanto o frontend possui agregador próprio (`web-platform/`). |
| 2026-12-02 | Padronizado o repositório do gateway como `gateway-service` e explicitado que o sufixo `-service` se aplica apenas ao nome do repositório/submódulo, enquanto o nome técnico do serviço, artefato Maven e serviço Docker é curto (`gateway`, `auth`, `people`, etc.). |
| 2026-11-28 | Adicionados os repositórios de suporte à engenharia de serviços Java: `java-service-template` e `java-service-starter` (`org.minervascholar:minerva-service-starter`). |

## Contexto

Com a adoção da topologia multi-repo ([ADR-0002](0002-multi-repo-submodules.md)), dos 7 domínios de negócio separados de `auth` ([ADR-0003](0003-domain-boundaries-and-auth-split.md)) e da fronteira de idioma banco (`pt-BR`) / código (`en`) ([ADR-0001](0001-database-code-language-boundary.md)), é necessário padronizar nomes de repositórios, submodules, diretórios de infraestrutura e pacotes Java antes da criação dos serviços.

## Decisão

!!! info "Decisão"
    ### 1. Repositórios na organização `Minerva-Scholar`

    Todos os serviços (incluindo gateway e autenticação) utilizam sufixo `-service` no **nome do repositório e do submódulo**; repositórios de plataforma e documentação utilizam nome direto. No código, artefato Maven (`artifactId`), `spring.application.name`, rotas HTTP e nomes de serviços na rede Docker, utiliza-se o **nome técnico curto** sem sufixo (`gateway`, `auth`, `people`, etc.):

    - **Plataforma e borda (backend):** `platform`, `platform-docs`, `gateway-service`, `auth-service`
    - **Suporte a serviços Java:** `java-service-template` (template de criação de novos serviços) e `java-service-starter` (biblioteca Spring Boot compartilhada `org.minervascholar:minerva-service-starter`)
    - **Plataforma e suporte frontend:** `web-platform` (agregador frontend com fluxo de desenvolvimento separado do `platform`), `web-shell` (moldura/host MFE), `web-ui` (Design System publicado como `@minerva-scholar/ui`) e `web-contracts` (contratos compartilhados Shell ↔ MFE publicados como `@minerva-scholar/web-contracts`)
    - **Módulos frontend (MFEs):** utilizam o sufixo `-web` (`<modulo>-web`), mas **não existe obrigatoriedade de mapeamento 1:1 com os serviços backend** — a divisão segue fronteiras coesas de jornada/UI (por exemplo, `academic-schedule-service` não tem um `academic-schedule-web` separado por ser fortemente acoplado ao fluxo de `academic-web`, conforme [ADR-0010](0010-frontend-architecture-and-design-system.md)).
    - **Domínios de negócio (backend):**

    | Schema (banco em `pt-BR`) | Nome técnico (`en`) | Repositório backend | Pacote Java (`groupId` / base) |
    | --- | --- | --- | --- |
    | `pessoas` | `people` | `people-service` | `org.minervascholar.people` |
    | `docencia` | `faculty` | `faculty-service` | `org.minervascholar.faculty` |
    | `academico` | `academic` | `academic-service` | `org.minervascholar.academic` |
    | `matriculas` | `enrollment` | `enrollment-service` | `org.minervascholar.enrollment` |
    | `agenda_academica` | `academic-schedule` | `academic-schedule-service` | `org.minervascholar.academicschedule` |
    | `espacos` | `spaces` | `spaces-service` | `org.minervascholar.spaces` |
    | `reservas` | `booking` | `booking-service` | `org.minervascholar.booking` |

    Para `gateway-service` e `auth-service`, os nomes técnicos são `gateway` e `auth`, e os pacotes seguem o mesmo prefixo: `org.minervascholar.gateway` e `org.minervascholar.auth`.

    ### 2. Layout dos agregadores `platform/` e `web-platform/`

    - **`platform/` (exclusivo da API e infraestrutura backend):**
        - **Submodules de serviços:** montados em `platform/services/<nome>/`.
        - **Infraestrutura compartilhada:** concentrada em `platform/infra/` (Compose, observabilidade, configurações de banco).
        - **`edge` (Nginx):** mantido em `platform/infra/edge/`, sem repositório separado.
    - **`web-platform/` (agregador de frontend, fluxo independente):**
        - **Submodules executáveis (Shell e MFEs):** `web-shell` e os módulos `<modulo>-web`.
        - **Bibliotecas (`web-ui` e `web-contracts`):** mantidas fora de `web-platform/` e consumidas como pacotes npm via GitHub Packages, de forma análoga ao `java-service-starter`.

    ### 3. Migrations de banco de dados (Flyway)

    - **Padrão de nome:** `VYYYYMMDDHHMM__<descricao_em_snake_case>.sql` (ex.: `V202612030200__create_people_schema.sql`).
    - **Motivação:** evita confusão entre a ordem das migrations e a versão da API (`/v1/`, `/v2/`), além de eliminar colisões de numeração sequencial entre branches e PRs paralelos.

## Consequências

- **Positivas:** padronização uniforme entre GitHub, submodules, diretórios locais e pacotes Maven (`org.minervascholar.*`), evitando colisões de nomes na organização e dispensando um repositório dedicado apenas para configuração do Nginx.
- **Negativas:** nomes de repositórios ligeiramente mais longos devido ao sufixo `-service`, e remoção do hífen no pacote Java de `academic-schedule` (`academicschedule`) por restrição da linguagem.
