# Mensageria

Este guia reúne as regras e os fluxos para publicar e consumir mensagens nos microsserviços do **Minerva-Scholar**. O porquê das decisões fica na [ADR-0006](../architecture/adrs/0006-hybrid-communication.md).

!!! info "Decisão"
    O código comum fica no `minerva-service-starter-messaging`, um módulo do repositório do starter que só os serviços que usam mensageria declaram: envelope, publicação, *Outbox*, consumo, idempotência, novas tentativas, DLT e criptografia. O serviço escreve apenas os próprios contratos e o que fazer com cada mensagem.

    O que é comum a qualquer ferramenta fica separado do código da ferramenta, cada um em um módulo. O serviço declara só o `minerva-service-starter-messaging`, que traz os dois, e o código dele não tem acesso à ferramenta.

---

## 1. Garantias { #garantias }

!!! info "Decisão"
    A arquitetura exige garantias da ferramenta de mensageria, e não uma ferramenta específica:

    - **Nenhuma mensagem se perde:** com o destinatário fora do ar, a mensagem fica guardada e é entregue quando ele volta, dentro do prazo de retenção do tópico.
    - **Ordem por chave:** mensagens com a mesma [chave](#topicos-e-chave) chegam na ordem em que foram publicadas.
    - **Todos recebem:** cada serviço interessado recebe todas as mensagens do tópico, sem depender dos outros.
    - **Falha separada:** a mensagem que não pôde ser processada vai para um tópico à parte, a [DLT](#falhas), e pode ser [reprocessada](#reprocessar-dlt).

    Guardar as mensagens já processadas não é uma garantia, mesmo que a ferramenta o faça. Nenhum serviço depende disso.

    A mesma mensagem pode ser entregue mais de uma vez. Isso não é um problema da ferramenta: quem consome [trata a repetição](#mensagens-repetidas).

    Nenhum serviço do Minerva usa a ferramenta diretamente nem depende dela: todos publicam e consomem só pelo starter. Um serviço de uma instituição que não possa usá-lo, por ser de outra linguagem, segue o mesmo contrato das mensagens. Ele também usa o [prefixo da instalação](#topicos-e-chave), se houver, e escolhe a partição de cada mensagem do mesmo jeito que o starter ([ADR-0006](../architecture/adrs/0006-hybrid-communication.md)). Outra ferramenta com as mesmas garantias pode ser acrescentada no starter, em outro módulo, sem mudar os serviços nem o formato das mensagens. Cada instalação escolhe a sua na configuração. O porquê está na [ADR-0006](../architecture/adrs/0006-hybrid-communication.md).

---

## 2. Mensagem ou HTTP { #mensagem-ou-http }

!!! info "Decisão"
    - **HTTP:** quando o serviço precisa da resposta para concluir a operação, como em uma consulta ou uma validação.
    - **Mensagem:** quando a operação termina sem depender do que os outros serviços vão fazer.

Há dois tipos de mensagem:

| | Evento | Comando |
| --- | --- | --- |
| **O que é** | Um fato que já ocorreu | Um pedido a um serviço específico |
| **Exemplo** | Um vínculo foi ativado | Enviar um e-mail |
| **`eventType`** | Verbo no particípio: `people.affiliation.activated` | Verbo no imperativo: `notification.email.send` |
| **Dono do contrato** | Quem publica | Quem executa |
| **Quem consome** | Qualquer serviço interessado, sem que o produtor saiba | Só o serviço que executa |
| **Quem publica** | Só o serviço dono da entidade | Qualquer serviço que precise do pedido |

---

## 3. Tópicos e Chave { #topicos-e-chave }

!!! info "Decisão"
    - **Nome:** `<service>.<entity>.v<N>`, com o nome técnico curto do serviço dono do contrato (ex.: `people.affiliation.v1`, `notification.email.v1`).
    - **Um tópico por entidade:** todas as mensagens da entidade vão para o mesmo tópico, e o `eventType` diz o que ocorreu ou o que se pede.
    - **Chave obrigatória:** toda mensagem tem chave, e mensagens com a mesma chave são lidas na ordem em que foram publicadas. Ela não é a chave secreta das [mensagens protegidas](#mensagens-protegidas) e fica sempre legível.
    - **Escolha da chave:** é o id de quem precisa ter as mensagens em ordem. Em geral é a própria entidade. Se a regra de quem consome depende de um conjunto, a chave é o id do conjunto: quando o acesso de uma pessoa depende de todos os vínculos dela, a chave dos eventos de vínculo é o id da pessoa.
    - **Declaração:** o serviço dono do contrato declara o tópico no próprio código. O consumidor não o cria, só a própria DLT, o que o starter faz sozinho.
    - **Prefixo da instalação:** instalações que usam o mesmo servidor de mensageria configuram, cada uma, um prefixo próprio. O starter o acrescenta ao nome dos tópicos, das DLTs e dos consumidores no servidor. O código, os contratos e os logs usam sempre o nome sem o prefixo.

---

## 4. Envelope { #envelope }

!!! info "Decisão"
    Toda mensagem é um JSON com o envelope abaixo, em inglês e em `camelCase`:

    | Campo | Conteúdo |
    | --- | --- |
    | `eventId` | Identificador único da mensagem (UUID). Não muda quando a mesma mensagem é publicada ou processada de novo. |
    | `eventType` | O que ocorreu ou o que se pede, no formato `<service>.<entity>.<verbo>`, em inglês. O verbo fica no particípio em um evento, que conta algo que já aconteceu, e no imperativo em um comando, que é uma ordem. Mais de uma palavra é separada por hífen. Identifica a mensagem, sem detalhar o conteúdo dela: variações do mesmo fato ou pedido usam o mesmo `eventType` e se distinguem no `payload`. |
    | `occurredAt` | Momento do fato ou do pedido, em UTC (ISO 8601), e não o da publicação. |
    | `producer` | Nome técnico curto do serviço que publicou. |
    | `correlationId` | O `X-Request-Id` da requisição que originou a mensagem, conforme [Observabilidade](#observabilidade). |
    | `payload` | Dados da mensagem, definidos pelo contrato de cada `eventType`. |

```json
{
  "eventId": "3f0c8f0e-5a55-4c0c-9a53-0c9b5a1f7d21",
  "eventType": "people.affiliation.activated",
  "occurredAt": "2026-12-22T19:36:58Z",
  "producer": "people",
  "correlationId": "b7a1d9c2-6f0e-4b8b-8a55-2f7e6f3c9d10",
  "payload": {
    "affiliationId": 42,
    "personId": 7,
    "affiliationTypeId": 3
  }
}
```

### Conteúdo do `payload` { #conteudo-do-payload }

!!! info "Decisão"
    O `payload` de um evento leva os ids e os dados que descrevem o fato, e não a entidade inteira. Quem precisa de mais informação consulta a API do serviço dono. Assim o contrato fica pequeno, e dados pessoais não são copiados para as mensagens sem necessidade.

### Onde o contrato é documentado { #documentacao-do-contrato }

!!! info "Decisão"
    O contrato de cada tópico fica no repositório do serviço dono, com um JSON de exemplo por `eventType`. Os testes usam os mesmos exemplos, para que eles não fiquem diferentes do código. O contrato também informa qual é a chave da mensagem.

### Mensagens protegidas { #mensagens-protegidas }

!!! info "Decisão"
    Um serviço pode publicar mensagens criptografadas quando o conteúdo é sensível, como uma senha temporária ou um link de recuperação. A proteção é um recurso do starter, disponível para qualquer evento ou comando.

    - **Por tópico:** o serviço dono do contrato declara o tópico como protegido, e todas as mensagens dele são criptografadas.
    - **`payload` inteiro:** nenhum campo do conteúdo fica legível. Os demais campos do envelope e a chave da mensagem continuam abertos, para rastrear a mensagem e reconhecer repetições.
    - **Antes da *Outbox*:** a mensagem já é gravada criptografada na *Outbox*.
    - **Uma chave secreta por tópico:** ela é entregue por variável de ambiente, só aos serviços que publicam ou consomem o tópico. Quem tem a chave pode ler e publicar.
    - **Identificador da chave:** cada mensagem informa o identificador da chave que a criptografou, e nunca a chave. Assim a chave pode ser trocada sem perder as mensagens que ainda não foram lidas.

    O tópico protegido também:

    - declara uma retenção menor que a padrão, que vale também para a DLT;
    - nunca tem o conteúdo das mensagens registrado em log;
    - tem o conteúdo oculto nos endpoints da DLT.

O `payload` de uma mensagem protegida tem só dois campos: `keyId`, o identificador da chave, e `ciphertext`, o conteúdo cifrado em AES-256-GCM. Esse algoritmo também detecta se o conteúdo foi alterado.

```json
"payload": {
  "keyId": "2026-12",
  "ciphertext": "kJ8xQ2vN...=="
}
```

!!! info "Decisão"
    O formato faz parte do contrato, porque um serviço que não usa o starter também precisa segui-lo:

    - **`ciphertext`:** é o base64 de três partes em sequência: um nonce aleatório de 12 bytes, novo a cada mensagem, o `payload` original cifrado e a tag de autenticação de 16 bytes.
    - **Dado autenticado:** é o texto `<eventId>:<eventType>`, em UTF-8, com os dois valores exatamente como estão no envelope. Assim, o conteúdo de uma mensagem não pode ser usado em outra.
    - **Chave:** tem 32 bytes aleatórios.
    - **`keyId`:** tem até 32 letras, números, pontos, hífens ou sublinhados, e começa com letra ou número.

#### Trocar a chave { #trocar-a-chave }

1. Todos os serviços que usam o tópico recebem a chave nova, com outro identificador, e mantêm a antiga. As mensagens ainda são publicadas com a antiga.
2. Quem publica passa a usar a chave nova. Quem consome escolhe a chave pelo identificador de cada mensagem.
3. A chave antiga é removida quando não há mais mensagens criptografadas com ela no tópico, na DLT e na *Outbox*.

---

## 5. Publicação { #publicacao }

!!! info "Decisão"
    - **Com mudança no banco:** a mensagem é gravada na *Transactional Outbox*, na mesma transação da mudança. Publicar sem a *Outbox* dentro de uma transação de banco é proibido: a mensagem poderia sair sem a mudança ser gravada, ou o contrário.
    - **Sem mudança no banco:** o serviço publica na hora, sem a *Outbox*.
    - **Serviço sem banco com a mensageria fora do ar:** não há onde guardar a mensagem para depois. Por padrão, ele responde que está indisponível e pede para tentar mais tarde (`503`, conforme [Engenharia Backend](backend.md#erros-rfc-9457)), como na recuperação de senha do `auth-service`.
    - **Publicação na hora sem confirmação a tempo:** a resposta também é `503`, porque não há como saber se a mensagem saiu.
    - **Exceções ao `503`:** são avaliadas caso a caso. Na recuperação de senha, por exemplo, um erro no momento da publicação revelaria que a conta existe ([Autenticação e Autorização](../architecture/auth-flow.md), seção 3).
    - **`eventId`:** é gerado uma única vez, por quem publica, e se mantém em uma nova publicação da mesma mensagem.

### *Transactional Outbox* { #outbox }

A *Outbox* é uma tabela no schema do produtor que guarda as mensagens a publicar.

```mermaid
sequenceDiagram
    participant S as Serviço
    participant B as Banco do serviço
    participant T as Tarefa da Outbox
    participant M as Mensageria

    S->>B: Grava a mudança e a mensagem (mesma transação)
    T->>B: Lê as mensagens pendentes
    T->>M: Publica
    M-->>T: Confirma
    T->>B: Marca como enviada
```

!!! info "Decisão"
    - Uma tarefa do starter lê a tabela em intervalos curtos e publica as mensagens pendentes. Uma só instância do serviço publica por vez, para manter a ordem.
    - Com a mensageria fora do ar, o serviço continua funcionando, e as mensagens saem quando ela volta.
    - Se a tarefa cair entre publicar e marcar, a mensagem é publicada de novo. A idempotência do consumidor trata a repetição.
    - As mensagens enviadas são apagadas depois de 1 dia. As que ainda não saíram ficam guardadas sem prazo, e os painéis de [observabilidade](#observabilidade) as mostram.

---

## 6. Consumo { #consumo }

!!! info "Decisão"
    - **Um consumidor por serviço:** ele é identificado pelo nome técnico curto do serviço. Cada serviço recebe todas as mensagens do tópico, e as instâncias dele dividem o trabalho.
    - **No mesmo processo do serviço:** o consumidor roda junto do HTTP, em threads próprias, e usa as mesmas regras de negócio e o mesmo banco. Não há uma aplicação separada para consumir.
    - **Confirmação depois de processar:** uma queda no meio do processamento faz a mensagem chegar de novo, e nunca se perder.
    - **Consumidor novo:** não conta com as mensagens publicadas antes de ele existir, mas pode recebê-las. Se precisar do passado, faz uma carga inicial pela API do serviço dono.
    - **Consumidor antes do produtor:** quando os dois são novos, o consumidor entra em uso primeiro, para não perder nenhuma mensagem.
    - **Tolerância:** o consumidor ignora campos que não conhece e eventos com `eventType` que não usa. Um comando com `eventType` desconhecido é inválido, porque ignorá-lo perderia o pedido.

### Escalar o consumo { #escalar-o-consumo }

O consumo e o HTTP dividem os recursos da instância. Quando um dos dois precisa de mais capacidade, a instalação muda só a configuração, sem alterar o código nem a imagem do serviço.

!!! info "Decisão"
    - **Consumo ligado por instância:** toda instância consome, a menos que a configuração dela desligue o consumo. Assim, o serviço pode rodar em [dois grupos](../architecture/installation.md#escalar-o-consumo), um para o HTTP e outro para o consumo.
    - **Mensagens simultâneas por instância:** cada instância trata uma mensagem por tópico de cada vez. A configuração pode aumentar essa quantidade, o que ajuda quando o tratamento passa a maior parte do tempo esperando, como no envio de e-mails.
    - **O limite é o paralelismo do tópico:** ele vale para a soma de todas as instâncias. Com paralelismo 3, tanto três instâncias com uma mensagem cada quanto uma instância com três já o atingem, e o que passar disso fica parado.
    - **A ordem não muda:** as mensagens com a mesma chave continuam sendo tratadas uma de cada vez.

### Mensagens repetidas { #mensagens-repetidas }

A mesma mensagem pode chegar mais de uma vez: o serviço cai antes de confirmar, a *Outbox* publica de novo ou o consumidor migra de versão. O efeito não pode se repetir.

!!! info "Decisão"
    - **Tabela por consumidor:** cada serviço que consome mensagens tem, no próprio schema, uma tabela com o id da mensagem (`id_evento`, chave primária) e a data do processamento (`dt_processamento`).
    - **Mesma transação:** o `eventId` e o efeito são gravados juntos. Se o `eventId` já está na tabela, a mensagem é ignorada.
    - **Limpeza:** as linhas com mais de 30 dias são apagadas. Uma mensagem fica cerca de 7 dias no tópico e mais 7 na DLT, então o prazo cobre as repetições com folga.
    - **Serviço sem banco:** só consome operações que podem ser repetidas sem causar problema. No `auth-service`, por exemplo, repetir a criação de uma conta gera, no máximo, outra senha temporária, e a última enviada é a que funciona.

A tabela protege apenas o que está no banco. Um efeito externo, como o envio de um e-mail, ainda pode se repetir se o serviço cair entre executá-lo e gravar o `eventId`.

### Mensagens atrasadas { #mensagens-atrasadas }

Um evento pode ser processado muito tempo depois do fato, por exemplo quando a mensageria ou o consumidor fica fora do ar. Nesse intervalo, o serviço consumidor continua em uso, e alguém pode mudar nele os dados que o evento vai alterar. Um exemplo com o `spaces-service`, dono das salas, e o `booking-service`, que cancela as reservas de uma sala interditada:

| Hora | O que acontece |
| --- | --- |
| 10h | A mensageria está fora do ar. No `spaces-service`, uma sala é interditada, e o evento fica na *Outbox* |
| 12h | A sala já foi liberada. No `booking-service`, um responsável confirma uma reserva nela |
| 14h | A mensageria volta. O evento das 10h é processado e cancela a reserva confirmada às 12h |

A chave não evita esse caso, porque só ordena as mensagens entre si, e não em relação ao uso direto do serviço. A tabela de mensagens repetidas também não, porque a mensagem nunca tinha sido processada.

!!! info "Decisão"
    Não há proteção automática, porque a resposta certa depende da regra de negócio. Antes de implementar o tratamento de cada `eventType`, quem escreve o consumidor responde: **este evento, processado horas depois, pode desfazer algo que alguém mudou direto neste serviço?** Se pode, o consumidor trata o caso:

    - **Consultar o serviço de origem:** quando aplicar um estado ultrapassado é grave ou difícil de desfazer, como dar acesso a alguém, o consumidor consulta o estado atual e aplica esse estado. No exemplo, a consulta mostraria que a sala está liberada, e a reserva continuaria. O `auth-service` faz o mesmo com os vínculos da pessoa ([Autenticação e Autorização](../architecture/auth-flow.md), seção 4).
    - **Comparar datas:** quando o consumidor sabe quando aquele dado foi alterado, ele compara essa data com o `occurredAt` e ignora o evento mais antigo. No exemplo, a confirmação é das 12h e o evento é das 10h, então a reserva continua.
    - **Alterar só o que o evento informa:** os demais campos do registro não são regravados.

!!! warning "Não compare com a data geral de atualização do registro"
    A data de atualização do registro muda com qualquer edição, mesmo sem relação com o evento. Se alguém corrige o nome de um usuário segundos depois de o vínculo dele ser desativado, o evento pareceria antigo e seria ignorado, e a pessoa continuaria com acesso. A comparação só vale com a data do próprio dado que o evento altera.

### Falhas { #falhas }

```mermaid
flowchart TD
    M["Mensagem recebida"] --> V{"É válida?"}
    V -->|"não"| D["DLT do consumidor"]
    V -->|"sim"| P["Processa"]
    P -->|"sucesso"| C["Confirma"]
    P -->|"falha"| T{"Restam tentativas?"}
    T -->|"sim"| E["Espera"] --> P
    T -->|"não"| D
    D --> C
```

!!! info "Decisão"
    - **Novas tentativas:** até 5 tentativas no próprio tópico, com esperas de 2, 4, 8 e 16 segundos (30 segundos no total). O consumidor pode ajustar esses valores. As mensagens seguintes com a mesma chave esperam, o que mantém a ordem, e as de outras chaves também podem esperar.
    - **Recusa definitiva:** quando o tratamento sabe que repetir não adianta, ele recusa a mensagem, que vai direto para a DLT.
    - **Espera por outro sistema:** quando a dependência está fora do ar, o tratamento pode pedir para tentar mais tarde, sem contar como tentativa. As mensagens seguintes esperam junto, então ele define quando desistir. É o que o `notification-service` faz com o [provedor de e-mail](services/notification.md).
    - **Mensagem inválida:** JSON malformado, campo obrigatório ausente ou comando desconhecido vai direto para a DLT, porque tentar de novo não resolve.
    - **DLT por consumidor:** o nome é `<tópico>.<consumidor>.dlt` (ex.: `people.affiliation.v1.auth.dlt`). Ela tem a mesma retenção do tópico de origem.

---

## 7. Configuração Base { #configuracao-base }

### Tópicos e entrega { #topicos-e-entrega }

!!! info "Decisão"
    | Item | Valor |
    | --- | --- |
    | Ferramenta no ambiente local | Versão da imagem fixada e sem porta publicada no host |
    | Criação de tópicos | Só os declarados no código dos serviços. A ferramenta não cria tópicos sozinha |
    | Paralelismo (quantas mensagens de um tópico cada serviço trata ao mesmo tempo, somando as instâncias, sem perder a ordem por chave) | 3 por padrão. No Kafka, é o número de partições. O serviço dono [escolhe outra faixa](#escolher-o-paralelismo), se precisar, antes de o tópico entrar em uso |
    | Paralelismo da DLT | 1, porque ela recebe poucas mensagens |
    | Retenção | 7 dias; um tópico com dados sensíveis declara uma retenção menor |
    | Publicação | Só termina quando a ferramenta confirma que guardou a mensagem |
    | Consumo | Confirmação depois do processamento |

### Escolher o paralelismo { #escolher-o-paralelismo }

!!! info "Decisão"
    O serviço dono escolhe uma das três faixas ao criar o tópico:

    | Paralelismo | Quando usar |
    | --- | --- |
    | 1 | Cadastros que quase não mudam |
    | 3 | O padrão, para os demais casos |
    | 6 | Tópicos com picos de mensagens ou com tratamento demorado, como o envio de e-mails |

    - **Pico, e não média:** um tópico parado quase o ano todo, mas que concentra o movimento em poucos dias, fica na faixa mais alta.
    - **Na dúvida, a faixa de cima:** aumentar o paralelismo de um tópico em uso exige uma [versão nova](#evolucao-do-contrato), porque mudaria a ordem das mensagens de uma mesma chave.
    - **Com 1, uma falha segura todo o tópico:** durante as [novas tentativas](#falhas), o serviço que falhou não trata as mensagens seguintes, mesmo as de outras chaves.

### Tabelas de mensageria { #tabelas-de-mensageria }

!!! info "Decisão"
    - **Criadas pelo starter:** as migrations das tabelas de mensagens processadas e da *Outbox* ficam no starter, que as aplica no schema do serviço. O serviço não escreve migration para elas.
    - **Ligadas uma a uma:** cada tabela tem a própria propriedade no `application.yaml`, desligada por padrão. Um serviço que só consome liga a de mensagens processadas, e um que só publica liga a *Outbox*.
    - **Histórico separado:** cada tabela tem o próprio histórico do Flyway no schema do serviço, `flyway_schema_history_mensagem_processada` e `flyway_schema_history_outbox`. As versões do starter não se misturam com as do serviço, e a mensageria pode ser ligada em um serviço que já tem migrations.
    - **Ordem na subida:** as migrations do serviço rodam primeiro, depois as do starter, e só então o JPA valida as tabelas.

---

## 8. Evolução do Contrato { #evolucao-do-contrato }

!!! info "Decisão"
    | Mudança | Tratamento |
    | --- | --- |
    | Campo opcional novo no `payload` | Mesma versão |
    | `eventType` novo | Mesma versão |
    | Remover ou renomear um campo | Versão nova |
    | Mudar o tipo, o formato ou o significado de um campo | Versão nova |
    | Campo obrigatório novo em um comando | Versão nova |
    | Mudar a chave da mensagem | Versão nova |
    | Mudar o paralelismo de um tópico em uso | Versão nova |

### Adicionar um campo ou um `eventType` { #adicionar-campo }

- **Em um evento:**
    1. O produtor passa a publicar o campo ou o `eventType` novo.
    2. Cada consumidor interessado passa a usá-lo quando precisar. Os demais o ignoram.
- **Em um comando:**
    1. O serviço que executa passa a aceitar o campo opcional ou o `eventType` novo.
    2. Só depois disso os produtores passam a enviá-lo.

Um consumidor nunca pressupõe que o campo novo está presente: mensagens publicadas antes da mudança ainda podem estar no tópico.

### Fazer uma mudança incompatível em um evento { #mudanca-em-evento }

O produtor é o dono do contrato e mantém as duas versões até todos os consumidores migrarem.

```mermaid
sequenceDiagram
    participant P as Produtor
    participant V1 as tópico v1
    participant V2 as tópico v2
    participant C as Consumidor

    P->>V1: Publica
    V1->>C: Consome
    Note over P,V2: O produtor declara o v2
    P->>V1: Publica
    P->>V2: Publica, com o mesmo eventId
    V1->>C: Consome
    V2->>C: Consome e descarta as repetidas
    Note over C: O consumidor deixa o v1
    V2->>C: Consome
    Note over P,V1: Todos migraram
    P->>V2: Publica só no v2
```

1. O produtor declara o tópico `v2` e passa a publicar cada evento nos dois tópicos, com o **mesmo `eventId`**.
2. Cada consumidor passa a consumir os dois tópicos. Como o `eventId` é o mesmo, a idempotência descarta as repetidas. Ele deixa o `v1` quando não restam nele mensagens publicadas antes de começar a consumir o `v2`. Nesse período, a ordem não é garantida entre os dois tópicos, então ele começa sem mensagens acumuladas no `v1` e avalia o caso como o das [mensagens atrasadas](#mensagens-atrasadas).
3. Quando nenhum consumidor usa mais o `v1`, o produtor deixa de publicar nele.
4. O tópico `v1` é removido quando não tem mais mensagens pendentes, nem na DLT dos consumidores.

### Fazer uma mudança incompatível em um comando { #mudanca-em-comando }

Aqui o dono do contrato é quem executa, então a ordem se inverte.

1. O serviço que executa declara o tópico `v2` e passa a consumir os dois.
2. Cada produtor troca o `v1` pelo `v2`. Um pedido vai para um só tópico, nunca para os dois.
3. Quando nenhum produtor usa mais o `v1` e ele não tem mensagens pendentes, o serviço deixa de consumi-lo.
4. O tópico `v1` é removido.

---

## 9. Criar um Consumidor { #criar-um-consumidor }

1. **Conferir o contrato** no repositório do serviço dono: os `eventType` disponíveis, os campos do `payload` e a chave. Se a ordem necessária não é a que a chave garante, a mudança é discutida com o serviço dono antes de começar.
2. **Avaliar as mensagens atrasadas** de cada `eventType` usado, conforme [Mensagens atrasadas](#mensagens-atrasadas). Na primeira execução, o consumidor pode receber mensagens de até 7 dias antes.
3. **Planejar a carga inicial**, se o serviço precisar do que ocorreu antes de ele existir.
4. **Tratar os `eventType` usados** e ignorar os demais. Em um tópico de comandos, todos são tratados.
5. **Garantir a idempotência**, conforme [Mensagens repetidas](#mensagens-repetidas).
6. **Rever as novas tentativas:** decidir o que fazer se a dependência chamada costuma ficar fora do ar por mais de 30 segundos: ajustar os valores ou [esperar a volta dela](#falhas).

---

## 10. Reprocessar Mensagens da DLT { #reprocessar-dlt }

!!! info "Decisão"
    - O reprocessamento é manual e é responsabilidade do serviço dono da DLT.
    - O starter oferece endpoints para listar, reprocessar e descartar as mensagens da DLT, protegidos por escopo.
    - Só o consumidor que falhou recebe a mensagem de novo. Os demais consumidores do tópico não são afetados.

1. **Identificar a causa** da falha e corrigi-la.
2. **Confirmar que a mensagem ainda vale.** Mensagens mais novas com a mesma chave podem já ter sido processadas, ou alguém pode ter mudado o dado direto no serviço. Aplicar a mensagem antiga restauraria um estado ultrapassado. O estado atual é consultado no serviço de origem.
3. **Reprocessar** as mensagens que ainda valem, com o `eventId` original.
4. **Descartar** as demais, com o motivo registrado.

---

## 11. Observabilidade { #observabilidade }

!!! info "Decisão"
    - **Correlação:** o `correlationId` é o `X-Request-Id` da requisição que originou a mensagem. Uma mensagem publicada por causa de outra repete o `correlationId` dela. Sem requisição de origem, como em uma tarefa agendada, um novo é gerado.
    - **Logs:** durante o processamento, o `correlationId` aparece nos logs como `requestId`. Assim, a mesma busca mostra a requisição e tudo o que ela causou nos outros serviços.
    - **Painéis de observabilidade:** mostram o atraso dos consumidores, as mensagens na DLT e as mensagens pendentes na *Outbox*.
    - **DLT:** cada envio para a DLT gera um log de erro com o tópico, o `eventId` e o motivo.
    - **Health check:** a mensageria não entra nele. Sem ela, o serviço continua atendendo as operações que não publicam na hora, e um `503` o faria parecer fora do ar.

A telemetria dos serviços está descrita em [Observabilidade](../devops/observability.md).

---

## 12. Testes { #testes }

!!! info "Decisão"
    - Os testes de integração usam a ferramenta de mensageria real em container, com uma classe base do starter, como já ocorre com o banco de dados ([Engenharia Backend](backend.md#testes)).
    - As classes base ficam no `minerva-service-starter-messaging-test`, que o serviço declara só para os testes. Há uma para serviços com banco e outra para serviços sem banco.
    - Cada teste vê só as mensagens publicadas desde o início dele. Por isso, os testes de mensageria de um serviço não rodam em paralelo.
    - A limpeza do banco entre os testes preserva toda tabela cujo nome começa com `flyway_schema_history`. Sem o histórico, o starter tentaria criar de novo uma tabela que já existe.
    - Os testes do serviço dono de um tópico usam os JSONs de exemplo do contrato ([Onde o contrato é documentado](#documentacao-do-contrato)).
