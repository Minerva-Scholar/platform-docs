# ADR-0007: Evolução Incremental (*Measure First*)

- **Status:** Aceito
- **Data:** 2026-11-27

## Contexto

O Minerva-Scholar possui vários domínios de negócio além da camada de borda (`edge`, `gateway`, `auth`). Introduzir todos os serviços e toda a infraestrutura distribuída de uma única vez aumenta o risco, o retrabalho e o custo de manutenção inicial.

## Decisão

!!! info "Decisão"
    A arquitetura evolui de forma **incremental**, guiada pelo princípio *Measure first*:

    - Serviços de domínio entram gradualmente em fatias verticais.
    - Componentes adicionais de infraestrutura (como um cache compartilhado e a mensageria) são introduzidos sob demanda, quando um requisito funcional ou uma medição justificar.

## Consequências

- **Positivas:** reduz complexidade inicial, entrega valor funcional mais cedo e fundamenta cada adição de infraestrutura em necessidade concreta.
- **Negativas:** exige manter contratos claros para que serviços e componentes adicionados posteriormente se integrem sem retrabalho estrutural.
