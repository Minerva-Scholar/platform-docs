# ADR-0003: Separação de `auth`/`pessoas` e 7 Domínios de Negócio

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

A modelagem inicial agrupa `tb_usuario` junto às entidades cadastrais em `pessoas` e divide o ERP acadêmico em 7 domínios coesos (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`). Na arquitetura de referência, autenticação e identidade de acesso pertencem a um serviço dedicado na camada de borda.

## Decisão

!!! info "Decisão"
    A arquitetura separa explicitamente:

    - **Camada de borda e plataforma:** `edge` (Nginx), `gateway` (Spring Cloud Gateway) e `auth` (credenciais, autenticação e emissão de tokens — retirando a responsabilidade de `tb_usuario` do domínio `pessoas`).
    - **Domínios de negócio:** mantêm-se os **7 domínios** como serviços independentes (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`), construídos gradualmente.

## Consequências

- **Positivas:** isola preocupações de segurança/credenciais do cadastro institucional e preserva fronteiras claras de domínio desde o início, evitando refatorações estruturais futuras.
- **Negativas:** maior quantidade total de serviços quando o sistema estiver completo, mitigada pela construção incremental ([ADR-0007](0007-incremental-evolution.md)).
