# ADR-0016: Modelo de Instalação e Customização

- **Status:** Aceito
- **Data:** 2026-12-23

## Contexto

Os dados de um ERP acadêmico são sensíveis, e cada instituição de ensino precisa adaptá-lo muito às próprias regras. Algumas querem usar o Minerva inteiro. Outras já têm sistemas próprios e querem só alguns serviços, ou os serviços com outro frontend. Faltava definir como o Minerva atende várias instituições e até onde cada uma pode mudá-lo sem deixar de receber as atualizações.

## Decisão

!!! info "Decisão"
    ### 1. Uma instalação por instituição

    - O Minerva é uma base que cada instituição adapta. Cada uma tem a própria instalação, com banco, usuários e configuração separados.
    - Nenhum serviço identifica a instituição: dentro de uma instalação só existe uma.
    - **Alternativa descartada:** uma instalação única para várias instituições (*multi-tenant*). Toda tabela, consulta, mensagem e configuração precisaria separar as instituições, um filtro esquecido exporia os dados de uma a outra, e a customização de uma afetaria as demais.

    ### 2. Base mínima e partes trocáveis

    - `gateway`, `auth` e `people` existem em toda instalação. Os outros serviços são opcionais ou podem ser trocados.
    - As partes se ligam por contrato, que é uma API ou uma mensagem. O que não é obrigatório pode ser trocado por outra peça que cumpra o mesmo contrato.
    - As ferramentas de mensageria e de identidade são recomendadas, e não obrigatórias. Cada uma fica atrás de um único ponto do código, para poder ser trocada ([ADR-0006](0006-hybrid-communication.md) e [ADR-0015](0015-identity-provider.md)).
    - **Banco de dados e mensageria são de quem instala:** guardam dados e, em produção, precisam de réplicas. As instituições costumam ter os próprios servidores, então o Minerva só recebe o endereço deles.
    - **O sistema de pessoas da instituição alimenta o `people`:** ele continua sendo a fonte, e um adaptador copia os dados. Substituir o `people` foi descartado, porque cada instituição teria de reproduzir tudo o que os outros serviços esperam dele.

    ### 3. Hospedagem de várias instalações

    - As instalações de instituições diferentes podem ser hospedadas juntas, atrás de uma entrada comum que as distingue pelo endereço.
    - **Isolamento obrigatório:** cada instalação tem os próprios usuários, emissor e chaves de token, e banco, tópicos e credenciais próprios. Compartilhar ou não os servidores é escolha de quem hospeda.
    - **O endereço não dá acesso:** ele só escolhe o destino. Quem protege os dados é o isolamento, porque o token de uma instalação não vale em outra.
    - **Alternativas descartadas:** um cabeçalho enviado pelo navegador, que não existe quando a página é aberta, e um endereço único com a escolha da instituição, que misturaria as sessões de todas.

    ### 4. Customizar sem perder as atualizações

    - As formas suportadas são configurar, acrescentar e substituir. Elas dependem só dos contratos, que por isso são um compromisso do Minerva.
    - Alterar o código é possível, em um fork do serviço a ser alterado. Uma mudança útil a várias instituições vira configuração no Minerva.
    - Toda regra de negócio é documentada, com prós e contras, e fica isolada atrás de uma interface própria. As que costumam variar entre instituições são configuráveis. Assim o fork é raro, consciente e fácil de atualizar.
    - **Alternativa descartada:** ter o fork como caminho normal. Cada instituição logo teria um sistema diferente, sem receber correções, inclusive as de segurança.

O que compõe uma instalação está em [Instalação e Hospedagem](../installation.md), e como adaptá-la, em [Customização](../../engineering/customization.md).

## Consequências

- **Positivas:**
    - os dados de uma instituição ficam isolados sem depender do código dos serviços;
    - cada instituição atualiza no próprio ritmo e adota só o que precisa;
    - os serviços ficam mais simples, porque não tratam várias instituições.
- **Negativas:**
    - cada instituição é mais uma instalação para manter e atualizar;
    - os contratos não podem mudar livremente: uma mudança incompatível exige uma versão nova e um prazo de adaptação;
    - as regras de negócio dão mais trabalho para escrever, por causa da documentação e do isolamento;
    - com um sistema de pessoas externo, os dados ficam em dois lugares e podem demorar a se atualizar.
