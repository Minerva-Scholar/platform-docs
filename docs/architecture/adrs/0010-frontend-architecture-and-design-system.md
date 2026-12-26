# ADR-0010: Arquitetura Frontend (Micro Frontends) e Design System

- **Status:** Aceito
- **Data:** 2026-12-03

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-26 | O Design System deixa de exigir uma única instância: o módulo com uma versão incompatível com a do shell carrega a própria. |
| 2026-12-23 | O tema por instituição deixa de depender do `tenant_id`, que não existe mais ([ADR-0016](0016-installation-and-customization.md)). |

## Contexto

O **Minerva-Scholar** adota uma topologia multi-repo modular no backend ([ADR-0002](0002-multi-repo-submodules.md), [ADR-0003](0003-domain-boundaries-and-auth-split.md)), com evolução incremental ([ADR-0007](0007-incremental-evolution.md)) e controle de acesso por perfis e permissões ([ADR-0009](0009-identity-and-rbac.md)).

Para a camada web em **Angular**, precisamos definir:

1. Como estruturar a independência entre a moldura da aplicação, o Design System e os módulos de domínio.
2. Qual estratégia de UI adotar para garantir controle visual completo sem reimplementar acessibilidade (WAI-ARIA), navegação por teclado e comportamentos comuns.
3. Como organizar theming (Light/Dark Mode e futuro tema por instituição) e fluxo de desenvolvimento sem acoplar o ciclo do frontend ao repositório `platform` da API.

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

    - Os componentes usam só **Design Tokens semânticos**, em CSS Custom Properties, e nunca cores literais.
    - Há suporte a **Light e Dark Mode** desde a base, que fica preparada para um tema por instituição ([ADR-0016](0016-installation-and-customization.md)).

    ### 4. Fronteiras e Contratos Shell ↔ MFE

    - O `web-shell` é o único responsável pela sessão. Os módulos recebem o estado autenticado por contrato e não reimplementam autenticação.
    - Um módulo nunca importa código de outro. Eles se comunicam por rotas e por contratos explícitos.
    - O Angular, o RxJS e os contratos (`web-contracts`) são compartilhados em uma única instância, porque a sessão, a navegação e a injeção de dependência precisam ser as mesmas no shell e nos módulos.
    - O Design System é compartilhado enquanto as versões são compatíveis. Um módulo com uma versão incompatível com a do shell carrega a própria, para que uma mudança incompatível no Design System não obrigue a publicar o shell e todos os módulos juntos.

A divisão de responsabilidades está em [Contratos Frontend](../frontend-contracts.md), e as regras de código, em [Engenharia Frontend](../../engineering/frontend.md).

## Consequências

- **Positivas:**
    - Liberdade visual total no Design System (`web-ui`) sem o custo de implementar acessibilidade, gestão de foco e overlays do zero.
    - Independência real de código, build e deploy entre moldura (`web-shell`), bibliotecas (`web-ui`, `web-contracts`) e módulos de interface (`<modulo>-web`), espelhando a topologia modular do backend sem forçar acoplamento 1:1.
    - Separação clara entre o fluxo de desenvolvimento da API (`platform`) e do frontend (`web-platform`).
    - Theming pronto desde a base para Light/Dark Mode e preparado para um tema por instituição.
- **Negativas:**
    - Maior sobrecarga operacional de múltiplos repositórios, pipelines de CI/CD e versionamento sincronizado de versões *major* do Angular entre `web-shell` e MFEs.
    - Exige disciplina no compartilhamento de estilos/tokens do Tailwind v4 entre Shell e MFEs e na ordem em que eles adotam cada versão de `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`.
    - Enquanto um módulo e o shell usam versões incompatíveis do Design System, o navegador baixa as duas, e os componentes do módulo seguem com o comportamento da versão dele.
