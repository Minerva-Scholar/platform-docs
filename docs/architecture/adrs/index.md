# Architecture Decision Records (ADRs)

Os **ADRs** registram decisões arquiteturais relevantes do projeto **Minerva-Scholar**, com seu contexto, a escolha feita e suas consequências.

!!! info "Decisão"
    - **O que entra:** o contexto, a escolha, o porquê, as alternativas descartadas e as consequências.
    - **O que não entra:** como aplicar a decisão (nomes, formatos, valores, rotas, passo a passo). Isso fica nos guias, e a ADR aponta para eles. Na dúvida, a pergunta é: *se isto mudar, mudamos de ideia ou só ajustamos um detalhe?*
    - **Padrões e exceções, não o que deriva deles:** uma ADR nunca precisa mudar porque surgiu um serviço, um repositório ou um tópico novo que segue o padrão.
    - **Revisões:** a ADR só muda quando a decisão muda, com uma entrada no **sumário de revisões** no topo do documento, da mais recente para a mais antiga. Uma ADR nova é criada apenas para um assunto novo ou uma substituição estrutural.

## Índice de ADRs

| Código | Título | Status |
| --- | --- | --- |
| [ADR-0001](0001-database-code-language-boundary.md) | Fronteira de idioma entre banco (`pt-BR`) e código (`en`) | Aceito |
| [ADR-0002](0002-multi-repo-submodules.md) | Topologia multi-repo com Git submodules | Aceito |
| [ADR-0003](0003-domain-boundaries-and-auth-split.md) | Separação de `auth`/`pessoas` e 7 domínios de negócio | Aceito |
| [ADR-0004](0004-schema-per-service.md) | Isolamento estrito de dados (um schema por serviço) | Aceito |
| [ADR-0005](0005-technology-stack.md) | Stack tecnológica | Aceito |
| [ADR-0006](0006-hybrid-communication.md) | Comunicação híbrida (síncrona e assíncrona) | Aceito |
| [ADR-0007](0007-incremental-evolution.md) | Evolução incremental (*Measure first*) | Aceito |
| [ADR-0008](0008-naming-and-repository-layout.md) | Nomenclatura de repositórios, serviços e pacotes | Aceito |
| [ADR-0009](0009-identity-and-rbac.md) | Modelo de identidade e RBAC | Aceito |
| [ADR-0010](0010-frontend-architecture-and-design-system.md) | Arquitetura frontend (Micro Frontends) e Design System | Aceito |
| [ADR-0011](0011-layering-and-dependency-direction.md) | Hierarquia de camadas e direção de dependências | Aceito |
| [ADR-0012](0012-openapi-documentation.md) | Documentação de API com OpenAPI | Aceito |
| [ADR-0013](0013-edge-authentication-and-authorization.md) | Autenticação e autorização na borda | Aceito |
| [ADR-0014](0014-email-delivery.md) | Envio de e-mails | Aceito |
| [ADR-0015](0015-identity-provider.md) | Provedor de identidade | Aceito |
| [ADR-0016](0016-installation-and-customization.md) | Modelo de instalação e customização | Aceito |
