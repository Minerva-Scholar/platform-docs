# ADR-0011: Hierarquia de Camadas e Direção de Dependências

- **Status:** Aceito
- **Data:** 2026-12-10

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-12 | O `@PublicEndpoint`, que marca as rotas públicas, também fica apenas no `Controller`, e um endpoint sem anotação passa a exigir só o login ([ADR-0013](0013-edge-authentication-and-authorization.md)). |

## Contexto

As ADRs anteriores definem as fronteiras **entre** serviços e aplicações ([ADR-0003](0003-domain-boundaries-and-auth-split.md), [ADR-0004](0004-schema-per-service.md), [ADR-0010](0010-frontend-architecture-and-design-system.md)), mas nenhuma define as camadas **dentro** de um microsserviço ou de uma aplicação web, nem a direção em que essas camadas podem depender umas das outras.

Sem essa regra, os serviços de domínio passaram a ter a camada de serviço dependendo dos DTOs HTTP da camada de API. Isso inverte a direção esperada e impede evoluir (e versionar) a regra de negócio separadamente da borda HTTP. No frontend, a mesma lacuna permitiu chamadas HTTP feitas direto a partir de componentes e DTOs de domínio definidos em vários lugares.

Esta decisão orienta todas as implementações daqui em diante. Ela foi tomada pelo desenho de longo prazo, e não pelo menor esforço de migração do código existente.

## Decisão

!!! info "Decisão"
    ### 1. Microsserviços Java: o serviço é dono do próprio contrato

    - Cada caso de uso do serviço declara um objeto de entrada `*Request`, e cada recurso tem um objeto de saída `*Response`. Ambos são `record` e podem conter DTOs aninhados.
    - O **controller é um adaptador**:
        - transforma endpoint, *path*, *query params*, *headers* (ou `RequestContext`) e *body* no `*Request`;
        - delega ao serviço do próprio recurso;
        - devolve o `*Response` como corpo HTTP.
    - O *body* desserializado nunca carrega campos que vêm do servidor (identificadores de *path*, `tenantId`, `userId`). Quando o `*Request` junta dados de várias origens, o *body* entra nele como DTO aninhado.
    - O `*Request` é obrigatório em criação, atualização, listagens com filtros e em toda operação que dependa do contexto do solicitante. Só leituras e exclusões por identificador sem dependência de contexto podem receber parâmetros explícitos.
    - O `*Response` é um por recurso, não por caso de uso. A conversão da entidade em `*Response` acontece dentro do serviço, na transação. O `*Response` de outro recurso só pode aparecer como DTO aninhado.
    - **DTOs usados por mais de um recurso:**
        - Com recurso dono (por exemplo, o `*Response` de um recurso aninhado no de outro): fica no `dto/` do recurso dono, e os demais o importam de lá. Aninhamento cruzado (A aninha B e B aninha A) é proibido.
        - Sem recurso dono (por exemplo, um endereço usado por dois recursos): sobe para o pacote `shared/` na raiz do serviço, apenas quando o segundo recurso precisar dele, nunca de forma antecipada.
        - Entre serviços, nenhum DTO de domínio é compartilhado: cada serviço é dono do próprio contrato. Apenas os envelopes da plataforma (`PageResponse`, `HealthResponse`, `ProblemDetail`) vêm do `minerva-service-starter`.

    ### 2. Microsserviços Java: pacotes por recurso (fatia vertical)

    ```text
    org.minervascholar.<service>   <Service>Application e <Service>Scopes (constantes de escopo)
    ├── <resource>/      <Resource>Controller, <Resource>Service, <Resource>Repository, <Resource>Entity
    │   └── dto/         *Request, *Response e DTOs aninhados do recurso
    ├── shared/          DTOs sem recurso dono, usados por dois ou mais recursos
    ├── exception/       exceções semânticas de domínio (estendem o DomainException do starter)
    ├── validation/      constraints customizadas
    ├── <external>/      saída HTTP para outro serviço ou IdP (client/ ou nome do sistema externo)
    ├── config/
    └── health/
    ```

    A direção de dependência vale pelo **papel** da classe:

    - `Controller` → `Service` → (`Repository`, `Entity`, saída HTTP).
    - `dto` depende apenas de `Entity` (conversões `from(entity)`), do `dto/` de outro recurso (aninhamento) e de `shared/`. `Entity` não depende de nenhum outro papel.
    - O `Controller` nunca acessa `Repository`, `Entity` ou saída HTTP. Nenhuma entidade JPA é exposta pela API.
    - `@Transactional` fica apenas no `Service`. `@RequireScope` e `@PublicEndpoint` ficam apenas no `Controller`. Um endpoint sem nenhum dos dois exige só o login.
    - Entre recursos do mesmo microsserviço, um `Service` pode **ler** o `Repository` de outro recurso (existência ou uso), mas **grava** apenas no próprio. Um `Service` não chama outro `Service`, salvo orquestração unidirecional e sem ciclos.
    - Recursos aninhados e de *self-service* ficam no pacote do recurso dono.
    - O `gateway-service`, que é um filtro de borda sem camadas de domínio, segue apenas a regra de pacotes transversais. O `auth-service`, que não persiste dados, agrupa por capacidade (por exemplo, `token/`, `user/`, `permission/`) com as mesmas regras de papel.

    ### 3. Frontend: grafo entre repositórios

    - `web-shell` e MFEs (`<modulo>-web`) dependem de `@minerva-scholar/ui` e `@minerva-scholar/web-contracts`. Essas duas bibliotecas não dependem de nenhum pacote `@minerva-scholar`.
    - Shell e MFEs se comunicam apenas por Native Federation (`./Routes` e `./Manifest`) e por tokens de DI de `web-contracts`, sem *import* direto em nenhum sentido. MFEs não importam outros MFEs e navegam entre si apenas por rota.
    - O `web-shell` não conhece DTOs de domínio, **exceto** os de recursos de *self-service* transversais, acessíveis a todo usuário autenticado (por exemplo, `GET /people/v1/people/me`). Esses recursos são consumidos por uma *feature* própria do shell. As demais telas de um domínio ficam no MFE do domínio.
    - Código compartilhado só é promovido para `web-contracts` (lógica pura, usada por dois ou mais apps e sem DTO de um único serviço) ou para `web-ui` (visual).

    ### 4. Frontend: fatia vertical por *feature*

    ```text
    src/app/
    ├── features/<feature>/
    │   ├── pages/        páginas: estado em Signals, orquestram services
    │   ├── components/   componentes: dados de domínio via input()/output()
    │   ├── services/     <Feature>ApiService: único ponto de HttpClient da feature
    │   └── models/       DTOs do domínio da feature
    ├── shared/           usado por duas ou mais features do mesmo app
    └── core/             transversal do app (bootstrap, providers, interceptors, utils)
    ```

    - `pages` → `services` → `HttpClient`. Componentes recebem dados de domínio por `input()` e emitem eventos por `output()`. Eles nunca usam `HttpClient` e nunca injetam `ApiService`.
    - Componentes complexos podem ter um serviço próprio de estado ou de controle interno (por exemplo, seleção, navegação entre etapas ou estado de edição). Esse serviço fica junto do componente, é provido em `providers` do próprio componente (com escopo e ciclo de vida do componente) e também não acessa `HttpClient` nem `ApiService`.
    - A mediação de paginação `0`/`1`-based e o *opt-out* do tratamento global RFC 9457 ficam no `ApiService`.
    - *Store* ou *facade* só quando o mesmo estado for compartilhado entre páginas.

    ### 5. Verificação automática

    As fronteiras desta ADR são verificadas automaticamente em cada repositório: por teste de arquitetura nos microsserviços Java e por lint de fronteiras de *imports* nas aplicações web. A ferramenta é definida em decisão própria.

