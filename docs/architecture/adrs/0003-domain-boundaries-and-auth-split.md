# ADR-0003: Separação de `auth`/`pessoas` e 7 Domínios de Negócio

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-24 | Quando a instituição mantém as próprias contas, é ela quem decide quando uma conta existe. |
| 2026-12-23 | O `id_usuario` sai do vínculo institucional e vai para a tabela de contas, que é do `auth-service` e fica no schema do `people-service`. As regras de usuário ficam no `auth-service`, e o provedor de identidade passa a ter responsabilidade mínima, para poder ser trocado. |
| 2026-11-28 | Adotado Keycloak como IdP já na V1: `auth-service` atua como camada anticorrupção stateless (sem schema próprio) e `id_usuario` referencia o UUID (`sub`) do usuário no Keycloak. |
| 2026-11-28 | Definida a direção do vínculo lógico entre `auth-service` e `people-service`: `people-service` guarda `id_usuario` (`user_id`, sem FK), mantendo `auth-service` agnóstico a dados de negócio. |

## Contexto

A modelagem inicial agrupa `tb_usuario` junto às entidades cadastrais em `pessoas` e divide o ERP acadêmico em 7 domínios coesos (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`). Autenticação e identidade de acesso são uma preocupação diferente do cadastro das pessoas.

## Decisão

!!! info "Decisão"
    A arquitetura separa explicitamente:

    - **Camada de borda e plataforma:** `edge`, `gateway`, provedor de identidade ([ADR-0015](0015-identity-provider.md)) e `auth-service` (camada anticorrupção stateless sobre ele, sem banco próprio).
    - **Domínios de negócio:** mantêm-se os **7 domínios** como serviços independentes (`pessoas`, `docencia`, `academico`, `matriculas`, `agenda_academica`, `espacos`, `reservas`), construídos gradualmente.
    - **Regras de usuário no `auth-service`:** ele decide quando uma conta é criada, quantas uma pessoa pode ter e como ela é identificada. A exceção são as contas mantidas pela instituição, em que é ela quem decide quando a conta existe ([ADR-0009](0009-identity-and-rbac.md)). O `people-service` cuida só do cadastro e dos vínculos.
    - **As tabelas de pessoas e de contas não se referenciam:** quem liga as duas é o vínculo institucional, que pode não ter conta. Assim é possível cadastrar a pessoa e o vínculo sem criar um usuário, e a quantidade de contas por pessoa não fica presa ao modelo de dados.
    - **A tabela de contas é do `auth-service`, no schema do `people-service`:** ela fica ali porque a conta se liga à pessoa pelo vínculo, porque o `auth-service` não tem banco e para que os outros serviços consultem os dados da conta sem depender dele. Só o `auth-service` cria e altera contas.
    - **Responsabilidade mínima do provedor de identidade:** ele é a ferramenta de gestão de identidade, e não a fonte dos dados das pessoas, que são do Minerva. Só o `auth-service` conhece a API dele, para que possa ser trocado com facilidade.

O fluxo das contas está em [Autenticação e Autorização](../auth-flow.md), e as regras, em [Auth](../../engineering/services/auth.md#contas).

## Consequências

- **Positivas:** isola completamente preocupações de segurança/credenciais do domínio de pessoas, permite trocar o provedor de identidade e preserva fronteiras claras desde o início.
- **Negativas:** maior quantidade total de serviços quando o sistema estiver completo (mitigada pela construção incremental, [ADR-0007](0007-incremental-evolution.md)), e serviços que precisarem resolver `person_id` a partir de `X-User-Id` consultarão o `people-service`. A criação de contas e a recuperação de senha dependem do `people-service` no ar.
