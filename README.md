# AI RAOS — Remote Assistance Operational System

Projeto da disciplina **Desenvolvimento de Aplicações Web Low Code** (UNIFECAF).

> Em desenvolvimento. Este README descreve o estado em 23/12/2026.

## Problema

Pedidos, prazos e comprovantes ficam espalhados em mensagens e anotações. Isso causa esquecimento, atraso e falta de acompanhamento.

O público são brasileiros que moram no Japão, a maioria trabalhadores de fábrica.

## Solução

Um serviço de assistente pessoal remoto: um só lugar para pedir o serviço, acompanhar o andamento e receber avisos.

Serviços: agendamento de consultas e exames, organização financeira doméstica, compras e entregas, burocracias, agenda e lembretes.

## Funcionalidades

| Funcionalidade | Situação |
|---|---|
| Login e perfis (cliente, assistente, gestor, administrador) | Publicado, a testar |
| Modelo de dados, regras de negócio e ações do serviço | Publicado, a testar |
| Início do cliente e nova solicitação | Publicado, a testar |
| Cadastro de cliente e assistente | Publicado, a testar |
| Detalhe da solicitação, comentários e anexos | Publicado, a testar |
| Painel do assistente | Publicado, a testar |
| Painel do gestor com indicadores | A fazer |
| Agenda com componente do Forge (calendário) | A fazer |

## Arquitetura

Arquitetura em camadas (Canvas) no OutSystems Developer Cloud (ODC).

| Camada | Aplicação | Conteúdo |
|---|---|---|
| Interface | `AIRAOS` | Telas de cada perfil, tema e login |
| Core | `AIRAOS_Core` | Entidades, listas fixas, *service actions* e timers |
| Foundation | Componentes reutilizáveis | OutSystems UI, gráficos e componentes do Forge |

A interface lê as entidades do Core; toda gravação passa por *service actions*, que aplicam as regras de negócio.

## Regras principais

- Um só tipo de registro, a **Solicitação**, para todos os serviços.
- A prioridade é definida automaticamente pelo prazo.
- Solicitações são canceladas, nunca apagadas.
- O cliente vê apenas os próprios registros.
- O pagamento é simulado; o app não movimenta dinheiro nem guarda senhas.

## Automação

- Prioridade automática pelo prazo.
- Timers diários: solicitações atrasadas e lembrete de compromisso.

## Tecnologias

- OutSystems Developer Cloud (ODC) e Mentor
- Claude Code (análise, modelagem e construção assistida)
- ChatGPT (ilustrações e diagramas, com revisão)

## Aplicação

https://personal-zsfcs1md-dev.outsystems.app/AIRAOS (ambiente de desenvolvimento, exige login)

## Protótipos

Wireframes por perfil em [`docs/wireframes`](docs/wireframes). São anteriores à construção e podem diferir das telas finais.

## Como testar

A preencher quando os dados de teste estiverem prontos.
