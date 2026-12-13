# ADR-0013: Autenticação e Autorização na Borda

- **Status:** Aceito
- **Data:** 2026-12-12

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-13 | Registrada a exceção do compose local, em que o PostgreSQL publica a própria porta para acesso direto ao banco durante o desenvolvimento. |

## Contexto

A [ADR-0009](0009-multitenancy-identity-and-rbac.md) define a hierarquia de identidade e permissões. Esta ADR define a relação de autenticação e autorização entre o `gateway` e os serviços.

No desenho anterior, o `gateway` conhecia cada serviço por nome: tinha uma rota escrita para cada um e uma lista fixa de rotas públicas. Adicionar um serviço exigia mudar o `gateway`.

A autorização também ficava dividida:
- o `gateway` buscava as permissões do usuário e as repassava no cabeçalho `X-User-Scope`;
- cada serviço verificava essas permissões com o `@RequireScope`.

Verificar permissão é responsabilidade da borda. O serviço deve aplicar só a regra de negócio.

## Decisão

!!! info "Decisão"
    ### 1. Roteamento pela lista de serviços em variáveis de ambiente

    - O `gateway` recebe a lista de serviços por variáveis de ambiente e monta as rotas a partir dela, sem nenhum serviço escrito no código. O caminho `/<service>/**` vai para o serviço de mesmo nome, sem *path rewrite*.
    - Só os serviços da lista são alcançáveis pelo `gateway`.
    - Adicionar um serviço não muda o código do `gateway`, só a lista.
    - O `gateway` lê a lista pela interface de descoberta do Spring Cloud (`DiscoveryClient`). A forma de fornecer a lista em produção será decidida quando a implantação for preparada.

    ### 2. Autorização no `gateway`, a partir da política publicada pelo serviço

    - O serviço continua declarando o acesso no código, junto de cada endpoint:
        - **Rota protegida:** `@RequireScope` com os escopos exigidos.
        - **Rota pública:** `@PublicEndpoint`, sem autenticação.
        - **Rota sem anotação:** exige só o login (JWT válido), sem escopo.
    - O `minerva-service-starter` gera em cada serviço a rota `GET /<service>/internal/access-policy`. Ela lista todos os endpoints do serviço, cada um com o método, o caminho e a regra: os escopos exigidos, pública ou somente login. O caminho é completo, com a versão da API (ex.: `/people/v1/...`), então cada versão da API tem as próprias regras. Por isso a rota da política não tem versão.
    - O starter marca como públicas, sem anotação no serviço:
        - a rota `GET /<service>/health`;
        - os caminhos de documentação da [ADR-0012](0012-openapi-documentation.md), só com o profile `dev`.
    - O `gateway` carrega a política de cada serviço da lista, guarda em cache e aplica a regra antes de encaminhar:
        - **rota pública:** encaminha sem exigir o JWT;
        - **rota protegida:** exige o JWT válido e todos os escopos declarados, consultados no `auth-service` com cache;
        - **rota somente login:** exige só o JWT válido;
        - **rota fora da política:** responde `404`, sem chegar ao serviço.
    - Um serviço sem política, como um que não use o starter, fica sempre com a regra de somente login em todas as rotas.
    - As rotas `/internal/` continuam bloqueadas no `gateway` para quem está fora da rede interna.
    - O serviço não verifica permissão.

    ### 3. Renovação da política

    - O `gateway` busca de novo a política de cada serviço em três momentos:
        - quando o serviço entra na lista;
        - periodicamente;
        - sob demanda, pela rota `POST /gateway/v1/access-policies/refresh`, que renova as políticas de todos os serviços. Ela existe para que uma pessoa contorne a espera pela renovação periódica depois de um deploy. É acessível pelo `edge` e exige o escopo `gateway:access-policies:refresh`, uma permissão do client `gateway` no Keycloak.
    - O `gateway` não conhece as instâncias dos serviços. Entre um deploy e a renovação seguinte:
        - um endpoint novo responde `404`, porque ainda não está na política;
        - um endpoint removido segue com a regra antiga, e o próprio serviço responde `404` quando a requisição chega a uma instância da versão nova;
        - um endpoint que mudou de regra segue com a regra antiga.
    - Se a busca da política falhar, o `gateway` mantém a última política que obteve. Só um serviço do qual ele nunca obteve a política fica com a regra de somente login.

    ### 4. Confiança garantida pela rede

    - O serviço confia nos cabeçalhos de identidade ([ADR-0009](0009-multitenancy-identity-and-rbac.md), seção 4) informados pelo `gateway`, sem verificá-los de novo.
    - O `gateway` é o único caminho de entrada para os serviços. Ele sempre remove os cabeçalhos de identidade enviados pelo cliente antes de preenchê-los.
    - Só o `edge` publica porta para os serviços. Nenhum serviço publica porta. A única exceção é o compose local, em que o PostgreSQL publica a própria porta para acesso direto ao banco durante o desenvolvimento.

    ### 5. Migração em uma única entrega

    Como nada está em produção, o starter, o `gateway`, o `auth-service`, os serviços de domínio e o compose mudam em uma única entrega coordenada, sem período de convivência entre os dois modelos.

## Consequências

- **Positivas:**
    - Adicionar um serviço não exige mudança no código do `gateway`, só na lista de serviços.
    - A autorização fica em um único lugar, e o serviço trata só da regra de negócio.
    - As regras de acesso continuam declaradas no código do serviço, junto de cada endpoint.
- **Negativas:**
    - Uma rota sem `@RequireScope` fica acessível a qualquer usuário logado. Esquecer a anotação abre o endpoint para todos os usuários autenticados.
    - Depois de um deploy, um endpoint novo fica indisponível e um endpoint que mudou de regra segue com a regra antiga até a renovação da política. Quando a regra fica mais rígida, a regra antiga, mais permissiva, vale nesse intervalo.
    - A segurança dos serviços depende de nenhum deles publicar porta. Essa regra precisa ser verificada em toda mudança de infraestrutura.