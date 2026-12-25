# ADR-0009: Modelo de Identidade e RBAC

- **Status:** Aceito
- **Data:** 2026-11-29

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-24 | O login pode ser delegado ao sistema da instituição, que passa a guardar a senha das contas dela. Um adaptador da instituição mantém essas contas. |
| 2026-12-23 | O multi-tenant deixa de fazer parte do modelo, e o `tenant_id` deixa de existir: cada instituição tem a própria instalação ([ADR-0016](0016-installation-and-customization.md)). |
| 2026-12-23 | A conta passa a nascer do vínculo e a ser bloqueada só pela falta de vínculo ativo. Cada conta tem o próprio e-mail, separado do e-mail pessoal. |
| 2026-12-12 | Os perfis passam a ser *Realm Roles* compostas com o prefixo `profile:`, usadas pelos serviços só para personalizar a informação. O `gateway` envia os perfis em `X-User-Profiles`, no lugar de `X-User-Scope`, e a verificação de permissões passa para a [ADR-0013](0013-edge-authentication-and-authorization.md). O JWKS passa para a rota interna `/auth/v1/internal/jwks.json`, acessível só na rede interna. |
| 2026-12-03 | Registrado que na V1 o schema de domínio `pessoas` (`people-service`) inicia sem coluna `tenant_id`, mantendo a infraestrutura de multi-tenancy (`tenant_id` no Keycloak e header `X-Tenant-Id` no gateway/starter) pronta para ativação nas fases seguintes. |

## Contexto

O Minerva-Scholar precisa separar claramente a experiência e as contas de alunos e funcionários (permitindo acúmulo de funções dentro de cada mundo) e aplicar controle de acesso granular sem inflar o tamanho do JWT trafegado entre cliente e `gateway`.

## Decisão

!!! info "Decisão"
    ### 1. Dois mundos de conta (`STUDENT` e `STAFF`)

    - Alunos e funcionários têm contas de tipos distintos na mesma base. Uma pessoa que atue nos dois mundos tem uma conta em cada um, e dentro de cada conta acumula funções por meio de perfis.
    - O padrão do Minerva é no máximo uma conta de cada tipo por pessoa. Uma instituição que precise de outra quantidade altera essa regra em um fork ([ADR-0016](0016-installation-and-customization.md)).
    - **A conta nasce do vínculo:** é o vínculo da pessoa com a instituição que dá direito ao acesso, e a conta e os perfis o acompanham. Sem nenhum vínculo ativo do tipo, a conta é bloqueada. Nas contas da instituição, o `auth-service` aplica isso com os vínculos que o adaptador dela envia (seção 2).
    - **Sem bloqueio manual:** um bloqueio à parte faria a conta contradizer o vínculo, e o próximo evento o desfaria.
    - **E-mail da conta separado do e-mail pessoal:** o da conta é único e a identifica, então só quem administra as contas pode alterá-lo. O pessoal recebe a senha temporária e o link de recuperação, porque o da conta costuma ter a mesma senha dela e não está acessível a quem a esqueceu.
    - **E-mail pessoal corrigido pela equipe de cadastro:** quem perdeu o acesso a ele, ou o teve digitado errado, não consegue entrar para corrigi-lo sozinho.
    - **Troca do e-mail pessoal pela própria pessoa, com confirmação de senha:** sem ela, quem usasse uma sessão aberta poderia trocar o e-mail e receber o link de recuperação. As demais escritas confiam na sessão: exigir a senha em todas a tornaria inútil.

    ### 2. Login com as contas da instituição

    - **Delegado, e não substituído:** o provedor de identidade do Minerva delega o login ao sistema da instituição, que confere a senha. As contas, as permissões e os perfis continuam no Minerva.
    - **Alternativas descartadas:** usar o provedor da instituição no lugar do nosso, porque ele teria de guardar as permissões e os perfis do Minerva, e cada um exigiria uma adaptação do `auth-service`. Ter só contas com senha no Minerva, porque a pessoa teria mais uma senha.
    - **Senha no Minerva ou SSO:** não há terceira opção. Um diretório interno, como o LDAP, não é consultado direto: a instituição que só tem um precisa de uma página de login na frente dele.
    - **Por tipo de conta:** uma instituição pode ter login próprio só para os funcionários, por exemplo.
    - **O adaptador conduz, e o `auth-service` executa:** a instituição já decide quando uma conta existe. Se o `auth-service` também reagisse aos eventos de vínculo, haveria duas fontes para a mesma decisão, que poderiam divergir.
    - **A conta chega separada do vínculo:** o e-mail é um dado da conta. Enviá-lo no vínculo foi descartado, porque dois vínculos da mesma conta poderiam trazer e-mails diferentes.
    - **Registro da conta pelo `auth-service`:** ele continua sendo o único que altera contas. Deixar isso com o adaptador foi descartado, porque uma falha no meio deixaria um usuário sem conta registrada.
    - **E-mail informado, e não gerado:** gerar o e-mail pela mesma regra da instituição poderia ligar a conta à pessoa errada, se as regras divergissem.
    - **Sem encerrar sessões:** um bloqueio feito só no sistema de login da instituição não é acompanhado. O acesso muda quando o adaptador informa a mudança.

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

O fluxo e os cabeçalhos estão em [Autenticação e Autorização](../auth-flow.md), e as regras das contas, em [Auth](../../engineering/services/auth.md#contas).

## Consequências

- **Positivas:** JWT externo sempre compacto, isolamento real do provedor de identidade atrás do `auth-service`, evolução de perfis sem deploy de serviços, separação limpa entre contas de alunos e funcionários e acesso que acompanha os vínculos.
- **Negativas:** exige cache eficiente no `gateway` para a resolução de permissões. A conta só fica disponível algum tempo depois do vínculo. Com o login da instituição, uma queda do sistema dela impede novos logins, um bloqueio feito só nele não encerra a sessão aberta, e o acesso continua se o adaptador não informar que o vínculo acabou.
