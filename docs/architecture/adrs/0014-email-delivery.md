# ADR-0014: Envio de E-mails

- **Status:** Aceito
- **Data:** 2026-12-21

## Revisões

| Data | Resumo |
| --- | --- |
| 2026-12-23 | Definidos o limite de responsabilidade do `notification-service`, os modelos versionados em banco, escritos em Mustache, e a proteção do conteúdo dos pedidos. O serviço passa a poder ser substituído em uma instalação ([ADR-0016](0016-installation-and-customization.md)). |

## Contexto

O Minerva passa a enviar e-mails aos usuários. Faltava definir quem envia, como o serviço fala com o provedor de e-mail e como o pedido de envio chega a ele.

## Decisão

!!! info "Decisão"
    - **Serviço próprio:** os e-mails saem do `notification-service`, uma camada anticorrupção sobre o provedor de e-mail, no mesmo papel do `auth-service` sobre o provedor de identidade. Ele não contém regra de negócio de outros serviços: quem pede o envio manda os dados prontos.
    - **SMTP:** é o protocolo usado para falar com o provedor, para que trocá-lo seja só configuração.
    - **Pedido por mensagem:** quem pede não depende do envio para concluir a própria operação, e uma falha momentânea é tentada de novo sem o usuário perceber. Esta é a necessidade que introduz a mensageria ([ADR-0007](0007-incremental-evolution.md)).
    - **Pode ser substituído:** quem pede o envio só publica o pedido, sem saber quem o atende. Uma instituição que já tem como enviar e-mails pode consumir os pedidos no lugar do `notification-service`.
    - **Pedidos protegidos:** o conteúdo é criptografado e tem [retenção curta](../../engineering/messaging.md#mensagens-protegidas), porque pode levar senhas temporárias e links de recuperação.
    - **Modelos no banco do serviço, com versões:** o texto dos e-mails não se espalha pelos serviços e muda sem uma release. Uma versão publicada não muda mais, para que se possa voltar a ela.
    - **Mustache:** a linguagem só encaixa os dados no texto. Um motor que avalia expressões, como o Thymeleaf, foi descartado, porque permitiria executar código no servidor a quem pudesse editar um modelo no banco.

Como pedir um envio e como o serviço trata modelos e falhas está em [Notification](../../engineering/services/notification.md).

## Consequências

- **Positivas:**
    - o Minerva não fica acoplado ao provedor de e-mail;
    - uma falha momentânea no envio é tentada de novo, sem o usuário perceber;
    - todo e-mail do sistema passa pelo mesmo serviço e pelos mesmos modelos.
- **Negativas:**
    - a mensageria entra no ambiente, e o `notification-service` é mais um serviço para manter;
    - os dados de cada e-mail ficam no tópico, criptografados, enquanto durar a retenção;
    - um e-mail parado por mais tempo que a retenção se perde e precisa ser pedido de novo;
    - o texto de um modelo muda sem passar pela revisão de código, e a conferência depende da prévia do rascunho;
    - o envio real depende de um provedor com o domínio verificado.
