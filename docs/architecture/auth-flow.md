# Autenticação e Autorização

Este documento descreve o fluxo ponta a ponta de autenticação, propagação de identidade e autorização no **Minerva-Scholar**, implementando as decisões arquiteturais registradas nas [ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md), [ADR-0006](adrs/0006-hybrid-communication.md), [ADR-0009](adrs/0009-identity-and-rbac.md) e [ADR-0013](adrs/0013-edge-authentication-and-authorization.md).

---

## Conceitos { #conceitos }

| Termo | O que é |
| --- | --- |
| **Pessoa** | O cadastro de alguém no `people-service`. |
| **Vínculo** | A relação da pessoa com a instituição. É ele que dá direito ao acesso. |
| **Conta** | O acesso da pessoa à plataforma, registrado na tabela de contas. O tipo dela (`account_type`) é `STUDENT` ou `STAFF`. |
| **Usuário** | O que o provedor de identidade guarda da conta, como o nome de usuário e, se ela fica no Minerva, a senha. |
| **Conta da instituição** | A conta cujo login é feito pelo sistema da instituição, que guarda a senha. As demais têm a senha no Minerva. |
| **Permissão** (ou escopo) | O que libera uma operação de um serviço, como `people:read`. |
| **Perfil** | Agrupa permissões e indica a função do usuário. Os serviços o usam só para personalizar a informação. |
| **Token (JWT)** | A identidade do usuário, assinada pelo provedor de identidade e enviada em cada requisição. |
| **JWKS** | As chaves públicas que conferem a assinatura do token. |

---

## 1. Visão Geral da Borda

Todos os clientes acessam a plataforma exclusivamente pelo **`edge`**. Só ele publica porta. No compose local, o banco de dados também publica a sua, para acesso direto durante o desenvolvimento. Os demais (`gateway`, `auth`, provedor de identidade e serviços de domínio) trafegam apenas na rede privada `minerva-net`.

```mermaid
flowchart LR
    Client["Cliente (Web / Mobile)"] --> Edge["edge (:8080)"]
    Edge --> Gateway["gateway (:8080)"]
    Edge -- "Acesso Direto" --> IdP["Provedor de identidade"]
    Gateway --> Auth["auth (:8080)"]
    Gateway --> Domain["Serviços de Domínio (:8080)"]
    Auth --> IdP
```

### Papel de cada componente

