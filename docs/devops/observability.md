# Observabilidade

O **Minerva-Scholar** adota instrumentação nativa com **OpenTelemetry** (`spring-boot-starter-opentelemetry` via `minerva-service-starter`) e visualização unificada de traces, métricas e logs com **`grafana/otel-lgtm`** (Grafana + Tempo + Prometheus + Loki), conforme [ADR-0005](../architecture/adrs/0005-technology-stack.md).

---

## 1. Arquitetura de Telemetria

```mermaid
flowchart LR
    Edge["edge"] --> Gateway["gateway"]
    Edge -->|"/grafana/"| LGTM["otel-lgtm (Grafana :3000)"]
    Gateway --> Auth["auth"]
    Gateway --> Domain["Serviços de Domínio (people, ...)"]
    Gateway -. "OTLP HTTP (:4318)" .-> LGTM
    Auth -. "OTLP HTTP (:4318)" .-> LGTM
    Domain -. "OTLP HTTP (:4318)" .-> LGTM
```

- **Instrumentação centralizada:** todos os microsserviços Java herdam `spring-boot-starter-opentelemetry` automaticamente do `minerva-service-starter` (`v0.5.0+`), sem necessidade de Java Agent externo nos `Dockerfile`s.
- **Exportação OTLP HTTP:** os serviços enviam traces (`/v1/traces`), métricas (`/v1/metrics`) e logs (`/v1/logs`) para `http://otel-lgtm:4318` na rede privada `minerva-net`.

---

## 2. Correlação de Requisições (`X-Request-Id` e `X-User-Id`)

Dois filtros registrados pelo `minerva-service-starter` correlacionam automaticamente cada requisição nos logs e nos spans:

- **`RequestIdFilter`** (`HIGHEST_PRECEDENCE + 5`): cuida do `X-Request-Id`. Vem antes da autenticação do `gateway`, para que as consultas feitas nela e as respostas de erro dela também tenham o identificador.
- **`UserIdFilter`** (`HIGHEST_PRECEDENCE + 20`): cuida do `X-User-Id`. Vem depois da autenticação do `gateway`, que é quem preenche esse cabeçalho.

| Cabeçalho HTTP | Chave no MDC (Logs) | Atributo no Span OpenTelemetry | Quando é preenchido |
| --- | --- | --- | --- |
| `X-Request-Id` | `requestId` | `http.request.id` | Todas as requisições (gerado ou preservado pelo `edge`, repassado nas chamadas entre serviços e ecoado na resposta) |
| `X-User-Id` | `userId` | `enduser.id` | Rotas autenticadas (injetado pelo `gateway` após validação do JWT e repassado nas chamadas entre serviços) |

---

## 3. Como Ativar em Desenvolvimento (`platform/`)

A infraestrutura de observabilidade é isolada em `platform/infra/observability/` (que define o sub-compose de `otel-lgtm`, o *provisioning* automático exclusivo da pasta `Minerva-Scholar` e os arquivos JSON dos dashboards) e integrada ao `platform/docker-compose.yml` por meio da diretiva `include:`.

O container `otel-lgtm` não expõe a porta `3000` diretamente no host: o acesso ao Grafana é centralizado exclusivamente pelo `edge` em `http://localhost:8080/grafana/` (configurável no `.env`: a `EDGE_PORT` define a porta, e a `PUBLIC_URL`, o endereço), com suporte a WebSocket e subpath (`/grafana/`).

O container `otel-lgtm` utiliza o *profile* opcional `observability` para não consumir memória quando não estiver em uso:

```bash
# Com imagens latest do GHCR + observabilidade
docker compose --profile observability -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.ghcr.yml up -d

# Ou com build local + observabilidade
docker compose --profile observability up -d --build
```

Acesse o **Grafana** em `http://localhost:8080/grafana/` para explorar:

- **Tempo:** traces distribuídos `gateway → auth / people` filtráveis por `http.request.id` e `enduser.id`.
- **Loki:** logs estruturados correlacionados por `traceId`, `requestId` e `userId`.
- **Prometheus:** métricas HTTP, JVM e pool HikariCP dos serviços.

