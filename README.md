# AI RAOS — Remote Assistance Operational System

Projeto da disciplina **Desenvolvimento de Aplicações Web Low Code** (UNIFECAF).

> Em desenvolvimento. Este README descreve o estado em 24/12/2026.

## Problema

Pedidos, prazos e comprovantes ficam espalhados em mensagens e anotações. Isso causa esquecimento, atraso e falta de acompanhamento.

O público são brasileiros que moram no Japão, a maioria trabalhadores de fábrica.

## Solução

Um serviço de assistente pessoal remoto: um só lugar para pedir o serviço, acompanhar o andamento e receber avisos.

Serviços: agendamento de consultas e exames, organização financeira doméstica, compras e entregas, burocracias, agenda e lembretes.

## Funcionalidades

| Funcionalidade | Situação |
|---|---|
| Login por perfil (cliente, assistente, gestor, administrador) | Publicado; entrada do administrador corrigida em 24/12 |
| Modelo de dados, regras de negócio e ações do serviço | Publicado |
| Início do cliente e nova solicitação | Publicado |
| Cadastro em abas, com desativar e reativar | Publicado em 24/12, a testar |
| Detalhe da solicitação, comentários e anexos | Publicado |
| Painel do assistente | Publicado |
| Portal do administrador (assistentes, clientes, solicitações) | Em construção |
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
- Cada usuário tem no máximo um perfil ativo entre cliente e assistente.
- Cadastros são desativados, nunca apagados.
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

1. Ter um usuário de cada perfil no ambiente (os acessos são entregues à parte, não ficam no repositório).
2. **Gestor:** em Cadastros, registrar um cliente e um assistente.3. **Cliente:** em Nova solicitação, escolher categoria, prazo e assistente e enviar.
4. **Cliente:** abrir o detalhe da solicitação e comentar.
5. **Assistente:** no painel, abrir a solicitação, mudar o status e responder.
6. **Administrador:** entrar, abrir Cadastros, desativar e reativar um cadastro.

## Testes e ajustes

Primeiro teste em 23/12/2026. Ajustes publicados em 24/12/2026, **ainda a testar**:

| Problema encontrado | Ajuste |
|---|---|
| Campo de usuário fora dos formulários e sem opção de desativar | Abas Cliente e Assistente, com desativar e reativar |
| Mesmo usuário como cliente e como assistente | Bloqueio de perfil duplo |
| Clique duplo criava registros repetidos | Botões desabilitados durante o envio |
| Primeira gravação podia exceder o tempo limite | Tempo limite de 30 segundos |
| Botão de anexo repetido | Um único botão |
| Administrador não passava do login | Login reconhece o papel Administrador |

## Limitações conhecidas

- O bloqueio de acesso aos registros de outros clientes é feito nas telas; as entidades do Core permitem leitura por usuários autenticados.
- A marca de solicitação atrasada é atualizada uma vez por dia.
- A opção vazia de alguns seletores ainda não mostra o texto "Selecione".
