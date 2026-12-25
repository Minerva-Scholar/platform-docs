# ADR-0015: Provedor de Identidade

- **Status:** Aceito
- **Data:** 2026-12-23

## Contexto

O Minerva-Scholar precisa de uma ferramenta que guarde os usuários e as senhas e emita os tokens. O Keycloak foi adotado em 2026-11-28, junto da [ADR-0003](0003-domain-boundaries-and-auth-split.md), e esta ADR reúne o que é próprio dele. A ferramenta pode ser trocada, e a troca não deve alcançar os outros serviços nem o restante da documentação.

## Decisão

!!! info "Decisão"
    ### 1. Keycloak como provedor de identidade

    - O Keycloak é a ferramenta recomendada, e a que o `auth-service` implementa.
    - **Um realm por instalação:** cada realm tem os próprios usuários, emissor e chaves, como exige a [ADR-0016](0016-installation-and-customization.md), mesmo quando várias instalações dividem o servidor.
    - **Alternativa descartada:** um único realm com uma *Organization* por instituição. Os usuários, o emissor e as chaves seriam os mesmos, e o token de uma instituição valeria em outra.

    ### 2. Responsabilidade mínima

    - O Keycloak é só a ferramenta de gestão de identidade. Os dados das pessoas e as regras de usuário são do Minerva ([ADR-0003](0003-domain-boundaries-and-auth-split.md)).
    - Só o `auth-service` conhece a API e os conceitos dele. Os outros serviços e o restante da documentação falam em provedor de identidade.
    - Os recursos nativos que acoplariam o Minerva a ele, como as telas de troca de senha e as telas e os e-mails de recuperação, não são usados.

    ### 3. Como os conceitos do Minerva são modelados

    | Conceito do Minerva | No Keycloak |
    | --- | --- |
    | Base de usuários de uma instalação | Um realm |
    | Tipo de conta (`account_type`) | Atributo validado pelo *User Profile* |
    | Identificador do usuário (`sub`) | UUID gerado pelo Keycloak |
    | Id da pessoa no usuário | Atributo do usuário |
    | Login delegado ao sistema da instituição | *Identity Provider* do realm |
    | Data da senha, que garante o uso único do link de recuperação | Data de criação da credencial de senha |
    | Serviço | Client `bearerOnly: true`, com o nome técnico do serviço como `clientId` |
    | Permissão | *Client Role* do serviço |
    | Perfil | *Realm Role* composta, com o prefixo `profile:`, que a separa das *Realm Roles* padrão |

    ### 4. Configuração versionada

    - A estrutura do realm (clients, permissões e perfis) é versionada junto da infraestrutura, sem usuários de pessoas. A conta de serviço que o `auth-service` usa faz parte dela.
    - Ao iniciar, o Keycloak só importa um realm que ainda não existe. Por isso, as mudanças de uma versão nova são aplicadas por uma etapa da implantação, que acrescenta o que falta e não altera nem apaga o que a instituição criou.
    - Cada mudança é um script numerado, aplicado uma única vez e registrado no próprio realm, como as migrações do banco de dados. Assim, a etapa alcança também os clients e perfis que já existem e não devolve o que a instituição removeu.
    - **Alternativas descartadas:** o `auth-service` aplicar as mudanças ao iniciar, porque ele precisaria de poder permanente para alterar permissões e perfis; um passo manual descrito em cada versão, que é fácil de esquecer; a importação parcial do Keycloak em toda implantação, que ignora os clients e perfis que já existem e devolveria o que a instituição removeu; e o `keycloak-config-cli`, que pode sobrescrever os ajustes da instituição e seria mais uma ferramenta a manter compatível com o Keycloak.

## Consequências

- **Positivas:** trocar a ferramenta exige rever esta ADR, adaptar o `auth-service` e refazer a configuração da infraestrutura, sem mudar os outros serviços.
- **Negativas:** o `auth-service` precisa traduzir os conceitos do Keycloak para os do Minerva, e uma ferramenta nova precisa atender a todos os itens da tabela acima. A implantação ganha uma etapa para construir e manter.
