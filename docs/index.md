# Minerva

O **Minerva-Scholar** é um ERP acadêmico modular, dividido em domínios de negócio que evoluem de forma independente.

---

## Domínios de Negócio { #dominios-de-negocio }

Cada domínio é um serviço com schema próprio no banco de dados. O `people` é também um serviço transversal, porque os outros o consultam.

| Schema (banco em `pt-BR`) | Nome técnico (`en`) | Responsabilidade principal |
| --- | --- | --- |
| `pessoas` | `people` | Identidade cadastral das pessoas, vínculos institucionais e a tabela de contas mantida pelo `auth` (sem credenciais de acesso). |
| `docencia` | `faculty` | Representação acadêmica e regras específicas de atuação docente. |
| `academico` | `academic` | Programas, cursos, currículos, séries, disciplinas, turmas, horários recorrentes e alocações planejadas. |
| `matriculas` | `enrollment` | Vínculo acadêmico do aluno com programas, currículos e turmas. |
| `agenda_academica` | `academic-schedule` | Ocorrências concretas das atividades, ajustes operacionais do dia a dia e controle de presença. |
| `espacos` | `spaces` | Inventário e classificação de espaços físicos (edifícios, andares, salas e rótulos). |
| `reservas` | `booking` | Solicitação, aprovação e utilização de espaços (incluindo vínculo com ocorrências acadêmicas). |

O repositório, o pacote e as rotas de cada domínio seguem do nome técnico, conforme a [ADR-0008](architecture/adrs/0008-naming-and-repository-layout.md).

### Dependências entre os domínios

As setas partem do domínio de que os outros dependem. São dependências lógicas, sem ciclos: como os serviços se integram está na [Visão Geral da Arquitetura](architecture/overview.md).

```mermaid
flowchart LR
    pessoas[pessoas]
    docencia[docencia]
    academico[academico]
    matriculas[matriculas]
    agenda[agenda_academica]
    espacos[espacos]
    reservas[reservas]

    pessoas --> docencia
    pessoas --> matriculas
    pessoas --> reservas

    docencia --> academico
    docencia --> agenda

    academico --> matriculas
    academico --> agenda

    matriculas --> agenda
    agenda --> reservas
    espacos --> reservas
```
