# Ambientes

Este guia define como separar o que existe só no ambiente de desenvolvimento do que existe em todos os ambientes do **Minerva-Scholar**.

---

## 1. Princípio { #principio }

!!! info "Decisão"
    A configuração base tem só o que existe em todos os ambientes. O que é de desenvolvimento fica em arquivos à parte, somados a ela.

    - **Ausente por padrão:** sem os arquivos de desenvolvimento, o recurso não existe. Não há nada para desligar em produção nem variável que, esquecida, deixe algo exposto.
    - **A base não cita o recurso:** nem o container, nem a rota, nem uma condição para ligá-lo.

É um recurso de desenvolvimento:

- o que facilita o trabalho local e seria um risco em produção, como a tela que mostra os e-mails enviados e a documentação interativa das APIs;
- o que, em produção, é fornecido por quem instala, como os servidores de banco de dados e de mensageria.

---

## 2. Onde Fica Cada Coisa { #onde-fica }

!!! info "Decisão"
    | Camada | Todos os ambientes | Só em desenvolvimento |
    | --- | --- | --- |
    | Containers e variáveis | `docker-compose.yml` | `docker-compose.dev.yml` |
    | Rotas do `edge` | `infra/edge/nginx.conf` | `infra/edge/dev/`, montado no container só pelo `docker-compose.dev.yml` |
    | Serviços Java | Sem profile | Profile `dev` do Spring, ativado só pelo `docker-compose.dev.yml` |
    | Banco de dados e mensageria | O endereço e as credenciais, por variável | Os containers e a porta do banco de dados, a única publicada além da do `edge` ([ADR-0013](../architecture/adrs/0013-edge-authentication-and-authorization.md)) |
    | Provedor de identidade | O container em modo de produção e a estrutura: clients, permissões e perfis | O modo de desenvolvimento e o usuário de exemplo |

O que cada serviço liga com o profile `dev` está em [Engenharia Backend](../engineering/backend.md#contratos-http).

---

## 3. Ligar o Ambiente de Desenvolvimento { #ligar }

!!! info "Decisão"
    O `.env`, criado a partir do `.env.example`, informa na variável `COMPOSE_FILE` os arquivos do compose a usar, incluindo o `docker-compose.dev.yml`. Assim o `docker compose up` do dia a dia não muda, e sem o `.env` nada de desenvolvimento sobe.

    O `docker-compose.override.yml` não é usado: o Docker o carrega sozinho, inclusive em produção.

Um comando com `-f` ignora a variável `COMPOSE_FILE`, então precisa citar também o `docker-compose.dev.yml`.

---

## 4. Adicionar um Recurso de Desenvolvimento { #adicionar }

1. **Declarar o container** no `docker-compose.dev.yml`, na rede interna e sem publicar porta.
2. **Criar a rota**, se ele tiver uma tela, em um arquivo próprio em `infra/edge/dev/`.
3. **Conferir a ausência:** só com o `docker-compose.yml`, o container não sobe e a rota não existe.

---

## 5. Preparar uma Instalação { #preparar }

!!! info "Decisão"
    A base não funciona sozinha. Quem instala fornece ou define:

    - **Banco de dados e mensageria:** são os servidores da instituição ou de quem hospeda ([ADR-0016](../architecture/adrs/0016-installation-and-customization.md)). Cada serviço cria o próprio schema, e só o do provedor de identidade precisa existir antes.
    - **Configuração da mensageria:** a criação automática de tópicos precisa estar desligada no servidor, porque um tópico criado assim nasceria com a configuração errada. Quem os cria são os serviços. Em produção, o servidor precisa guardar cada mensagem em mais de uma máquina, para não perdê-la se uma falhar. O disco precisa comportar todo o prazo de retenção dos tópicos, porque eles são criados sem limite de tamanho, para que nenhuma mensagem seja apagada antes do prazo.
    - **Permissões na mensageria:** a credencial de cada serviço precisa publicar ou consumir nos tópicos que ele usa e consultar esses tópicos e a configuração deles. A do serviço dono de um tópico também precisa criá-lo e alterar a configuração dele, e a de quem consome, criar a própria DLT, publicar nela e alterar a configuração dela ([Mensageria](../engineering/messaging.md#falhas)).
    - **Senhas:** as variáveis têm um valor de exemplo como padrão, e quem instala define os seus no `.env`, que em uma instalação não inclui o `docker-compose.dev.yml` na `COMPOSE_FILE`.
    - **Endereço público:** o provedor de identidade e o `gateway` o recebem por variável, porque um o escreve nos tokens e o outro o confere.
    - **Primeiro administrador:** a base não traz nenhum usuário. Quem instala cria a primeira conta direto no provedor de identidade, com as permissões de administração.
    - **Provedor de e-mail:** está em [Notification](../engineering/services/notification.md#provedor).

### Atualizar o provedor de identidade { #atualizar-identidade }

!!! info "Decisão"
    Uma versão nova de um serviço pode trazer permissões ou perfis novos. As mudanças são versionadas junto da infraestrutura e aplicadas em cada implantação. A atualização acrescenta o que falta e não altera nem apaga o que a instituição criou.

    Cada mudança é aplicada uma única vez. Se uma falhar, a implantação é interrompida, e o `auth-service` não sobe com permissões ou perfis incompletos.

O porquê está na [ADR-0015](../architecture/adrs/0015-identity-provider.md).
