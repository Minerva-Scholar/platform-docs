# Engenharia Backend

Este guia reúne as regras do dia a dia para escrever código, testes e configuração nos repositórios backend do **Minerva-Scholar**. O "porquê" de cada regra fica nas [ADRs](../architecture/adrs/index.md), linkadas em cada seção.

---

## 1. Escopo e Como Usar Esta Página { #escopo }

- **Repositórios cobertos:** microsserviços Java (`*-service`), `java-service-starter` (biblioteca `org.minervascholar:minerva-service-starter`), `java-service-template` e o agregador `platform`.
- **Regras comuns:** valem para todos os repositórios acima e são mantidas apenas aqui.
- **Regras específicas de um repositório:** ficam no `docs/CONTRIBUTING.md` do próprio repositório, que aponta para esta página para as regras comuns.

---

## 2. Stack e Versões { #stack-e-versoes }

!!! info "Decisão"
    A stack backend é definida na [ADR-0005](../architecture/adrs/0005-technology-stack.md):

    - **Linguagem e frameworks:** Java 21, Spring Boot 4, Spring Cloud `2025.1` e Maven Wrapper (`mvnw`).
    - **Dados:** PostgreSQL 17 (imagem `postgres:17-alpine`) e Flyway para migrations.
    - **Identidade:** o provedor de identidade da [ADR-0015](../architecture/adrs/0015-identity-provider.md).
    - **Observabilidade:** OpenTelemetry (`spring-boot-starter-opentelemetry`) e `grafana/otel-lgtm`.

    As versões exatas de cada dependência ficam apenas no `pom.xml` de cada repositório.

---

## 3. Nomenclatura { #nomenclatura }

!!! info "Decisão"
    - **Banco de dados em `pt-BR`:** schemas, tabelas e colunas (ex.: `pessoas.tb_pessoa`), conforme a [ADR-0001](../architecture/adrs/0001-database-code-language-boundary.md).
    - **Código e API em inglês:** identificadores, pacotes (`org.minervascholar.<service>`), DTOs, endpoints e schemas JSON.
    - **Sufixo `-service` só no repositório e no submódulo** (ex.: `people-service`). O nome técnico curto (ex.: `people`) é usado em:
        - `artifactId`;
        - `spring.application.name`;
        - nome do serviço Docker;
        - identificador do serviço no provedor de identidade;
        - prefixo HTTP.

