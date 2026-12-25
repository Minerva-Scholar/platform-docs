# ADR-0012: Documentação de API com OpenAPI

- **Status:** Aceito
- **Data:** 2026-12-11

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-12 | Os caminhos de documentação deixam de ser liberados por uma regra própria do `gateway`. O starter os publica como públicos na política de acesso do serviço, só com o profile `dev` ([ADR-0013](0013-edge-authentication-and-authorization.md)). |

## Contexto

Só com as tabelas "Endpoints e escopos" do README de cada serviço, mantidas à mão, não há uma especificação OpenAPI. A [ADR-0005](0005-technology-stack.md) só registra que o `springdoc-openapi 3.x` é compatível com o Spring Boot 4, sem decidir pela adoção.

Configurar a documentação em cada serviço repetiria a mesma configuração e levaria os serviços a divergir. Além disso, o caminho padrão do springdoc, `/v3/api-docs`, usa o "v3" para a versão do formato OpenAPI e não para a versão da API. Sob o prefixo do serviço, ele seria lido como `/<service>/v<N>`, o prefixo versionado da API, que também é usado pelo roteamento do frontend.

A documentação ajuda o desenvolvimento, mas não deve ficar exposta em produção.

## Decisão

!!! info "Decisão"
    - **`springdoc-openapi` no starter:** todo serviço Java ganha a especificação OpenAPI e o Swagger UI com a mesma configuração, sem código próprio.
    - **Caminhos próprios, sob `/<service>/docs`:** o caminho padrão do springdoc foi descartado. Nos caminhos dos serviços, o "v" significa sempre a versão da API do serviço.
    - **Só em desenvolvimento, pelo profile `dev`:** sem o profile, a documentação não é servida, e ninguém precisa se lembrar de desligá-la em produção.
    - **Acesso e escopos lidos do código:** os escopos exigidos aparecem na especificação sem anotação manual, para que ela não fique diferente do que o `gateway` aplica.
    - **As tabelas de endpoints dos READMEs continuam:** elas mantêm a visão dos endpoints e escopos no GitHub, onde o Swagger UI não está acessível.

Os caminhos e o uso estão em [Engenharia Backend](../../engineering/backend.md#contratos-http).

## Consequências

- **Positivas:**
    - Todos os serviços têm um contrato navegável, gerado a partir do código e com os escopos exigidos por endpoint.
    - A configuração fica em um único lugar e muda para todos os serviços com uma nova versão do starter.
    - A especificação por versão da API pode servir de base para os contratos consumidos pelos frontends.
- **Negativas:**
    - O jar dos serviços inclui o `springdoc-openapi` e os recursos do Swagger UI também em produção, onde ficam desligados.
    - O profile `dev` passa a existir como conceito de ambiente e precisa estar ativo no compose local.
    - As tabelas dos READMEs duplicam parte da especificação e precisam ser mantidas em dia na revisão de código.
