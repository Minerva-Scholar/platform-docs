# Instalação e Hospedagem

Cada instituição de ensino tem a própria instalação do **Minerva-Scholar**. Esta página explica o que compõe uma instalação, o que pode ser trocado nela e como várias podem ser hospedadas juntas. O porquê desse modelo está na [ADR-0016](adrs/0016-installation-and-customization.md).

---

## 1. O que Compõe uma Instalação { #composicao }

!!! info "Decisão"
    | Parte | Obrigatória | Pode ser trocada |
    | --- | --- | --- |
    | `gateway`, `auth` e `people` | Sim | Não |
    | Provedor de identidade | Sim | Sim, com uma adaptação no `auth` ([ADR-0015](adrs/0015-identity-provider.md)) |
    | Mensageria | Sim | Sim, com uma implementação nova na biblioteca comum dos serviços ([ADR-0006](adrs/0006-hybrid-communication.md)) |
    | Envio de e-mails | Se houver [contas com senha no Minerva](#contas-da-instituicao) ou um serviço que envie e-mails | Sim. O Minerva oferece o `notification`, e [outro serviço](../engineering/services/notification.md#substituir) pode atender os pedidos no lugar dele |
    | Frontend | Não | Sim, por outro que use as mesmas APIs |
    | Serviços de domínio | Não | Sim, por outro com a mesma API e as mesmas mensagens |

Toda instalação tem também o `edge` e o banco de dados da [stack base](overview.md#3-stack-tecnologica). Os servidores de banco de dados e de mensageria são fornecidos pela instituição ou por quem hospeda ([Ambientes](../devops/environments.md#preparar)).

Os três primeiros serviços sustentam os demais: o `gateway` protege o acesso, o `auth` cuida das contas e o `people` diz quem são as pessoas. Nenhum serviço funciona sem o `gateway` na frente, porque é ele que verifica as permissões.

Um serviço pode depender de outro, e quem instala o primeiro precisa também do segundo ou de um substituto. As dependências estão no [Início](../index.md#dominios-de-negocio).

---

## 2. Instituição com Sistema Próprio de Pessoas { #sistema-de-pessoas }

Muitas instituições já têm onde cadastrar pessoas e vínculos. Nesse caso, um adaptador da instituição copia os dados para o `people`:

```mermaid
flowchart LR
    S["Sistema da instituição"] --> D["Adaptador"]
    D -->|API| P["people"]
    P --> O["auth e demais serviços"]
```

!!! info "Decisão"
    - **A fonte continua sendo o sistema da instituição.** O adaptador usa a API do `people`, sem acessar o banco.
    - **O cadastro mantido por fora não é editado no Minerva.** O `people` sabe quais são e recusa a edição, para que os dois lados não fiquem diferentes. Isso vale também para o e-mail pessoal, que nesse caso a pessoa altera no sistema da instituição.
    - **Os outros serviços não percebem a diferença:** eles só conhecem o `people`.

---

## 3. Instituição que Já Tem Contas { #contas-da-instituicao }

Uma instituição que já dá contas às pessoas pode mantê-las como login do Minerva. O Minerva deixa de guardar a senha dos tipos de conta escolhidos, mas as contas, as permissões e os perfis continuam registrados nele. O [login](auth-flow.md#login-da-instituicao) e a [criação das contas](auth-flow.md#contas-da-instituicao) estão em Autenticação e Autorização.

Nesse caso, um adaptador da instituição envia as contas ao `auth`. Isso não depende de onde as pessoas são mantidas:

!!! info "Decisão"
    | Pessoas e vínculos | Contas | Quem cria a conta | O que o adaptador faz |
    | --- | --- | --- | --- |
    | No Minerva | No Minerva | O `auth`, a partir do evento de vínculo | Não é necessário |
    | Na instituição | No Minerva | O `auth`, a partir do evento de vínculo | Envia as pessoas e os vínculos ao `people` |
    | Na instituição | Na instituição | O `auth`, a pedido do adaptador | Envia as pessoas e os vínculos ao `people` e as contas ao `auth` |
    | No Minerva | Na instituição | O `auth`, a pedido do adaptador | Recebe o evento de vínculo do `people` e envia a conta ao `auth` |

    **Responsabilidade da instituição:** nas duas últimas linhas, a conta só muda quando o adaptador avisa. Se um vínculo acaba e ele não informa o `auth`, o acesso continua aberto.

---

## 4. Várias Instalações Hospedadas Juntas { #hospedagem }

Quem hospeda o Minerva para mais de uma instituição coloca uma entrada comum na frente do `edge` de cada instalação:

```mermaid
flowchart LR
    A["insta.example.com"] --> E["Entrada comum"]
    B["instb.example.com"] --> E
    E --> IA["Instalação A"]
    E --> IB["Instalação B"]
```

!!! info "Decisão"
    - **Reconhecer a instituição:** é pelo endereço, porque antes do login ainda não existe token. Um endereço desconhecido é recusado, e nunca vai para uma instalação padrão.
    - **Cabeçalho interno:** a entrada escreve um cabeçalho com a instalação de destino, apagando qualquer um que venha de fora. Ele serve para logs e roteamento, e nenhum serviço decide nada com base nele.

### O que pode ser compartilhado { #o-que-pode-ser-compartilhado }

!!! info "Decisão"
    | Parte | Entre instalações |
    | --- | --- |
    | Entrada comum | Compartilhada |
    | Frontend | Compartilhado entre as instituições que usam o do Minerva sem código próprio. O logo e as cores de cada uma são configuração. Várias versões ficam publicadas, e cada instalação usa a compatível com as APIs dela |
    | Serviços | Próprios de cada instalação |
    | Provedor de identidade | O servidor pode ser compartilhado. Os usuários, as chaves e o emissor (quem o token diz que o gerou) são próprios de cada instalação |
    | Banco e mensageria | O servidor pode ser compartilhado. O banco, os tópicos e as credenciais são próprios de cada instalação |

Em um servidor de mensageria compartilhado, cada instalação configura um prefixo, que separa os tópicos e os consumidores dela ([Mensageria](../engineering/messaging.md#topicos-e-chave)). Com um servidor só para ela, o prefixo não é necessário. Um serviço da instituição que não usa a biblioteca comum precisa acrescentar o prefixo por conta própria.

Compartilhar um servidor economiza recursos, mas uma queda ou uma atualização dele afeta todas as instalações que o usam.

---

## 5. Escalar o HTTP e o Consumo Separadamente { #escalar-o-consumo }

Por padrão, cada instância de um serviço atende as requisições e consome as mensagens. Se uma carga grande de mensagens deixar as respostas lentas, a instalação pode dividir as instâncias do serviço em dois grupos, com a mesma imagem:

```mermaid
flowchart LR
    G["gateway"] --> H["Grupo de HTTP<br/>consumo desligado"]
    M["Mensageria"] --> C["Grupo de consumo<br/>consumo ligado"]
    H --> B[("Banco do serviço")]
    C --> B
```

!!! info "Decisão"
    - **Grupo de HTTP:** tem o consumo desligado na configuração e é o único para onde o `gateway` encaminha as requisições.
    - **Grupo de consumo:** mantém o consumo ligado. O servidor HTTP dele serve só para o *health check*.
    - **Mesma versão e mesma configuração:** os dois grupos são atualizados juntos. Fora o consumo, só mudam a quantidade de instâncias e os recursos de cada uma.
    - **Mensagens com falha:** são consultadas e [reprocessadas](../engineering/messaging.md#reprocessar-dlt) pelo grupo de HTTP, que por isso também precisa das chaves das [mensagens protegidas](../engineering/messaging.md#mensagens-protegidas).
    - **Conexões do banco:** o limite do servidor precisa comportar a soma dos dois grupos. Cada mensagem tratada ao mesmo tempo pode ocupar uma conexão.

!!! warning "Mantenha pelo menos uma instância consumindo"
    Se todas as instâncias de um serviço tiverem o consumo desligado, as mensagens se acumulam no tópico e são apagadas no fim da retenção.

A quantidade de mensagens que cada instância trata ao mesmo tempo também é configurável ([Mensageria](../engineering/messaging.md#escalar-o-consumo)). Aumentá-la costuma ser o primeiro passo, porque não exige outra instância.
