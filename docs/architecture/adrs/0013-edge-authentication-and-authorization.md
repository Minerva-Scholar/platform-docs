# ADR-0013: Autenticação e Autorização na Borda

- **Status:** Aceito
- **Data:** 2026-12-12

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-26 | Os serviços também recebem os cabeçalhos de identidade de outros serviços do Minerva ([ADR-0006](0006-hybrid-communication.md)). |
| 2026-12-13 | Registrada a exceção do compose local, em que o PostgreSQL publica a própria porta para acesso direto ao banco durante o desenvolvimento. |

## Contexto

A [ADR-0009](0009-identity-and-rbac.md) define a hierarquia de identidade e permissões. Esta ADR define a relação de autenticação e autorização entre o `gateway` e os serviços.

No desenho anterior, o `gateway` conhecia cada serviço por nome: tinha uma rota escrita para cada um e uma lista fixa de rotas públicas. Adicionar um serviço exigia mudar o `gateway`.

A autorização também ficava dividida:

- o `gateway` buscava as permissões do usuário e as repassava no cabeçalho `X-User-Scope`;
- cada serviço verificava essas permissões com o `@RequireScope`.

Verificar permissão é responsabilidade da borda. O serviço deve aplicar só a regra de negócio.

## Decisão

!!! info "Decisão"
    ### 1. O `gateway` não conhece os serviços no código

    - Ele recebe a lista de serviços por variáveis de ambiente e monta as rotas a partir dela. Só os serviços da lista são alcançáveis.

    ### 2. O serviço declara o acesso, e o `gateway` o aplica

    - O acesso continua declarado no código, junto de cada endpoint, e o starter o publica como a política de acesso do serviço. O `gateway` aplica essa política antes de encaminhar, e o serviço não verifica permissão.
    - Um endpoint sem declaração exige só o login. Um que não está na política não é alcançável.
    - Um serviço sem política, como um que não use o starter, exige o login em todas as rotas.

    ### 3. Política em cache, renovada sem conhecer as instâncias

    - O `gateway` guarda a política de cada serviço e a renova periodicamente ou a pedido de uma pessoa. Se a renovação falhar, vale a última obtida.
    - Entre um deploy e a renovação seguinte, valem as regras antigas. Esse intervalo foi aceito, para que o `gateway` não precise conhecer as instâncias dos serviços.

    ### 4. Confiança garantida pela rede

    - O serviço confia nos cabeçalhos de identidade que recebe do `gateway` ou de outro serviço do Minerva, sem verificá-los de novo. O `gateway` sempre remove os que vêm do cliente.
    - O `gateway` é o único caminho de entrada, e nenhum serviço publica porta. **Exceção:** no compose local, o banco de dados publica a própria porta, para acesso direto durante o desenvolvimento.

O fluxo, a classificação das rotas e a renovação da política estão em [Autenticação e Autorização](../auth-flow.md). Como declarar o acesso está em [Engenharia Backend](../../engineering/backend.md#declarar-o-acesso).

## Consequências

- **Positivas:**
    - Adicionar um serviço não exige mudança no código do `gateway`, só na lista de serviços.
    - A autorização fica em um único lugar, e o serviço trata só da regra de negócio.
    - As regras de acesso continuam declaradas no código do serviço, junto de cada endpoint.
- **Negativas:**
    - Uma rota sem `@RequireScope` fica acessível a qualquer usuário logado. Esquecer a anotação abre o endpoint para todos os usuários autenticados.
    - Depois de um deploy, um endpoint novo fica indisponível e um endpoint que mudou de regra segue com a regra antiga até a renovação da política. Quando a regra fica mais rígida, a regra antiga, mais permissiva, vale nesse intervalo.
    - A segurança dos serviços depende de nenhum deles publicar porta. Essa regra precisa ser verificada em toda mudança de infraestrutura.