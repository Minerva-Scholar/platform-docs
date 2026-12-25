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

Com a adoção da topologia multi-repo ([ADR-0002](0002-multi-repo-submodules.md)), dos domínios de negócio separados de `auth` ([ADR-0003](0003-domain-boundaries-and-auth-split.md)) e da fronteira de idioma banco (`pt-BR`) / código (`en`) ([ADR-0001](0001-database-code-language-boundary.md)), é necessário padronizar nomes de repositórios, submodules, diretórios de infraestrutura e pacotes Java.

## Decisão

!!! info "Decisão"
    ### 1. Nome técnico

    Todo serviço tem um **nome técnico curto**, em inglês, do qual derivam os demais nomes (ex.: `people`). Ele é usado sem sufixo no código, nas rotas HTTP e na rede Docker.

    | O que se nomeia | Padrão | Exemplo |
    | --- | --- | --- |
    | Repositório de serviço | `<nome>-service` | `people-service` |
    | Pacote Java | `org.minervascholar.<nome>` | `org.minervascholar.people` |
    | Repositório de módulo web | `<modulo>-web` | `people-web` |
    | Repositório de suporte a serviços Java | `java-service-<papel>` | `java-service-starter` |
    | Repositório de base do frontend | `web-<papel>` | `web-ui` |

    O sufixo `-service` vale para todos os serviços, inclusive o `gateway` e o `auth`, e só aparece no nome do repositório e do submódulo.

    ### 2. Exceções

    - **Repositórios agregadores e de documentação** usam o nome direto, sem sufixo: `platform` e `platform-docs`.
    - **Pacote Java de um nome com hífen:** o hífen é removido, por restrição da linguagem.
    - **Módulos web não acompanham os serviços 1:1:** a divisão segue as fronteiras de jornada e de interface ([ADR-0010](0010-frontend-architecture-and-design-system.md)), então um serviço pode não ter um `-web` próprio.
    - **O `edge` não tem repositório:** é só configuração e fica junto da infraestrutura.

    ### 3. Agregadores

    - O `platform/` é exclusivo da API e da infraestrutura backend: os serviços ficam em `services/`, e a infraestrutura compartilhada, em `infra/`.
    - O `web-platform/` reúne as aplicações web, com um fluxo de desenvolvimento independente.
    - As bibliotecas ficam fora dos agregadores e são consumidas como pacotes publicados.

    ### 4. Migrations

    O nome de uma migration usa a data e a hora, e não um número sequencial. Assim ele não se confunde com a versão da API nem colide entre branches paralelos. O formato está em [Engenharia Backend](../../engineering/backend.md#banco-e-migrations).

## Consequências

- **Positivas:** padronização uniforme entre GitHub, submodules, diretórios locais e pacotes Maven (`org.minervascholar.*`), evitando colisões de nomes na organização e dispensando um repositório dedicado apenas à configuração do `edge`. O nome de um serviço novo sai do padrão, sem uma decisão nova.
- **Negativas:** nomes de repositórios ligeiramente mais longos devido ao sufixo `-service`, e o pacote Java diferente do nome técnico quando ele tem hífen.
