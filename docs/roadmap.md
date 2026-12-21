# Roadmap

Ordem planejada de construção incremental dos serviços e capacidades do **Minerva-Scholar**.

!!! warning "Estado atual (mutável)"
    Este roadmap reflete o planejamento atual e pode ser ajustado conforme a evolução do projeto.

## V1

- **Backend / Plataforma:**
    - `platform` (Docker Compose, PostgreSQL, Keycloak e `infra/edge` Nginx)
    - `gateway-service`
    - `auth-service`
    - `people-service`
- **Frontend:**
    - `web-platform` (agregador frontend separado de `platform`)
    - `web-ui` (Design System em Angular Primitives + Tailwind v4 + tokens semânticos)
    - `web-contracts` (contratos compartilhados Shell ↔ MFE)
    - `web-shell` (moldura, autenticação e host Native Federation)
    - `people-web` (primeiro MFE de domínio)
- **CI/CD** (pré-requisito desde a V1)

## V2

- `spaces-service`
- `booking-service`
- MFEs correspondentes às jornadas de espaços/reservas *(granularidade definida por fronteira de UI, conforme [ADR-0010](architecture/adrs/0010-frontend-architecture-and-design-system.md))*
- Observabilidade

## V3

- `academic-service`
- `faculty-service`
- `enrollment-service`
- `academic-schedule-service` *(por último, fechando também o vínculo de reserva acadêmica em `booking-service`)*
- MFEs correspondentes às jornadas acadêmicas *(sem mapeamento 1:1 obrigatório com os serviços backend; por exemplo, `academic-schedule` integrado ao fluxo de `academic-web`)*
