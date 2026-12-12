# Autenticação e Autorização

Este documento descreve o fluxo ponta a ponta de autenticação, propagação de identidade e autorização no **Minerva-Scholar**, implementando as decisões arquiteturais registradas nas [ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md), [ADR-0006](adrs/0006-hybrid-communication.md) e [ADR-0009](adrs/0009-multitenancy-identity-and-rbac.md).

---

## 1. Visão Geral da Borda

Todos os clientes acessam a plataforma exclusivamente pelo **`edge` (Nginx)**. Os serviços internos (`gateway`, `auth`, `keycloak` e microsserviços de domínio) trafegam apenas na rede privada `minerva-net`.

```mermaid
flowchart LR
    Client["Cliente (Web / Mobile)"] --> Edge["edge (Nginx :8080)"]
    Edge --> Gateway["gateway (:8080)"]
    Gateway --> Auth["auth (:8080)"]
    Gateway --> Domain["Serviços de Domínio (:8080)"]
    Auth --> Keycloak["keycloak (:8080)"]
```

### Papel de cada componente

- **`edge` (Nginx):** ponto único de entrada HTTP. Gera ou preserva `X-Request-Id` e encaminha todas as rotas (exceto `/edge/health`) para `http://gateway:8080`.
- **`gateway` (`gateway-service`):** fronteira de segurança e roteamento sem *path rewrite*. Sanitiza cabeçalhos confiáveis, bloqueia rotas `/internal/`, valida tokens JWT RS256 localmente via JWKS em cache, resolve permissões filtradas por serviço destino (com cache) e injeta o contexto do usuário nos cabeçalhos propagados.
- **`auth` (`auth-service`):** camada anticorrupção *stateless* sobre o Keycloak. Centraliza login, refresh, logout, criação de usuários, exposição interna do JWKS e resolução interna de permissões efetivas.
- **`keycloak`:** provedor de identidade (IdP) com realm único (`minerva`), isolamento multi-tenant via **Keycloak Organizations** (`tenant_id`), validação de `account_type` (`STUDENT` / `STAFF`) via User Profile e RBAC híbrido (*Client Roles* + *Groups*).
- **Serviços de domínio:** confiam nos cabeçalhos injetados pelo `gateway` (via `minerva-service-starter`), validam escopos com `@RequireScope` e aplicam isolamento por `tenant_id` e regras ABAC no domínio.

---

## 2. Fluxo de Login, Refresh e Logout

Rotas públicas de ciclo de vida de sessão passam pelo `gateway` sem exigir `Authorization: Bearer`, mas continuam sujeitas à sanitização de cabeçalhos confiáveis.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant E as edge (Nginx)
    participant G as gateway
    participant A as auth
    participant K as keycloak

    C->>E: POST /auth/v1/login (username, password)
    E->>G: Encaminha + X-Request-Id
    G->>G: Sanitiza X-User-* / X-Tenant-Id / X-Account-Type
    G->>A: POST /auth/v1/login (rota pública)
    A->>K: OIDC Password Grant (client minerva-api)
    K-->>A: access_token (JWT RS256, 15 min) + refresh_token
    A-->>G: 200 OK (TokenResponse)
    G-->>E: 200 OK
    E-->>C: 200 OK (tokens)
```

- **Token leve:** o `access_token` emitido pelo Keycloak contém apenas identidade básica (`sub`, `email`, `tenant_id`, `account_type`), sem lista de *roles*, evitando inflar cabeçalhos HTTP.
- **Renovação:** `POST /auth/v1/refresh` troca o `refresh_token` por um novo par de tokens.
- **Logout e revogação:** `POST /auth/v1/logout` revoga a sessão imediatamente no Keycloak (`204 No Content`), impedindo novos *refreshes*. Os *access tokens* já emitidos permanecem *stateless* até expirarem (TTL curto de **15 minutos**).

---

## 3. Fluxo de Requisição Autenticada (Token Enrichment)

Em qualquer rota protegida (ex.: `/auth/v1/users` ou `/people/v1/...`), o `gateway` valida o token localmente e enriquece a requisição apenas com as permissões do serviço de destino.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant E as edge (Nginx)
    participant G as gateway (+ Cache)
    participant A as auth
    participant S as Serviço Destino

    C->>E: POST /auth/v1/users + Authorization: Bearer JWT
    E->>G: Encaminha + X-Request-Id
    G->>G: Remove cabeçalhos X-User-*, X-Tenant-Id, X-Account-Type
    G->>G: Bloqueia se caminho contiver /internal/
    G->>G: Valida assinatura RS256, exp, iss e claims via JWKS em cache
    alt JWKS ausente ou kid desconhecido
        G->>A: GET /auth/v1/.well-known/jwks.json (interno)
        A-->>G: JWKS atualizado
    end
    G->>G: Identifica serviço destino pelo 1º segmento (/auth/ -> auth)
    G->>G: Consulta cache de permissões (userId, tenantId, service) [TTL 60s]
    alt Cache miss
        G->>A: GET /auth/v1/internal/users/{userId}/permissions?service=auth
        A-->>G: ["auth:users:write", ...]
        G->>G: Armazena no cache Caffeine (60s)
    end
    G->>S: Encaminha + X-User-Id, X-User-Email, X-Tenant-Id, X-Account-Type, X-User-Scope
    S->>S: @RequireScope valida escopo + regras de domínio/tenant
    S-->>G: Resposta HTTP
    G-->>E: Resposta HTTP
    E-->>C: Resposta HTTP
```

### Cabeçalhos propagados pelo `gateway`

O `gateway` **sempre remove** esses cabeçalhos caso venham do cliente externo e os preenche exclusivamente após validação do JWT:

