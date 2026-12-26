# Contratos e Responsabilidades Frontend (`web-shell` ↔ MFEs)

Este documento descreve a divisão de responsabilidades e os contratos técnicos compartilhados entre o **`web-shell`** (Host), os **Micro Frontends (`<modulo>-web`)**, o **`@minerva-scholar/web-contracts`** e o **`@minerva-scholar/ui`**, concretizando as decisões da [ADR-0008](adrs/0008-naming-and-repository-layout.md), [ADR-0009](adrs/0009-identity-and-rbac.md) e [ADR-0010](adrs/0010-frontend-architecture-and-design-system.md).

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
    - **`web-contracts` não possui dependência visual:** não importa `@minerva-scholar/ui`, Tailwind CSS ou `ng-primitives`. Ele define só contratos, proteções de acesso e utilitários puros.
    - **MFEs nunca importam código de outros MFEs nem do `web-shell`:** toda interação entre o Host e um MFE ocorre via Native Federation (`./Manifest` e `./Routes`), navegação de rotas e contratos do `@minerva-scholar/web-contracts`.

---

## 2. Matriz de Responsabilidades

| Capacidade | `web-shell` | `<modulo>-web` (MFE) | `web-contracts` | `ui` |
| --- | --- | --- | --- | --- |
| **Sessão (login, renovação e logout)** | Dono exclusivo dos tokens e da sessão | Só lê os dados do usuário | Define o contrato da sessão | — |
| **Controle de acesso na interface** | Filtra módulos e menus e redireciona para o login ou para a página de acesso negado | Protege as próprias rotas e ações | Fornece as proteções de rota e de elemento | — |
| **Requisições HTTP** | Anexa o token e o renova em um `401` | Faz as chamadas sem lidar com o token | Define os cabeçalhos transversais | — |
| **Erros HTTP (RFC 9457)** | Exibe em toast as falhas que a tela não trata | Escolhe quais erros trata na própria tela | Define o formato do erro e como lê-lo | — |
| **Paginação** | — | Trabalha sempre em `1`-based | Converte entre a tela (`1`-based) e a API (`0`-based) | Componente `1`-based |
| **Toasts e snackbars** | Recebe os pedidos e os exibe | Pede a exibição | Define o contrato do pedido | Componentes visuais |
| **Tema** | Carrega fontes, ícones, reset CSS e tokens globais e oferece a escolha do tema | Usa só os tokens semânticos | — | Tokens e tema |
| **Classes utilitárias do Tailwind CSS** | Gera as que ele usa | Gera e leva as próprias, escopadas ao módulo | — | Mapeamento dos tokens |
| **Navegação e moldura** | Exibe a moldura, o seletor de módulos e o aviso de módulo fora do ar | Descreve a própria navegação e expõe as rotas | Define o formato dessa descrição | Componentes da moldura |
| **Formatação e validação de dados brasileiros** | Usa na exibição | Usa na exibição e valida antes do envio | Fornece as funções | Máscaras de digitação |

