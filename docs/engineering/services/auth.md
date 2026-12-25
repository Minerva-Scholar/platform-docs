# Auth

O `auth-service` cuida das contas e do acesso no **Minerva-Scholar**. Esta página reúne o que os outros serviços precisam saber para usá-lo. Os fluxos completos estão em [Autenticação e Autorização](../../architecture/auth-flow.md).

---

## 1. Responsabilidade { #responsabilidade }

!!! info "Decisão"
    - É o único serviço que conhece o provedor de identidade. Nenhum outro acessa a API dele nem depende dos conceitos dele ([ADR-0015](../../architecture/adrs/0015-identity-provider.md)).
    - É dono das regras de usuário: quando uma conta é criada, quantas uma pessoa pode ter e como ela é identificada. Só nas [contas da instituição](#origem-do-login) é ela quem decide quando a conta existe.
    - Não guarda estado. Os dados cadastrais ficam no `people-service`, e a tabela de contas também.
    - Um serviço não chama o `auth-service` para saber quem é o usuário nem o que ele pode fazer: isso chega pronto do `gateway` ([Engenharia Backend](../backend.md#borda-identidade-rbac)).

---

## 2. Contas { #contas }

!!! info "Decisão"
    - **Quantidade:** é no máximo uma conta de cada tipo (`STUDENT` e `STAFF`) por pessoa. Dentro da conta, várias funções se acumulam por meio de vários perfis.
    - **Tabela de contas:** guarda o `id_usuario`, que é o identificador (`sub`) do usuário no provedor de identidade, sem FK, além do tipo e do e-mail da conta. O vínculo aponta para a conta, e pode não ter nenhuma. As tabelas de pessoas e de contas não se referenciam.
    - **Quem altera:** só o `auth-service` cria e altera contas, pela API interna do `people-service`, sem acessar o banco.
    - **Suspender o acesso:** não há bloqueio manual da conta de uma pessoa. Para suspender o acesso, muda-se o vínculo. Se a senha for descoberta por outra pessoa, o certo é trocá-la, no Minerva ou na instituição, e encerrar as sessões do Minerva.

### Origem do login { #origem-do-login }

!!! info "Decisão"
    A senha de uma conta fica no Minerva ou no sistema da instituição. A configuração da instalação define qual dos dois vale para cada tipo de conta (`STUDENT` e `STAFF`). As contas de serviço e de administração sempre têm a senha no Minerva, para que haja acesso mesmo com o sistema da instituição fora do ar.

    A escolha é feita antes de criar as contas daquele tipo.

    Em uma **conta da instituição**:

    - **Quem a mantém:** o adaptador da instituição, pela API do `auth-service`. Ele envia a situação atual da conta (pessoa, tipo, e-mail e vínculos ativos), e o `auth-service` a aplica. Um erro volta na resposta.
    - **E-mail da conta:** é o institucional, e liga a conta ao login da instituição. É um dado da conta, e não do vínculo.
    - **Suspender o acesso:** depende de o adaptador informar que o vínculo acabou. Desativá-lo só no `people-service` não bloqueia a conta.
    - **Fluxos de senha:** o primeiro acesso, a troca e a recuperação de senha não existem.
    - **Dados cadastrais:** a pessoa não altera os próprios dados no Minerva por essa conta. Se ela também tem uma conta com senha no Minerva, faz a alteração por ela, a menos que o cadastro seja mantido por um sistema da instituição.
    - **Um login para cada conta:** quem tem uma conta de cada tipo tem um login da instituição para cada uma. Se a instituição dá um só login por pessoa, a quantidade de contas precisa ser outra, o que exige um [fork](../customization.md#fork).

Os fluxos estão em [Login com a Conta da Instituição](../../architecture/auth-flow.md#login-da-instituicao) e em [Contas da Instituição](../../architecture/auth-flow.md#contas-da-instituicao).

### Consultar uma conta { #consultar-uma-conta }

!!! info "Decisão"
    Os dados de uma conta são consultados na API pública do `people-service`, e não no `auth-service`. Um vínculo pode ficar um tempo sem conta, porque a conta é criada depois dele, a partir do evento de vínculo ou a pedido do adaptador da instituição, e porque em muitas instituições a criação envolve etapas manuais, como a atribuição de licenças. Quem consulta precisa tratar esse caso.

### Tipo de vínculo novo { #tipo-de-vinculo-novo }

!!! info "Decisão"
    A configuração do `auth-service` liga cada tipo de vínculo, pelo id, a um tipo de conta e a um [perfil](../../architecture/auth-flow.md#conceitos). Um tipo novo não é criado em tela: a equipe técnica o cria nesta ordem, em todos os ambientes:

    1. **Id:** escolher um id livre a partir de 1000, o mesmo em todos os ambientes. Os menores são reservados aos tipos do Minerva, para que um tipo novo dele nunca use o id de um tipo da instituição.
    2. **Perfil:** criar o perfil, com as permissões adequadas, no provedor de identidade.
    3. **Configuração do `auth-service`:** ligar o id ao tipo de conta e ao perfil.
    4. **Tabela de tipos do `people-service`:** inserir o tipo com o id escolhido, em vez de deixar o banco gerá-lo.
    5. **Conferência:** criar um vínculo de teste e verificar a conta e o perfil. Um id ligado ao perfil errado não gera erro, mas dá o acesso errado.

    A inserção vem depois da configuração, para que nenhum vínculo do tipo novo surja antes de o `auth-service` saber tratá-lo. Se isso ocorrer, a mensagem vai para a [DLT](../messaging.md#falhas), o tópico das mensagens que falharam. Corrija a configuração e [reprocesse a mensagem](../messaging.md#reprocessar-dlt) antes que a retenção termine. Na [conta da instituição](#origem-do-login), o adaptador recebe o erro na resposta.

### E-mail da conta e e-mail pessoal { #emails }

!!! info "Decisão"
    | | E-mail da conta | E-mail pessoal |
    | --- | --- | --- |
    | **Onde fica** | Na tabela de contas | No cadastro da pessoa |
    | **Para que serve** | Identificar a conta | Receber o nome de usuário, a senha temporária e o link de recuperação |
    | **É único** | Sim, entre todas as contas, dos dois tipos | Não precisa ser, porque não identifica nenhuma conta |
    | **De onde vem** | É gerado na criação, com o nome de usuário e o domínio do tipo de conta. Fora de produção, pode ser informado. Na [conta da instituição](#origem-do-login), vem do sistema dela | É informado no cadastro |
    | **Quem altera** | Só quem administra as contas ou, na conta da instituição, o adaptador, sempre pelo `auth-service` | A equipe de cadastro, sempre que preciso, ou a própria pessoa, por uma conta com senha no Minerva e com a [confirmação da senha](#exigir-a-senha). O endereço antigo recebe um aviso só quando é a própria pessoa que o troca. Se o cadastro é mantido por um [sistema da instituição](../../architecture/installation.md#sistema-de-pessoas), só ele o altera |

---

## 3. Exigir a Senha em uma Operação Sensível { #exigir-a-senha }

!!! info "Decisão"
    Quando uma sessão aberta não basta para autorizar uma operação, como a troca do e-mail pessoal no `people-service`, o serviço exige o comprovante de senha emitido pelo `auth-service`:

    - **Quando exigir:** só quando a própria pessoa faz uma operação que permite tomar a conta dela de forma permanente, como trocar o endereço que recebe o link de recuperação. A equipe de cadastro troca esse endereço pela permissão que tem, sem o comprovante. As outras escritas confiam na sessão e são protegidas pelas permissões.
    - **Quem decide:** o serviço dono da operação.
    - **O que ele recebe:** o comprovante, junto do pedido. Ele nunca recebe a senha, nem para repassá-la.
    - **O que ele faz:** confirma o comprovante com o `auth-service` e recusa o pedido se ele não for válido.

O fluxo está em [Confirmação de Senha em Operações Sensíveis](../../architecture/auth-flow.md#confirmacao-de-senha).