Os padrões de nome e as exceções estão na [ADR-0008](../architecture/adrs/0008-naming-and-repository-layout.md). O schema e o nome técnico de cada domínio estão no [Início](../index.md#dominios-de-negocio).

---

## 4. Rede e Portas { #rede-e-portas }

!!! info "Decisão"
    - Todo microsserviço escuta na porta interna `8080`.
    - Os valores padrão de configuração apontam para os hostnames da rede Docker `minerva-net` (ex.: `http://auth:8080`, `http://people:8080`, `postgres:5432`).

A topologia da borda e da rede interna está em [Autenticação e Autorização](../architecture/auth-flow.md).

---

## 5. Estrutura de Pacotes por Recurso { #estrutura-de-pacotes }

!!! info "Decisão"
    Os pacotes são organizados por recurso, em fatias verticais:

    ```text
    org.minervascholar.<service>   <Service>Application e <Service>Scopes (constantes de escopo)
    ├── <resource>/      <Resource>Controller, <Resource>Service, <Resource>Repository, <Resource>Entity
    │   └── dto/         *Request, *Response e DTOs aninhados do recurso
    ├── shared/          DTOs sem recurso dono, usados por dois ou mais recursos
    ├── exception/       exceções semânticas de domínio (estendem o DomainException do starter)
    ├── validation/      constraints customizadas
    ├── <external>/      saída HTTP para outro serviço ou IdP (client/ ou nome do sistema externo)
    ├── config/
    └── health/
    ```

    A direção de dependência vale pelo **papel** da classe:

    - `Controller` → `Service` → (`Repository`, `Entity`, saída HTTP).
    - `dto` depende apenas de `Entity` (conversões `from(entity)`), do `dto/` de outro recurso (aninhamento) e de `shared/`. `Entity` não depende de nenhum outro papel.
    - O `Controller` nunca acessa `Repository`, `Entity` ou saída HTTP. Nenhuma entidade JPA é exposta pela API.
    - `@Transactional` fica apenas no `Service`. `@RequireScope` e `@PublicEndpoint` ficam apenas no `Controller`. Um endpoint sem nenhum dos dois exige só o login.
    - Entre recursos do mesmo microsserviço, um `Service` pode **ler** o `Repository` de outro recurso (existência ou uso), mas **grava** apenas no próprio. Um `Service` não chama outro `Service`, salvo orquestração unidirecional e sem ciclos.
    - Recursos aninhados e de *self-service* ficam no pacote do recurso dono.
    - O `gateway-service`, que é um filtro de borda sem camadas de domínio, segue apenas a regra de pacotes transversais. O `auth-service`, que não persiste dados, agrupa por capacidade (por exemplo, `token/`, `user/`, `permission/`) com as mesmas regras de papel.
    - Métodos de leitura no `Service` usam `@Transactional(readOnly = true)`.

O porquê está na [ADR-0011](../architecture/adrs/0011-layering-and-dependency-direction.md).

---

## 6. Contrato Request/Response { #contrato-request-response }

!!! info "Decisão"
    O serviço é dono do próprio contrato, e o `Controller` só o adapta ao HTTP:

    - Cada caso de uso do serviço declara um objeto de entrada `*Request`, e cada recurso tem um objeto de saída `*Response`. Ambos são `record` e podem conter DTOs aninhados.
    - O **controller é um adaptador**:
        - transforma endpoint, *path*, *query params*, *headers* (ou `RequestContext`) e *body* no `*Request`;
        - delega ao serviço do próprio recurso;
        - devolve o `*Response` como corpo HTTP.
    - O *body* desserializado nunca carrega campos que vêm do servidor (identificadores de *path*, `accountType`, `userId`). Quando o `*Request` junta dados de várias origens, o *body* entra nele como DTO aninhado.
    - O `*Request` é obrigatório em criação, atualização, listagens com filtros e em toda operação que dependa do contexto do solicitante. Só leituras e exclusões por identificador sem dependência de contexto podem receber parâmetros explícitos.
    - O `*Response` é um por recurso, não por caso de uso. A conversão da entidade em `*Response` acontece dentro do serviço, na transação. O `*Response` de outro recurso só pode aparecer como DTO aninhado.
    - **DTOs usados por mais de um recurso:**
        - Com recurso dono (por exemplo, o `*Response` de um recurso aninhado no de outro): fica no `dto/` do recurso dono, e os demais o importam de lá. Aninhamento cruzado (A aninha B e B aninha A) é proibido.
        - Sem recurso dono (por exemplo, um endereço usado por dois recursos): sobe para o pacote `shared/` na raiz do serviço, apenas quando o segundo recurso precisar dele, nunca de forma antecipada.
        - Entre serviços, nenhum DTO de domínio é compartilhado: cada serviço é dono do próprio contrato. Apenas os envelopes da plataforma (`PageResponse`, `HealthResponse`, `ProblemDetail`) vêm do `minerva-service-starter`.
    - **A API não é um BFF:** o `*Response` descreve o recurso, com as referências a outros recursos por identificador, e não é moldado para uma tela. Compor a informação exibida, como os nomes dos recursos referenciados, é trabalho do frontend.

O porquê está na [ADR-0011](../architecture/adrs/0011-layering-and-dependency-direction.md).

---

## 7. Validação { #validacao }

!!! info "Decisão"
    A validação ocorre em três níveis:

    1. **Formato:** Bean Validation nos DTOs de `dto/`, ativada com `@Valid` no `Controller`.
    2. **Regra de domínio:** no `Service` ou na `Entity`, que aplicam as [regras de negócio](#regras-de-negocio) pela interface de cada uma.
    3. **Constraint de banco:** última barreira.

!!! info "Decisão"
    A normalização de texto de entrada também é formato e acontece no construtor compacto dos `*Request` e dos DTOs de entrada, com o `TextNormalizer` do `minerva-service-starter`:

    - **Campo obrigatório:** `TextNormalizer.trim(...)` remove os espaços nas pontas; um valor em branco vira vazio e é rejeitado pelo `@NotBlank`.
    - **Campo opcional:** `TextNormalizer.trimToNull(...)` remove os espaços nas pontas e transforma valor vazio ou em branco em `null`.

    Assim, o `Service` e a `Entity` já recebem o valor normalizado, inclusive nas verificações de unicidade, e não repetem `.trim()`.

---

## 8. Regras de Negócio { #regras-de-negocio }

!!! info "Decisão"
    Uma instituição pode precisar de uma regra diferente da que o Minerva adota. Por isso, toda regra de negócio de um serviço é documentada e isolada:

    - **Página de regras:** cada serviço tem uma, em `docs/business-rules.md`, no próprio repositório. A regra, o texto e o código mudam no mesmo PR.
    - **Configurável ou fixa:** segue o [critério de customização](customization.md#o-que-e-configuravel) e é definida junto com o requisito, e não durante a implementação. Se o requisito não disser, pergunte antes de implementar.
    - **Isolada atrás de uma interface:** a regra fica em um arquivo próprio, no pacote do recurso a que pertence, e implementa uma interface com nome de domínio. O resto do código só conhece a interface. Assim, trocar a regra é acrescentar outra implementação.

    Cada regra da página informa:

    1. o que ela faz e por que é assim;
    2. os prós e os contras;
    3. se é configurável, com as opções e o valor padrão;
    4. se é fixa, o que é afetado ao alterá-la;
    5. a interface que a isola.

Validações simples, como o tamanho máximo de um campo, não são regras de negócio: ficam na [Validação](#validacao), sem página nem interface. Uma regra que é só estrutura de dados, como uma coluna obrigatória, vai para a página, mas não tem o que isolar.

O porquê está na [ADR-0016](../architecture/adrs/0016-installation-and-customization.md), e há um exemplo em [Customização](customization.md#exemplo-de-fork).

---

## 9. Banco e Migrations { #banco-e-migrations }

!!! info "Decisão"
    - **Migrations Flyway:** nome no padrão `VYYYYMMDDHHMM__<descricao_snake_case>.sql`, com timestamp desvinculado da versão da API ([ADR-0008](../architecture/adrs/0008-naming-and-repository-layout.md)).
    - **JPA:** `spring.jpa.hibernate.ddl-auto: validate` e `spring.jpa.open-in-view: false`.

---

## 10. Estilo Java { #estilo-java }

!!! info "Decisão"
    - **Sem Lombok** ([ADR-0005](../architecture/adrs/0005-technology-stack.md)):
        - DTOs são Java `record`;
        - classes `@Entity` expõem métodos de domínio explícitos (ex.: `update`, `updateDetails`, `updateProfile`) em vez de setters individuais.
    - **Injeção por construtor:** campos `private final` com construtor único, sem `@Autowired` em campos nem no construtor.
    - **Código auto-explicativo:** clareza por nomes e funções coesas; comentários são raros e só registram um *porquê* não óbvio (ex.: contorno de limitação externa ou invariante crítica), nunca narram o código.

---

## 11. Contratos HTTP { #contratos-http }

!!! info "Decisão"
    - Rotas com prefixo `/<service>/v1/...`, encaminhadas pelo `gateway` sem *path rewrite*. Uma versão nova só é criada em uma mudança incompatível.
    - `POST` de criação retorna `201 Created` com header `Location` relativo, gerado com `Locations.of(<Recurso>Controller.class, c -> c.findById(id))` do starter a partir da rota do `GET` do recurso criado, sem montar o caminho em texto.
    - Toda chamada HTTP de saída define os timeouts de conexão (`connect`) e de leitura (`read`), inclusive o encaminhamento do `gateway` aos serviços. As esperas de um serviço pelas próprias dependências, como o banco e outros serviços, são curtas o bastante para ele responder antes de o `gateway` desistir, porque é o serviço que sabe o que falhou.
    - **Clients HTTP:** todo client é criado a partir de uma das duas bases do `minerva-service-starter`, escolhida pelo destino da chamada. As duas trazem os timeouts padrão, ajustáveis por serviço e por client, a propagação do `traceparent` e o tratamento das [falhas de conexão e de tempo](#erros-rfc-9457) e dos [erros respondidos](#erros-em-chamadas). Ficam no serviço as rotas, os DTOs e as exceções próprias.
        - **Client interno**, para outro serviço do Minerva: repassa o `X-Request-Id` e os cabeçalhos de identidade do usuário (`X-User-Id`, `X-User-Email`, `X-Account-Type` e `X-User-Profiles`) da requisição em andamento. Sem usuário, como em uma mensagem ou uma tarefa agendada, os cabeçalhos de identidade não são enviados. Ao processar uma mensagem, o `X-Request-Id` é o `correlationId` dela ([Mensageria](messaging.md#observabilidade)).
        - **Client externo**, para qualquer sistema fora do Minerva, inclusive o provedor de identidade: não envia nenhum desses cabeçalhos.
        - **Sem seguir redirecionamentos:** a identidade do usuário ou uma credencial poderia ir parar em outro endereço. O serviço que precisar disso em uma chamada externa liga de forma explícita.
        - **Endereço por variável de ambiente**, para cada destino.
        - **Sem nova tentativa automática:** repetir uma escrita poderia duplicá-la.
    - **Usuário logado fora do contrato:** os dados de quem está logado nunca são parâmetro nem campo de uma requisição entre serviços, porque já vão nos cabeçalhos. O id de um usuário só faz parte do contrato quando ele é o alvo da operação, e não quem a pediu, como em uma consulta à conta de outra pessoa.
    - Uma escrita que causaria problema se fosse repetida, como criar o mesmo registro duas vezes, exige o cabeçalho `Idempotency-Key`.
    - **Documentação OpenAPI:** gerada pelo starter, sem configuração no serviço. Com o profile `dev`, a especificação de cada versão da API fica em `/<service>/docs/openapi/v<N>` e o Swagger UI em `/<service>/docs/swagger-ui`, com os escopos do `@RequireScope` em cada operação. Sem o profile `dev`, esses caminhos não existem. Um serviço com mais de uma versão da API declara as versões em `minerva.openapi.api-versions` (padrão `v1`).
        - As rotas `/internal/` ficam fora da especificação.
        - As chamadas feitas pelo Swagger UI passam pelo `gateway` e exigem o token, informado em "Authorize".
        - Os escopos também são publicados na extensão `x-required-scopes`, sem anotação manual.
        - O README de cada serviço mantém a tabela "Endpoints e escopos", com o link para o Swagger UI, porque ele não está acessível no GitHub.

O porquê do versionamento está na [ADR-0006](../architecture/adrs/0006-hybrid-communication.md); a documentação OpenAPI, na [ADR-0012](../architecture/adrs/0012-openapi-documentation.md).

---

## 12. Erros RFC 9457 { #erros-rfc-9457 }

!!! info "Decisão"
    - Respostas de erro usam `application/problem+json` (RFC 9457), montadas com `ProblemDetails.of(...)` do `minerva-service-starter`.
    - O `DefaultProblemExceptionHandler` do starter (`@Order(Ordered.HIGHEST_PRECEDENCE + 100)`) trata os erros transversais.
    - Exceções de domínio estendem o `DomainException` do starter e são convertidas pelo próprio `DefaultProblemExceptionHandler`; um handler próprio do serviço só existe para exceções que não são de domínio e usa `@Order(Ordered.HIGHEST_PRECEDENCE)` para ter precedência.
    - Respostas `500` nunca expõem detalhes internos nem *stacktrace*.
    - **Dependência fora do ar:** quando o serviço não consegue concluir a operação porque algo de que ele depende está fora do ar, como o banco, a mensageria ou outro serviço, a resposta é `503` com o `type` `service-unavailable`, e pede para tentar mais tarde.
    - **Dependência que não respondeu a tempo:** quando a conexão foi feita e o tempo de leitura acabou, a resposta é `504` com o `type` `gateway-timeout`. A operação pode ter sido concluída, então a mensagem pede para conferir antes de repetir. A exceção é a publicação de uma mensagem, que responde `503` quando não é confirmada a tempo ([Mensageria](messaging.md#publicacao)).
    - **Tratamento pelo starter:** o `minerva-service-starter` converte sozinho em `503` a falha de conexão, e em `504` o fim do tempo de leitura, tanto no banco quanto em uma chamada HTTP. As migrations não têm limite de tempo, para que uma migration longa não seja interrompida durante a implantação. O serviço só lança a `ServiceUnavailableException` do starter quando a falha não chega como uma dessas, como na verificação da mensageria.
    - **Encaminhamento do `gateway`:** as mesmas respostas valem quando o serviço de destino está fora do ar ou não responde a tempo, inclusive o `auth-service`.
    - **Exceção para a identidade:** qualquer falha na comunicação do `auth-service` com o provedor de identidade, ou nas consultas que o próprio `gateway` faz ao `auth-service`, responde `502` com o `type` `identity-provider-error`, e não os tipos acima ([Autenticação e Autorização](../architecture/auth-flow.md#respostas-de-erro)).

### Erros respondidos em chamadas HTTP { #erros-em-chamadas }

!!! info "Decisão"
    - **Erro de outro serviço do Minerva é propagado:** o que o serviço não tratar chega a quem fez a requisição com o mesmo `status`, `type`, `title`, `detail` e `errors`, qualquer que seja o status. O serviço dono do erro sabe o que aconteceu, e trocá-lo por um `500` perderia essa informação.
        - O `instance` é a rota que o usuário chamou, para não expor a rota interna.
        - O `401` não é exceção: entre serviços, ele só acontece se a identidade não foi repassada, o que é um erro de implementação a corrigir, e não a esconder.
        - O serviço que não quer expor o erro o trata, com uma exceção própria ou com a resposta genérica oferecida pelo starter: `502` com o `type` `bad-gateway`, e o original só no log.
    - **Erro de sistema externo é convertido:** o serviço que se conecta com um sistema fora do Minerva converte os erros relevantes dele em exceções próprias, com `type` e `detail` do Minerva. Por exemplo, o `auth-service` converte o conflito do provedor de identidade em `user-already-exists`.
    - **Último recurso:** o erro externo que ninguém converteu e o erro interno que não veio em `application/problem+json` respondem `502` com o `type` `bad-gateway`. O status e o corpo originais vão só para o log.

---

## 13. Exceções Semânticas de Domínio { #excecoes-de-dominio }

!!! info "Decisão"
    - **Modelo compacto:** uma exceção por categoria HTTP em cada domínio (ex.: `<Domain>NotFoundException` → `404`, `<Domain>ConflictException` → `409`), em vez de exceções genéricas ou de uma classe por caso.
    - **Forma da exceção:**
        - estende o `DomainException` do `minerva-service-starter`, passando `status`, `type`, `title` e `detail` ao construtor;
        - tem construtor privado;
        - é criada apenas por fábricas estáticas nomeadas pelo caso (ex.: `person(id)`, `personAlreadyExists(cpf)`).
    - **`type` e `detail`:** `type` em *slug* kebab-case (`<recurso>-not-found`, `<recurso>-already-exists`, `<recurso>-in-use`); `detail` traz o dado dinâmico relevante (id, código).
    - **Sem handler por serviço:** o `DefaultProblemExceptionHandler` do starter converte toda `DomainException` com `ProblemDetails.of(status, type, title, detail)`.
    - **Fallback de integridade:** o `DataIntegrityProblemExceptionHandler` do starter, registrado quando o serviço tem `spring-tx`, converte `DataIntegrityViolationException` em `409` com `type` `conflict` genérico, sem vazar nomes de *constraints*.

---

## 14. Paginação { #paginacao }

!!! info "Decisão"
    - Índice `0`-based: `page >= 0` (padrão `0`).
    - `size` entre `1` e `100` (padrão `20`).
    - Entrada com o `PageQuery` do starter: o controller recebe `@Valid PageQuery`, que aplica os padrões e os limites acima, e o `Service` o converte com `toPageable(Sort)`.
    - Resposta no envelope `PageResponse<T>` (`content`, `page`, `size`, `totalElements`, `totalPages`).
    - **Filtros de listagem com vários valores:**
        - **Formato:** o parâmetro de query se repete com o nome no singular (ex.: `?labelId=1&labelId=2`), que é o formato padrão de lista em query do OpenAPI (`style: form`, `explode: true`). Um único valor continua válido. O controller recebe `@RequestParam(name = "labelId", required = false) Set<Long> labelIds`.
        - **Semântica:** os valores do mesmo filtro combinam com "E", como já acontece entre filtros diferentes. Por exemplo, com dois rótulos, a listagem devolve apenas os itens que têm os dois.
        - **Consulta:** cada valor vira uma condição `EXISTS` própria, sem `join` na consulta principal. Assim não há linhas duplicadas e a contagem da paginação continua correta.

A convenção é da [ADR-0006](../architecture/adrs/0006-hybrid-communication.md). A conversão para índices `1`-based de interface é feita apenas no frontend ([Contratos Frontend](../architecture/frontend-contracts.md), seção 4).

---

## 15. Health Check { #health-check }

!!! info "Decisão"
    - Todo serviço expõe `GET /<service>/health`, público no `gateway`.
    - A resposta usa o `HealthResponse` do starter: `200` com `UP`, ou `503` com `DEGRADED` e o mapa de dependências. A mensageria não entra no mapa ([Mensageria](messaging.md#observabilidade)).
    - A resposta nunca expõe variáveis de ambiente.

---

## 16. Borda Única, Identidade e RBAC { #borda-identidade-rbac }

!!! info "Decisão"
    - **Borda única:** todo tráfego externo passa pelo `edge` (`:8080`). Nenhum serviço publica porta; no compose local, só o banco de dados publica a própria porta, para acesso direto. O `edge` encaminha as rotas do provedor de identidade a ele e as rotas de API ao `gateway`, que:
        - encaminha `/<service>/**` aos serviços da lista recebida por variáveis de ambiente, sem nenhum serviço escrito no código;
        - remove os cabeçalhos `X-User-*` e `X-Account-Type` enviados pelo cliente, antes de qualquer outra etapa;
        - bloqueia rotas `/internal/` com `403`;
        - valida o JWT RS256 via JWKS em cache;
        - aplica a política de acesso publicada pelo serviço, verificando os escopos (permissões e perfis em cache na memória por 60 s);
        - injeta `X-User-Profiles` com os perfis do usuário.
    - **Serviço de domínio:** é cadastrado no provedor de identidade com as próprias permissões, no formato `<serviço>:<recurso>:<ação>` ou `<serviço>:<ação>`. Como o cadastro é modelado está na [ADR-0015](../architecture/adrs/0015-identity-provider.md), e como uma permissão nova chega às instalações, em [Ambientes](../devops/environments.md#atualizar-identidade).
        - O acesso é [declarado no `Controller`](#declarar-o-acesso). O starter publica a regra de todos os endpoints em `GET /<service>/internal/access-policy`, e o `gateway` as aplica. Uma rota fora da política recebe `404` no `gateway`.
        - Depois de um deploy, um endpoint novo ou com regra nova só passa a valer quando o `gateway` renova a política, o que pode ser forçado por `POST /gateway/v1/access-policies/refresh`, com o escopo `gateway:access-policies:refresh`.
        - O serviço não verifica permissão. Os perfis (`RequestContext.profiles()`) servem só para personalizar a informação de acordo com a regra de negócio. Casos como "ver os próprios dados" e "ver os dados de qualquer pessoa" são endpoints com permissões diferentes.
    - **Constantes de escopo:** cada serviço declara os seus escopos em uma única classe `<Servico>Scopes` (`final`, com construtor privado, no pacote raiz ao lado do `<Servico>Application`). O `@RequireScope` e os testes usam essas constantes, nunca o escopo escrito como texto. A estrutura espelha a string do escopo:
        - escopo do serviço inteiro é uma constante direta (ex.: `PeopleScopes.READ = "people:read"`, usado como `@RequireScope(PeopleScopes.READ)`);
        - escopo de um recurso fica em uma classe aninhada com o nome do recurso (ex.: `PeopleScopes.Affiliations.READ = "people:affiliations:read"`).
    - **Bootstrap do frontend:** `GET /auth/v1/me` agrega o perfil básico da conta e as permissões efetivas de todos os serviços, sem inflar o JWT externo.

### Declarar o acesso { #declarar-o-acesso }

O acesso é declarado no `Controller`. Um endpoint sem anotação exige só o login. Uma rota protegida informa as permissões no formato `<servico>:<recurso>:<acao>` ou `<servico>:<acao>`:

```java
@PostMapping("/users")
@RequireScope("auth:users:write")
public ResponseEntity<CreatedUserResponse> createUser(
        @Valid @RequestBody CreateUserRequest request) {
    // ...
}
```

Uma rota pública usa `@PublicEndpoint`:

```java
@PostMapping("/login")
@PublicEndpoint
public TokenResponse login(@Valid @RequestBody LoginRequest request) {
    // ...
}
```

- Quando múltiplos escopos são informados em `@RequireScope({"a", "b"})`, o usuário precisa possuir **todos** os escopos listados.
- Se `@RequireScope` estiver presente na classe e também no método, os escopos exigidos são combinados.
- O starter publica essas declarações na política de acesso do serviço. Quem verifica os escopos é o `gateway`, que responde `403 Forbidden` em RFC 9457 antes de a requisição chegar ao serviço.
- O starter marca como públicas, sem anotação no serviço, a rota `GET /<service>/health` e, com o profile `dev`, os caminhos de documentação.

### Usar o contexto do usuário { #contexto-do-usuario }

O `minerva-service-starter` resolve o contexto a partir dos cabeçalhos enviados pelo `gateway` e repassados entre os serviços, sem que o serviço precise conhecer JWT, JWKS ou o provedor de identidade.

Para regras de tipo de conta (`STUDENT` / `STAFF`), posse de recurso ou personalização por perfil, o controller recebe o `RequestContext`:

```java
@GetMapping("/me")
public MeResponse me(RequestContext context) {
    // context.userId(), context.userEmail(), context.accountType(), context.profiles()
}
```

- Os perfis servem para personalizar a informação de acordo com a regra de negócio, nunca para autorizar o acesso a um endpoint. Nas rotas autenticadas, o `gateway` sempre envia `X-User-Profiles`, vazio quando o usuário não tem perfil.
- O identificador, o e-mail e os perfis são obrigatórios: toda conta tem identificador e e-mail, e os perfis chegam como lista, vazia quando o usuário não tem nenhum. Se o serviço acessar um desses dados e ele não estiver disponível (por exemplo, rodando sem o `gateway` para injetar os cabeçalhos), o acesso falha com `401 Unauthorized`, em vez de assumir um valor padrão.
- O tipo de conta é opcional, porque nem toda conta o tem (por exemplo, uma conta técnica). Ele chega vazio (`Optional`) quando o token não o traz, e o serviço decide o que fazer nesse caso.

O fluxo completo está em [Autenticação e Autorização](../architecture/auth-flow.md); o modelo de identidade e RBAC, na [ADR-0009](../architecture/adrs/0009-identity-and-rbac.md); a relação entre o `gateway` e os serviços, na [ADR-0013](../architecture/adrs/0013-edge-authentication-and-authorization.md).

---

## 17. Observabilidade { #observabilidade }

!!! info "Decisão"
    - O `minerva-service-starter` exporta telemetria via OTLP e registra os filtros `RequestIdFilter` e `UserIdFilter`, que levam o `X-Request-Id` e o `X-User-Id` aos logs e aos spans.
    - Todo client HTTP anexa o `ObservationRegistry` para propagar o cabeçalho W3C `traceparent`, e o client interno também repassa o `X-Request-Id` da requisição em andamento. As [bases do starter](#contratos-http) já fazem os dois.
    - A stack de observabilidade sobe sob demanda com `--profile observability`, sem expor porta no host. Os painéis são acessados apenas via `edge`, em `/grafana/`, com SSO estrito no provedor de identidade, e só os da pasta `Minerva-Scholar` são carregados.

Detalhes de configuração, correlação e dashboards estão em [Observabilidade](../devops/observability.md).

---

## 18. Testes { #testes }

!!! info "Decisão"
    - **Constantes nomeadas:** valores reutilizados ficam em constantes (`private static final ...`) em vez de literais espalhados.
    - **Testes de integração por controller:**
        - ficam no subpacote `integration/`, com um arquivo por controller (`<Recurso>ControllerIntegrationTest`);
        - herdam de uma classe base abstrata do serviço (`Abstract<Servico>IntegrationTest`), que estende o `AbstractPostgresIntegrationTest` do starter (`@SpringBootTest`, `@AutoConfigureMockMvc` e um único container `postgres:17-alpine` estático e compartilhado);
        - limpam o banco em `@BeforeEach` na classe base do serviço;
        - nas rotas autenticadas, enviam os cabeçalhos do auxiliar `authenticatedHeaders` do starter, que reproduz o que o `gateway` envia.
    - **Autorização:** o serviço não testa a própria política de acesso nem respostas `403` por escopo. As anotações são a única fonte da verdade das regras, e quem as aplica é o `gateway` ([ADR-0013](../architecture/adrs/0013-edge-authentication-and-authorization.md)).
    - **Exceções de domínio:** os testes de integração do controller cobrem `status`, `type`, `title` e `detail` de cada caso de erro.
    - **Asserções de erro RFC 9457:**
        - usam `ProblemResultMatchers.problem(status, type[, detailFragment])` do starter, que valida `status`, `Content-Type` (`application/problem+json`) e `type` exato;
        - verificam que `detail` traz os dados dinâmicos esperados (ex.: ids), sem acoplar o teste à frase literal;
        - garantem que respostas `500` não vazam dados internos.

---

## 19. Verificação e CI { #verificacao-e-ci }

Os pipelines de CI e de release dos repositórios backend estão descritos em [CI/CD](../devops/ci-cd.md).
