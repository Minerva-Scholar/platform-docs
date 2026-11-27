# ADR-0006: Comunicação Híbrida (Síncrona e Assíncrona)

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

Com o isolamento estrito de schemas ([ADR-0004](0004-schema-per-service.md)), toda interação entre os serviços do Minerva-Scholar precisa ocorrer pela rede. Parte das operações exige resposta imediata (consultas e validações síncronas), enquanto outras propagam mudanças de estado entre domínios (ex.: impacto de alterações de agenda sobre reservas).

## Decisão

!!! info "Decisão"
    A comunicação entre serviços segue um modelo **híbrido**:

    - **Síncrona (HTTP/REST):** utilizada para consultas e comandos que exigem resposta imediata ao chamador.
    - **Assíncrona (mensageria/eventos):** utilizada para propagar eventos de domínio e desacoplar efeitos colaterais entre serviços.

## Consequências

- **Positivas:** combina simplicidade nos fluxos diretos com resiliência e desacoplamento temporal nos fluxos reativos entre domínios.
- **Negativas:** exige definição clara de contratos HTTP e de eventos, além de tratamento explícito de falhas parciais e consistência eventual.

## Pontos em Aberto

!!! question "Em aberto"
    Os detalhes contratuais abaixo ainda não foram decididos e serão tratados em ADRs dedicados:

    - Formato padrão de erros HTTP (ex.: RFC 9457 `application/problem+json`).
    - Convenção de rotas e prefixos no gateway (com ou sem *path rewrite*).
    - Contrato de propagação de identidade e rastreabilidade via headers (ex.: `X-User-*`, `X-Request-Id`, `Idempotency-Key`).
    - Padrões de publicação/consumo de eventos (ex.: *Transactional Outbox*, idempotência, DLT e convenção de tópicos).