### Como Acessar o Grafana e Autenticação SSO (OIDC)

O acesso anônimo ao Grafana é desabilitado (`GF_AUTH_ANONYMOUS_ENABLED=false`) e a autenticação é integrada ao provedor de identidade por OIDC (`GF_AUTH_GENERIC_OAUTH_*` com PKCE habilitado).

1. **Via SSO (recomendado):**
    - Acesse `http://localhost:8080/grafana/` e escolha a entrada por SSO.
    - Na tela de login, utilize um usuário que possua uma das permissões do Grafana:
        - `grafana:admin` → perfil `Admin` no Grafana.
        - `grafana:viewer` → perfil `Viewer` (somente leitura) no Grafana.
    - No seed padrão de desenvolvimento, apenas o usuário **`admin`** (`admin@minerva.com` / senha **`admin123`**) possui `grafana:admin`.
    - Como `GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_STRICT=true`, qualquer usuário sem `grafana:admin` ou `grafana:viewer` tem o login negado. Para liberar acesso a outros usuários, atribua uma dessas permissões no provedor de identidade.

2. **Via login local de contingência (formulário padrão do Grafana):**
    - Na própria tela de login do Grafana (sem usar o SSO), utilize as credenciais configuradas em `GRAFANA_ADMIN_USER` e `GRAFANA_ADMIN_PASSWORD` no `.env` (padrão local: **`admin`** / **`admin_dev`**). O segredo do client OIDC é configurável via `GRAFANA_OAUTH_CLIENT_SECRET`.

---

## 4. Dashboard Pré-provisionado (`Minerva-Scholar: Visão Geral da API`)

O diretório `platform/infra/observability/provisioning/dashboards/` é montado integralmente sobre `/otel-lgtm/grafana/conf/provisioning/dashboards` (contendo apenas `minerva.yaml`), removendo todos os dashboards padrão/sample da imagem `grafana/otel-lgtm:latest`.

Ao subir o *profile* `observability`, o Grafana carrega exclusivamente na pasta **`Minerva-Scholar`** o dashboard **`Minerva-Scholar: Visão Geral da API`** (`uid: minerva-overview`).

### Filtros no topo

| Variável | Tipo | Comportamento padrão |
| --- | --- | --- |
| `$service` | Query Prometheus (`service_name`) | Seleção múltipla com `All` ativo por padrão |
| `$userId` | Caixa de texto (*textbox*) | Vazio por padrão; filtra traces (`span.enduser.id`) e logs (`userId`) |
| `$requestId` | Caixa de texto (*textbox*) | Vazio por padrão; filtra traces (`span.http.request.id`) e logs (`requestId`) |

### Blocos do dashboard

1. **Tráfego, Latência e Erros (Prometheus):** taxa de requisições por segundo (`http_server_requests_milliseconds_count`), erros `4xx` e `5xx` discriminados por serviço/URI/status e percentis de latência `p50`/`p95`/`p99` (`http_server_requests_milliseconds_bucket`).
2. **Traces Distribuídos, Erros e Rastreio por Usuário (Tempo):** tabela de traces com erro (`status=error`) e busca de traces filtrável por `$service`, `span.enduser.id` (`$userId`) e `span.http.request.id` (`$requestId`), com link direto no `traceID` para abrir o *waterfall* completo de cada chamada entre serviços (`gateway → auth / people`).
3. **Logs Correlacionados (Loki):** painel dedicado a logs `ERROR`/`WARN` e painel de stream completo filtrados por `$service`, `$userId` e `$requestId`.
4. **Runtime e Banco de Dados (Prometheus):** uso de CPU (`process_cpu_usage`), consumo e limite de Heap JVM (`jvm_memory_used_bytes` / `jvm_memory_max_bytes`), threads ativas (`jvm_threads_live`) e conexões ativas/pendentes do pool HikariCP (`hikaricp_connections_active`, `hikaricp_connections_pending`).
