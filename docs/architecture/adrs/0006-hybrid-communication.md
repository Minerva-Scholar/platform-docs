# ADR-0006: Comunicação Híbrida (Síncrona e Assíncrona)

- **Status:** Aceito
- **Data:** 2026-11-27

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-26 | O código de mensageria passa a ficar em módulos próprios do starter, com a parte comum separada da ferramenta, e só os serviços que a usam os carregam. A ferramenta é escolhida na configuração da instalação. Definido o cálculo da partição para quem publica sem o starter. A DLT passa a ter uma só partição. O consumo pode ser desligado por instância, para escalar separado do HTTP. |
| 2026-12-26 | Definidos o repasse da identidade do usuário e a propagação dos erros nas chamadas entre serviços, e a separação entre client interno e externo. |
| 2026-12-23 | A mensageria passa a ser usada só pelo starter, e o Kafka passa de obrigatório a recomendado: a decisão exige garantias, e não a ferramenta. O `X-Tenant-Id` deixa de existir ([ADR-0016](0016-installation-and-customization.md)). |
| 2026-12-22 | Detalhada a comunicação assíncrona: eventos e comandos, um tópico por entidade (no lugar de um por evento), JSON sem registro de schemas, Outbox lida pelo próprio serviço, idempotência em tabela, DLT por consumidor, mensagens protegidas e código comum no starter. |
| 2026-12-12 | O `gateway` passa a enviar `X-User-Profiles` no lugar de `X-User-Scope` e a aplicar a autorização na borda ([ADR-0013](0013-edge-authentication-and-authorization.md)). |
| 2026-12-05 | Formalizada a convenção de paginação REST **`0`-based** (`page >= 0`, envelope `PageResponse<T>`), mantendo a eventual conversão para índices `1`-based de UI centralizada no frontend (`@minerva-scholar/web-contracts`). |
| 2026-11-29 | Incluídos os headers `X-Tenant-Id` e `X-Account-Type` e o encapsulamento de JWKS + permissões filtradas por serviço no `gateway` ([ADR-0009](0009-identity-and-rbac.md)). |
| 2026-11-28 | Fechada a adoção do **Keycloak** como IdP (emissor de JWT RS256 e JWKS), mantendo `auth-service` como camada anticorrupção stateless. |
| 2026-11-28 | Detalhados os contratos transversais: erros RFC 9457, versionamento `/<service>/v1/...` sem rewrite no gateway, JWT RS256/JWKS com headers `X-User-*`, `X-Request-Id`, timeouts, `Idempotency-Key`, health check e padrões Kafka (Outbox, idempotência, DLT, envelope e tópicos). Registrado estudo futuro de Keycloak como IdP. |

## Contexto

Com o isolamento estrito de schemas ([ADR-0004](0004-schema-per-service.md)), toda interação entre os serviços do Minerva-Scholar precisa ocorrer pela rede. Parte das operações exige resposta imediata (consultas e validações síncronas), enquanto outras propagam mudanças de estado entre domínios (ex.: um vínculo ativado no `people-service`, que muda uma conta no `auth-service`).

## Decisão

