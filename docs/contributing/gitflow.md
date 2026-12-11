# Gitflow e Padrões de Pull Request

Este guia define o modelo de branches, o padrão de commits e as convenções de Pull Request dos repositórios do **Minerva-Scholar**.

---

## 1. Modelo de Branches

!!! info "Decisão"
    - **Repositórios de código** (`java-service-starter`, `java-service-template`, `platform`, `*-service`, `web-ui`, `web-contracts`, `web-platform` e `*-web`):
        - `develop` é a **branch padrão de trabalho**; nunca se commita diretamente na `main`.
        - Branches derivadas de `develop` (`feature/*`, `fix/*`) são **opcionais**, indicadas para mudanças longas, e voltam para `develop` via Pull Request.
        - `main` é a **branch de release**, atualizada apenas via Pull Request de release vindo de `develop`.
    - **Repositórios de branch única (`platform-docs` e `.github`):**
        - `main` é a única branch. No `platform-docs`, cada push publica o site no GitHub Pages; no `.github`, os workflows reutilizáveis são consumidos diretamente da `main` ([CI/CD](../devops/ci-cd.md)).

```mermaid
%%{init: { 'theme': 'base', 'themeVariables': { 'git0': '#2563eb', 'git1': '#059669', 'gitBranchLabel0': '#ffffff', 'gitBranchLabel1': '#ffffff', 'commitLabelColor': '#f8fafc', 'commitLabelBackground': '#1e293b', 'tagLabelColor': '#0f172a', 'tagLabelBackground': '#e2e8f0', 'tagLabelBorder': '#94a3b8' } }}%%
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "feat: A"
    commit id: "fix: B"
    checkout main
    merge develop id: "[v0.1.0]" tag: "v0.1.0"
```

---

## 2. Padrão de Commits

!!! info "Decisão"
    - **Commits atômicos e compiláveis:** cada commit representa uma única responsabilidade coesa e deixa o projeto compilável por si só. Regra prática: se o título precisa de "e" para descrever duas responsabilidades distintas, o commit não está atômico.
    - **Conventional Commits** com **título e corpo em português do Brasil (`pt-BR`, com acentos)**, descrevendo **o que** foi feito e **por quê**. Tipos aceitos: `feat`, `fix`, `refactor`, `perf`, `docs`, `style`, `test`, `build`, `ci`, `chore` e `revert`.
    - **Arquivos locais não versionados:** nunca são commitados nem referenciados em mensagens de commit.

---

## 3. Padrões de Pull Request

!!! info "Decisão"
    Todo Pull Request deve ter o título no padrão **Conventional Commits** em `pt-BR`.

### PR de desenvolvimento (`feature/*` / `fix/*` → `develop`)

- Formato: `<tipo>: <descrição curta>` (ex.: `feat: adiciona endpoint de pessoas`, `fix: corrige validação de vínculo`).
- Deve passar obrigatoriamente pelo workflow de CI antes do merge.

### PR de release (`develop` → `main`)

!!! info "Decisão"
    Todo PR de release de `develop` para `main` deve usar o prefixo SemVer seguido de Conventional Commits:

    ```text
    [vX.Y.Z] <tipo>(<escopo opcional>): <descrição curta>
    ```

    Exemplos:

    - `[v0.1.0] feat: primeira versão funcional do people-service`
    - `[v0.1.1] fix(auth): corrige expiração de token`

Ao fazer merge desse PR na `main`, a automação de CD cria a tag Git `vX.Y.Z` e publica a imagem correspondente (detalhes em [CI/CD](../devops/ci-cd.md)).