| Cabeçalho | Origem | Exemplo |
| --- | --- | --- |
| `X-User-Id` | Claim `sub` do JWT | `9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d` |
| `X-User-Email` | Claim `email` do JWT | `admin@minerva.local` |
| `X-Tenant-Id` | Claim `tenant_id` (Keycloak Organization) | `minerva-campus-1` |
| `X-Account-Type` | Claim `account_type` (`STUDENT` ou `STAFF`) | `STAFF` |
| `X-User-Scope` | Permissões efetivas do usuário **apenas para o serviço destino** (separadas por espaço) | `auth:users:write auth:users:read` |

---

## 4. Classificação de Rotas no Gateway

| Categoria | Rotas | Comportamento no `gateway` |
| --- | --- | --- |
| **Públicas** | `GET /gateway/health`, `GET /auth/health`, `GET /people/health`, `GET /spaces/health`, `POST /auth/v1/login`, `POST /auth/v1/refresh`, `POST /auth/v1/logout` | Encaminhadas sem exigir `Authorization: Bearer` (cabeçalhos `X-User-*` ainda são sanitizados). |
| **Internas (bloqueadas)** | Qualquer rota contendo `/internal/` (ex.: `/auth/v1/internal/users/{id}/permissions`) | Bloqueadas na borda com `403 Forbidden` (`type: "forbidden"`). Acessíveis apenas entre containers na `minerva-net`. |
| **JWKS (privado)** | `GET /auth/v1/.well-known/jwks.json` | Não é pública externamente; consumida apenas pelo `gateway` na rede interna. |
| **Protegidas** | Demais rotas (ex.: `GET /auth/v1/me`, `POST /auth/v1/users`, `/people/v1/**`) | Exigem JWT RS256 válido; enriquecidas com os cabeçalhos confiáveis antes do encaminhamento. |

### Resolução de perfil de conta e permissões cross-service no bootstrap (`GET /auth/v1/me`)

- Enquanto o `gateway` continua injetando em `X-User-Scope` **apenas** as permissões do serviço destino em cada requisição de API (preservando o isolamento definido na [ADR-0009](adrs/0009-multitenancy-identity-and-rbac.md)), o endpoint `GET /auth/v1/me` no `auth-service` consulta diretamente o Keycloak (reutilizando um único token de serviço) para retornar:
  - os dados básicos de conta do usuário (`username`, `firstName` e `lastName`), úteis inclusive para contas técnicas/administrativas sem pessoa vinculada no `people-service`;
  - as permissões efetivas agregadas em **todos os clients de serviço de domínio** (`bearerOnly: true`, como `auth`, `people` e futuros domínios), excluindo clients não-API (como `minerva-grafana` e `minerva-api`).
- O campo `scopes` de `MeResponse` devolve essa lista plana, deduplicada e ordenada (`["auth:users:read", "people:read", ...]`), permitindo ao frontend (`web-shell` e MFEs) exibir a identificação da conta e filtrar menus, rotas e ações de UI com uma única chamada de bootstrap sem inflar o JWT externo.
- A autorização efetiva no backend continua dependendo exclusivamente do cabeçalho `X-User-Scope` injetado pelo `gateway`.

---

## 5. Autorização nos Microsserviços

Os microsserviços Java herdam o suporte de contexto e autorização diretamente do `minerva-service-starter` (`org.minervascholar:minerva-service-starter`), sem precisar conhecer JWT, JWKS ou Keycloak.

### 5.1. Proteção declarativa por escopo (`@RequireScope`)

Para proteger um endpoint (ou um controller inteiro) exigindo uma ou mais permissões no formato `<servico>:<recurso>:<acao>`:

```java
@PostMapping("/users")
@RequireScope("auth:users:write")
public ResponseEntity<CreatedUserResponse> createUser(
        @Valid @RequestBody CreateUserRequest request) {
    // ...
}
```

- Quando múltiplos escopos são informados em `@RequireScope({"a", "b"})`, o usuário precisa possuir **todos** os escopos listados.
- Se `@RequireScope` estiver presente na classe e também no método, os escopos exigidos são combinados.
- Se faltar qualquer escopo em `X-User-Scope`, o `RequireScopeInterceptor` bloqueia a execução antes do controller e retorna `403 Forbidden` em RFC 9457.

### 5.2. Contexto do usuário, Multi-tenancy e ABAC

Para regras de isolamento por instituição (`tenant_id`), tipo de conta (`STUDENT` / `STAFF`) ou posse de recurso (ABAC), o controller recebe o `RequestUserContext` resolvido automaticamente pelo starter:

```java
@GetMapping("/me")
public MeResponse me(RequestUserContext user) {
    // user.userId(), user.email(), user.tenantId(), user.accountType(), user.scopes()
}
```

---

## 6. Respostas de Erro (RFC 9457)

Todas as falhas de autenticação, autorização e integração seguem `application/problem+json` com `type` em *kebab-case*:

| HTTP Status | `type` | Quando ocorre |
| --- | --- | --- |
| `401 Unauthorized` | `unauthorized` | Cabeçalho `Authorization: Bearer` ausente, token malformado, expirado, assinatura inválida ou credenciais inválidas no login/refresh. |
| `403 Forbidden` | `forbidden` | Acesso externo a rota `/internal/` no `gateway`, ou usuário autenticado sem o escopo exigido por `@RequireScope` / regra de domínio. |
| `502 Bad Gateway` | `identity-provider-error` | Falha de comunicação entre `gateway` e `auth` (resolução de JWKS ou permissões) ou entre `auth` e `keycloak`. |
