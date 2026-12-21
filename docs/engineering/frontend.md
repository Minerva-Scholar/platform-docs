# Engenharia Frontend

Esta página reúne as regras de engenharia comuns aos repositórios web do **Minerva-Scholar**. O *porquê* de cada regra está nas ADRs e em [Contratos Frontend](../architecture/frontend-contracts.md), linkados em cada seção.

---

## 1. Escopo e como usar esta página { #escopo }

- **Abrangência:** `web-shell` (Host, no repositório `web-platform`), Micro Frontends de domínio (`<modulo>-web`) e as bibliotecas `web-contracts` (`@minerva-scholar/web-contracts`) e `web-ui` (`@minerva-scholar/ui`).
- **Aplicação por tipo de repositório:** as seções de arquitetura de app, Native Federation, estilos de MFE, convenções de UX e empacotamento em imagem valem para o `web-shell` e os MFEs; as demais valem também para as bibliotecas.
- **Regras específicas de um repositório** (por exemplo, prefixo de seletores, Storybook e testes da `web-ui`, ou o layout do pacote `web-contracts`) ficam no `docs/CONTRIBUTING.md` daquele repositório.

---

## 2. Stack e versões { #stack-e-versoes }

!!! info "Decisão"
    - **Framework:** Angular 22, com componentes *standalone*, Signals e `ChangeDetectionStrategy.OnPush`.
    - **Gerenciador de pacotes:** `pnpm` 12.
    - **Estilização:** Tailwind CSS v4 (*CSS-first*), com os tokens semânticos de `@minerva-scholar/ui`.
    - **Bibliotecas internas:** `@minerva-scholar/ui` (Design System) e `@minerva-scholar/web-contracts` (contratos lógicos).
    - **Micro Frontends:** `@angular-architects/native-federation` 22.
    - **Testes:** Vitest 5.
    - **Específico da `web-ui`:** `ng-primitives`, `@tanstack/angular-table` e Storybook 11 (`@storybook/angular-vite`).

As versões exatas ficam no `package.json` de cada repositório. A escolha da stack está registrada na [ADR-0005](../architecture/adrs/0005-technology-stack.md) e detalhada na [ADR-0010](../architecture/adrs/0010-frontend-architecture-and-design-system.md).

---

## 3. Ambiente local { #ambiente-local }

!!! info "Decisão"
    - **Portas:** `4200` é reservada ao `web-shell`; os MFEs usam portas sequenciais a partir de `4201` (por exemplo, `people-web` em `4201`). O `proxy.conf.json` é opcional nos MFEs.
    - **Roteamento de APIs versionadas:** o proxy local (`proxy.conf.json`) e o Nginx `edge` do frontend (`web-platform/infra/edge/nginx.conf`) reconhecem as chamadas de API por regex pelo prefixo versionado `/<service>/v<N>` (seguido de `/`, query string ou fim do caminho). Assim, a API não colide com rotas da SPA de mesmo prefixo (por exemplo, a rota `/people` do MFE e a API `/people/v1/...`).
    - **Ambientes:** `local`, `development` e `production`.
        - `src/environments/environment.ts` representa `production`, usado pelo build padrão (`pnpm build`, que é o que o `Dockerfile` executa).
        - `environment.development.ts` e `environment.local.ts` entram por `fileReplacements` nas configurações `development` e `local` do `angular.json`.
        - O tipo `AppEnvironmentName` usa os mesmos três nomes.

---

## 4. Estilo Angular { #estilo-angular }

!!! info "Decisão"
    - **Idioma:** código (identificadores, arquivos, tipos) em inglês; textos exibidos na interface em `pt-BR`, com acentos.
    - **100% *standalone*:** todo componente declara `changeDetection: ChangeDetectionStrategy.OnPush`.
    - **APIs de Signals:** use `input()`, `output()`, `model()`, `signal()`, `computed()` e `linkedSignal()`.
        - Inputs booleanos usam `transform: booleanAttribute`; inputs numéricos usam `transform: numberAttribute`.
        - `effect()` só para efeito colateral fora do grafo de signals (DOM, armazenamento, integração externa). Nunca use `effect()` para derivar ou resetar estado: use `computed()` ou `linkedSignal()`.
    - **Proibidos:** `@Input`, `@Output`, `@HostBinding`, `@HostListener` e `@NgModule`. Classes, atributos e eventos do elemento host são declarados na propriedade `host: { ... }` do decorator.
    - **Guards e interceptors funcionais:** guards como `CanActivateFn` / `CanMatchFn` e interceptors como funções.
    - **Templates:** inline até ~15 linhas, ou em páginas estáticas sem lógica (pouco ou nenhum TypeScript na classe). Acima disso, o template vai para um arquivo `.component.html` próprio, referenciado por `templateUrl`.
        - O limite vale para todos os repositórios web, inclusive a `web-ui`.
        - Componentes existentes acima do limite são ajustados quando forem alterados.
    - **APIs de navegador:** acessos a APIs de navegador são protegidos com guardas SSR (`isPlatformBrowser` / `DOCUMENT`), e as limpezas são registradas via `DestroyRef`.
    - **Comentários:** o código se explica por bons nomes, funções coesas e fluxo direto. Comentários só em casos raros, para registrar um *porquê* não óbvio (contorno de limitação externa ou invariante crítica), nunca para narrar o que o código faz.

