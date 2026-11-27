# ADR-0001: Fronteira de Idioma entre Banco (`pt-BR`) e Código (`en`)

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

O modelo de dados do Minerva-Scholar utiliza terminologia acadêmica brasileira (`academico`, `pessoas`, `matriculas`, `tb_turma`, etc.), enquanto o padrão de engenharia do projeto exige código-fonte inteiramente em inglês (classes, métodos, DTOs, endpoints e variáveis).

## Decisão

!!! info "Decisão"
    Banco de dados e código de aplicação são tratados como mundos isolados quanto ao idioma:

    - **Banco de dados:** schemas, tabelas e colunas permanecem em `pt-BR` (minúsculas, sem acentos e sem hífens).
    - **Código de aplicação:** entidades, DTOs, repositórios, serviços, controladores e endpoints são escritos em inglês.
    - **Fronteira:** o mapeamento da camada de persistência (ex.: anotações `@Table` e `@Column`) traduz explicitamente entre os dois mundos.

## Consequências

- **Positivas:** preserva a semântica exata do domínio acadêmico brasileiro no banco sem poluir o código Java/Python com nomes bilíngues.
- **Negativas:** exige disciplina no mapeamento explícito da camada de persistência e consistência nos nomes traduzidos em inglês entre serviços.
