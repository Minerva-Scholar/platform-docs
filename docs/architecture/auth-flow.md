# Autenticação e Autorização

Este documento descreve o fluxo ponta a ponta de autenticação, propagação de identidade e autorização no **Minerva-Scholar**, implementando as decisões arquiteturais registradas nas [ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md), [ADR-0006](adrs/0006-hybrid-communication.md), [ADR-0009](adrs/0009-identity-and-rbac.md) e [ADR-0013](adrs/0013-edge-authentication-and-authorization.md).

---

## 1. Visão Geral da Borda

Todos os clientes acessam a plataforma exclusivamente pelo **`edge`**. Só ele publica porta. No compose local, o banco de dados também publica a sua, para acesso direto durante o desenvolvimento. Os demais (`gateway`, `auth`, provedor de identidade e serviços de domínio) trafegam apenas na rede privada `minerva-net`.

```mermaid
flowchart LR
    Client["Cliente (Web / Mobile)"] --> Edge["edge (Nginx :8080)"]
    Edge --> Gateway["gateway (:8080)"]
    Edge -- "Acesso Direto" --> IdP["Provedor de identidade"]
    Gateway --> Auth["auth (:8080)"]
    Gateway --> Domain["Serviços de Domínio (:8080)"]
    Auth --> IdP
```

### Papel de cada componente

- **`edge`:** ponto único de entrada HTTP. Gera ou preserva `X-Request-Id` e encaminha cada rota ao seu destino: as rotas de API ao `gateway`, `/grafana/` aos painéis de observabilidade e as do provedor de identidade a ele, para o SSO desses painéis e a administração do próprio provedor. Responde sozinho apenas `/edge/health`.
- **`gateway` (`gateway-service`):** fronteira de segurança e roteamento sem *path rewrite*. Roteia para os serviços da lista recebida por variáveis de ambiente, sem tê-los escritos no código, remove os cabeçalhos de identidade enviados pelo cliente, bloqueia rotas `/internal/`, valida tokens JWT RS256 localmente via JWKS em cache, aplica a política de acesso publicada por cada serviço e injeta o contexto do usuário nos cabeçalhos propagados.
- **`auth` (`auth-service`):** camada anticorrupção sobre o provedor de identidade: os outros serviços não dependem dele. Não guarda estado. Centraliza login, refresh, logout, recuperação e confirmação de senha, criação e atualização de contas, exposição interna do JWKS e resolução interna de permissões e perfis.
- **Provedor de identidade (IdP):** guarda os usuários, as senhas, as permissões e os perfis, e emite os tokens. A ferramenta adotada e como esses conceitos são modelados nela estão na [ADR-0015](adrs/0015-identity-provider.md).
- **Serviços de domínio:** declaram o acesso de cada endpoint (`@RequireScope` ou `@PublicEndpoint`), confiam nos cabeçalhos injetados pelo `gateway` (via `minerva-service-starter`) e aplicam as regras de negócio. Não verificam permissão.

---

## 2. Fluxo de Login, Refresh e Logout

As rotas de ciclo de vida de sessão são declaradas públicas no `auth-service` com `@PublicEndpoint`. Elas passam pelo `gateway` sem exigir `Authorization: Bearer`, mas continuam sujeitas à sanitização de cabeçalhos confiáveis.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant E as edge (Nginx)
    participant G as gateway
    participant A as auth
    participant I as provedor de identidade

    C->>E: POST /auth/v1/login (username, password)
    E->>G: Encaminha + X-Request-Id
    G->>G: Sanitiza X-User-* / X-Account-Type
    G->>A: POST /auth/v1/login (rota pública na política do auth)
    A->>I: OIDC Password Grant
    I-->>A: access_token (JWT RS256, 15 min) + refresh_token
    A-->>G: 200 OK (TokenResponse)
    G-->>E: 200 OK
    E-->>C: 200 OK (tokens)