## Visão das dependências

```mermaid
flowchart LR
    subgraph API["Microsserviço (por recurso)"]
        C["Controller"] --> S["Service"]
        S --> R["Repository"]
        S --> E["Entity"]
        S --> X["Saída HTTP"]
        C --> D["dto (Request/Response)"]
        S --> D
        D --> E
        R --> E
    end
    subgraph WEB["App web (por feature)"]
        P["pages"] --> AS["services (ApiService)"]
        P --> CO["components"]
        AS --> M["models"]
        P --> M
    end
```

## Consequências

- **Positivas:**
    - A direção de dependência fica correta e uniforme: a regra de negócio não conhece HTTP. O serviço pode ser reutilizado por outras portas (`/internal/`, eventos) e evoluído separadamente do controller.
    - Converter dentro da transação elimina o risco de `LazyInitializationException` com `open-in-view: false`.
    - Recursos e *features* ficam coesos e localizados, o que facilita a navegação, a remoção e a evolução de cada fatia.
    - Backend e frontend seguem a mesma lógica de fatia vertical.
- **Negativas:**
    - O `*Response` do serviço é também o contrato HTTP público: mudar a saída do serviço muda a API versionada.
    - Com pacotes por recurso, a direção de dependência deixa de aparecer na estrutura de pacotes e passa a depender da verificação automática.
    - Os repositórios existentes precisam ser migrados, um por vez, para não manter dois padrões convivendo.