- **`edge`:** ponto único de entrada HTTP. Gera ou preserva `X-Request-Id` e encaminha cada rota ao seu destino: as rotas de API ao `gateway`, `/grafana/` aos painéis de observabilidade e as do provedor de identidade a ele, para o [login com a conta da instituição](#login-da-instituicao), o SSO desses painéis e a administração do próprio provedor. Responde sozinho apenas `/edge/health`.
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
    participant E as edge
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

### Login com a conta da instituição { #login-da-instituicao }

Uma instituição que já tem contas em outro sistema pode usá-las no Minerva. O provedor de identidade delega o login a esse sistema, configurado na instalação, e a instituição define quem consegue entrar nele. A senha é digitada na página dela:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as auth
    participant I as provedor de identidade
    participant S as sistema de login da instituição

    C->>A: Entrar com a conta da instituição
    A-->>C: Redireciona
    C->>S: Digita a senha
    S-->>I: Confirma quem entrou
    I->>I: Encontra a conta no Minerva
    alt A conta existe e está liberada
        I-->>A: Tokens
        A-->>C: Tokens, como no login com senha
    else Não há conta, ou ela está bloqueada
        A-->>C: Acesso recusado
    end
```

- **Depois do login, nada muda:** os tokens, as permissões, os perfis e a renovação são os mesmos de qualquer conta.
- **O login não cria contas:** quem entra com sucesso no sistema da instituição, mas não tem conta no Minerva, é recusado. A conta é criada antes, [a pedido do adaptador](#contas-da-instituicao).
- **Encontrar a conta:** no primeiro login, é pelo e-mail da conta, e só entre as contas da instituição. Uma conta com senha no Minerva, como a de administração, nunca é ligada a esse login. Depois, é pelo identificador da pessoa no sistema da instituição.
- **Bloqueio só na instituição:** impede um login novo, mas não encerra a sessão aberta no Minerva, que segue até expirar ou até o adaptador informar a mudança.
- **Sistema da instituição fora do ar:** ninguém entra com as contas dela. As sessões abertas continuam, e as contas com senha no Minerva entram normalmente.
- **Logout:** encerra só a sessão do Minerva. A do sistema da instituição continua aberta no navegador.

Quais contas usam esse login está em [Auth](../engineering/services/auth.md#origem-do-login).

---

## 3. Fluxo de Recuperação de Senha

A recuperação de senha é do Minerva, e não a recuperação nativa do provedor de identidade. O provedor só guarda a senha, e a troca é feita pelo `auth-service`, para que o Minerva não fique acoplado às telas e aos e-mails dele. As duas rotas do fluxo são públicas, como as da seção 2, e passam pelo `edge` e pelo `gateway` do mesmo jeito.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as auth
    participant P as people
    participant I as provedor de identidade
    participant N as notification

    C->>A: Pede a recuperação (e-mail da conta)
    A->>A: Verifica se a mensageria está no ar
    A->>P: Busca a conta e o e-mail pessoal
    opt A conta existe e tem senha no Minerva
        A->>I: Busca o usuário e a data de criação da senha
        A->>A: Gera o token de recuperação
        A-)N: Pedido de envio do link (mensagem)
    end
    A-->>C: Mesma resposta, exista ou não a conta
    opt O envio foi pedido
        N-->>C: Link no e-mail pessoal
    end
    C->>A: Redefine a senha (token, nova senha)
    A->>I: Confere a data de criação da senha
    A->>I: Troca a senha
    A-->>C: Senha trocada
```

- **E-mail informado:** é o e-mail da conta, único entre todas ([Auth](../engineering/services/auth.md#emails)), e por isso identifica uma só.
- **Destino do link:** é o e-mail pessoal, que o `auth-service` consulta no `people-service`. O e-mail da conta não serve, porque costuma ter a mesma senha da conta: quem a esqueceu também não consegue abri-lo.
- **Token de recuperação:** token assinado pelo `auth-service`, de validade curta, que carrega a data de criação da senha atual do usuário no provedor de identidade.
- **Uso único:** na redefinição, o `auth-service` compara essa data com a da senha atual. Se a senha já mudou, o token não vale mais. Assim cada token serve uma única vez, e o `auth-service` continua sem estado.
- **Envio do link:** o `auth-service` pede o envio ao `notification-service` por mensagem ([Notification](../engineering/services/notification.md)). Ele publica a mensagem direto, sem *Transactional Outbox*, porque o pedido de recuperação não grava nada em banco.
- **Mensageria ou `people-service` fora do ar:** o `auth-service` responde que o serviço está indisponível e pede para tentar mais tarde ([`503`](#respostas-de-erro)). Ele verifica a mensageria e consulta o `people-service` para qualquer e-mail informado, antes de procurar o usuário no provedor de identidade, para que a resposta não revele se a conta existe. Se a mensageria cair depois dessa verificação, ele dá a mesma resposta de sempre e registra o erro no log, porque a publicação só ocorre quando a conta existe, e um erro revelaria isso.
- **Contas que não usam este fluxo:** as de serviço, as de administração e as [da instituição](#login-da-instituicao), cuja senha não fica no Minerva. A resposta para o e-mail de uma delas é a mesma de um e-mail desconhecido.

---

## 4. Fluxo de Criação e Atualização de Contas

As contas com senha no Minerva acompanham os vínculos da pessoa. As da instituição têm [outro fluxo](#contas-da-instituicao). O `people-service` informa o que ocorreu com os vínculos, e o `auth-service` aplica as [regras das contas](../engineering/services/auth.md#contas). O porquê desse desenho está nas [ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md) e [ADR-0009](adrs/0009-identity-and-rbac.md).

```mermaid
sequenceDiagram
    participant P as people
    participant A as auth
    participant I as provedor de identidade
    participant N as notification

    P-)A: Vínculo ativado ou desativado (mensagem)
    A->>P: Consulta a pessoa e os vínculos ativos
    A->>I: Busca o usuário pelo id da pessoa e pelo tipo
    alt Há vínculo ativo do tipo
        A->>I: Cria ou libera o usuário e ajusta os perfis
        A->>P: Registra a conta e a liga ao vínculo (HTTP)
        opt Primeiro acesso pendente
            A->>I: Define uma senha temporária
            A-)N: Pedido de envio da senha temporária (mensagem)
        end
    else Não há vínculo ativo, e o usuário existe
        A->>I: Bloqueia o usuário
    end
```

- **Estado atual, e não o evento:** o evento só avisa que algo mudou. O `auth-service` deixa a conta de acordo com os vínculos ativos no momento em que o processa, então um evento atrasado ou repetido não causa erro. Sem nenhum vínculo ativo do tipo, a conta é bloqueada ou, se ainda não existe, não é criada. Esse é o único motivo de bloqueio. Só mudam os perfis ligados a tipos de vínculo: os que foram dados à mão continuam na conta.
- **Encontrar o usuário:** o usuário guarda no provedor de identidade o id da pessoa. A mesma busca liga um vínculo novo a um usuário existente e retoma uma criação interrompida, sem criar um segundo usuário.
- **Conta criada:** a conta de uma pessoa só é considerada criada quando está na tabela de contas, que é do `auth-service` e fica no schema do `people-service` ([ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md)). Por isso o registro é feito por HTTP, na API interna dele, com a conta já completa, e a senha só é enviada depois dele.
- **Senha temporária:** enquanto o [primeiro acesso](#primeiro-acesso) não é feito, processar um evento da conta gera e envia outra senha temporária. A pessoa pode receber mais de um e-mail, e só a última senha funciona, mas ninguém fica sem ela por causa de uma falha.
- **`people-service` fora do ar:** o evento é tentado de novo, conforme a [Mensageria](../engineering/messaging.md#falhas). O login não depende dele.

### Primeiro acesso { #primeiro-acesso }

A senha temporária só serve para definir a senha da pessoa. A troca é obrigatória e é feita em uma tela do Minerva, pelo `auth-service`, como na recuperação de senha:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as auth
    participant I as provedor de identidade

    C->>A: Login com a senha temporária
    A->>I: Confere a senha
    A-->>C: Troca obrigatória, sem tokens
    C->>A: Senha temporária e senha nova
    A->>I: Confere a temporária e grava a nova
    A-->>C: Senha trocada
```

- **Sem acesso antes da troca:** enquanto a senha for temporária, o login não devolve tokens, então a pessoa não consegue usar nenhuma parte da plataforma.
- **Depois da troca:** a senha temporária deixa de funcionar, e a pessoa entra com a nova.

### Contas da instituição { #contas-da-instituicao }

Quando as contas são da instituição, é ela quem decide quando uma conta existe. Um adaptador dela conduz o processo, e o `auth-service` só registra o usuário e concede os perfis. O diagrama mostra uma instituição que também mantém as pessoas:

```mermaid
sequenceDiagram
    autonumber
    participant S as sistema da instituição
    participant D as adaptador
    participant P as people
    participant A as auth
    participant I as provedor de identidade

    S->>D: Pessoa, vínculos e conta

    Note over D,P: Cadastro
    D->>P: Envia a pessoa e os vínculos
    P-->>D: Ids da pessoa e dos vínculos

    Note over D,I: Conta
    D->>A: Envia a conta (pessoa, tipo e e-mail) e os vínculos ativos do tipo
    A->>I: Busca o usuário pelo id da pessoa e pelo tipo
    alt Há vínculo ativo
        A->>I: Cria ou atualiza o usuário, sem senha
        A->>I: Ajusta os perfis aos tipos de vínculo
        A->>P: Registra a conta e a liga aos vínculos
    else Não há vínculo ativo, e o usuário existe
        A->>I: Bloqueia o usuário
    end
    A-->>D: Resultado
```

- **Tudo o que o `auth-service` precisa vem na chamada:** ele não consulta os vínculos no `people-service` e ignora os eventos de vínculo dos tipos de conta da instituição.
- **Uma chamada para tudo:** o adaptador envia sempre a situação atual completa da conta, seja para criar a conta, trocar o e-mail, mudar os vínculos ou encerrar o acesso. O `auth-service` ajusta só o que estiver diferente, então repetir a chamada não cria um segundo usuário.
- **Erro na resposta:** se algo falhar, como um e-mail já usado por outra conta, o adaptador recebe o erro na hora e tenta de novo depois de corrigi-lo.
- **Pessoas mantidas no Minerva:** a parte do cadastro não existe. O adaptador recebe o evento de vínculo publicado pelo `people-service`, consulta nele os vínculos ativos da pessoa e envia a conta.

As combinações possíveis estão em [Instalação e Hospedagem](installation.md#contas-da-instituicao).

---

## 5. Confirmação de Senha em Operações Sensíveis { #confirmacao-de-senha }

Uma operação [sensível](../engineering/services/auth.md#exigir-a-senha) de outro serviço exige a senha atual da pessoa, para que uma sessão aberta não baste para executá-la. Só o `auth-service` recebe a senha: ele a confere e emite um comprovante, que o outro serviço aceita no lugar dela. Quem entra pela página da instituição não tem senha a confirmar no Minerva, então não executa essas operações por essa conta. Um exemplo é a troca do e-mail pessoal pela própria pessoa:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as auth
    participant I as provedor de identidade
    participant P as people
    participant N as notification

    C->>A: Envia a senha atual
    A->>I: Confere a senha
    A-->>C: Comprovante
    C->>P: Novo e-mail pessoal + comprovante
    P->>A: Confirma o comprovante
    P->>P: Troca o e-mail
    P-->>C: E-mail trocado
    P-)N: Aviso ao endereço antigo (mensagem)
```

- **Comprovante:** é assinado pelo `auth-service`, vale poucos minutos e só para a conta que informou a senha. O `auth-service` não precisa guardá-lo.
- **Quem exige:** o serviço dono da operação, conforme a página do [Auth](../engineering/services/auth.md#exigir-a-senha).
- **A senha não circula:** nenhum outro serviço recebe a senha, nem para repassá-la ao `auth-service`.

---

## 6. Fluxo de Requisição Autenticada

Em qualquer rota protegida (ex.: `/auth/v1/users` ou `/people/v1/...`), o `gateway` valida o token localmente, verifica os escopos exigidos pela política do serviço destino e só então encaminha a requisição.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant E as edge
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

O `gateway` **sempre remove** esses cabeçalhos caso venham do cliente externo, antes de qualquer outra etapa, e os preenche exclusivamente após validação do JWT:

| Cabeçalho | Origem | Exemplo |
| --- | --- | --- |
| `X-User-Id` | Claim `sub` do JWT | `9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d` |
| `X-User-Email` | Claim `email` do JWT | `admin@minerva.com` |
| `X-Account-Type` | Claim `account_type` (`STUDENT` ou `STAFF`) | `STAFF` |
| `X-User-Profiles` | Perfis do usuário, separados por espaço | `profile:<area>:<funcao> profile:<funcao>` |

- As permissões (escopos) não são enviadas aos serviços.
- Quando um serviço chama outro durante a requisição, ele repassa esses cabeçalhos, para que o serviço chamado também saiba quem é o usuário ([Engenharia Backend](../engineering/backend.md#contratos-http)).
- Os perfis não são filtrados por serviço, porque pertencem ao usuário como um todo. Uma mudança de perfil passa a valer quando o cache expira.
- Todo perfil tem o prefixo `profile:`, no formato `profile:<area>:<funcao>` ou `profile:<funcao>`.

---

## 7. Classificação de Rotas no Gateway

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

## 8. Dados do Usuário para a Interface { #dados-para-a-interface }

Ao abrir a aplicação, a interface chama `GET /auth/v1/me` uma única vez. O `auth-service` consulta o provedor de identidade e devolve:

- os dados básicos da conta, como o nome, inclusive nas contas sem pessoa no `people-service`, como as técnicas e as de administração;
- as permissões efetivas de todos os serviços, sem as de ferramentas que não são serviços do Minerva, como os painéis de observabilidade.

Com isso, o `web-shell` e os módulos web mostram só os menus, as rotas e as ações que o usuário pode usar, sem que o token precise carregar as permissões. Esse filtro é só uma conveniência: quem autoriza cada requisição é o `gateway`.

---

## 9. Respostas de Erro (RFC 9457) { #respostas-de-erro }

Todas as falhas de autenticação, autorização e integração seguem `application/problem+json` com `type` em *kebab-case*:

| HTTP Status | `type` | Quando ocorre |
| --- | --- | --- |
| `401 Unauthorized` | `unauthorized` | Cabeçalho `Authorization: Bearer` ausente em rota protegida, token malformado, expirado, assinatura inválida ou credenciais inválidas no login/refresh. |
| `403 Forbidden` | `forbidden` | Acesso externo a rota `/internal/` no `gateway`, usuário autenticado sem algum escopo exigido pela política do serviço, ou regra de negócio do serviço. |
| `404 Not Found` | `not-found` | Rota fora da política de acesso de um serviço da lista, respondida pelo `gateway`. |
| `502 Bad Gateway` | `identity-provider-error` | Falha nas consultas que o próprio `gateway` faz ao `auth` (resolução de JWKS, permissões ou perfis) ou na comunicação entre `auth` e o provedor de identidade. |
| `502 Bad Gateway` | `bad-gateway` | Um sistema externo respondeu com um erro que o serviço não converteu, ou outro serviço do Minerva respondeu com um erro fora do formato `application/problem+json` ([Engenharia Backend](../engineering/backend.md#erros-em-chamadas)). |
| `503 Service Unavailable` | `service-unavailable` | O serviço de destino da requisição está fora do ar, como o `auth` no login, ou o serviço não consegue concluir a operação porque uma dependência está fora do ar, como a mensageria ou o `people-service` na recuperação de senha. |
| `504 Gateway Timeout` | `gateway-timeout` | O serviço de destino ou uma dependência recebeu a requisição e não respondeu a tempo. A operação pode ter sido concluída. |
