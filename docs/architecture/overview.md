# Visão Geral da Arquitetura

O **Minerva-Scholar** é baseado em microsserviços, e cada instituição de ensino tem a própria instalação ([Instalação e Hospedagem](installation.md)). Esta página mostra como a plataforma é dividida, como as partes conversam e as regras que valem para qualquer serviço. Os domínios de negócio estão no [Início](../index.md#dominios-de-negocio).

---

## 1. Divisão da Plataforma

!!! info "Decisão"
    A plataforma separa a borda e a identidade de acesso dos domínios de negócio ([ADR-0003](adrs/0003-domain-boundaries-and-auth-split.md)).

### Aplicações web

O `web-shell` cuida da moldura da interface e da sessão do usuário. Ele carrega, enquanto a aplicação roda, os módulos web, que são publicados de forma independente ([Contratos Frontend](frontend-contracts.md)).

### Borda

- **`edge`:** ponto único de entrada HTTP.
- **`gateway`:** roteia para os serviços, valida a autenticação e aplica a política de acesso que cada serviço publica ([ADR-0013](adrs/0013-edge-authentication-and-authorization.md)).

### Serviços transversais

São usados pelos demais serviços, qualquer que seja o domínio.

- **`auth`:** isola a plataforma do provedor de identidade (uma camada anticorrupção) e cuida de login, tokens, permissões, perfis e as regras de usuário ([Auth](../engineering/services/auth.md)).
- **`people`:** domínio de negócio com o cadastro das pessoas e dos vínculos delas com a instituição. É transversal porque os outros serviços o consultam.
- **`notification`:** isola a plataforma do provedor de e-mail e envia os e-mails pedidos pelos outros serviços ([Notification](../engineering/services/notification.md)).
- **Provedor de identidade:** guarda os usuários e as senhas e emite os tokens. Pode delegar o login ao [sistema da instituição](auth-flow.md#login-da-instituicao). Só o `auth` conhece a ferramenta adotada ([ADR-0015](adrs/0015-identity-provider.md)).

O fluxo completo do acesso está em [Autenticação e Autorização](auth-flow.md).

### Serviços de domínio

!!! info "Decisão"
    - Cada domínio de negócio é um serviço independente, com schema próprio no banco de dados ([ADR-0004](adrs/0004-schema-per-service.md)).
    - **Não** há FKs nem *joins* entre schemas. Toda integração entre serviços ocorre por API ou por eventos ([ADR-0006](adrs/0006-hybrid-communication.md)).
    - As dependências entre os domínios não formam ciclos.

---

## 2. Como as Partes Conversam

```mermaid
flowchart LR
    Web["Aplicações web"] --> Edge["edge"]
    Edge --> Gateway["gateway"]
    Gateway --> Auth["auth"]
    Gateway --> People["people"]
    Gateway --> Domain["Serviços de domínio"]
    Gateway --> Notification["notification"]
    Auth <--> People
    Domain --> People
    Domain --> Auth
    Auth --> IdP["Provedor de identidade"]
    Auth <-.-> Messaging(["Mensageria"])
    People <-.-> Messaging
    Domain <-.-> Messaging
    Messaging -.-> Notification
```

As linhas contínuas são chamadas HTTP, e as tracejadas, mensagens.

- **API (HTTP):** usada quando o serviço precisa da resposta para concluir a operação, como em uma consulta ou uma validação.
- **Mensagens:** usadas quando a operação termina sem depender do que os outros serviços vão fazer, como no aviso de que um vínculo mudou ([Mensageria](../engineering/messaging.md)).
- **Usuário:** o `gateway` confere o token e as permissões e informa ao serviço quem é o usuário. O serviço não os verifica de novo.

O porquê desse modelo está na [ADR-0006](adrs/0006-hybrid-communication.md).

---

## 3. Stack Tecnológica

!!! info "Decisão"
    Stack base adotada ([ADR-0005](adrs/0005-technology-stack.md)):

    - **Backend:** Java 21, Spring Boot e Spring Cloud.
    - **Frontend:** Angular, com Native Federation e Tailwind CSS ([ADR-0010](adrs/0010-frontend-architecture-and-design-system.md)).
    - **Dados:** PostgreSQL.
    - **Mensageria:** os serviços publicam e consomem só pela biblioteca comum, sem conhecer a ferramenta adotada ([ADR-0006](adrs/0006-hybrid-communication.md)).
    - **Borda e observabilidade:** Nginx, OpenTelemetry e `grafana/otel-lgtm`.
    - **Ambiente local:** Docker Compose.

Cada componente de infraestrutura entra quando um requisito ou uma medição o justifica ([ADR-0007](adrs/0007-incremental-evolution.md)).

As decisões arquiteturais detalhadas estão registradas nas [ADRs](adrs/index.md).
