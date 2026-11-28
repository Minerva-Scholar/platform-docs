# ADR-0006: Comunicação Híbrida (Síncrona e Assíncrona)

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-11-28 | Detalhados os contratos transversais: erros RFC 9457, versionamento `/<service>/v1/...` sem rewrite no gateway, JWT RS256/JWKS com headers `X-User-*`, `X-Request-Id`, timeouts, `Idempotency-Key`, health check e padrões Kafka (Outbox, idempotência, DLT, envelope e tópicos). Registrado estudo futuro de Keycloak como IdP. |

## Contexto

Com o isolamento estrito de schemas ([ADR-0004](0004-schema-per-service.md)), toda interação entre os serviços do Minerva-Scholar precisa ocorrer pela rede. Parte das operações exige resposta imediata (consultas e validações síncronas), enquanto outras propagam mudanças de estado entre domínios (ex.: impacto de alterações de agenda sobre reservas).

## Decisão

!!! info "Decisão"
    A comunicação entre serviços segue um modelo **híbrido** com contratos transversais padronizados:

    ### 1. Comunicação síncrona (HTTP/REST)

    - **Erros e respostas:** erros no padrão **RFC 9457** (`application/problem+json`, via `ProblemDetail`); `POST` que cria recurso retorna `201 Created` com header `Location`.
    - **Rotas e versionamento:** versionamento *major* independente por serviço na URI no formato `/<service>/v1/...` (ex.: `/people/v1/...`, `/booking/v1/...`), criando nova versão apenas em *breaking changes*. Cada serviço já atende sob seu prefixo e o `gateway` encaminha **sem *path rewrite*** (`/<service>/**`).
    - **Autenticação e identidade:** `auth-service` emite **JWT RS256** e expõe **JWKS**; o `gateway` valida o token localmente via JWKS, **remove qualquer header `X-User-*` enviado pelo cliente** e injeta `X-User-Id`, `X-User-Email` e `X-User-Scope` para os serviços internos.
    - **Rastreabilidade, resiliência e saúde:**
      - `X-Request-Id` gerado/propagado no `edge` (Nginx) e registrado em logs/traces.
      - Toda chamada HTTP de saída define explicitamente `connect` e `read` timeouts.
      - Operações de escrita sensíveis a duplicidade (ex.: reservas, matrículas) exigem header `Idempotency-Key`.
      - Health check padrão em `GET /<service>/health` sem expor variáveis de ambiente.

    ### 2. Comunicação assíncrona (Kafka KRaft)

    - **Publicação confiável:** produtores utilizam **Transactional Outbox** (nunca publicar direto no Kafka dentro de uma transação de banco).
    - **Consumo resiliente:** consumidores são **idempotentes** (deduplicação por `eventId`) com encaminhamento para **DLT (Dead Letter Topic)** após esgotar retries.
    - **Envelope e tópicos:** envelope padrão contendo `eventId`, `eventType`, `occurredAt`, `producer`, `correlationId` e `payload`; tópicos no formato `<service>.<entity>.<event>` (ex.: `academic-schedule.session.canceled`).

## Consequências

- **Positivas:** padronização uniforme entre todos os microsserviços, versionamento independente sem *path rewrite*, validação de autenticação sem chamadas extras por requisição e garantia de entrega/idempotência nos fluxos assíncronos.
- **Negativas:** exige garantir isolamento de rede para que serviços internos não sejam acessíveis fora do `gateway` e impõe disciplina de Outbox/idempotência nos serviços que usarem eventos.

## Pontos em Aberto

!!! question "Em aberto"
    - Avaliar a adoção do **Keycloak** como gestor de identidade (IdP), mantendo o `auth-service` como camada anticorrupção (*Anti-Corruption Layer*). O contrato via JWKS/RS256 no `gateway` já isola os demais serviços dessa eventual mudança.
