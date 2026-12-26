# Gitflow e Padrões de Pull Request

Este guia define o modelo de branches, o padrão de commits, as convenções de Pull Request e o versionamento dos repositórios do **Minerva-Scholar**.

---

## 1. Modelo de Branches

!!! info "Decisão"
    - **Repositórios de código** (`java-service-*`, `*-service`, `web-ui`, `web-contracts`, `web-shell` e `*-web`):
        - `develop` é a **branch padrão de trabalho**; nunca se commita diretamente na `main`.
        - Branches derivadas de `develop` (`feature/*`, `fix/*`) são **opcionais**, indicadas para mudanças longas, e voltam para `develop` via Pull Request.
        - `main` é a **branch de release**, atualizada apenas via Pull Request de release vindo de `develop`.
    - **Repositórios de branch única (`platform`, `web-platform`, `platform-docs` e `.github`):**
        - `main` é a única branch, e esses repositórios não têm releases. No `platform-docs`, cada push publica o site no GitHub Pages; no `.github`, os workflows reutilizáveis são consumidos diretamente da `main` ([CI/CD](../devops/ci-cd.md)).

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
    - **Pastas locais de trabalho:** o `.gitignore` de todo repositório Java lista as pastas locais de trabalho, que nunca são versionadas. A lista de referência é a do `.gitignore` do `java-service-template`.
    - **Fim de linha do `mvnw`:** todo repositório Java versiona um `.gitattributes` com `mvnw text eol=lf`. Assim o `mvnw` mantém LF mesmo no Windows com `core.autocrlf=true`, e o `docker build` não falha ao executá-lo na imagem Linux.

---

## 3. Padrões de Pull Request

### Título

!!! info "Decisão"
    O título de todo Pull Request segue **Conventional Commits** em `pt-BR` e é validado automaticamente pelo workflow `pr-title-lint.yml`. O escopo é opcional e `!` marca uma mudança incompatível:

    | Destino | Formato |
    | --- | --- |
    | `main` (release) | `[vX.Y.Z] <tipo>(<escopo>): <descrição curta>` |
    | Demais branches | `<tipo>(<escopo>): <descrição curta>` |

    Exemplos:

    - `feat: adiciona endpoint de pessoas`
    - `fix(auth): corrige expiração de token`
    - `[v0.1.0] feat: primeira versão funcional do people-service`

### Descrição

!!! info "Decisão"
    - Use o template oficial da organização (`.github/PULL_REQUEST_TEMPLATE.md` no repositório `.github`), **removendo seções vazias ou não aplicáveis** em vez de deixar placeholders.
    - Descreva apenas o **diff entre a versão lançada na `main` e a `develop`**, sem narrar bugs ou estados intermediários da branch.

### PR de desenvolvimento (branch derivada → `develop`)

- Deve passar obrigatoriamente pelo workflow de CI antes do merge.

### PR de release (`develop` → `main`)

Ao fazer merge desse PR na `main`, a automação de CD cria a tag Git `vX.Y.Z` e publica o artefato correspondente (detalhes em [CI/CD](../devops/ci-cd.md)).

---

## 4. Versionamento

!!! info "Decisão"
    Os repositórios seguem **SemVer pragmático**:

    - **Patch** (`v0.X.Y+1`): ajustes pequenos ou aditivos e atualizações de dependências sem mudança estrutural.
    - **Minor** (`v0.X+1.0`): novas funcionalidades estruturais ou novos serviços. A primeira release de um repositório é `v0.1.0`.

---

## 5. Ordem de Release

!!! info "Decisão"
    Bibliotecas base (`java-service-starter`, `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`) são publicadas e confirmadas no GitHub Packages **antes** de atualizar a dependência e abrir Pull Requests nos repositórios consumidores. No frontend, a ordem entre o `web-shell` e os módulos depende do que mudou na biblioteca: [Ordem de atualização entre shell e módulos](../engineering/frontend.md#ordem-de-atualizacao).

    **Ponteiros de submódulo no `platform` e no `web-platform`:** o ponteiro de um repositório só muda quando sai uma release dele. Ele aponta para o commit de merge da release na `main`, que recebe a tag `vX.Y.Z`, nunca para um commit da `develop`. Antes da primeira release, aponta para o commit inicial da `main`. No `platform`, o ponteiro não afeta o CI, que valida o compose sem baixar os submódulos, nem o compose local, que monta as imagens a partir da pasta de cada serviço. Por isso, atualizá-lo a cada push da `develop` só geraria commits de ponteiro.
