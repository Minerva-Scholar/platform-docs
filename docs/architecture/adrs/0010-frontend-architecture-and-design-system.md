# ADR-0010: Arquitetura Frontend (Micro Frontends) e Design System

- **Status:** Aceito
- **Data:** 2026-12-03

## Contexto

O **Minerva-Scholar** adota uma topologia multi-repo modular no backend ([ADR-0002](0002-multi-repo-submodules.md), [ADR-0003](0003-domain-boundaries-and-auth-split.md)), com evolução incremental ([ADR-0007](0007-incremental-evolution.md)) e suporte a multi-tenancy e RBAC ([ADR-0009](0009-multitenancy-identity-and-rbac.md)).

Para a camada web em **Angular**, precisamos definir:

1. Como estruturar a independência entre a moldura da aplicação, o Design System e os módulos de domínio.
2. Qual estratégia de UI adotar para garantir controle visual completo sem reimplementar acessibilidade (WAI-ARIA), navegação por teclado e comportamentos comuns.
3. Como organizar theming (Light/Dark Mode e futuro suporte multi-tenant) e fluxo de desenvolvimento sem acoplar o ciclo do frontend ao repositório `platform` da API.

## Decisão

!!! info "Decisão"
    ### 1. Topologia de Micro Frontends (MFE) em Runtime

    Adota-se uma arquitetura de **Micro Frontends em runtime** usando **`@angular-architects/native-federation`** (baseado em *Import Maps* e `esbuild`), distribuída em repositórios independentes conforme a [ADR-0008](0008-naming-and-repository-layout.md):

    - **`web-ui` (`@minerva-scholar/ui`):** biblioteca de Design System agnóstica de negócio, publicada no GitHub Packages.
    - **`web-contracts` (`@minerva-scholar/web-contracts`):** biblioteca leve de contratos compartilhados entre Shell e MFEs (contexto de autenticação, `tenant_id`, `account_type`, diretivas/guards de escopo, tipos de erro RFC 9457), publicada no GitHub Packages — análoga ao `java-service-starter` no backend.
    - **`web-shell`:** aplicação *Host* responsável pela moldura do sistema (header, sidebar/navbar, footer), telas de autenticação/sessão, tratamento global de erros, roteamento raiz e carregamento dinâmico dos módulos via manifesto de federação.
    - **`<modulo>-web` (ex.: `people-web`, `spaces-web`, `academic-web`):** repositórios independentes de Micro Frontends que expõem suas rotas filhas para injeção no `web-shell`. A granularidade dos MFEs **não é 1:1 com os serviços backend**, sendo definida por fronteiras coesas de jornada e acoplamento de interface (por exemplo, `academic-schedule-service` não possui um MFE próprio por ser fortemente acoplado ao fluxo de `academic-web`, sendo atendido dentro dele).
    - **`web-platform`:** repositório agregador exclusivo do frontend (com fluxo de desenvolvimento e orquestração separados de `platform/`, que permanece dedicado à API e infraestrutura backend).

    ### 2. Design System Próprio sobre Primitivos Headless

    O `web-ui` é construído sobre **primitivos *headless*** para delegar acessibilidade e comportamentos complexos mantendo 100% de controle sobre HTML e estilização:

    - **Framework e tooling:** **Angular 22** (componentes *standalone* e Signals) gerenciado com **`pnpm`**.
    - **Primitivos de acessibilidade e comportamento:** **Angular Primitives (`ng-primitives`)**.
    - **Estilização:** **Tailwind CSS v4** (*CSS-first*).
    - **Construção incremental:** os componentes do `web-ui` são criados sob demanda conforme as fatias verticais dos domínios exigirem ([ADR-0007](0007-incremental-evolution.md)), evitando criar catálogos especulativos antes das telas reais.
    - **Componentes especialistas (sob demanda):** para necessidades de alta densidade típicas de ERP (como tabelas avançadas, calendários ou gráficos), podem ser adotadas bibliotecas especialistas *headless* ou focadas (ex.: `@tanstack/angular-table`), estilizadas com os mesmos tokens do `web-ui`.

    ### 3. Theming e Design Tokens Semânticos

    - Toda a estilização dos componentes utiliza **Design Tokens semânticos via CSS Custom Properties** (ex.: `--color-primary`, `--color-surface`, `--color-foreground`, `--color-border`), evitando cores literais fixas nos componentes.
    - A base nasce com suporte a **Light e Dark Mode** e preparada para sobrescrita de tema por **`tenant_id`** (`data-theme` / CSS Variables carregadas pelo `web-shell`), em alinhamento com a [ADR-0009](0009-multitenancy-identity-and-rbac.md).

    ### 4. Fronteiras e Contratos Shell ↔ MFE

    - O `web-shell` é o único responsável por gerenciar a sessão com o `auth-service` (via `edge`/`gateway`) e expor o estado autenticado através dos contratos de `web-contracts`.
    - Módulos `<modulo>-web` **não** reimplementam autenticação nem importam diretamente código de outros módulos `<modulo>-web`; a comunicação entre módulos ocorre por navegação de rotas ou contratos explícitos providos pelo `web-shell`.
    - Dependências centrais (`@angular/*`, `rxjs`, `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`) devem ser compartilhadas como *singletons* na configuração de Native Federation para evitar duplicação de runtime no navegador.

## Visão da Topologia

```mermaid
flowchart TB
    UI["web-ui (@minerva-scholar/ui)"]
    CT["web-contracts (@minerva-scholar/web-contracts)"]
    SH["web-shell (Host / Moldura + Auth)"]
    M1["people-web (MFE)"]
    M2["spaces-web (MFE)"]
    MN["academic-web (MFE)"]

    UI -.->|"npm / shared"| SH
    UI -.->|"npm / shared"| M1
    UI -.->|"npm / shared"| M2
    CT -.->|"npm / shared"| SH
    CT -.->|"npm / shared"| M1
    CT -.->|"npm / shared"| M2
    SH -->|"Native Federation"| M1
    SH -->|"Native Federation"| M2
    SH -->|"Native Federation"| MN
```

## Consequências

- **Positivas:**
    - Liberdade visual total no Design System (`web-ui`) sem o custo de implementar acessibilidade, gestão de foco e overlays do zero.
    - Independência real de código, build e deploy entre moldura (`web-shell`), bibliotecas (`web-ui`, `web-contracts`) e módulos de interface (`<modulo>-web`), espelhando a topologia modular do backend sem forçar acoplamento 1:1.
    - Separação clara entre o fluxo de desenvolvimento da API (`platform`) e do frontend (`web-platform`).
    - Theming pronto desde a base para Light/Dark Mode e futura personalização por instituição (*multi-tenant*).
- **Negativas:**
    - Maior sobrecarga operacional de múltiplos repositórios, pipelines de CI/CD e versionamento sincronizado de versões *major* do Angular entre `web-shell` e MFEs.
    - Exige disciplina no compartilhamento de estilos/tokens do Tailwind v4 entre Shell e MFEs e no versionamento compatível de `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`.
