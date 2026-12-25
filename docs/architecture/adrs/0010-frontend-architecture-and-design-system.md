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

    - A interface é dividida em **Micro Frontends (MFEs) em runtime**, com **`@angular-architects/native-federation`**. Cada módulo web é compilado e publicado sem recompilar os demais.
    - A moldura (`web-shell`), os contratos (`web-contracts`) e o Design System (`web-ui`) são repositórios separados dos módulos. O Design System não conhece o negócio.
    - **Os módulos web não acompanham os serviços 1:1:** a divisão segue as fronteiras de jornada e de interface. Um serviço muito acoplado ao fluxo de outro é atendido dentro do módulo dele.
    - O frontend tem o próprio agregador (`web-platform`), para que o desenvolvimento dele não dependa do ciclo da API.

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

    - O `web-shell` é o único responsável pela sessão. Os módulos recebem o estado autenticado por contrato e não reimplementam autenticação.
    - Um módulo nunca importa código de outro. Eles se comunicam por rotas e por contratos explícitos.
    - As dependências centrais são compartilhadas em uma única instância, para não duplicar o runtime no navegador.

A divisão de responsabilidades está em [Contratos Frontend](../frontend-contracts.md), e as regras de código, em [Engenharia Frontend](../../engineering/frontend.md).

## Consequências

- **Positivas:**
    - Liberdade visual total no Design System (`web-ui`) sem o custo de implementar acessibilidade, gestão de foco e overlays do zero.
    - Independência real de código, build e deploy entre moldura (`web-shell`), bibliotecas (`web-ui`, `web-contracts`) e módulos de interface (`<modulo>-web`), espelhando a topologia modular do backend sem forçar acoplamento 1:1.
    - Separação clara entre o fluxo de desenvolvimento da API (`platform`) e do frontend (`web-platform`).
    - Theming pronto desde a base para Light/Dark Mode e futura personalização por instituição (*multi-tenant*).
- **Negativas:**
    - Maior sobrecarga operacional de múltiplos repositórios, pipelines de CI/CD e versionamento sincronizado de versões *major* do Angular entre `web-shell` e MFEs.
    - Exige disciplina no compartilhamento de estilos/tokens do Tailwind v4 entre Shell e MFEs e no versionamento compatível de `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`.
