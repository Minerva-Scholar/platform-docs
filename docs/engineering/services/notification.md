# Notification

O `notification-service` envia os e-mails do **Minerva-Scholar**. Esta página explica como os outros serviços pedem um envio e como ele trata modelos, dados sensíveis e falhas. O porquê das decisões fica na [ADR-0014](../../architecture/adrs/0014-email-delivery.md).

---

## 1. Responsabilidade { #responsabilidade }

!!! info "Decisão"
    - Ele só sabe enviar notificações e não contém regra de negócio de outros serviços.
    - Quem pede o envio manda os dados prontos. Um link, por exemplo, chega montado: o `notification-service` não conhece as rotas nem os tokens de ninguém.
    - O texto dos e-mails fica nos modelos dele, e não nos serviços que pedem o envio.
    - O schema dele no banco é o `notificacoes`.

---

## 2. Pedir um Envio { #pedir-um-envio }

!!! info "Decisão"
    O pedido é um comando publicado no tópico `notification.email.v1`, com as regras da [Mensageria](../messaging.md).

    - **`eventType`:** diz o tipo do pedido, que muda conforme quem define o [remetente](#remetente). O modelo do e-mail não faz parte dele: vai no `payload`. Um modelo novo não cria um `eventType` novo.
    - **`payload`:** informa o destinatário, o modelo e os dados dele. A versão do modelo não é informada: vale a que estiver publicada no momento do envio.
    - **Chave da mensagem:** é o id da pessoa que recebe o e-mail, para que os pedidos dela sejam processados em ordem. Entre duas senhas temporárias, por exemplo, só a última funciona. O endereço de e-mail não é usado, porque a chave fica legível mesmo em um tópico protegido.
    - **Validade:** o pedido pode informar até quando vale. Um pedido vencido é descartado, com registro em log, para que ninguém receba um dado que já não é mais valido.

### Remetente { #remetente }

!!! info "Decisão"
    | `eventType` | Remetente |
    | --- | --- |
    | `notification.email.send` | O do modelo, se ele tiver um, ou o padrão do serviço, que não recebe respostas. Quem pede não precisa saber qual dos dois será usado. |
    | `notification.email.send-as` | O informado no pedido, que é obrigatório e precisa ser de um domínio configurado no serviço. Com outro domínio, o pedido é inválido e vai para a [DLT](../messaging.md#falhas), o tópico das mensagens que falharam. |

### Quem publica { #quem-publica }

- **Com mudança no próprio banco:** o pedido passa pela [*Transactional Outbox*](../messaging.md#outbox), como no aviso que o `people-service` envia quando a própria pessoa troca o e-mail pessoal.
- **Sem mudança no banco:** o pedido é publicado na hora, sem a *Outbox*, como na recuperação de senha do `auth-service`.

---

## 3. Modelos { #modelos }

!!! info "Decisão"
    - **Onde ficam:** no banco do serviço, com versionamento. Eles mudam sem uma release e são mantidos por endpoints, sem tela.
    - **Rascunho e publicação:** uma versão nasce como rascunho, que pode ser editado e visualizado com dados de teste. Depois de publicada, ela não muda mais e passa a valer para os próximos envios.
    - **Voltar atrás:** é publicar de novo uma versão anterior.
    - **Dados exigidos:** cada modelo declara os dados que exige, e a declaração vale para todas as versões dele. Uma versão que usa um dado não declarado não pode ser publicada. Assim, mudar um texto nunca quebra quem pede o envio.
    - **Linguagem:** Mustache, que só encaixa os dados no texto.

---

## 4. Dados Sensíveis { #dados-sensiveis }

!!! info "Decisão"
    Os pedidos são [mensagens protegidas](../messaging.md#mensagens-protegidas), porque podem levar dados sensíveis que só devem ser vistos ou acessados pelo(s) destinatório(s). O conteúdo é criptografado e não aparece em logs, e o tópico e a DLT têm retenção de 24 horas.

---

## 5. Falhas no Envio { #falhas-no-envio }

!!! info "Decisão"
    | Causa | Tratamento |
    | --- | --- |
    | Provedor fora do ar | O consumo pausa, e o envio é tentado de novo até o provedor voltar, o pedido vencer ou completar 24 horas. A queda afeta todos os e-mails, então não há motivo para passar ao próximo. |
    | Recusa temporária de um e-mail | Segue as [novas tentativas padrão](../messaging.md#falhas) e depois vai para a DLT. |
    | Recusa definitiva, como um endereço inexistente | Vai direto para a DLT. |

Um e-mail parado por mais de 24 horas se perde e precisa ser pedido de novo.

---

## 6. Provedor e Ambiente de Desenvolvimento { #provedor }

!!! info "Decisão"
    - O serviço fala com o provedor por SMTP, e trocar de provedor é só configuração.
    - Em desenvolvimento, o Mailpit recebe os e-mails, sem envio real. A tela dele é acessada pelo `edge`, em `/mailpit/`, sem publicar porta.
    - O Mailpit e a rota só existem em desenvolvimento ([Ambientes](../../devops/environments.md)), porque a tela mostra links de recuperação e senhas temporárias.
    - Em produção, cada instalação configura o próprio provedor. O remetente usa o domínio da instituição, e só ela pode autorizar o provedor a enviar por ele (SPF e DKIM).

---

## 7. Substituir o `notification` { #substituir }

!!! info "Decisão"
    Para trocar só o provedor de e-mail, basta [configurar o SMTP](#provedor). Outro serviço pode ficar no lugar do `notification-service` em uma [instalação](../../architecture/installation.md#composicao), porque quem pede um envio só publica o pedido e não sabe quem o atende. O substituto precisa:

    - **Declarar o tópico** `notification.email.v1`, como [protegido](../messaging.md#mensagens-protegidas) e com retenção de 24 horas, porque passa a ser o dono dele.
    - **Consumir os pedidos** dos dois `eventType`, com a chave secreta do tópico, e tratar as mensagens repetidas e as falhas conforme a [Mensageria](../messaging.md#consumo).
    - **Conhecer os modelos:** o pedido leva o nome do modelo e os dados dele, e não o texto do e-mail. A lista dos modelos usados pelo Minerva, com os dados de cada um, faz parte do contrato do tópico.
    - **Respeitar a validade** do pedido e não registrar o conteúdo dele em logs.

Sem ninguém para atender os pedidos, as senhas temporárias e os links de recuperação não chegam, e quem tem a senha no Minerva não faz o primeiro acesso.
