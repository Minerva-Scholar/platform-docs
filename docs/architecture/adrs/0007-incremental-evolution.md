# ADR-0007: Evolução Incremental (*Measure First*)

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

O Minerva-Scholar possui 7 domínios de negócio além da camada de borda (`edge`, `gateway`, `auth`). Criar todos os serviços e toda a infraestrutura distribuída (cache, mensageria, orquestração avançada) de uma única vez aumenta o risco, o retrabalho e o custo de manutenção inicial.

## Decisão

!!! info "Decisão"
    A construção do sistema segue uma **evolução incremental por fatias verticais**, guiada pelo princípio *Measure first*:

    - Os serviços de domínio são construídos aos poucos, um conjunto coeso por vez.
    - Componentes adicionais de infraestrutura (como cache Redis, mensageria Kafka e ajustes de escala) são introduzidos sob demanda, quando um requisito funcional ou uma medição de carga justificar.

## Consequências

- **Positivas:** reduz complexidade inicial, entrega valor funcional mais cedo e fundamenta cada adição de infraestrutura em evidência prática.
- **Negativas:** exige manter contratos claros para que serviços adicionados posteriormente se integrem sem retrabalho estrutural.

## Pontos em Aberto

!!! question "Em aberto"
    A ordem de implementação dos serviços e o escopo da primeira fatia vertical ainda não foram definidos.
