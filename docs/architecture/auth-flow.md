# Autenticação e Autorização

Este documento descreve o fluxo ponta a ponta de autenticação, propagação de identidade e autorização no **Minerva-Scholar**, implementando as decisões arquiteturais registradas nas [ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md), [ADR-0006](adrs/0006-hybrid-communication.md), [ADR-0009](adrs/0009-multitenancy-identity-and-rbac.md) e [ADR-0013](adrs/0013-edge-authentication-and-authorization.md).

---

## 1. Visão Geral da Borda

Todos os clientes acessam a plataforma exclusivamente pelo **`edge` (Nginx)**. Nenhum serviço publica porta; no compose local, só o PostgreSQL publica a própria porta, para acesso direto ao banco durante o desenvolvimento. Os demais (`gateway`, `auth`, `keycloak` e microsserviços de domínio) trafegam apenas na rede privada `minerva-net`.

```mermaid
flowchart LR
    Client["Cliente (Web / Mobile)"] --> Edge["edge (Nginx :8080)"]
    Edge --> Gateway["gateway (:8080)"]
    Edge -- "/keycloak/" --> Keycloak["keycloak (:8080)"]
    Gateway --> Auth["auth (:8080)"]
    Gateway --> Domain["Serviços de Domínio (:8080)"]
    Auth --> Keycloak
```

### Papel de cada componente

- **`edge` (Nginx):** ponto único de entrada HTTP. Gera ou preserva `X-Request-Id` e encaminha cada rota ao seu destino: `/keycloak/` ao Keycloak, `/grafana/` ao Grafana e as rotas de API ao `gateway`. Responde sozinho apenas `/edge/health`.
- **`gateway` (`gateway-service`):** fronteira de segurança e roteamento sem *path rewrite*. Roteia para os serviços da lista recebida por variáveis de ambiente, sem tê-los escritos no código, sanitiza cabeçalhos confiáveis, bloqueia rotas `/internal/`, valida tokens JWT RS256 localmente via JWKS em cache, aplica a política de acesso publicada por cada serviço e injeta o contexto do usuário nos cabeçalhos propagados.
- **`auth` (`auth-service`):** camada anticorrupção *stateless* sobre o Keycloak. Centraliza login, refresh, logout, recuperação de senha, criação de usuários, exposição interna do JWKS e resolução interna de permissões e perfis.
- **`keycloak`:** provedor de identidade (IdP) com realm único (`minerva`), isolamento multi-tenant via **Keycloak Organizations** (`tenant_id`), validação de `account_type` (`STUDENT` / `STAFF`) via User Profile e RBAC com *Client Roles* agrupadas em perfis (*Realm Roles* `profile:`).
- **Serviços de domínio:** declaram o acesso de cada endpoint (`@RequireScope` ou `@PublicEndpoint`), confiam nos cabeçalhos injetados pelo `gateway` (via `minerva-service-starter`) e aplicam isolamento por `tenant_id` e regras de negócio. Não verificam permissão.

---

## 2. Fluxo de Login, Refresh e Logout

As rotas de ciclo de vida de sessão são declaradas públicas no `auth-service` com `@PublicEndpoint`. Elas passam pelo `gateway` sem exigir `Authorization: Bearer`, mas continuam sujeitas à sanitização de cabeçalhos confiáveis.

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
    G->>A: POST /auth/v1/login (rota pública na política do auth)
    A->>K: OIDC Password Grant (client minerva-api)
    K-->>A: access_token (JWT RS256, 15 min) + refresh_token
    A-->>G: 200 OK (TokenResponse)
    G-->>E: 200 OK
    E-->>C: 200 OK (tokens)
