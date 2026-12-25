# Como Contribuir para a Documentação

Este guia define as regras, convenções e o fluxo de trabalho para escrever e manter a documentação do projeto **Minerva**.

---

## 1. Princípios de Escrita

!!! info "Decisão"
    Toda página da documentação segue as seguintes regras permanentes:

    1. **Simples, direta e concisa, mas completa:** vá direto ao ponto sem omitir pré-requisitos, comandos ou restrições importantes. Evite adjetivos vagos e texto de preenchimento.
    2. **Orientada a fatos:** documente o que foi decidido e o que foi medido. Nunca invente métricas, benchmarks ou resultados: toda medição precisa ser reprodutível.
    3. **Decisões e padrões, não o estado da implementação:** a documentação descreve o que foi decidido, sem avisar o que já foi ou ainda não foi implementado. Deixe claro o que é **Decisão** e o que está **Em aberto** (aguardando definição).
    4. **Idioma:** texto em **português do Brasil (`pt-BR`, com acentuação correta)**; nomes de arquivos, diretórios, identificadores, comandos e trechos de código sempre em **inglês**.
    5. **Apenas artefatos versionados:** nunca referencie arquivos locais que não estejam versionados no repositório.
    6. **Estrutura com baixo custo de manutenção:** ao documentar organização, indique apenas onde fica cada coisa (responsabilidade por diretório ou ponto de entrada), sem listar posição e conteúdo de cada arquivo individual.
    7. **Tudo registrado em Markdown:** todo padrão, convenção ou decisão acordada é registrado em um arquivo `.md` versionado, no local definido em [Onde Documentar Cada Coisa](#4-onde-documentar-cada-coisa).
    8. **O padrão, não todos os casos:** a documentação descreve o padrão, com exemplos, e não lista todos os casos que o seguem. Ela não precisa ser exaustiva, mas nunca pode afirmar algo falso. Assim, adicionar algo novo que segue o padrão (um serviço, uma rota, um componente) não exige atualizar a documentação.
    9. **Comportamentos e padrões, não componentes:** a documentação define como o sistema e a interface se comportam e os padrões que o código segue, e não quais componentes, *inputs* ou variantes usar. Qual peça de uma biblioteca implementa cada comportamento fica na documentação da própria biblioteca (por exemplo, o Storybook da `@minerva-scholar/ui`).
    10. **Exemplos com módulos transversais:** os exemplos usam `people`, `auth` ou `gateway`, que todos os times conhecem. Outro módulo só aparece quando nenhum dos três serve para explicar o assunto.
    11. **Arquitetura independente dos domínios:** as páginas de Arquitetura descrevem o que vale para qualquer serviço e só citam pelo nome os transversais, como `people`, `auth`, `gateway` e `notification`. Os domínios de negócio são apresentados no [Início](../index.md#dominios-de-negocio).
    12. **Ferramentas trocáveis pela função:** o provedor de identidade e a mensageria podem ser trocados, por isso só as ADRs citam a ferramenta pelo nome: a [ADR-0015](../architecture/adrs/0015-identity-provider.md) e a [ADR-0006](../architecture/adrs/0006-hybrid-communication.md). O restante da documentação fala em "provedor de identidade" e em "mensageria", e o histórico de revisões das ADRs mantém os nomes.

---

## 2. Como Declarar Decisões e Pontos em Aberto

Use rótulos explícitos (via *admonitions* do Zensical ou marcação em negrito) para separar o que está decidido do que ainda aguarda definição:

| Classificação | Quando usar | Bloco sugerido |
| --- | --- | --- |
| **Decisão** | Regra acordada, padrão técnico ou escolha arquitetural vigente. | `!!! info "Decisão"` |
| **Em aberto** | Ponto conhecido que ainda aguarda escolha ou validação. | `!!! question "Em aberto"` |

Exemplo de uso em Markdown:

```markdown
!!! info "Decisão"
    O gerador de documentação oficial do projeto é o Zensical.
```

---

## 3. Estrutura e Organização

!!! info "Decisão"
    Todo conteúdo publicado reside em `docs/` e é exposto na navegação via `zensical.toml`.

- **Caminhos e arquivos:** use inglês em `kebab-case` (ex.: `docs/contributing/documentation.md`, `docs/architecture/data-model.md`).
- **Títulos e navegação:** use `pt-BR` nos cabeçalhos (`# ...`) e nos rótulos de `nav` em `zensical.toml`.
- **Inclusão na navegação:** ao criar uma página nova, registre-a no bloco `nav` de `zensical.toml` para que apareça no menu lateral.
- **Diretórios gerados:** nunca versione `site/` nem `.cache/` (ambos já constam no `.gitignore`).

---

## 4. Onde Documentar Cada Coisa

!!! info "Decisão"
    Cada regra tem um único lugar. Quando outro documento precisa dela, ele aponta para esse lugar em vez de copiar o texto.

    O que separa Arquitetura de Engenharia é o objetivo de quem lê:

    - **Arquitetura:** para entender o sistema. Como ele é dividido, como as partes conversam e por quê.
    - **Engenharia:** para construir. As regras que alguém segue ao escrever código ou ao usar um serviço transversal.

    Quando um assunto tem os dois lados, o fluxo fica em Arquitetura e as regras de uso ficam em Engenharia, com um link entre as páginas.

    | Conteúdo | Onde fica |
    | --- | --- |
    | Decisões arquiteturais e seu porquê, sem o como aplicá-las | [ADRs](../architecture/adrs/index.md) em `docs/architecture/adrs/` deste site |
    | Domínios de negócio e as dependências entre eles | [Início](../index.md) deste site |
    | Divisão do sistema e fluxos entre serviços e entre aplicações web | Páginas de `docs/architecture/` deste site |
    | Serviços transversais, usados pelos demais (ex.: `auth`): o que fazem e como usá-los | Páginas de `docs/engineering/services/` deste site. Os serviços de domínio não têm página |
    | Contrato das mensagens de um tópico | Repositório do serviço dono do contrato |
    | Regras de código válidas para vários repositórios | Páginas de Engenharia ([Backend](../engineering/backend.md), [Frontend](../engineering/frontend.md) e [Mensageria](../engineering/messaging.md)) |
    | Fluxo de Git, CI/CD e documentação | Páginas de `docs/contributing/` e `docs/devops/` deste site |
    | Regras de negócio de um serviço | [Página de regras](../engineering/backend.md#regras-de-negocio) do repositório do próprio serviço |
    | Como adaptar o Minerva a uma instituição | [Customização](../engineering/customization.md) |
    | Regras de código e testes específicas de um repositório | `docs/CONTRIBUTING.md` do próprio repositório, que aponta para as páginas de Engenharia nas regras comuns |
    | O que o repositório é, como executá-lo e onde fica cada coisa | `README.md` do próprio repositório |

### Documentação nos repositórios

!!! info "Decisão"
    - O `README.md` descreve o repositório e não cita ADRs diretamente: as decisões ficam neste site.
    - O `docs/CONTRIBUTING.md` contém apenas o que é específico daquele repositório. Um repositório sem regras específicas não precisa ter o arquivo.

---

## 5. Recursos de Markdown Disponíveis

As extensões abaixo estão habilitadas em `zensical.toml` e podem ser usadas diretamente:

- **Admonitions e blocos expansíveis:** `!!! tipo "Título"` e `??? tipo "Título"` (`admonition`, `pymdownx.details`).
- **Diagramas Mermaid:** blocos cercados com ```` ```mermaid ```` (`pymdownx.superfences`).
- **Abas de conteúdo:** `=== "Aba 1"` (`pymdownx.tabbed`).
- **Código com destaque e cópia:** blocos com linguagem declarada, numeração de linhas e botão de cópia (`pymdownx.highlight`).
- **Tabelas, listas de tarefas e notas de rodapé:** `tables`, `pymdownx.tasklist`, `footnotes`.
- **Fórmulas matemáticas:** sintaxe LaTeX via `pymdownx.arithmatex`.

!!! warning "Listas aninhadas: 4 espaços por nível"
    O gerador do site só reconhece uma sublista com **4 espaços** a mais que o item acima dela. Com 2 ou 3, os itens aparecem no mesmo nível, embora a prévia do editor mostre a sublista. Dentro de um admonition (`!!! info`), o conteúdo já começa com 4 espaços, então a sublista precisa de **8**.

---

## 6. Ambiente Local e Validação

O projeto usa `zensical==0.1.3` sobre Python `>= 3.12`. O `pyproject.toml` está compatível tanto com `python -m zensical` quanto com `uv run zensical`.

Execute os comandos na raiz de `platform-docs/`:

=== "Python"

    ```bash
    # Visualização local com live reload
    python -m zensical serve

    # Build estático limpo
    python -m zensical build --clean
    ```

=== "uv"

    ```bash
    # Visualização local com live reload
    uv run zensical serve

    # Build estático limpo
    uv run zensical build --clean
    ```

!!! info "Decisão"
    Nenhuma alteração de documentação deve ser commitada sem passar em `zensical build --clean` sem erros ou avisos de links/configuração.

---

## 7. Fluxo de Contribuição e Git

!!! info "Decisão"
    Toda contribuição segue os padrões de controle de versão do projeto ([Gitflow e PRs](gitflow.md)):

    - **Commits atômicos e compiláveis:** cada commit representa uma única mudança coesa e deixa o site compilável por si só.
    - **Conventional Commits com contexto (em `pt-BR`):** use os tipos definidos em [Gitflow e PRs](gitflow.md) (na documentação, normalmente `docs:`) com **título e corpo em português do Brasil (`pt-BR`, com acentos)**, descrevendo **o que** mudou e **por quê**.

### Checklist antes do commit

- [ ] Texto direto, conciso, em `pt-BR` corretamente acentuado.
- [ ] Decisões e pontos em aberto explicitamente marcados.
- [ ] Novos arquivos registrados em `nav` no `zensical.toml`.
- [ ] `python -m zensical build --clean` executado sem erros.
- [ ] Nenhum arquivo de `site/` ou `.cache/` incluído no staging.
