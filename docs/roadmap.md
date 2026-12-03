# Roadmap

Ordem planejada de construção incremental dos serviços e capacidades do **Minerva-Scholar**.

!!! warning "Estado atual (mutável)"
    Este roadmap reflete o planejamento atual e pode ser ajustado conforme a evolução do projeto.

## V1

- `platform` (Docker Compose, PostgreSQL, Keycloak e `infra/edge` Nginx)
- `gateway-service`
- `auth-service`
- `people-service`
- **CI/CD** (pré-requisito desde a V1)

## V2

- `spaces-service`
- `booking-service`
- Observabilidade

## V3

- `academic-service`
- `faculty-service`
- `enrollment-service`
- `academic-schedule-service` *(por último, fechando também o vínculo de reserva acadêmica em `booking-service`)*