Como usar cada contrato no código está em [Engenharia Frontend](../engineering/frontend.md#contratos-e-sessao).

---

## 3. Sessão, Identidade e RBAC

!!! info "Decisão"
    - O `web-shell` mantém o **`accessToken` exclusivamente em memória** e persiste apenas o **`refreshToken` em `localStorage`**, restaurando a sessão silenciosamente na inicialização da aplicação no navegador via `POST /auth/v1/refresh`.
    - O estado autenticado é exposto aos MFEs como contrato **somente leitura**, com o usuário, o tipo de conta e os escopos. Os MFEs o usam para proteger rotas e ações.

---

## 4. HTTP, Erros, Paginação e Notificações

!!! info "Decisão"
    - **Requisições:** o `web-shell` intercepta todas, anexa o token nas rotas protegidas e o renova uma única vez em um `401`. Os MFEs não lidam com o token.
    - **Erros:** o `web-shell` exibe em um toast as falhas RFC 9457 de qualquer requisição. A tela que quer tratar o próprio erro, como um formulário com erros por campo, avisa isso na requisição.
    - **Paginação:** a API é `0`-based, e as telas e os componentes visuais são `1`-based. A conversão fica só no `@minerva-scholar/web-contracts`, para que nenhuma tela a repita.
    - **Notificações:** os MFEs pedem toasts e snackbars por um contrato, e quem os exibe é o `web-shell`.

---

## 5. Dependências Compartilhadas

!!! info "Decisão"
    - **Instância única:** `@angular/*`, `rxjs` e o *entry point* principal da `@minerva-scholar/web-contracts` são compartilhados como *singletons*, para que a injeção de dependência, os Signals, a sessão e as notificações sejam os mesmos no shell e nos módulos.
    - **Design System por compatibilidade:** a `@minerva-scholar/ui` e as bibliotecas visuais dela são compartilhadas quando a versão do shell atende à que o módulo declara. Quando não atende, o módulo carrega a própria versão.
    - **Cópia própria em cada módulo:** cada módulo usa sempre a própria cópia dos *secondary entry points* da `@minerva-scholar/web-contracts` (`/forms`, `/utils`, `/formatters` e `/validators`). Eles não têm tokens de injeção nem estado compartilhado, então versões diferentes não interferem entre si.
    - **O que não passa de uma versão para a outra:** um módulo com a própria versão da `ui` não recebe o que o shell configura nela, como as mensagens de validação. Por isso, cada módulo cuida das próprias mensagens.
    - **Overlays:** os estilos do painel vêm sempre do shell, porque o overlay é montado fora da área do módulo. O conteúdo usa os estilos do módulo, e o comportamento vem da versão da `ui` que o módulo usa. Toasts e snackbars são inteiramente do shell. São overlays o *Drawer*, o *Dialog*, os menus, os *tooltips* e as listas dos campos de seleção.

A ordem em que o shell e os módulos adotam cada tipo de mudança está em [Engenharia Frontend](../engineering/frontend.md#ordem-de-atualizacao).

---

## 6. Federação de Rotas e Manifesto de Navegação { #federacao }

!!! info "Decisão"
    Cada MFE (`<modulo>-web`) expõe exatamente dois pontos de entrada:

    1. **`./Routes`:** as rotas do módulo, montadas pelo `web-shell` sob o prefixo dele.
    2. **`./Manifest`:** a descrição do módulo (nome, caminho base, grupos, páginas e restrições de acesso), que o `web-shell` usa para montar a navegação. Ele é estritamente declarativo, para que o shell o carregue sem carregar o código do módulo.

### Descoberta dinâmica, filtragem e navegação no `web-shell`

- **Lista de módulos:** o `web-shell` **não conhece em código quais nem quantos MFEs existem**. A lista fica só em `/federation.manifest.json`.
- **Módulo fora do ar:** cada módulo é testado individualmente, com tempo limite curto, para que um MFE offline nunca impeça o carregamento dos demais. Se ele falhar depois, a tela dele mostra um aviso de módulo indisponível, e o resto da aplicação continua funcionando.
- **Registro das rotas:** o `web-shell` lê o `./Manifest` de cada módulo alcançável e registra a rota dele. O código do módulo só é carregado quando a rota é aberta.
- **Filtro de acesso:** módulos sem nenhuma página acessível ao usuário não aparecem no seletor. Sem nenhum módulo disponível, o seletor continua visível e desabilitado.
- **Seleção:** trocar o módulo no seletor abre a primeira página acessível dele, e navegar por URL muda o módulo selecionado.
- **Atualização:** o ponto de entrada de cada módulo é servido sem cache, então uma versão nova passa a valer no próximo recarregamento da página, sem reiniciar o `web-shell`. O usuário também pode refazer a descoberta sem recarregar a página.

---

## 7. Estilos nos MFEs { #estilos }

O Native Federation carrega apenas os módulos JavaScript expostos em `./Routes`, e **não** o `styles.css` global do MFE. Por isso, uma classe utilitária do Tailwind CSS v4 usada só dentro de um MFE não existe no stylesheet gerado pelo `web-shell`.

!!! info "Decisão"
    - O **`web-shell`** é o único dono de fontes, ícones, reset CSS (`preflight`) e tokens globais de tema.
    - Cada **MFE** leva os próprios utilitários no bundle federado `./Routes`, escopados ao módulo. Sem o escopo, as classes de um MFE sobrescreveriam as do `web-shell` e as de outros MFEs.

Como configurar os estilos de um MFE está em [Engenharia Frontend](../engineering/frontend.md#estilos-tailwind-e-mfe).