```

- **Token leve:** o `access_token` emitido pelo Keycloak contém apenas identidade básica (`sub`, `email`, `tenant_id`, `account_type`), sem lista de *roles*, evitando inflar cabeçalhos HTTP.
- **Emissor:** o `iss` do token é o endereço público do Keycloak (`/keycloak/realms/minerva`), mesmo quando o `auth-service` fala com o Keycloak pela rede interna.
- **Renovação:** `POST /auth/v1/refresh` troca o `refresh_token` por um novo par de tokens.
- **Logout e revogação:** `POST /auth/v1/logout` revoga a sessão imediatamente no Keycloak (`204 No Content`), impedindo novos *refreshes*. Os *access tokens* já emitidos permanecem *stateless* até expirarem (TTL curto de **15 minutos**).

---

## 3. Fluxo de Recuperação de Senha

A recuperação de senha é do Minerva, e não a recuperação nativa do Keycloak. O Keycloak só guarda a senha, e a troca é feita pelo `auth-service`, para que o Minerva não fique acoplado às telas e aos e-mails do provedor de identidade. As duas rotas do fluxo são públicas, como as da seção 2, e passam pelo `edge` e pelo `gateway` do mesmo jeito.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as auth
    participant K as keycloak
    participant N as notification

    C->>A: Pede a recuperação (e-mail)
    A->>K: Busca o usuário e a data de criação da senha
    A->>A: Gera o token de recuperação
    A-)N: Pedido de envio do link (Kafka)
    N-->>C: E-mail com o link
    C->>A: Redefine a senha (token, nova senha)
    A->>K: Confere a data de criação da senha
    A->>K: Troca a senha (Admin API)
    A-->>C: Senha trocada
```

- **Token de recuperação:** token assinado pelo `auth-service`, de validade curta, que carrega a data de criação da senha atual do usuário no Keycloak.
- **Uso único:** na redefinição, o `auth-service` compara essa data com a da senha atual. Se a senha já mudou, o token não vale mais. Assim cada token serve uma única vez, e o `auth-service` continua sem estado.
- **Envio do link:** o `auth-service` pede o envio ao `notification-service` pelo Kafka ([ADR-0014](adrs/0014-email-delivery.md)). Ele publica direto no Kafka, sem *Transactional Outbox*, porque o pedido de recuperação não grava nada em banco.

---

## 4. Fluxo de Requisição Autenticada

Em qualquer rota protegida (ex.: `/auth/v1/users` ou `/people/v1/...`), o `gateway` valida o token localmente, verifica os escopos exigidos pela política do serviço destino e só então encaminha a requisição.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant E as edge (Nginx)
    participant G as gateway (+ Cache)
    participant A as auth
    participant S as Serviço Destino

    C->>E: GET /people/v1/people + Authorization: Bearer JWT
    E->>G: Encaminha + X-Request-Id
    G->>G: Remove cabeçalhos X-User-*, X-Tenant-Id, X-Account-Type
    G->>G: Bloqueia se caminho contiver /internal/
    G->>G: Identifica o serviço destino pelo 1º segmento (/people/ -> people) entre os da lista
    G->>G: Busca a rota na política de acesso do serviço (em cache)
    G->>G: Valida assinatura RS256, exp, iss e claims via JWKS em cache
    alt JWKS ausente ou kid desconhecido
        G->>A: GET /auth/v1/internal/jwks.json
        A-->>G: JWKS atualizado
    end
    G->>G: Consulta cache de permissões e perfis (userId, tenantId, service) [TTL 60s]
    alt Cache miss
        G->>A: Consulta interna de permissões do serviço e perfis do usuário
        A-->>G: Permissões filtradas e perfis
        G->>G: Armazena no cache Caffeine (60s)
    end
    G->>G: Verifica os escopos exigidos pela rota (403 se faltar algum)
    G->>S: Encaminha + X-User-Id, X-User-Email, X-Tenant-Id, X-Account-Type, X-User-Profiles
    S->>S: Regras de negócio e de tenant
    S-->>G: Resposta HTTP
    G-->>E: Resposta HTTP
    E-->>C: Resposta HTTP
