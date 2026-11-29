# ADR-0003: Separação de `auth`/`pessoas` e 7 Domínios de Negócio

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-11-28 | Adotado Keycloak como IdP já na V1: `auth-service` atua como camada anticorrupção stateless (sem schema próprio) e `id_usuario` referencia o UUID (`sub`) do usuário no Keycloak. |
| 2026-11-28 | Definida a direção do vínculo lógico entre `auth-service` e `people-service`: `people-service` guarda `id_usuario` (`user_id`, sem FK), mantendo `auth-service` agnóstico a dados de negócio. |

## Contexto

A modelagem inicial agrupa `tb_usuario` junto às entidades cadastrais em `pessoas` e divide o ERP acadêmico em 7 domínios coesos (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`). Na arquitetura de referência, autenticação e identidade de acesso pertencem a um serviço dedicado na camada de borda.

## Decisão

!!! info "Decisão"
    A arquitetura separa explicitamente:

    - **Camada de borda e plataforma:** `edge` (Nginx), `gateway` (Spring Cloud Gateway), **Keycloak** (gestor de identidade / IdP) e `auth-service` (camada anticorrupção stateless sobre o Keycloak, sem banco próprio).
    - **Domínios de negócio:** mantêm-se os **7 domínios** como serviços independentes (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`), construídos gradualmente.
    - **Vínculo `auth-service` ↔ `people-service`:** `people-service` armazena o identificador lógico `id_usuario` (`user_id`, sem FK), correspondendo ao UUID (`sub`) do usuário no Keycloak. O `auth-service` e o Keycloak permanecem 100% agnósticos a dados cadastrais ou de negócio.

## Consequências

- **Positivas:** isola completamente preocupações de segurança/credenciais do domínio de pessoas (facilitando inclusive eventual adoção de um IdP externo como Keycloak) e preserva fronteiras claras desde o início.
- **Negativas:** maior quantidade total de serviços quando o sistema estiver completo (mitigada pela construção incremental, [ADR-0007](0007-incremental-evolution.md)), e serviços que precisarem resolver `person_id` a partir de `X-User-Id` consultarão o `people-service`.
