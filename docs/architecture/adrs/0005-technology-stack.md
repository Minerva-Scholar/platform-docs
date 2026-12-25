# ADR-0005: Stack Tecnológica

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-24 | O Redis e o Python com FastAPI saem da stack, porque nada os usa. Uma ferramenta de cache compartilhado ou outra linguagem para serviços será escolhida se houver necessidade ([ADR-0007](0007-incremental-evolution.md)). |
| 2026-12-23 | A mensageria e o provedor de identidade deixam de ser fixados pela stack: as ferramentas recomendadas ficam na [ADR-0006](0006-hybrid-communication.md) e na [ADR-0015](0015-identity-provider.md). |
| 2026-12-03 | Adicionada a stack oficial de frontend: Angular 22 (standalone + Signals), `pnpm`, Tailwind CSS v4, Angular Primitives (`ng-primitives`), `@angular-architects/native-federation` e Design Tokens via CSS Variables. |
| 2026-11-28 | Adicionado **Keycloak** como gestor de identidade (IdP) oficial na camada de plataforma. |
| 2026-11-28 | Fixadas as versões iniciais da stack Java: Java 21 LTS, Spring Boot `4.1.3`, Spring Cloud `2025.1.5`, Maven Wrapper e PostgreSQL 17. |

## Contexto

Definir uma stack base única reduz atrito entre repositórios e garante alinhamento com os padrões de observabilidade e entrega contínua.

## Decisão

!!! info "Decisão"
    Adota-se a seguinte stack:

    - **Serviços:** Java 21 (LTS), Spring Boot 4, Spring Cloud `2025.1` (incluindo Spring Cloud Gateway) e Maven Wrapper (`mvnw`). As versões exatas ficam no `pom.xml` de cada repositório.
    - **Convenção Java:** sem Lombok; DTOs modelados como Java `record`.
    - **Dados:** PostgreSQL 17.
    - **Mensageria:** a ferramenta recomendada é definida na [ADR-0006](0006-hybrid-communication.md).
    - **Borda e observabilidade:** Nginx, OpenTelemetry e `grafana/otel-lgtm`.
    - **Identidade:** o provedor de identidade é definido na [ADR-0015](0015-identity-provider.md).
    - **Frontend:** Angular 22 (componentes *standalone* e Signals), `pnpm`, Tailwind CSS v4, Angular Primitives (`ng-primitives`), `@angular-architects/native-federation` e Design Tokens semânticos em CSS Variables (detalhado na [ADR-0010](0010-frontend-architecture-and-design-system.md)).
    - **Ambiente local:** Docker Compose.

## Consequências

- **Positivas:** linha Spring Boot `4.1.x` com suporte OSS até julho/2027, compatibilidade oficial com Spring Cloud `2025.1.5` e starters modularizados do Boot 4 (`spring-boot-starter-flyway`, Jackson 3, `springdoc-openapi 3.x`).
- **Negativas:** maior consumo de memória em ambiente local quando muitos serviços JVM sobem simultaneamente, mitigado pela evolução incremental ([ADR-0007](0007-incremental-evolution.md)).
