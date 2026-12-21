# ADR-0014: Envio de E-mails

- **Status:** Aceito
- **Data:** 2026-12-21

## Contexto

O Minerva passa a enviar e-mails aos usuários. Faltava definir quem envia, como o serviço fala com o provedor de e-mail e como o pedido de envio chega a ele.

## Decisão

!!! info "Decisão"
    ### 1. `notification-service`

    - Os e-mails saem de um serviço próprio, o `notification-service`: uma camada anticorrupção sobre o provedor de e-mail, no mesmo papel do `auth-service` sobre o Keycloak.
    - Os modelos de e-mail ficam nele. Quem pede o envio informa o modelo e os dados, e o texto dos e-mails não se espalha pelos serviços.

    ### 2. SMTP

    - O `notification-service` fala com o provedor por SMTP. Trocar de provedor é só configuração.
    - No compose local, o Mailpit recebe os e-mails, sem envio real.

    ### 3. Pedido de envio pelo Kafka

    - O pedido de envio chega ao `notification-service` por mensagem no Kafka, com os padrões da [ADR-0006](0006-hybrid-communication.md), seção 2: envelope, consumo idempotente e DLT. Esta é a necessidade que introduz o Kafka ([ADR-0007](0007-incremental-evolution.md)).
    - Quem pede o envio junto com uma mudança no próprio banco usa a *Transactional Outbox*. Quem não grava nada em banco ao pedir o envio publica direto no Kafka.

## Consequências

- **Positivas:**
    - o Minerva não fica acoplado ao provedor de e-mail;
    - uma falha momentânea no envio é tentada de novo, sem o usuário perceber;
    - todo e-mail do sistema passa pelo mesmo serviço e pelos mesmos modelos.
- **Negativas:**
    - o Kafka e o Mailpit entram no compose, e o `notification-service` é mais um serviço para manter;
    - os dados de cada e-mail ficam no tópico enquanto durar a retenção;
    - o envio real depende de um provedor com o domínio verificado (SPF e DKIM), ainda a escolher.
