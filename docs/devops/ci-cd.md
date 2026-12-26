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

## 2. Centralização com Reusable Workflows

!!! info "Decisão"
    A lógica dos pipelines de todos os repositórios é centralizada como **Reusable Workflows (`workflow_call`)** no repositório especial da organização **`Minerva-Scholar/.github`**.

    - Cada repositório mantém apenas arquivos chamadores mínimos em `.github/workflows/` (`ci.yml` e `release.yml`) para disparar os gatilhos (`push`, `pull_request`), referenciando o workflow central (ex.: `uses: Minerva-Scholar/.github/.github/workflows/java-service-ci.yml@main`).
    - A referência oficial é **`@main`**: uma correção num workflow central passa a valer para todos os repositórios de uma vez. Uma mudança incompatível é publicada como **workflow novo**, nunca como alteração do existente.
    - O título de todo Pull Request é validado por `pr-title-lint.yml` ([Gitflow e PRs](../contributing/gitflow.md)).

    **OBS.:** Se o repositório `.github` for privado, é necessário habilitar o acesso interno da organização em *Settings → Actions → General → Access*.

---

## 3. CI dos Microsserviços e do Gateway

!!! info "Decisão"
    Disparado em `pull_request` e `push` na branch `develop`:

    1. Compilação e execução de testes com `./mvnw verify`.
    2. Validação do `Dockerfile` com `docker build` (sem push de imagem).

!!! info "Decisão"
    **Credenciais do GitHub Packages no `docker build`:** o `Dockerfile` dos serviços Java baixa o `minerva-service-starter` do GitHub Packages usando dois *secrets* de build. Nenhum deles fica gravado na imagem.

    - `maven_settings`: o `settings.xml`, montado em `/root/.m2/settings.xml`.
    - `github_packages_token`: o token, exposto ao Maven como a variável `GITHUB_PACKAGES_TOKEN`.

    ```dockerfile
    RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
        --mount=type=secret,id=github_packages_token,env=GITHUB_PACKAGES_TOKEN \
        ./mvnw package -DskipTests -B
    ```

    - **CI e release:** o workflow central gera um `settings.xml` com o `GITHUB_TOKEN` e passa apenas `maven_settings`.
    - **Compose local:** o `settings.xml` do desenvolvedor lê a senha de `${env.GITHUB_PACKAGES_TOKEN}`, e o compose passa o *secret* `github_packages_token` a partir da variável de ambiente de mesmo nome. O token nunca fica escrito em arquivo.

---

## 4. CI do Repositório Agregador (`platform`)

!!! info "Decisão"
    Disparado em `pull_request` e `push` na branch `main`, sem verificação do título, porque o `platform` não tem releases:

    1. Validação da composição de serviços (`docker compose config`).
    2. Validação de sintaxe da configuração do `edge` (`nginx.conf`).

---

## 5. CD: Release e Publicação de Imagens

!!! info "Decisão"
    Disparado no **merge** de um Pull Request de `develop` para `main` cujo título siga o padrão `[vX.Y.Z] <tipo>(<escopo opcional>): <descrição>` ([Gitflow e PRs](../contributing/gitflow.md)):

    1. Extrai a versão `vX.Y.Z` do título do PR.
    2. Cria automaticamente a tag Git `vX.Y.Z` no repositório.
    3. Constrói e publica a imagem Docker no **GitHub Container Registry (GHCR)**:
       `ghcr.io/minerva-scholar/<service>:vX.Y.Z`
    4. Autenticação realizada via `GITHUB_TOKEN` nativo (sem credenciais externas).

---

## 6. CI/CD das Bibliotecas Java (`java-service-starter`)

!!! info "Decisão"
    - **CI (`develop` e PRs):** executa `./mvnw verify` via `java-library-ci.yml`.
    - **CD (merge de PR `develop` → `main` com título `[vX.Y.Z] <tipo>(<escopo opcional>): <descrição>`):** via `java-library-release.yml`, define a versão `X.Y.Z` em todos os módulos (que ficam em `-SNAPSHOT` na `develop`), executa `./mvnw deploy` publicando os módulos no **GitHub Packages**, todos com a mesma versão (ex.: `org.minervascholar:minerva-service-starter:X.Y.Z`), com `GITHUB_TOKEN` e cria a tag Git `vX.Y.Z`.

---

## 7. CI/CD do Frontend

### Bibliotecas npm (`web-ui`, `web-contracts`)

!!! info "Decisão"
    - **CI (`develop` e PRs):** via `web-library-ci.yml`, executa `pnpm install --frozen-lockfile`, `pnpm format:check`, `pnpm typecheck` (na biblioteca que tiver esse script), `pnpm test` e `pnpm build` (e, opcionalmente, o build do Storybook).
    - **CD (merge de PR `develop` → `main` com título `[vX.Y.Z] ...`):** via `web-library-release.yml`, define a versão `X.Y.Z` no `package.json`, executa o build, publica o pacote no **GitHub Packages** sob o escopo `@minerva-scholar` a partir do diretório de saída do build e cria a tag Git `vX.Y.Z`.

### Aplicações (`web-shell`, `<modulo>-web`)

!!! info "Decisão"
    - **CI (`develop` e PRs):** via `web-app-ci.yml`, executa `pnpm install --frozen-lockfile`, `pnpm format:check`, `pnpm test` e `pnpm build` e valida o `Dockerfile` com `docker build` (sem push de imagem).
    - **CD (merge de PR `develop` → `main` com título `[vX.Y.Z] ...`):** via `web-app-release.yml`, cria a tag Git `vX.Y.Z` e constrói e publica a imagem no **GHCR** (`ghcr.io/minerva-scholar/<repositorio>:vX.Y.Z`).
    - O acesso ao registry `@minerva-scholar` durante o `docker build` usa um segredo BuildKit (`npmrc`), sem gravar o token na imagem.

---

## 8. CI/CD da Documentação (`platform-docs`)

!!! info "Decisão"
    - **Em `pull_request` para `main`:** executa `uv sync --frozen` e `uv run zensical build --clean` para validar o build.
    - **Em `push` na `main` (ou disparo manual):** executa o build e publica o artefato `./site` no GitHub Pages via `actions/deploy-pages`.
