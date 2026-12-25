# ADR-0011: Hierarquia de Camadas e Direção de Dependências

- **Status:** Aceito
- **Data:** 2026-12-10

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-12 | O `@PublicEndpoint`, que marca as rotas públicas, também fica apenas no `Controller`, e um endpoint sem anotação passa a exigir só o login ([ADR-0013](0013-edge-authentication-and-authorization.md)). |

## Contexto

As ADRs anteriores definem as fronteiras **entre** serviços e aplicações ([ADR-0003](0003-domain-boundaries-and-auth-split.md), [ADR-0004](0004-schema-per-service.md), [ADR-0010](0010-frontend-architecture-and-design-system.md)), mas nenhuma define as camadas **dentro** de um microsserviço ou de uma aplicação web, nem a direção em que essas camadas podem depender umas das outras.

Sem essa regra, a camada de serviço pode depender dos DTOs HTTP da camada de API. Isso inverte a direção esperada e impede evoluir (e versionar) a regra de negócio separadamente da borda HTTP. No frontend, a mesma lacuna permite chamadas HTTP feitas direto a partir de componentes e DTOs de domínio definidos em vários lugares.

Esta decisão foi tomada pelo desenho de longo prazo, e não pelo menor esforço.

## Decisão

!!! info "Decisão"
    ### 1. Microsserviços: o serviço é dono do próprio contrato

    - A entrada e a saída de cada caso de uso são definidas pela camada de serviço, e não pela camada HTTP. O controller é só um adaptador entre as duas.
    - A conversão da entidade para a saída acontece dentro do serviço, na transação. Nenhuma entidade de persistência é exposta pela API.
    - Entre serviços, nenhum DTO de domínio é compartilhado. Só os envelopes da plataforma vêm do starter.

    ### 2. Microsserviços: pacotes por recurso (fatia vertical)

    - Cada recurso reúne as próprias camadas em um pacote. A direção de dependência vale pelo **papel** da classe, e não pelo pacote: `Controller` → `Service` → (`Repository`, `Entity`, saída HTTP).
    - Um serviço pode ler os dados de outro recurso do mesmo microsserviço, mas grava só nos próprios.
    - **Exceções:** o `gateway-service`, que é um filtro de borda sem camadas de domínio, e o `auth-service`, que não persiste dados e agrupa por capacidade, com as mesmas regras de papel.

    ### 3. Frontend: grafo entre repositórios

    - O `web-shell` e os MFEs dependem só das bibliotecas `web-ui` e `web-contracts`, que não dependem de nenhum outro pacote do projeto.
    - O shell e os MFEs não se importam em nenhum sentido, e os MFEs também não se importam entre si. Eles se comunicam por Native Federation, por rotas e pelos contratos de `web-contracts`.
    - O shell não conhece DTOs de domínio. **Exceção:** os recursos de *self-service*, acessíveis a todo usuário autenticado.

    ### 4. Frontend: fatia vertical por *feature*

    - Cada *feature* reúne as próprias páginas, componentes, serviços e modelos, com a direção `pages` → `services` → `HttpClient`.
    - Componentes recebem os dados prontos e nunca chamam a API.

    ### 5. Verificação automática

    As fronteiras são verificadas automaticamente em cada repositório: por teste de arquitetura nos microsserviços e por lint de fronteiras de *imports* nas aplicações web. A ferramenta é definida em decisão própria.

As regras de cada camada e a estrutura de pastas estão em [Engenharia Backend](../../engineering/backend.md#estrutura-de-pacotes) e [Engenharia Frontend](../../engineering/frontend.md#estrutura-por-feature).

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
