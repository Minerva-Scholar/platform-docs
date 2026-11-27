# ADR-0002: Topologia Multi-repo com Git Submodules

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

O projeto é composto por múltiplos microsserviços, camada de borda e um site de documentação. Era necessário escolher entre concentrar todos os serviços em um monorepo único ou separar cada serviço em seu próprio repositório.

## Decisão

!!! info "Decisão"
    O Minerva-Scholar adota uma **topologia multi-repo**:

    - Cada microsserviço vive em seu próprio repositório Git.
    - O repositório agregador `platform/` reúne os serviços via **Git submodules** e concentra a orquestração local de ambiente.
    - O repositório `platform-docs/` permanece separado e dedicado à documentação da plataforma.

## Consequências

- **Positivas:** isolamento completo de ciclo de vida, histórico de commits, permissões e pipelines de CI/CD por serviço.
- **Negativas:** maior cuidado operacional ao sincronizar ponteiros de submodules no repositório agregador `platform/` e ao coordenar mudanças que tocam mais de um serviço.
