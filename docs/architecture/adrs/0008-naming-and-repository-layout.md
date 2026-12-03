# ADR-0008: Nomenclatura de Repositórios, Serviços e Pacotes

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-02 | Padronizado o repositório do gateway como `gateway-service` e explicitado que o sufixo `-service` se aplica apenas ao nome do repositório/submódulo, enquanto o nome técnico do serviço, artefato Maven e serviço Docker é curto (`gateway`, `auth`, `people`, etc.). |
| 2026-11-28 | Adicionados os repositórios de suporte à engenharia de serviços Java: `java-service-template` e `java-service-starter` (`org.minervascholar:minerva-service-starter`). |

## Contexto

Com a adoção da topologia multi-repo ([ADR-0002](0002-multi-repo-submodules.md)), dos 7 domínios de negócio separados de `auth` ([ADR-0003](0003-domain-boundaries-and-auth-split.md)) e da fronteira de idioma banco (`pt-BR`) / código (`en`) ([ADR-0001](0001-database-code-language-boundary.md)), é necessário padronizar nomes de repositórios, submodules, diretórios de infraestrutura e pacotes Java antes da criação dos serviços.

## Decisão

!!! info "Decisão"
    ### 1. Repositórios na organização `Minerva-Scholar`

    Todos os serviços (incluindo gateway e autenticação) utilizam sufixo `-service` no **nome do repositório e do submódulo**; repositórios de plataforma e documentação utilizam nome direto. No código, artefato Maven (`artifactId`), `spring.application.name`, rotas HTTP e nomes de serviços na rede Docker, utiliza-se o **nome técnico curto** sem sufixo (`gateway`, `auth`, `people`, etc.):

    - **Plataforma e borda:** `platform`, `platform-docs`, `gateway-service`, `auth-service`
    - **Suporte a serviços Java:** `java-service-template` (template de criação de novos serviços) e `java-service-starter` (biblioteca Spring Boot compartilhada `org.minervascholar:minerva-service-starter`)
    - **Domínios de negócio:**

    | Schema (banco em `pt-BR`) | Nome técnico (`en`) | Repositório | Pacote Java (`groupId` / base) |
    | --- | --- | --- | --- |
    | `pessoas` | `people` | `people-service` | `org.minervascholar.people` |
    | `docencia` | `faculty` | `faculty-service` | `org.minervascholar.faculty` |
    | `academico` | `academic` | `academic-service` | `org.minervascholar.academic` |
    | `matriculas` | `enrollment` | `enrollment-service` | `org.minervascholar.enrollment` |
    | `agenda_academica` | `academic-schedule` | `academic-schedule-service` | `org.minervascholar.academicschedule` |
    | `espacos` | `spaces` | `spaces-service` | `org.minervascholar.spaces` |
    | `reservas` | `booking` | `booking-service` | `org.minervascholar.booking` |

    Para `gateway-service` e `auth-service`, os nomes técnicos são `gateway` e `auth`, e os pacotes seguem o mesmo prefixo: `org.minervascholar.gateway` e `org.minervascholar.auth`.

    ### 2. Layout do agregador `platform/`

    - **Submodules de serviços:** montados em `platform/services/<nome>/`.
    - **Infraestrutura compartilhada:** concentrada em `platform/infra/` (Compose, observabilidade, configurações de banco).
    - **`edge` (Nginx):** mantido em `platform/infra/edge/`, sem repositório separado.

## Consequências

- **Positivas:** padronização uniforme entre GitHub, submodules, diretórios locais e pacotes Maven (`org.minervascholar.*`), evitando colisões de nomes na organização e dispensando um repositório dedicado apenas para configuração do Nginx.
- **Negativas:** nomes de repositórios ligeiramente mais longos devido ao sufixo `-service`, e remoção do hífen no pacote Java de `academic-schedule` (`academicschedule`) por restrição da linguagem.
