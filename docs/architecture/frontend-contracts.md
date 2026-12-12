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
| **Tema e Brand (`Light`/`Dark`/`System`)** | Inicializa `provideMnvTheme`, carrega fontes, ícones, `preflight` e tokens globais, e expõe seletor em `/settings` | Nunca altera tema global nem duplica fontes/ícones/`preflight`; usa apenas tokens semânticos CSS | — | `MnvThemeService`, `tokens.css` e `theme.css` |
| **Utilitários Tailwind CSS v4** | Compila utilitários usados pelo próprio shell | Empacota seus próprios utilitários no bundle federado `./Routes` via componente wrapper com `ViewEncapsulation.None` | — | `styles/theme.css` (mapeamento `@theme`) |
| **Navegação e Moldura** | Renderiza `mnv-sidebar`, seletor de módulos, `Início`, `/settings` e fallback de MFE offline | Expõe `./Manifest` (`MfeModuleDescriptor`) e `./Routes` | Define `MfeModuleDescriptor` e filtros de acesso | `mnv-sidebar` e subcomponentes |
| **Formatação e validação (CPF, telefone, data ISO, UUID)** | Consome `@minerva-scholar/web-contracts/formatters` para exibição | Consome `/formatters` e `/validators`, formatando no `(blur)` e validando antes do envio | Funções puras, pipes standalone e `ValidatorFn` em *secondary entry points* | Máscaras interativas de digitação |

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
    - Dependências centrais (`@angular/*`, `rxjs`, `@minerva-scholar/ui`, `@minerva-scholar/web-contracts`) são compartilhadas como *singletons* no Native Federation para garantir uma única instância de injeção de dependência e de Signals no navegador.
    - Os *secondary entry points* (`@minerva-scholar/web-contracts/formatters` e `/validators`) não exigem configuração adicional: o `shareAll` do Native Federation inclui *secondary entry points* por padrão (`includeSecondaries`), e `ignoreUnusedDeps` restringe o compartilhamento aos entry points efetivamente importados.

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
  - O `MfeRegistryService` carrega `./Manifest` de cada remote alcançável via `Promise.allSettled`, **registra dinamicamente a rota raiz (`basePath` → `./Routes`) no roteador via `router.resetConfig`**, aplica `filterAccessibleModules` conforme os escopos/tipo de conta do usuário e exclui das opções módulos sem nenhuma página acessível (mantendo o seletor visível em estado desabilitado com `"Nenhum módulo disponível"` quando nenhum módulo estiver acessível ou online).
  - Trocar o módulo no seletor navega automaticamente para a primeira rota acessível (`findFirstAccessibleRoute`), e navegar por URL sincroniza o módulo selecionado.
  - Caso o carregamento de `./Routes` falhe em runtime, `loadRemoteRoutes` exibe o fallback gracioso de módulo indisponível sem quebrar o shell.
  - O usuário pode **recarregar a descoberta de módulos em runtime sem reiniciar a página** pelo botão de recarregamento ao lado do seletor na sidebar ou pelo botão `"Tentar novamente"` na tela de módulo indisponível (`MfeRegistryService.reloadModules()`), que relê `/federation.manifest.json`, testa novamente os remotes, registra novos `remoteEntry.json` via `loadRemoteModule({ remoteEntry, ... })` e atualiza as rotas dinamicamente.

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

---

## 7. Estilos e Utilitários Tailwind CSS v4 nos MFEs

Como o Native Federation carrega apenas os módulos JavaScript expostos em `./Routes` (e **não** o `styles.css` global do MFE), classes utilitárias do Tailwind CSS v4 usadas exclusivamente dentro de um MFE não existem no stylesheet gerado pelo `web-shell`.

