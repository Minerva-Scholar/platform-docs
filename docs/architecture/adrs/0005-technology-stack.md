# ADR-0005: Stack Tecnológica de Referência

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

O Minerva-Scholar utiliza como referência a arquitetura apresentada na disciplina (edições 2026.2 e 2027.1). Definir uma stack base única reduz atrito entre repositórios e garante alinhamento com os padrões de observabilidade, testes de carga e entrega contínua.

## Decisão

!!! info "Decisão"
    Adota-se a seguinte stack de referência:

    - **Serviços principais:** Java 21 (LTS), Spring Boot, Spring Cloud (incluindo Spring Cloud Gateway) e Maven.
    - **Convenção Java:** sem Lombok; DTOs modelados como Java `record`.
    - **Serviços auxiliares (quando aplicável):** Python 3.12 com FastAPI e `uv`.
    - **Dados e mensageria:** PostgreSQL, Redis e Apache Kafka em modo KRaft.
    - **Borda e observabilidade:** Nginx, OpenTelemetry e `grafana/otel-lgtm`.
    - **Ambiente local e carga:** Docker Compose e k6.

## Consequências

- **Positivas:** alinhamento direto com a referência da disciplina, ecossistema maduro para microsserviços e observabilidade padronizada via OpenTelemetry.
- **Negativas:** maior consumo de memória em ambiente local quando muitos serviços JVM sobem simultaneamente, mitigado pela evolução incremental ([ADR-0007](0007-incremental-evolution.md)).

!!! question "Em aberto"
    As versões exatas de Spring Boot / Spring Cloud e a estratégia de orquestração em nuvem serão fixadas na inicialização do primeiro serviço.