!!! info "Decisão"
    A comunicação entre serviços segue um modelo **híbrido**, com contratos transversais padronizados.

    ### 1. Comunicação síncrona (HTTP/REST)

    - **Quando usar:** o serviço precisa da resposta para concluir a operação, como em uma consulta ou uma validação.
    - **Contrato único:** todos os serviços usam o mesmo formato de erro (**RFC 9457**), a mesma paginação (`0`-based, alinhada ao Spring Data) e a mesma propagação de identidade e de rastreio. A conversão da paginação para a interface é do frontend.
    - **Versão na URI, por serviço:** cada serviço evolui a própria API sem coordenar com os demais, e o `gateway` encaminha sem *path rewrite*.
    - **Identidade validada na borda:** o `gateway` valida o token e informa o usuário aos serviços ([ADR-0009](0009-identity-and-rbac.md) e [ADR-0013](0013-edge-authentication-and-authorization.md)).
    - **Identidade repassada entre serviços:** o serviço que chama outro durante a requisição repassa a identidade do usuário nos mesmos cabeçalhos que o `gateway` envia. Colocar esses dados no contrato de cada rota foi descartado: eles já vêm do token, e cada contrato teria de repeti-los.
    - **Erros propagados entre serviços:** o erro que o serviço chamador não trata chega ao usuário como foi respondido pelo serviço dono, que é quem sabe o que aconteceu. Trocá-lo por um erro interno genérico foi descartado, porque perde essa informação.
    - **Sistemas externos separados:** um sistema fora do Minerva não recebe a identidade do usuário, e o serviço que o chama converte os erros relevantes dele para o formato do Minerva.

    ### 2. Comunicação assíncrona (mensageria)

    - **Quando usar:** a operação termina sem depender do que os outros serviços vão fazer.
    - **Eventos e comandos:**
        - Um evento informa um fato que já ocorreu, e o contrato é de quem publica.
        - Um comando pede algo a um serviço específico, e o contrato é de quem executa.
    - **Garantias, e não uma ferramenta:** 
        1. A mensagem não se perde quando o destinatário está fora do ar;
        2. As que têm a mesma chave chegam em ordem;
        3. Cada serviço interessado recebe todas; 
        4. A mensagem que falha é separada e pode ser reprocessada.
    - Qualquer ferramenta que dê essas garantias serve. Guardar as mensagens já processadas não é exigido: o ganho é pequeno, porque um serviço novo precisa de uma carga inicial de qualquer forma, e a exigência excluiria as ferramentas que apagam a mensagem depois de lida.
    - **Usada só pelo starter:** nenhum serviço do Minerva conhece a ferramenta, então trocá-la não altera os serviços nem o formato das mensagens. Em troca, os serviços não usam recursos que só uma ferramenta tem.
    - **Em módulos próprios do starter:** eles ficam no mesmo repositório e têm a mesma versão do módulo principal. O serviço que usa mensageria declara um só, e os demais não carregam as bibliotecas da ferramenta. Pedir que cada serviço declarasse essas bibliotecas foi descartado, porque ele passaria a conhecer a ferramenta. Deixar esse código no módulo principal foi descartado, porque as levaria a todos os serviços, inclusive ao `gateway`. Um repositório separado também foi descartado, porque teria versões próprias, e cada combinação com as do starter precisaria ser testada.
    - **Parte comum separada da ferramenta:** o que os serviços usam e as regras das mensagens ficam em um módulo que não depende de nenhuma ferramenta, e cada ferramenta fica em um módulo próprio. A parte comum define as garantias, e o módulo da ferramenta, como atendê-las. Assim, acrescentar uma ferramenta não muda os serviços nem as regras já testadas.
    - **Escolha na configuração da instalação:** as instalações usam as mesmas imagens dos serviços, e a configuração diz qual ferramenta usar. Escolher pela dependência de cada serviço deixaria as imagens menores, mas foi descartado: a instituição que usa outra ferramenta precisaria de um fork de cada serviço ([ADR-0016](0016-installation-and-customization.md)).
    - **Apache Kafka, em modo KRaft, como recomendado:** é a implementação que o starter oferece. Outra pode ser acrescentada nele, em outro módulo, quando uma instalação precisar.
    - **Sem um modo que dispense a ferramenta:** entregar as mensagens por HTTP, a partir da Outbox, foi descartado. Seriam dois modos para manter, quem publica teria de conhecer os destinatários, e impediria services stateless (como o `auth-service`) que não possuem  banco para a Outbox.
    - **Um tópico por entidade, com a versão no nome:** a ordem só é garantida dentro de um tópico, entre mensagens com a mesma chave. Com um tópico por evento, a desativação de um vínculo poderia ser processada antes da ativação. Uma mudança incompatível cria um tópico novo, que convive com o anterior até todos migrarem.
    - **JSON sem registro central de schemas:** o contrato é documentado e testado no repositório do serviço dono, sem mais um componente para manter.
    - **Transactional Outbox:** quem publica junto com uma mudança no próprio banco usa a Outbox, para que a mensagem nunca saia sem a mudança, nem o contrário. Uma tarefa do próprio serviço a lê. Uma ferramenta de captura de mudanças do banco foi descartada, porque o volume esperado não a justifica.
    - **Consumidores idempotentes:** cada um guarda as mensagens já processadas em uma tabela do próprio schema, na mesma transação do efeito. Um armazenamento externo ao banco foi descartado, porque não daria essa garantia.
    - **Consumo no processo do serviço, desligável por instância:** o consumidor usa as mesmas regras de negócio e o mesmo banco do HTTP. Para escalar os dois separadamente, a instalação roda a mesma imagem em dois grupos, um deles com o consumo desligado. Uma aplicação separada para consumir foi descartada, porque cada serviço teria duas imagens para publicar e as regras de negócio precisariam ir para uma biblioteca comum.
    - **Falhas:** as novas tentativas ocorrem no próprio tópico, o que mantém a ordem. Esgotadas, a mensagem vai para uma **DLT (Dead Letter Topic)** de cada consumidor, para que a falha de um não afete os outros.
    - **Mensagens atrasadas:** não há proteção automática contra um evento que desfaz uma mudança mais recente, porque a resposta depende da regra de negócio. Cada consumidor avalia e trata o caso.
    - **Mensagens protegidas:** o conteúdo sensível pode ser criptografado, com uma chave secreta por tópico. Uma chave pública por consumidor foi descartada, porque obrigaria o produtor de um evento a conhecer todos os consumidores.
    - **Código e tabelas no starter:** todos os serviços publicam e consomem do mesmo jeito, e uma mudança nas tabelas de mensageria não exige uma migration em cada serviço.

    ### 3. Como as garantias são atendidas no Kafka

    | Garantia | No Kafka |
    | --- | --- |
    | Não perder mensagens | A publicação só termina quando todas as réplicas em sincronia a confirmam, com o produtor idempotente |
    | Ordem por chave | Mensagens com a mesma chave vão para a mesma partição. A quantidade de partições não muda depois que o tópico está em uso, porque a mudança levaria chaves existentes para outra partição. Um serviço que publica sem usar o starter calcula a partição como o cliente Java do Kafka (murmur2), para que a mesma chave não vá para partições diferentes |
    | Todos recebem | Cada serviço é um grupo de consumidores, com a própria posição de leitura |
    | Falha separada | A DLT é um tópico comum, criado pelo starter com uma só partição, porque recebe poucas mensagens |

As regras do dia a dia estão em [Engenharia Backend](../../engineering/backend.md#contratos-http) e [Mensageria](../../engineering/messaging.md).

## Consequências

- **Positivas:** padronização uniforme entre todos os microsserviços, versionamento independente sem *path rewrite*, validação de autenticação sem chamadas extras por requisição e garantia de entrega/idempotência nos fluxos assíncronos.
- **Negativas:** exige garantir isolamento de rede para que serviços internos não sejam acessíveis fora do `gateway` e impõe disciplina de Outbox/idempotência nos serviços que usarem eventos. Com a propagação dos erros, o usuário pode receber o erro de um serviço que ele não chamou diretamente. O consumidor recebe todos os tipos de mensagem da entidade e ignora os que não usa. Sem registro de schemas, a compatibilidade dos contratos depende de testes e de revisão. O tratamento de mensagens atrasadas depende do cuidado de quem escreve cada consumidor. Cada ferramenta de mensageria nova precisa ser implementada e testada no starter.
