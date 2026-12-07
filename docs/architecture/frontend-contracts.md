# Contratos e Responsabilidades Frontend (`web-shell` ↔ MFEs)

Este documento descreve a divisão de responsabilidades e os contratos técnicos compartilhados entre o **`web-shell`** (Host), os **Micro Frontends (`<modulo>-web`)**, o **`@minerva-scholar/web-contracts`** e o **`@minerva-scholar/ui`**, concretizando as decisões da [ADR-0008](adrs/0008-naming-and-repository-layout.md), [ADR-0009](adrs/0009-multitenancy-identity-and-rbac.md) e [ADR-0010](adrs/0010-frontend-architecture-and-design-system.md).

---

## 1. Visão Geral das Fronteiras

```mermaid
flowchart TB
    Shell["web-shell (Host)"]
    Contracts["@minerva-scholar/web-contracts<br/>(Contratos lógicos, sem UI)"]
    UI["@minerva-scholar/ui<br/>(Design System + Tema + Toast/Snackbar)"]
    MFE["&lt;modulo&gt;-web (MFE Remote)"]

    Shell -->|"implementa e provê tokens"| Contracts
    Shell -->|"renderiza moldura, tema e overlays"| UI
    MFE -->|"consome tokens, guards, diretivas e tipos"| Contracts
    MFE -->|"consome componentes e tokens CSS"| UI
    Shell -->|"Native Federation: ./Manifest e ./Routes"| MFE
```

!!! info "Decisão"
    - **`web-contracts` não possui dependência visual:** não importa `@minerva-scholar/ui`, Tailwind CSS ou `ng-primitives`. Ele define exclusivamente interfaces, `InjectionToken`s, guards funcionais, diretivas estruturais e utilitários puros.
    - **MFEs nunca importam código de outros MFEs nem do `web-shell`:** toda interação entre o Host e um MFE ocorre via Native Federation (`./Manifest` e `./Routes`), navegação de rotas e tokens de injeção declarados no `@minerva-scholar/web-contracts`.

---

## 2. Matriz de Responsabilidades

| Capacidade | `web-shell` (Host) | `<modulo>-web` (MFE) | `@minerva-scholar/web-contracts` | `@minerva-scholar/ui` |
| --- | --- | --- | --- | --- |
| **Autenticação (`login`, `refresh`, `logout`)** | Dono exclusivo (gerencia tokens e sessão) | Nunca implementa; apenas consome `MNV_AUTH_CONTEXT` | Define `AuthContext`, `SessionController` e DTOs | — |
| **RBAC em rotas e UI** | Filtra módulos/menus da sidebar e redireciona `/login` e `/forbidden` | Protege rotas filhas com `scopeGuard`/`anyScopeGuard`/`accountTypeGuard` e ações com `*mnvHasScope` | Fornece guards, `provideWebContractsRouting` e `*mnvHasScope` | — |
| **HTTP `Authorization: Bearer` e refresh `401`** | Interceptor global anexa `Bearer` e deduplica refresh em `401` | Faz chamadas `HttpClient` normais sem anexar token manualmente | Define cabeçalhos transversais (`X-Request-Id`, `Idempotency-Key`) | — |
| **Erros HTTP (RFC 9457)** | Handler global exibe toast para falhas não opt-out | Opta por tratamento local de formulários com `SKIP_GLOBAL_HTTP_ERROR_HANDLING` + `extractFieldErrors` | Define `ProblemDetail`, `PROBLEM_TYPES`, `parseProblemDetail` e `extractFieldErrors` | — |
| **Paginação (`1`-based ↔ `0`-based)** | — | Trabalha sempre em `1`-based usando `createPageParams` e `normalizePageResponse` | Faz a mediação `1`-based (UI) ↔ `0`-based (API REST) | `mnv-pagination` (`1`-based) |
| **Toasts e Snackbars** | Provê `MNV_NOTIFICATION_BUS` delegando ao `web-ui` | Dispara notificações injetando `MNV_NOTIFICATION_BUS` | Define `NotificationBus`, `ToastOptions` e `SnackbarOptions` | `MnvToastService` e `MnvSnackbarService` |
| **Tema e Brand (`Light`/`Dark`/`System`)** | Inicializa `provideMnvTheme` e expõe seletor em `/settings` | Nunca altera tema global; usa apenas tokens semânticos CSS | — | `MnvThemeService`, `tokens.css` e `theme.css` |
| **Navegação e Moldura** | Renderiza `mnv-sidebar`, seletor de módulos, `Início`, `/settings` e fallback de MFE offline | Expõe `./Manifest` (`MfeModuleDescriptor`) e `./Routes` | Define `MfeModuleDescriptor` e filtros de acesso | `mnv-sidebar` e subcomponentes |