!!! info "Decisão"
    - O **`web-shell`** é o único dono de fontes, ícones (`@phosphor-icons/web`), reset CSS (`preflight`) e tokens globais de tema (`@minerva-scholar/ui/styles/tokens.css`).
    - Cada **MFE (`<modulo>-web`)** empacota seus próprios utilitários Tailwind CSS v4 diretamente no bundle federado `./Routes`, por meio de um componente *wrapper* leve na rota pai com `encapsulation: ViewEncapsulation.None`, atributo de host `data-mfe="<id>"` e um `styleUrl` dedicado contendo apenas:
        - `@import 'tailwindcss/theme.css' reference;` (escala padrão de espaçamento, tamanhos e *breakpoints* do Tailwind v4 apenas por referência)
        - `@import '@minerva-scholar/ui/styles/theme.css' reference;` (tokens semânticos do Design System apenas por referência, sem reemitir `tokens.css` nem `@layer base`)
        - `@source '../';` (apontando para a raiz de código-fonte do MFE)
        - `@layer utilities { @scope ([data-mfe='<id>']) { @tailwind utilities; } }` (escopa todas as classes utilitárias compiladas pelo MFE ao seu próprio atributo `data-mfe`, impedindo que classes base do MFE sobrescrevam variantes responsivas/de estado do `web-shell` ou de outros MFEs na cascata global)
    - **Overlays do MFE (`MnvDrawerService` / `MnvDialogService`):** como overlays são montados fora da árvore do componente raiz do MFE (em `document.body`), todo componente de drawer ou dialog do MFE deve declarar `host: { 'data-mfe': '<id>' }` para receber os utilitários escopados do módulo.
    - O MFE **não deve** importar `@import 'tailwindcss';` completo, `preflight`, `tokens.css`, fontes ou ícones nesse stylesheet federado, evitando duplicação de payload e conflitos com os estilos globais do Host.

### Exemplo de *wrapper* federado em um MFE

```css
/* src/app/mfe-shell-styles.css */
@import 'tailwindcss/theme.css' reference;
@import '@minerva-scholar/ui/styles/theme.css' reference;
@source '../';

@layer utilities {
  @scope ([data-mfe='people']) {
    @tailwind utilities;
  }
}
```

```ts
// src/app/mfe-root.component.ts
import { ChangeDetectionStrategy, Component, ViewEncapsulation } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'mnv-people-mfe-root',
  imports: [RouterOutlet],
  template: '<router-outlet />',
  styleUrl: './mfe-shell-styles.css',
  encapsulation: ViewEncapsulation.None,
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: {
    'data-mfe': 'people',
  },
})
export class MfeRootComponent {}
```

Na definição de `./Routes`, `MfeRootComponent` envolve as rotas filhas do módulo (`path: '', component: MfeRootComponent, children: [...]`), garantindo que o Angular injete os utilitários do MFE automaticamente no `<head>` ao carregar o remoto em runtime — tanto dentro do `web-shell` quanto em execução standalone.

---

## 8. Formatadores e Validadores Compartilhados

Para evitar duplicação de regras de exibição e validação de dados brasileiros entre o `web-shell` e os MFEs, o `@minerva-scholar/web-contracts` expõe dois *secondary entry points*, importados separadamente do entry point principal.

!!! info "Decisão"
    - **Critério de entrada:** só são promovidos ao pacote utilitários transversais a 2+ aplicações, puros e determinísticos, sem dependência visual e independentes de DTOs de um único microsserviço. Máscaras interativas de digitação pertencem ao `@minerva-scholar/ui`.
    - **`@minerva-scholar/web-contracts/formatters`:** funções puras (`stripDigits`, `formatCpf`, `formatPhone`, `formatIsoDate`) e pipes standalone puros (`mnvCpf`, `mnvPhone`, `mnvIsoDate`).
        - Valores vazios retornam `''` por padrão; o placeholder de exibição é aplicado pelo consumidor com `||` ou pelo argumento opcional de fallback.
        - Valores fora do formato esperado são devolvidos sem alteração.
    - **`@minerva-scholar/web-contracts/validators`:** funções puras (`isValidCpf`, `isValidPhone`, `isValidUuid`) e `ValidatorFn` reativos (`cpfValidator` → `{ invalidCpf: true }`, `phoneValidator` → `{ invalidPhone: true }`, `uuidValidator` → `{ invalidUuid: true }`).
        - Validadores reativos ignoram valores vazios e devem ser combinados com `Validators.required` quando o campo for obrigatório.
        - `@angular/forms` é `peerDependency` opcional do pacote, necessária apenas para quem importa `/validators`.
    - **Telefones:** números nacionais com 10 (fixo) ou 11 (celular) dígitos e números com DDI `+55`; números com `+` e outro código de país não são formatados e são inválidos. A validação exige DDD sem dígito zero, celular iniciado em `9` e fixo iniciado entre `2` e `5`.

### Exemplo de uso em um MFE

```ts
import { FormControl, Validators } from '@angular/forms';
import { formatCpf, MnvCpfPipe } from '@minerva-scholar/web-contracts/formatters';
import { cpfValidator, phoneValidator } from '@minerva-scholar/web-contracts/validators';

const cpf = new FormControl('', [Validators.required, cpfValidator]);
const phone = new FormControl('', phoneValidator);

const displayCpf = formatCpf(person.cpf) || '—';
```

```html
<td>{{ (person.cpf | mnvCpf) || '—' }}</td>
<td>{{ person.birthDate | mnvIsoDate: '—' }}</td>
```