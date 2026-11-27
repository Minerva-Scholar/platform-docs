# Architecture Decision Records (ADRs)

Os **ADRs** registram decisões arquiteturais relevantes do projeto **Minerva-Scholar**, com seu contexto, a escolha feita e suas consequências.

!!! info "Decisão"
    ADRs são imutáveis após aceitos. Quando uma decisão muda, cria-se um novo ADR que marca o anterior como **Substituído**.

## Índice de ADRs

| Código | Título | Status |
| --- | --- | --- |
| [ADR-0001](0001-database-code-language-boundary.md) | Fronteira de idioma entre banco (`pt-BR`) e código (`en`) | Aceito |
| [ADR-0002](0002-multi-repo-submodules.md) | Topologia multi-repo com Git submodules | Aceito |
| [ADR-0003](0003-domain-boundaries-and-auth-split.md) | Separação de `auth`/`pessoas` e 7 domínios de negócio | Aceito |
| [ADR-0004](0004-schema-per-service.md) | Isolamento estrito de dados (um schema por serviço) | Aceito |
| [ADR-0005](0005-technology-stack.md) | Stack tecnológica de referência | Aceito |
| [ADR-0006](0006-hybrid-communication.md) | Comunicação híbrida (síncrona e assíncrona) | Aceito |
| [ADR-0007](0007-incremental-evolution.md) | Evolução incremental (*Measure first*) | Aceito |