---

## 3. Sessão, Identidade e RBAC

!!! info "Decisão"
    - O `web-shell` mantém o **`accessToken` exclusivamente em memória** e persiste apenas o **`refreshToken` em `localStorage`**, restaurando a sessão silenciosamente na inicialização da aplicação no navegador (`provideAppInitializer`) via `POST /auth/v1/refresh`.
    - O estado autenticado é exposto aos MFEs como contrato **somente leitura** via `MNV_AUTH_CONTEXT` (`user`, `isAuthenticated`, `tenantId`, `accountType`, `scopes`, `hasScope`, `hasAnyScope`, `hasAllScopes`).

### Proteção de rotas e elementos nos MFEs

```ts
import { Routes } from '@angular/router';
import { accountTypeGuard, anyScopeGuard, scopeGuard } from '@minerva-scholar/web-contracts';

export const routes: Routes = [
  {
    path: '',
    canActivate: [scopeGuard('people:read')],
    loadComponent: () => import('./pages/people-list.component').then((m) => m.PeopleListComponent),
  },
  {
    path: 'new',
    canActivate: [scopeGuard('people:read', 'people:write'), accountTypeGuard('STAFF')],
    loadComponent: () => import('./pages/person-form.component').then((m) => m.PersonFormComponent),
  },
];
```

Para renderização condicional em templates, os MFEs utilizam a diretiva estrutural standalone `*mnvHasScope` (com suporte a `mode: 'all' | 'any'` e template `else`).

---

## 4. HTTP, Erros RFC 9457, Paginação e Notificações

### 4.1. Interceptors e tratamento global de erros

!!! info "Decisão"
    - O `web-shell` registra `authInterceptor` (anexa `Authorization: Bearer` em rotas protegidas e executa refresh único em `401`) e `globalHttpErrorInterceptor` (normaliza falhas RFC 9457 com `parseProblemDetail` e dispara toast `destructive` via `MNV_NOTIFICATION_BUS`).
    - Quando uma tela ou formulário de um MFE quiser tratar o erro localmente (ex.: erros de validação `400` por campo ou `409 Conflict`), deve marcar a requisição com `SKIP_GLOBAL_HTTP_ERROR_HANDLING` no `HttpContext`.

```ts
import { HttpClient, HttpContext } from '@angular/common/http';
import {
  extractFieldErrors,
  parseProblemDetail,
  SKIP_GLOBAL_HTTP_ERROR_HANDLING,
} from '@minerva-scholar/web-contracts';

const context = new HttpContext().set(SKIP_GLOBAL_HTTP_ERROR_HANDLING, true);
```

### 4.2. Mediação de paginação

!!! info "Decisão"
    - As APIs REST do backend permanecem **0-based** (`PageResponse.page` começa em `0`).
    - Os componentes visuais (`mnv-pagination`) e as telas dos MFEs operam sempre em **1-based**.
    - O `@minerva-scholar/web-contracts` centraliza a mediação sem duplicar tipos:
      - `createPageParams({ page, size }, filters)` recebe `page` **1-based** e serializa `page - 1` (`0`-based) no `HttpParams`.
      - `normalizePageResponse(response)` recebe o `PageResponse<T>` da API e devolve o mesmo tipo com `page` convertido para **1-based**.

### 4.3. Disparo de toasts e snackbars pelos MFEs

Para exibir feedback visual, MFEs injetam `MNV_NOTIFICATION_BUS` (não precisam montar contêineres nem acoplar à configuração de overlay do Host):