```

### Cabeçalhos propagados pelo `gateway`

O `gateway` **sempre remove** esses cabeçalhos caso venham do cliente externo e os preenche exclusivamente após validação do JWT:

| Cabeçalho | Origem | Exemplo |
| --- | --- | --- |
| `X-User-Id` | Claim `sub` do JWT | `9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d` |
| `X-User-Email` | Claim `email` do JWT | `admin@minerva.com` |
| `X-Tenant-Id` | Claim `tenant_id` (Keycloak Organization) | `minerva-campus-1` |
| `X-Account-Type` | Claim `account_type` (`STUDENT` ou `STAFF`) | `STAFF` |
| `X-User-Profiles` | Perfis do usuário (*Realm Roles* com prefixo `profile:`), separados por espaço | `profile:<area>:<funcao> profile:<funcao>` |

As permissões (escopos) não são enviadas aos serviços.

---

## 5. Classificação de Rotas no Gateway

O `gateway` classifica cada rota pela política de acesso publicada pelo serviço destino em `GET /<service>/internal/access-policy`, gerada pelo `minerva-service-starter`. A política lista todos os endpoints do serviço. O `gateway` a renova quando o serviço entra na lista, periodicamente e sob demanda pela rota `POST /gateway/v1/access-policies/refresh`, que exige o escopo `gateway:access-policies:refresh`, como define a [ADR-0013](adrs/0013-edge-authentication-and-authorization.md), seção 3.

| Categoria | Rotas | Comportamento no `gateway` |
| --- | --- | --- |
| **Públicas** | Endpoints com `@PublicEndpoint` (ex.: `POST /auth/v1/login`, `POST /auth/v1/refresh`, `POST /auth/v1/logout`), `GET /<service>/health` e, com o profile `dev`, `GET /<service>/docs/**` | Encaminhadas sem exigir `Authorization: Bearer` (cabeçalhos `X-User-*` ainda são sanitizados). |
| **Protegidas** | Endpoints com `@RequireScope` (ex.: `POST /auth/v1/users`, `/people/v1/**`) | Exigem JWT RS256 válido e todos os escopos declarados; enriquecidas com os cabeçalhos confiáveis antes do encaminhamento. |
| **Internas (bloqueadas)** | Qualquer rota contendo `/internal/` (ex.: a política de acesso, o JWKS e a consulta de permissões do `auth`) | Bloqueadas na borda com `403 Forbidden` (`type: "forbidden"`). Acessíveis apenas entre containers na `minerva-net`. |
| **Somente login** | Endpoints sem anotação (listados na política como somente login) e todas as rotas de um serviço sem política | Exigem JWT RS256 válido, sem escopo; enriquecidas com os cabeçalhos confiáveis. |
| **Fora da política** | Rotas que não aparecem na política de um serviço da lista | Respondem `404 Not Found` no `gateway`, sem chegar ao serviço. |

### Resolução de perfil de conta e permissões cross-service no bootstrap (`GET /auth/v1/me`)

- O endpoint `GET /auth/v1/me` no `auth-service` consulta diretamente o Keycloak (reutilizando um único token de serviço) para retornar:
  - os dados básicos de conta do usuário (`username`, `firstName` e `lastName`), úteis inclusive para contas técnicas/administrativas sem pessoa vinculada no `people-service`;
  - as permissões efetivas agregadas em **todos os clients de serviço de domínio** (`bearerOnly: true`, como `auth`, `people` e futuros domínios), excluindo clients não-API (como `minerva-grafana` e `minerva-api`).
- O campo `scopes` de `MeResponse` devolve essa lista plana, deduplicada e ordenada (`["auth:users:read", "people:read", ...]`), permitindo ao frontend (`web-shell` e MFEs) exibir a identificação da conta e filtrar menus, rotas e ações de UI com uma única chamada de bootstrap sem inflar o JWT externo.
- O filtro de UI é só uma conveniência. A autorização efetiva continua sendo aplicada pelo `gateway` em cada requisição.

---

## 6. Declaração de Acesso nos Microsserviços

Os microsserviços Java herdam a declaração de acesso e o contexto do usuário diretamente do `minerva-service-starter` (`org.minervascholar:minerva-service-starter`), sem precisar conhecer JWT, JWKS ou Keycloak.

### 6.1. Rotas protegidas e públicas

O acesso é declarado no `Controller`. Um endpoint sem anotação exige só o login. Uma rota protegida informa as permissões no formato `<servico>:<recurso>:<acao>` ou `<servico>:<acao>`:

```java
@PostMapping("/users")
@RequireScope("auth:users:write")
public ResponseEntity<CreatedUserResponse> createUser(
        @Valid @RequestBody CreateUserRequest request) {
    // ...
}
```

Uma rota pública usa `@PublicEndpoint`:

```java
@PostMapping("/login")
@PublicEndpoint
public TokenResponse login(@Valid @RequestBody LoginRequest request) {
    // ...
}
```

- Quando múltiplos escopos são informados em `@RequireScope({"a", "b"})`, o usuário precisa possuir **todos** os escopos listados.
- Se `@RequireScope` estiver presente na classe e também no método, os escopos exigidos são combinados.
- O starter publica essas declarações na política de acesso do serviço. Quem verifica os escopos é o `gateway`, que responde `403 Forbidden` em RFC 9457 antes de a requisição chegar ao serviço.

### 6.2. Contexto do usuário, Multi-tenancy e perfis

Para regras de isolamento por instituição (`tenant_id`), tipo de conta (`STUDENT` / `STAFF`), posse de recurso ou personalização por perfil, o controller recebe o `RequestContext` resolvido automaticamente pelo starter:

```java
@GetMapping("/me")
public MeResponse me(RequestContext context) {
    // context.userId(), context.userEmail(), context.tenantId(), context.accountType(), context.profiles()
}
```

- Os perfis servem para personalizar a informação de acordo com a regra de negócio, nunca para autorizar o acesso a um endpoint. Nas rotas autenticadas, o `gateway` sempre envia `X-User-Profiles`, vazio quando o usuário não tem perfil.
- O identificador, o e-mail e os perfis são obrigatórios: toda conta tem identificador e e-mail, e os perfis chegam como lista, vazia quando o usuário não tem nenhum. Se o serviço acessar um desses dados e ele não estiver disponível (por exemplo, rodando sem o `gateway` para injetar os cabeçalhos), o acesso falha com `401 Unauthorized`, em vez de assumir um valor padrão.
- A instituição e o tipo de conta são opcionais, porque nem toda conta os tem (por exemplo, uma conta técnica). Eles chegam vazios (`Optional`) quando o token não os traz, e o serviço decide o que fazer nesse caso.

---

## 7. Respostas de Erro (RFC 9457)

Todas as falhas de autenticação, autorização e integração seguem `application/problem+json` com `type` em *kebab-case*:

| HTTP Status | `type` | Quando ocorre |
| --- | --- | --- |
| `401 Unauthorized` | `unauthorized` | Cabeçalho `Authorization: Bearer` ausente em rota protegida, token malformado, expirado, assinatura inválida ou credenciais inválidas no login/refresh. |
| `403 Forbidden` | `forbidden` | Acesso externo a rota `/internal/` no `gateway`, usuário autenticado sem algum escopo exigido pela política do serviço, ou regra de negócio do serviço. |
| `404 Not Found` | `not-found` | Rota fora da política de acesso de um serviço da lista, respondida pelo `gateway`. |
| `502 Bad Gateway` | `identity-provider-error` | Falha de comunicação entre `gateway` e `auth` (resolução de JWKS, permissões ou perfis) ou entre `auth` e `keycloak`. |
