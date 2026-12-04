# ADR-0009: Modelo de Multi-tenancy, Identidade e RBAC

- **Status:** Aceito
- **Data:** 2026-11-29

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-03 | Registrado que na V1 o schema de domínio `pessoas` (`people-service`) inicia sem coluna `tenant_id`, mantendo a infraestrutura de multi-tenancy (`tenant_id` no Keycloak e header `X-Tenant-Id` no gateway/starter) pronta para ativação nas fases seguintes. |

## Contexto

O Minerva-Scholar precisa suportar múltiplas instituições de ensino isoladas, separar claramente a experiência e as contas de alunos e funcionários (permitindo acúmulo de funções dentro de cada mundo) e aplicar controle de acesso granular sem inflar o tamanho do JWT trafegado entre cliente e `gateway`.

## Decisão

!!! info "Decisão"
    ### 1. Multi-tenancy em Realm Único (Keycloak Organizations)

    - O Keycloak opera com **um único Realm** para a plataforma, modelando instituições de ensino como **Keycloak Organizations** (`tenant_id`).
    - O isolamento de dados entre instituições nas consultas e escritas é responsabilidade de cada microsserviço usando o `X-Tenant-Id` propagado pelo `gateway`.

    ### 2. Dois Mundos de Conta (`STUDENT` e `STAFF`)

    - Existem dois mundos distintos de conta no mesmo Realm, diferenciados pelo atributo/claim `account_type`: **`STUDENT`** (alunos) e **`STAFF`** (funcionários).
    - Uma mesma pessoa que atue nos dois mundos possui contas separadas em cada mundo.
    - Dentro de cada mundo, a conta acumula múltiplas funções (ex.: funcionário + docente em `STAFF`; graduação + pós-graduação em `STUDENT`) por meio de **Groups** e **Client Roles** no Keycloak.

    ### 3. Autorização Híbrida (RBAC Granular + ABAC no Domínio)

    - **Capacidade (Keycloak):** permissões granulares modeladas como **Client Roles** por serviço (ex.: `booking:read`, `booking:approve`) e agrupadas em perfis via **Groups** / *Composite Roles*, permitindo criar novos perfis sem alterar código dos serviços.
    - **Contexto/propriedade (Serviços):** regras dependentes de relacionamento ou propriedade do recurso (ex.: docente só lança presença nas próprias turmas; aluno só consulta sua matrícula) são validadas dentro de cada microsserviço de domínio.

    ### 4. Gateway Token Enrichment e JWKS

    - **JWT externo leve:** o token emitido pelo Keycloak ao cliente carrega apenas identidade mínima (`sub`, `email`, `tenant_id`, `account_type`), evitando crescimento ilimitado do header `Authorization`.
    - **JWKS encapsulado:** o `auth-service` expõe `GET /auth/v1/.well-known/jwks.json` encapsulando o Keycloak como camada anticorrupção; o `gateway` mantém o JWKS em cache.
    - **Permissões filtradas por serviço destino:** ao rotear para um serviço (ex.: `booking-service`), o `gateway` consulta o `auth-service` (com cache curto por `(userId, tenantId, targetService)` — em memória na V1, Redis sob demanda depois) e injeta em `X-User-Scope` **apenas as permissões daquele serviço**, junto com `X-User-Id`, `X-User-Email`, `X-Tenant-Id` e `X-Account-Type`.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant G as Gateway (+ Cache)
    participant A as auth-service / Keycloak
    participant S as Serviço de Domínio

    C->>G: Bearer JWT leve (sub, email, tenant_id, account_type)
    G->>G: Valida assinatura via JWKS (em cache)
    G->>A: (cache miss) Permissões do usuário para o serviço destino
    A-->>G: Permissões filtradas do serviço
    G->>S: X-User-Id, X-User-Email, X-Tenant-Id, X-Account-Type, X-User-Scope
```

## Consequências

- **Positivas:** JWT externo sempre compacto, isolamento real do Keycloak atrás do `auth-service`, evolução de perfis sem deploy de serviços, suporte nativo a múltiplas instituições em um único Realm e separação limpa entre contas de alunos e funcionários.
- **Negativas:** exige cache eficiente no `gateway` para resolução de permissões, endpoint interno de permissões no `auth-service`, disciplina de filtro por `tenant_id` nos serviços de domínio e inclusão dos headers `X-Tenant-Id` e `X-Account-Type` no `minerva-service-starter`.
