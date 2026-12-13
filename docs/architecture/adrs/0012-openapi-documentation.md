# ADR-0012: Documentação de API com OpenAPI

- **Status:** Aceito
- **Data:** 2026-12-11

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-12 | Os caminhos de documentação deixam de ser liberados por uma regra própria do `gateway`. O starter os publica como públicos na política de acesso do serviço, só com o profile `dev` ([ADR-0013](0013-edge-authentication-and-authorization.md)). |

## Contexto

Os endpoints dos serviços Java estão documentados apenas nas tabelas "Endpoints e escopos" do README de cada serviço. Não há especificação OpenAPI, e a [ADR-0005](0005-technology-stack.md) só registra que o `springdoc-openapi 3.x` é compatível com o Spring Boot 4, sem decidir pela adoção.

Configurar a documentação em cada serviço repetiria a mesma configuração e levaria os serviços a divergir. Além disso, o caminho padrão do springdoc, `/v3/api-docs`, usa o "v3" para a versão do formato OpenAPI e não para a versão da API. Sob o prefixo do serviço, ele seria lido como `/<service>/v<N>`, o prefixo versionado da API, que também é usado pelo roteamento do frontend.

A documentação ajuda o desenvolvimento, mas não deve ficar exposta em produção.

## Decisão

!!! info "Decisão"
    ### 1. springdoc-openapi no starter

    O `minerva-service-starter` traz o `springdoc-openapi` com auto-configuração. Todo serviço Java ganha a especificação OpenAPI e o Swagger UI com a mesma configuração, sem código próprio.

    ### 2. Caminhos sob `/<service>/docs`

    - **Especificação:** um grupo por versão da API, em `/<service>/docs/openapi/v<N>` (ex.: `/spaces/docs/openapi/v1`), com os caminhos `/<service>/v<N>/**`. As rotas `/internal/`, bloqueadas pelo `gateway`, ficam fora da especificação.
    - **Swagger UI:** em `/<service>/docs/swagger-ui`, com as versões da API em um seletor.
    - Nos caminhos dos serviços, o "v" significa sempre a versão da API do serviço.

    ### 3. Apenas em desenvolvimento, pelo profile `dev`

    - Sem o profile `dev` do Spring, o starter desliga a especificação e o Swagger UI, e os caminhos de documentação não existem.
    - Com o profile `dev`, o starter publica `GET /<service>/docs/**` como rota pública na política de acesso do serviço, e o `gateway` a encaminha sem JWT ([ADR-0013](0013-edge-authentication-and-authorization.md)). Sem o profile `dev`, os caminhos não existem nem entram na política.
    - O compose local ativa o profile `dev`. Em produção, nem o `gateway` nem os serviços expõem a documentação.

    ### 4. Autenticação e escopos a partir do código

    - A especificação declara o esquema de autenticação Bearer (JWT). As chamadas feitas pelo Swagger UI passam pelo `gateway` e exigem o token, informado em "Authorize".
    - O starter lê o `@RequireScope` de cada endpoint e publica os escopos exigidos na descrição da operação e na extensão `x-required-scopes`, sem anotação manual.

    ### 5. READMEs

    As tabelas "Endpoints e escopos" continuam no README de cada serviço, com o link para o Swagger UI em desenvolvimento. Elas mantêm a visão dos endpoints e escopos no GitHub, onde o Swagger UI não está acessível.

## Consequências

- **Positivas:**
    - Todos os serviços têm um contrato navegável, gerado a partir do código e com os escopos exigidos por endpoint.
    - A configuração fica em um único lugar e muda para todos os serviços com uma nova versão do starter.
    - A especificação por versão da API pode servir, no futuro, de base para os contratos consumidos pelos frontends.
- **Negativas:**
    - O jar dos serviços inclui o `springdoc-openapi` e os recursos do Swagger UI também em produção, onde ficam desligados.
    - O profile `dev` passa a existir como conceito de ambiente e precisa estar ativo no compose local.
    - As tabelas dos READMEs duplicam parte da especificação e precisam ser mantidas em dia na revisão de código.
