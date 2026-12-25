# ADR-0004: Isolamento Estrito de Dados (Um Schema por Serviço)

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

Os domínios do Minerva-Scholar possuem [relacionamentos lógicos entre si](../../index.md#dominios-de-negocio). Em uma arquitetura de microsserviços, compartilhar tabelas ou criar chaves estrangeiras entre schemas acopla o ciclo de vida dos serviços ao banco.

## Decisão

!!! info "Decisão"
    Cada serviço é dono exclusivo do seu próprio schema no PostgreSQL:

    - **Sem FKs nem *cross-schema joins*:** um serviço lê e escreve apenas nas tabelas do seu schema.
    - **Referências externas por ID lógico:** relacionamentos com outros domínios são armazenados como identificadores lógicos e resolvidos via API ou eventos.
    - **Migrações independentes:** cada serviço versiona e executa suas próprias migrações de schema (*append-only*).
    - **Exceção:** a tabela de contas é do `auth-service`, que não tem banco, e fica no schema do `people-service`. Ele a altera pela API interna, sem acessar o banco ([ADR-0003](0003-domain-boundaries-and-auth-split.md)).

## Consequências

- **Positivas:** permite evoluir, testar, versionar e eventualmente mover o schema de qualquer serviço para uma instância física dedicada de PostgreSQL sem reescrever consultas SQL.
- **Negativas:** a consistência entre domínios deixa de ser garantida por FKs do SGBD e passa a ser responsabilidade da camada de aplicação e da integração entre serviços.