---

## 5. Arquitetura Host ↔ MFE { #arquitetura-host-mfe }

!!! info "Decisão"
    - **Grafo entre repositórios:** `web-shell` e MFEs dependem apenas de `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`. Essas duas bibliotecas não dependem de nenhum pacote `@minerva-scholar`.
    - **Comunicação Shell ↔ MFE:** apenas por Native Federation (`./Routes` e `./Manifest`) e por tokens de DI de `web-contracts`, sem *import* direto em nenhum sentido. MFEs não importam outros MFEs e navegam entre si apenas por rota.
    - **DTOs de domínio no shell:** o `web-shell` não conhece DTOs de domínio, exceto os de recursos de *self-service* transversais, acessíveis a todo usuário autenticado (por exemplo, `GET /people/v1/people/me`). Esses recursos são consumidos por uma *feature* própria do shell; as demais telas de um domínio ficam no MFE do domínio.
    - **Promoção de código compartilhado:**
        - `shared/` do próprio app: código usado por duas ou mais *features* do app.
        - `@minerva-scholar/web-contracts`: lógica pura usada por dois ou mais apps, sem DTO de um único serviço.
        - `@minerva-scholar/ui`: código visual.
    - **Shell agnóstico de MFEs:** o `web-shell` não conhece em código quais nem quantos MFEs existem. Ele lê `/federation.manifest.json`, sonda cada `remoteEntry.json` com timeout curto, carrega o `./Manifest` (`MfeModuleDescriptor`) de cada remote, registra as rotas com `router.resetConfig`, exibe `RemoteUnavailableComponent` quando um remote falha e recarrega a descoberta em runtime (`MfeRegistryService.reloadModules()`) sem recarregar a página.

Grafo, comunicação e promoção de código: [ADR-0011](../architecture/adrs/0011-layering-and-dependency-direction.md) (seção 3) e [ADR-0010](../architecture/adrs/0010-frontend-architecture-and-design-system.md) (seção 4). Descoberta dinâmica de MFEs: [Contratos Frontend](../architecture/frontend-contracts.md) (seção 6).

---

## 6. Estrutura por *feature* { #estrutura-por-feature }