```

- **Token leve:** o `access_token` emitido pelo provedor de identidade contém apenas identidade básica (`sub`, `email`, `account_type`), sem lista de permissões, evitando inflar cabeçalhos HTTP.
- **Emissor:** o `iss` do token é o endereço público do provedor de identidade, mesmo quando o `auth-service` fala com ele pela rede interna.
- **Renovação:** `POST /auth/v1/refresh` troca o `refresh_token` por um novo par de tokens.
- **Logout e revogação:** `POST /auth/v1/logout` revoga a sessão imediatamente no provedor de identidade (`204 No Content`), impedindo novos *refreshes*. Os *access tokens* já emitidos permanecem *stateless* até expirarem (TTL curto de **15 minutos**).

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
    participant I as provedor de identidade
    participant S as Serviço Destino

    C->>E: GET /people/v1/people + Authorization: Bearer JWT
    E->>G: Encaminha + X-Request-Id
    G->>G: Remove cabeçalhos X-User-*, X-Account-Type
    G->>G: Bloqueia se caminho contiver /internal/
    G->>G: Identifica o serviço destino pelo 1º segmento (/people/ -> people) entre os da lista
    G->>G: Busca a rota na política de acesso do serviço (em cache)
    alt JWKS ausente ou kid desconhecido
        G->>A: GET /auth/v1/internal/jwks.json
        A-->>G: JWKS atualizado
    end
    G->>G: Valida a assinatura RS256 com o JWKS em cache e confere exp, iss e claims
    G->>G: Consulta cache de permissões e perfis (userId, service) [TTL 60s]
    alt Cache miss
        G->>A: Consulta interna de permissões do serviço e perfis do usuário
        A->>I: Consulta as permissões e os perfis
        I-->>A: Permissões e perfis
        A-->>G: Permissões filtradas e perfis
        G->>G: Armazena no cache (60s)
    end
    G->>G: Verifica os escopos exigidos pela rota (403 se faltar algum)
    G->>S: Encaminha + X-User-Id, X-User-Email, X-Account-Type, X-User-Profiles
    S->>S: Regras de negócio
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
| `X-Account-Type` | Claim `account_type` (`STUDENT` ou `STAFF`) | `STAFF` |
| `X-User-Profiles` | Perfis do usuário, separados por espaço | `profile:<area>:<funcao> profile:<funcao>` |

- As permissões (escopos) não são enviadas aos serviços.
- Os perfis não são filtrados por serviço, porque pertencem ao usuário como um todo. Uma mudança de perfil passa a valer quando o cache expira.
- Todo perfil tem o prefixo `profile:`, no formato `profile:<area>:<funcao>` ou `profile:<funcao>`.

---

## 5. Classificação de Rotas no Gateway

O `gateway` classifica cada rota pela política de acesso publicada pelo serviço destino em `GET /<service>/internal/access-policy`, gerada pelo `minerva-service-starter`. A política lista todos os endpoints do serviço. O caminho de cada um é completo, com a versão da API, então cada versão tem as próprias regras, e a rota da política não tem versão. Como declarar o acesso de um endpoint está em [Engenharia Backend](../engineering/backend.md#declarar-o-acesso), e o porquê desse desenho, na [ADR-0013](adrs/0013-edge-authentication-and-authorization.md).

| Categoria | Rotas | Comportamento no `gateway` |
| --- | --- | --- |
| **Públicas** | Endpoints com `@PublicEndpoint` (ex.: `POST /auth/v1/login`, `POST /auth/v1/refresh`, `POST /auth/v1/logout`), `GET /<service>/health` e, com o profile `dev`, `GET /<service>/docs/**` | Encaminhadas sem exigir `Authorization: Bearer` (cabeçalhos `X-User-*` ainda são sanitizados). |
| **Protegidas** | Endpoints com `@RequireScope` (ex.: `POST /auth/v1/users`, `/people/v1/**`) | Exigem JWT RS256 válido e todos os escopos declarados; enriquecidas com os cabeçalhos confiáveis antes do encaminhamento. |
| **Internas (bloqueadas)** | Qualquer rota contendo `/internal/` (ex.: a política de acesso, o JWKS e a consulta de permissões do `auth`) | Bloqueadas na borda com `403 Forbidden` (`type: "forbidden"`). Acessíveis apenas entre containers na `minerva-net`. |
| **Somente login** | Endpoints sem anotação (listados na política como somente login) e todas as rotas de um serviço sem política | Exigem JWT RS256 válido, sem escopo; enriquecidas com os cabeçalhos confiáveis. |
| **Fora da política** | Rotas que não aparecem na política de um serviço da lista | Respondem `404 Not Found` no `gateway`, sem chegar ao serviço. |

### Renovação da política { #renovacao-da-politica }

O `gateway` busca de novo a política de cada serviço em três momentos:

- quando o serviço entra na lista;
- periodicamente;
- sob demanda, pela rota `POST /gateway/v1/access-policies/refresh`, que renova as políticas de todos os serviços. Ela é acessível pelo `edge`, exige o escopo `gateway:access-policies:refresh` e existe para que uma pessoa contorne a espera pela renovação periódica depois de um deploy.

O `gateway` não conhece as instâncias dos serviços. Entre um deploy e a renovação seguinte:

- um endpoint novo responde `404`, porque ainda não está na política;
- um endpoint removido segue com a regra antiga, e o próprio serviço responde `404` quando a requisição chega a uma instância da versão nova;
- um endpoint que mudou de regra segue com a regra antiga.

Se a busca falhar, o `gateway` mantém a última política que obteve. Só um serviço do qual ele nunca obteve a política fica com a regra de somente login.

---

## 6. Dados do Usuário para a Interface { #dados-para-a-interface }

Ao abrir a aplicação, a interface chama `GET /auth/v1/me` uma única vez. O `auth-service` consulta o provedor de identidade e devolve:

- os dados básicos da conta, como o nome, inclusive nas contas sem pessoa no `people-service`, como as técnicas e as de administração;
- as permissões efetivas de todos os serviços, sem as de ferramentas que não são serviços do Minerva, como os painéis de observabilidade.

Com isso, o `web-shell` e os módulos web mostram só os menus, as rotas e as ações que o usuário pode usar, sem que o token precise carregar as permissões. Esse filtro é só uma conveniência: quem autoriza cada requisição é o `gateway`.

---

## 7. Respostas de Erro (RFC 9457) { #respostas-de-erro }

Todas as falhas de autenticação, autorização e integração seguem `application/problem+json` com `type` em *kebab-case*:

| HTTP Status | `type` | Quando ocorre |
| --- | --- | --- |
| `401 Unauthorized` | `unauthorized` | Cabeçalho `Authorization: Bearer` ausente em rota protegida, token malformado, expirado, assinatura inválida ou credenciais inválidas no login/refresh. |
| `403 Forbidden` | `forbidden` | Acesso externo a rota `/internal/` no `gateway`, usuário autenticado sem algum escopo exigido pela política do serviço, ou regra de negócio do serviço. |
| `404 Not Found` | `not-found` | Rota fora da política de acesso de um serviço da lista, respondida pelo `gateway`. |
| `502 Bad Gateway` | `identity-provider-error` | Falha de comunicação entre `gateway` e `auth` (resolução de JWKS, permissões ou perfis) ou entre `auth` e o provedor de identidade. |
| `503 Service Unavailable` | `service-unavailable` | O serviço não consegue concluir a operação porque uma dependência está fora do ar, como a mensageria ou o `people-service` na recuperação de senha. |
