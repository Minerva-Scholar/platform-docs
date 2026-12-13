# Visão Geral da Arquitetura

O **Minerva-Scholar** é um ERP Acadêmico modular baseado em microsserviços, tomando como referência arquitetural a disciplina *Plataformas, Microsserviços, DevOps e APIs / System Architecture*.

---

## 1. Camadas e Fronteiras de Domínio

!!! info "Decisão"
    A plataforma separa infraestrutura de borda/identidade dos domínios de negócio. Cada domínio corresponde a um serviço independente com schema próprio no PostgreSQL ([ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md), [ADR-0004](adrs/0004-schema-per-service.md)).

### Camada de borda e plataforma

- **`edge` (Nginx):** ponto único de entrada HTTP.
- **`gateway` (Spring Cloud Gateway):** roteia para os serviços, valida a autenticação e aplica a política de acesso que cada serviço publica ([ADR-0013](adrs/0013-edge-authentication-and-authorization.md)).
- **`auth`:** camada anticorrupção sobre o Keycloak, com login, tokens, permissões e perfis, separada do cadastro de `pessoas`.
- **Keycloak:** provedor de identidade, com o modelo de multi-tenancy e RBAC da [ADR-0009](adrs/0009-multitenancy-identity-and-rbac.md).

O fluxo completo está em [Autenticação e Autorização](auth-flow.md).

### Domínios de negócio (7 schemas)

| Schema (banco em `pt-BR`) | Responsabilidade principal |
| --- | --- |
| `pessoas` | Identidade cadastral das pessoas e vínculos institucionais (sem credenciais de acesso). |
| `docencia` | Representação acadêmica e regras específicas de atuação docente. |
| `academico` | Programas, cursos, currículos, séries, disciplinas, turmas, horários recorrentes e alocações planejadas. |
| `matriculas` | Vínculo acadêmico do aluno com programas, currículos e turmas. |
| `agenda_academica` | Ocorrências concretas das atividades, ajustes operacionais do dia a dia e controle de presença. |
| `espacos` | Inventário e classificação de espaços físicos (edifícios, andares, salas e rótulos). |
| `reservas` | Solicitação, aprovação e utilização de espaços (incluindo vínculo com ocorrências acadêmicas). |

### Dependências lógicas entre os domínios

O grafo abaixo representa dependências lógicas entre os domínios (sem ciclos). **Não** há FKs nem *joins* entre schemas no banco — toda integração ocorre via API ou eventos ([ADR-0004](adrs/0004-schema-per-service.md), [ADR-0006](adrs/0006-hybrid-communication.md)).

```mermaid
flowchart LR
    pessoas[pessoas]
    docencia[docencia]
    academico[academico]
    matriculas[matriculas]
    agenda[agenda_academica]
    espacos[espacos]
    reservas[reservas]

    pessoas --> docencia
    pessoas --> matriculas
    pessoas --> reservas

    docencia --> academico
    docencia --> agenda

    academico --> matriculas
    academico --> agenda

    matriculas --> agenda
    agenda --> reservas
    espacos --> reservas
```

---

## 2. Stack Tecnológica de Referência

!!! info "Decisão"
    Stack base adotada ([ADR-0005](adrs/0005-technology-stack.md)):

    - **Backend principal:** Java 21, Spring Boot, Spring Cloud, Maven (sem Lombok; DTOs como Java `record`).
    - **Serviços auxiliares (opcional):** Python 3.12 com FastAPI e `uv` onde fizer sentido.
    - **Persistência e mensageria:** PostgreSQL (1 schema por serviço), Redis, Apache Kafka (KRaft).
    - **Borda e observabilidade:** Nginx, OpenTelemetry + `grafana/otel-lgtm`.
    - **Ambiente e testes de carga:** Docker Compose e k6.

!!! warning "Estado atual (mutável)"
    Os componentes de infraestrutura (como Redis e Kafka) entram gradualmente conforme demanda e medição (*Measure first*, [ADR-0007](adrs/0007-incremental-evolution.md)).

As decisões arquiteturais detalhadas e seus eventuais pontos em aberto estão registrados em [ADRs](adrs/index.md).
