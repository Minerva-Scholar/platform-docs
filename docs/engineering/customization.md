# Customização

Este guia explica como uma instituição adapta o **Minerva-Scholar** às próprias necessidades sem deixar de receber as atualizações. O porquê dessas regras está na [ADR-0016](../architecture/adrs/0016-installation-and-customization.md).

---

## 1. Formas de Customizar { #formas }

!!! info "Decisão"
    Use a primeira forma da tabela que resolver a necessidade. Quanto mais abaixo, maior o trabalho para manter:

    | Forma | Exemplo | Ao atualizar o Minerva |
    | --- | --- | --- |
    | **Configurar** | O domínio do e-mail das contas | Nada a fazer |
    | **Acrescentar** | Um serviço ou um módulo web da instituição, que usa as APIs e as mensagens do Minerva | Funciona enquanto os contratos forem mantidos |
    | **Substituir** | Outro consumidor no lugar do `notification` | Funciona enquanto os contratos forem mantidos |
    | **Fazer um fork** | Mudar uma regra dentro do `auth` | A instituição traz cada versão nova para o fork |

Um fork é uma cópia do repositório personalizada para a instituição.

O que pode ser substituído está em [Instalação e Hospedagem](../architecture/installation.md#composicao).

### Contratos { #contratos }

!!! info "Decisão"
    As APIs e as mensagens são o que as customizações usam, então são um compromisso com quem as fez. Uma mudança incompatível cria uma versão nova, que convive com a anterior durante um prazo de adaptação.

### Um dado a mais { #um-dado-a-mais }

O schema do Minerva atende às funções do Minerva. Um dado novo quase sempre vem com uma regra, uma tela ou um relatório que o usa, então em geral é tratado como qualquer customização: um serviço da instituição guarda o dado, ou o serviço original ganha um fork. Não há um recurso de campos extras, que pode ser avaliado se surgir uma necessidade real.

---

## 2. O que é Configurável { #o-que-e-configuravel }

!!! info "Decisão"
    Uma regra é configurável quando a mudança cabe em um valor, em uma escolha entre formas prontas ou em uma lista. Quando muda o fluxo ou a estrutura dos dados, ela é fixa e documentada.

    | Regra | O que muda | Tratamento |
    | --- | --- | --- |
    | Domínio do e-mail da conta | Um valor por tipo de conta | Configurável |
    | Logo e cores | Um valor | Configurável |
    | [Onde fica a senha](services/auth.md#origem-do-login) de cada tipo de conta | Uma escolha entre formas prontas | Configurável |
    | Tipos de vínculo | Uma lista | Configurável, pela [equipe técnica](services/auth.md#tipo-de-vinculo-novo) |
    | No máximo uma conta de cada tipo por pessoa | O fluxo de criação de contas | Fixa |
    | CPF obrigatório e único | A estrutura dos dados | Fixa |

    **Onde se configura:**

    - **Variável de ambiente:** o que se define uma vez, na instalação. O valor padrão já funciona.
    - **Tela:** o que a instituição mantém no dia a dia.
    - **Equipe técnica:** uma configuração complexa e delicada em que uma alteração novo exige também ajustar outros parâmetros com impacto negativo no sistema caso feito errado.

As regras de cada serviço, configuráveis ou fixas, estão no `docs/business-rules.md` do repositório dele. O que essa página contém e como o código isola cada regra está em [Engenharia Backend](backend.md#regras-de-negocio).

---

## 3. Fazer um Fork { #fork }

!!! info "Decisão"
    - **Quando:** só depois de descartar as outras formas e de ler, na página de regras do serviço, por que a regra existe e o que ela afeta.
    - **O que:** só o repositório alterado, a partir de uma versão lançada. Os outros continuam nas versões do Minerva.
    - **Impacto:** Um fork desatualizado deixa de receber as correções de segurança e melhorias.

    **Como alterar:**

    - **Regra:** crie outra implementação da interface dela, em um arquivo novo, em vez de mudar a existente.
    - **API e mensagens:** o fork pode acrescentar, mas não remover nem mudar o que já existe.
    - **Banco:** crie tabelas novas, em vez de colunas nas tabelas do Minerva, e mantenha as migrations do fork separadas das originais, para que a ordem de umas não interfira na das outras.
    - **Registro:** anote o que mudou, por quê e de qual versão o fork partiu.

    **Como atualizar:** traga cada versão nova do Minerva e rode os testes. Os que verificam a regra alterada são trocados pelos do fork, e todos os outros precisam continuar passando.

    **Quando deixar de ter um fork:** se a mudança servir a outras instituições, proponha que ela vire configuração no Minerva.

### Exemplo: uma conta por vínculo { #exemplo-de-fork }

No Minerva, quem é secretário e professor tem uma só conta de colaborador, com os dois perfis. Uma instituição quer que essa pessoa tenha duas contas, uma para cada vínculo.

1. **Descartar as outras formas.** Não há configuração para isso. Um serviço à parte não muda como o `auth` cria as contas, e o `auth` não pode ser substituído.
2. **Ler a página de regras do `auth`.** A regra afeta como a conta é encontrada, quando é bloqueada e quais perfis tem.
3. **Fazer o fork do `auth-service`** a partir da última versão lançada.
4. **Criar a nova regra.** No código do `auth`, a regra fica atrás de uma interface, e o resto do serviço só conhece a interface. O exemplo é ilustrativo:

    ```java
    public interface AccountPolicy {
        AccountKey accountFor(Affiliation affiliation);
        boolean isActive(AccountKey account, List<Affiliation> affiliations);
        Set<String> profilesFor(AccountKey account, List<Affiliation> affiliations);
    }
    ```

    O fork acrescenta outra implementação e a indica como a usada:

    | | Minerva | Fork |
    | --- | --- | --- |
    | Conta encontrada | Pela pessoa e pelo tipo de conta | Pelo vínculo |
    | Conta bloqueada | Quando não resta vínculo ativo do tipo | Quando aquele vínculo é desativado |
    | Perfis da conta | Os de todos os vínculos ativos do tipo | Só o daquele vínculo |

5. **Conferir os contratos.** As mensagens, a API do `people`, a tabela de contas e o token não mudam, então os outros serviços continuam funcionando sem alteração. A regra nova também precisa dar a cada conta um nome de usuário próprio.
6. **Atualizar.** Uma correção de segurança no `auth` chega ao fork normalmente. Já uma correção na regra original não vale para a do fork: confira se ela precisa ser repetida.
