# ADR-0009: Modelo de Multi-tenancy, Identidade e RBAC

- **Status:** Aceito
- **Data:** 2026-11-29

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-12 | Os perfis passam a ser *Realm Roles* compostas com o prefixo `profile:`, usadas pelos serviços só para personalizar a informação. O `gateway` envia os perfis em `X-User-Profiles`, no lugar de `X-User-Scope`, e a verificação de permissões passa para a [ADR-0013](0013-edge-authentication-and-authorization.md). O JWKS passa para a rota interna `/auth/v1/internal/jwks.json`, acessível só na rede interna. |
| 2026-12-03 | Registrado que na V1 o schema de domínio `pessoas` (`people-service`) inicia sem coluna `tenant_id`, mantendo a infraestrutura de multi-tenancy (`tenant_id` no Keycloak e header `X-Tenant-Id` no gateway/starter) pronta para ativação nas fases seguintes. |

## Contexto

O Minerva-Scholar precisa suportar múltiplas instituições de ensino isoladas, separar claramente a experiência e as contas de alunos e funcionários (permitindo acúmulo de funções dentro de cada mundo) e aplicar controle de acesso granular sem inflar o tamanho do JWT trafegado entre cliente e `gateway`.

## Decisão

!!! info "Decisão"
    ### 1. Multi-tenancy em Realm Único (Keycloak Organizations)

    - O Keycloak opera com **um único Realm** para a plataforma, modelando instituições de ensino como **Keycloak Organizations** (`tenant_id`).
    - O isolamento de dados entre instituições nas consultas e escritas é responsabilidade de cada microsserviço usando o `X-Tenant-Id` propagado pelo `gateway`.

    ### 2. Dois Mundos de Conta (`STUDENT` e `STAFF`)

    - Existem dois mundos distintos de conta no mesmo Realm, diferenciados pelo atributo/claim `account_type`: **`STUDENT`** (alunos) e **`STAFF`** (funcionários).
    - Uma mesma pessoa que atue nos dois mundos possui contas separadas em cada mundo.
    - Dentro de cada mundo, a conta acumula múltiplas funções (ex.: funcionário + docente em `STAFF`; graduação + pós-graduação em `STUDENT`) por meio de vários **perfis** (seção 3).

    ### 3. Autorização híbrida (RBAC granular e regras no domínio)

    - **Permissões:** são granulares e definidas por serviço.
    - **Perfis:** agrupam as permissões. Um perfil novo é criado sem alterar o código dos serviços.
    - **Perfis não autorizam:** o serviço os usa só para personalizar a informação de acordo com a regra de negócio, nunca para liberar o acesso a um endpoint.
    - **Contexto e propriedade:** regras que dependem da relação do usuário com o recurso são validadas dentro de cada microsserviço.

    ### 4. Token leve e permissões resolvidas no `gateway`

    - O token entregue ao cliente carrega só a identidade mínima, para que o cabeçalho não cresça com a quantidade de permissões.
    - O `gateway` consulta no `auth-service` as permissões e os perfis do usuário, com um cache curto em memória, que pode passar para um cache compartilhado quando houver demanda. Ele envia ao serviço a identidade e os perfis, e nunca as permissões. A verificação das permissões é definida na [ADR-0013](0013-edge-authentication-and-authorization.md).
    - As chaves que validam o token são expostas pelo `auth-service`, para que nenhum outro serviço dependa do provedor de identidade.

Como esses conceitos são modelados na ferramenta adotada está na [ADR-0015](0015-identity-provider.md).

O fluxo e os cabeçalhos estão em [Autenticação e Autorização](../auth-flow.md), e as regras das contas, em Auth.

## Consequências

- **Positivas:** JWT externo sempre compacto, isolamento real do Keycloak atrás do `auth-service`, evolução de perfis sem deploy de serviços, suporte nativo a múltiplas instituições em um único Realm e separação limpa entre contas de alunos e funcionários.
- **Negativas:** exige cache eficiente no `gateway` para resolução de permissões, endpoint interno de permissões no `auth-service`, disciplina de filtro por `tenant_id` nos serviços de domínio e inclusão dos headers `X-Tenant-Id` e `X-Account-Type` no `minerva-service-starter`.