!!! info "Decisão"
    Todo app web (`web-shell` e MFEs) organiza `src/app/` em fatias verticais por *feature*:

    - `features/<feature>/pages/`: páginas; mantêm o estado em Signals e orquestram os services.
    - `features/<feature>/components/`: componentes; recebem dados de domínio por `input()` e emitem eventos por `output()`.
    - `features/<feature>/services/`: `<Feature>ApiService`, único ponto de `HttpClient` da *feature*.
    - `features/<feature>/models/`: DTOs do domínio da *feature*.
    - `shared/`: código usado por duas ou mais *features* do mesmo app.
    - `core/`: transversal do app (bootstrap, providers, interceptors e utilitários).

    Direção de dependência:

    - `pages` → `services` → `HttpClient`.
    - Componentes nunca usam `HttpClient` e nunca injetam `ApiService`.
    - Componentes complexos podem ter um service próprio de estado ou de controle interno (por exemplo, seleção, navegação entre etapas ou estado de edição). Esse service fica junto do componente, é declarado nos `providers` do próprio componente (com o escopo e o ciclo de vida dele) e também não acessa `HttpClient` nem `ApiService`.
    - A mediação de paginação `0`/`1`-based e o *opt-out* do tratamento global RFC 9457 ficam no `ApiService`.
    - *Store* ou *facade* só quando o mesmo estado for compartilhado entre páginas.

    Carregamento de dados nas páginas:

    - **Informação exibida pela página** (listas, detalhes): carregada com `rxResource`, com `params` derivados do estado da página (filtros, paginação). Depois de uma gravação, a página recarrega o recurso com `reload()`.
    - **Dados entregues a um *overlay*:** ficam em Signals da página, preenchidos antes de abri-lo (ver [*Overlays* não buscam dados](#convencoes-de-ux)). Depois de uma gravação, a página os ajusta com `update()`, sem buscar tudo de novo.
    - **Composição no frontend:** a API não é um BFF ([Engenharia Backend](backend.md#contrato-request-response)). Quando a tela exibe dados de recursos referenciados por identificador, como o campus e o edifício de uma sala, a página busca esses recursos e compõe a informação.

O motivo da fatia vertical e da direção de dependência está na [ADR-0011](../architecture/adrs/0011-layering-and-dependency-direction.md) (seção 4).

---

## 7. Contratos, sessão e RBAC { #contratos-e-sessao }

!!! info "Decisão"
    - **Remote Native Federation:** cada MFE expõe exatamente `./Routes` e `./Manifest` em `federation.config.mjs` e compartilha as dependências centrais (`@angular/*`, `rxjs`, `@minerva-scholar/ui`, `@minerva-scholar/web-contracts`) como *singletons*.
    - **`./Manifest` estritamente declarativo:** `MFE_MANIFEST: MfeModuleDescriptor` importa apenas tipos de `@minerva-scholar/web-contracts` e constantes puras, sem componentes nem serviços.
    - **`app.config.ts` minimalista:** o MFE não registra mocks de sessão nem de notificação em runtime, porque sua execução depende do `web-shell`.
    - **Sessão:** o `accessToken` fica apenas em memória e o `refreshToken` em `localStorage`, sob responsabilidade exclusiva do `web-shell`.
    - **HTTP e erros:** os interceptors globais do `web-shell` anexam `Authorization: Bearer`, deduplicam o refresh em `401` e tratam erros RFC 9457. A requisição que precisa de tratamento local (como mutações com erros de validação por campo) é marcada com `SKIP_GLOBAL_HTTP_ERROR_HANDLING` e trata o erro com `parseProblemDetail` / `extractFieldErrors`.
    - **RBAC nos MFEs:** estado autenticado via `MNV_AUTH_CONTEXT`, rotas protegidas com `scopeGuard` / `anyScopeGuard` e elementos de template com `*mnvHasScope`.
    - **Notificações:** toasts e snackbars via `MNV_NOTIFICATION_BUS`.
    - **Paginação:** as telas trabalham em `1`-based e a API em `0`-based; a conversão passa exclusivamente por `createPageParams` e `normalizePageResponse` de `@minerva-scholar/web-contracts`.

Contratos completos e exemplos: [Contratos Frontend](../architecture/frontend-contracts.md) (seções 3 a 6).

---

## 8. Estilos Tailwind v4 e `@scope` em MFEs { #estilos-tailwind-e-mfe }

!!! info "Decisão"
    - **Estilos globais:** o `web-shell` é o único dono de fontes, ícones (`@phosphor-icons/web`), `preflight` e `tokens.css`.
    - **Utilitários do MFE:** um componente *wrapper* `MfeRootComponent` (`ViewEncapsulation.None`, `host: { 'data-mfe': '<id>' }`) envolve as rotas filhas em `./Routes` e carrega `mfe-shell-styles.css`, que contém apenas:
        - `@import 'tailwindcss/theme.css' reference;`
        - `@import '@minerva-scholar/ui/styles/theme.css' reference;`
        - `@source '../';`
        - `@layer utilities { @scope ([data-mfe='<id>']) { @tailwind utilities; } }`
    - **Overlays:** todo componente aberto por `MnvDrawerService` ou `MnvDialogService` também declara `host: { 'data-mfe': '<id>' }`, porque é montado diretamente no `document.body`.

O motivo do `@scope` e o exemplo completo estão em [Contratos Frontend](../architecture/frontend-contracts.md) (seção 7).

---

## 9. Convenções de UX/UI { #convencoes-de-ux }

!!! info "Decisão"
    - **Cores:** apenas tokens semânticos de `@minerva-scholar/ui/styles/theme.css`, nunca cores literais do Tailwind.
    - **Ação `Cancelar`:** sempre com aparência destrutiva.
    - **Ações em linhas de tabela e cards** (`Abrir`, `Editar` etc.): aparência secundária, nunca sem fundo, para preservar o contraste.
    - **Formulários de cadastro e edição do domínio:** a página que não é um formulário (por exemplo, uma listagem) abre o formulário em um *Drawer*, com os switches de status por último. A página que já é o próprio formulário (por exemplo, o perfil do usuário) edita os dados nela mesma, sem *Drawer*.
    - **Salvar em formulários de edição:** o botão só é liberado quando os valores atuais diferem dos carregados.
        - A comparação é por valor, e não pelo estado *dirty*, para que desfazer uma alteração volte a contar como "sem alterações".
        - A referência é capturada de novo sempre que o formulário é recarregado, por exemplo com os dados devolvidos pela API depois de salvar.
    - **Campos formatados:** dígitos verificadores (por exemplo, de CPF) são validados antes do envio, e campos como CPF e telefone são formatados no evento `(blur)`, no próprio MFE.
    - **Filtros ativos:** filtros discretos aparecem como *chips* removíveis na própria barra de filtros.
    - ***Overlays* não buscam dados:** um *overlay* (*Drawer* ou *Dialog*) nunca chama a API.
        - A página busca os dados antes de abri-lo e os entrega prontos na abertura.
        - O *overlay* nunca abre com dados em carregamento ou com erro.
        - Enquanto a busca acontece, a ação que abre o *overlay* (por exemplo, `Abrir` na linha da tabela) fica em carregamento e desabilitada.
        - Se a busca falhar, o *overlay* não abre, e o erro é tratado como em qualquer busca disparada por uma ação (veja **Erros da API**).
    - **Erros da API:** um erro da API nunca é ignorado nem mascarado, por exemplo convertido em lista vazia, em valor padrão ou em um estado que pareça sucesso. Toda falha:
        - fica visível ao usuário, em um único aviso;
        - devolve ao usuário o controle da tela, sem nenhuma ação travada em carregamento;
        - deixa um caminho direto para tentar de novo.

        Cada situação atende a essas regras assim:

        - **Carga da informação exibida na página** (listas, detalhes):
            - O estado vazio só aparece quando a API devolve sucesso com dados vazios.
            - Se a carga falhar, a página mostra o erro no lugar da informação, com a ação `Tentar novamente`.
            - Essas leituras usam `SKIP_GLOBAL_HTTP_ERROR_HANDLING`, para que o erro não apareça também em um toast.
        - **Busca disparada por uma ação do usuário:**
            - Enquanto a busca acontece, a ação que a disparou fica em carregamento e desabilitada.
            - Se a busca falhar, o erro aparece pelo tratamento global (toast) e a ação volta a ficar disponível.
            - Para tentar de novo, o usuário clica na mesma ação, que já está sob o cursor.
        - **Gravações (mutações):**
            - Usam tratamento local, porque o erro precisa aparecer no próprio formulário, por campo quando a API devolve erros de validação ([seção 7](#contratos-e-sessao)).
            - O botão de envio sai do estado de carregamento, e o usuário corrige e envia de novo.
    - **Limitações da `web-ui`:** quando uma limitação pertence à `@minerva-scholar/ui`, o MFE não cria contorno definitivo; a correção é coordenada e lançada na própria biblioteca.

Tokens semânticos: [ADR-0010](../architecture/adrs/0010-frontend-architecture-and-design-system.md) (seção 3). Formatadores e validadores compartilhados: [Contratos Frontend](../architecture/frontend-contracts.md) (seção 8).

---

## 10. Testes { #testes }

!!! info "Decisão"
    - **Constantes nomeadas:** valores reutilizados nos cenários são declarados como constantes (`const ...`) no topo de cada `.spec.ts`, em vez de literais espalhados.
    - **Erros RFC 9457:** as asserções validam `status`, `Content-Type` (`application/problem+json`), `type` exato e a presença dos dados dinâmicos esperados em `detail`, sem acoplar à frase literal e sem vazamento de detalhes internos em respostas `500`.
    - **Antes de commitar:** `pnpm test` e `pnpm build` executam sem erros.

---

## 11. Build e empacotamento { #build-e-empacotamento }

!!! info "Decisão"
    - **Pacotes privados:** os pacotes `@minerva-scholar/*` vêm do GitHub Packages. O token pessoal (escopo `read:packages`) fica em `~/.npmrc`, fora dos repositórios. No Docker, ele entra exclusivamente como segredo do BuildKit (`--mount=type=secret,id=npmrc,target=/root/.npmrc`).
    - **Imagem:** apps e MFEs usam `Dockerfile` multi-stage, com build em `node` 22 Alpine e servidor estático em `nginx` Alpine.
    - **`nginx.conf`:** expõe `/health` e serve `/remoteEntry.json` com `Cache-Control: no-cache, no-store, must-revalidate`, para que mudanças no `./Manifest` de um MFE valham no próximo recarregamento da aba ([Contratos Frontend](../architecture/frontend-contracts.md), seção 6).

Os workflows reutilizáveis de CI e de release dos repositórios web estão descritos em [CI/CD](../devops/ci-cd.md).
