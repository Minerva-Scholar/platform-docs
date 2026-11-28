# CI/CD

Este documento descreve os fluxos de integração contínua (CI) e entrega contínua (CD) executados via **GitHub Actions** nos repositórios do **Minerva-Scholar**.

---

## 1. Visão Geral dos Fluxos

```mermaid
flowchart LR
    PRDev["PR / Push em develop"] --> CI["CI: ./mvnw verify + docker build"]
    PRRel["PR develop -> main<br/>[vX.Y.Z] tipo: ..."] --> Merge["Merge na main"]
    Merge --> Tag["Cria tag Git vX.Y.Z"]
    Tag --> GHCR["Build e push de imagem<br/>ghcr.io/minerva-scholar/&lt;service&gt;:vX.Y.Z"]
```

---

## 2. CI — Microsserviços e Gateway

!!! info "Decisão"
    Disparado em `pull_request` e `push` na branch `develop`:

    1. Compilação e execução de testes com `./mvnw verify`.
    2. Validação do `Dockerfile` com `docker build` (sem push de imagem).

---

## 3. CI — Repositório Agregador (`platform`)

!!! info "Decisão"
    Disparado em `pull_request` e `push` na branch `develop`:

    1. Validação da composição de serviços (`docker compose config`).
    2. Validação de sintaxe da configuração do `edge` (`nginx.conf`).

---

## 4. CD — Release e Publicação de Imagens

!!! info "Decisão"
    Disparado no **merge** de um Pull Request de `develop` para `main` cujo título siga o padrão `[vX.Y.Z] <tipo>(<escopo opcional>): <descrição>` ([Gitflow e PRs](../contributing/gitflow.md)):

    1. Extrai a versão `vX.Y.Z` do título do PR.
    2. Cria automaticamente a tag Git `vX.Y.Z` no repositório.
    3. Constrói e publica a imagem Docker no **GitHub Container Registry (GHCR)**:
       `ghcr.io/minerva-scholar/<service>:vX.Y.Z`
    4. Autenticação realizada via `GITHUB_TOKEN` nativo (sem credenciais externas).

---

## 5. CI/CD — Documentação (`platform-docs`)

!!! info "Decisão"
    - **Em `pull_request` para `main`:** executa `uv sync --frozen` e `uv run zensical build --clean` para validar o build.
    - **Em `push` na `main` (ou disparo manual):** executa o build e publica o artefato `./site` no GitHub Pages via `actions/deploy-pages`.