```ts
import { inject } from '@angular/core';
import { MNV_NOTIFICATION_BUS } from '@minerva-scholar/web-contracts';

const notifications = inject(MNV_NOTIFICATION_BUS);
notifications.success('Pessoa cadastrada', 'O registro foi salvo com sucesso.');
notifications.snackbar({
  message: 'Vínculo desativado.',
  actionLabel: 'Desfazer',
  onAction: () => { /* ... */ },
});
```

## 5. Dependências Compartilhadas

!!! info "Decisão"
    Dependências centrais (`@angular/*`, `rxjs`, `@minerva-scholar/ui`, `@minerva-scholar/web-contracts`) são compartilhadas como *singletons* no Native Federation para garantir uma única instância de injeção de dependência e de Signals no navegador.

---

## 6. Federação de Rotas e Manifesto de Navegação (`./Manifest` e `./Routes`)

!!! info "Decisão"
    Cada MFE (`<modulo>-web`) expõe exatamente dois pontos de entrada padrão no `federation.config.mjs`:

    1. **`./Routes`:** exporta `routes: Routes` (ou `default`) montado sob o prefixo do módulo no `web-shell`.
    2. **`./Manifest`:** exporta `MFE_MANIFEST: MfeModuleDescriptor` (ou `default`) descrevendo o nome do módulo, `basePath`, grupos colapsáveis, páginas, subitens aninhados (`children`) e restrições de acesso (`requiredScopes`, `scopeMatchMode`, `allowedAccountTypes`).

### Regras obrigatórias para `./Manifest`

**Estritamente declarativo:** o arquivo de manifesto **não pode** importar componentes Angular, serviços ou dependências pesadas — apenas tipos do `@minerva-scholar/web-contracts` e constantes puras de rota/escopo (que podem ser compartilhadas com o `app.routes.ts` do próprio MFE para evitar *drift*).

**Descoberta dinâmica, filtragem e navegação no `web-shell`:**

  - O `web-shell` **não conhece em código quais nem quantos MFEs existem**; a lista de remotes vive exclusivamente em `/federation.manifest.json`.
  - Na inicialização da aplicação no navegador, o `web-shell` testa cada `remoteEntry.json` listado em `/federation.manifest.json` individualmente com timeout curto para que **um MFE offline nunca impeça o carregamento dos demais**. Como `remoteEntry.json` é servido sem cache (`no-cache`), atualizações no `./Manifest` de um MFE já conectado passam a valer no próximo recarregamento da aba sem reiniciar ou rebuildar o `web-shell`.
  - O `MfeRegistryService` carrega `./Manifest` de cada remote alcançável via `Promise.allSettled`, **registra dinamicamente a rota raiz (`basePath` → `./Routes`) no roteador via `router.resetConfig`**, aplica `filterAccessibleModules` conforme os escopos/tipo de conta do usuário e oculta do seletor `<select>` módulos sem nenhuma página acessível.
  - Trocar o módulo no seletor navega automaticamente para a primeira rota acessível (`findFirstAccessibleRoute`), e navegar por URL sincroniza o módulo selecionado.
  - Caso o carregamento de `./Routes` falhe em runtime, `loadRemoteRoutes` exibe o fallback gracioso de módulo indisponível sem quebrar o shell.

### Exemplo de `mfe-manifest.ts` em um MFE

```ts
import { MfeModuleDescriptor } from '@minerva-scholar/web-contracts';

export const MFE_MANIFEST: MfeModuleDescriptor = {
  id: 'people',
  remoteName: 'people',
  basePath: '/people',
  displayName: 'Pessoas',
  order: 1,
  navigation: [
    {
      id: 'people-records',
      label: 'Cadastros',
      order: 1,
      collapsible: true,
      defaultExpanded: true,
      items: [
        {
          id: 'people-list',
          label: 'Pessoas',
          route: '/people',
          icon: 'users',
          order: 1,
          requiredScopes: ['people:read'],
        },
        {
          id: 'affiliation-types',
          label: 'Tipos de Vínculo',
          route: '/people/affiliation-types',
          icon: 'tag',
          order: 2,
          requiredScopes: ['people:affiliations:read'],
        },
      ],
    },
  ],
};
```
