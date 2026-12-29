# AI RAOS — Remote Assistance Operational System

Projeto da disciplina **Desenvolvimento de Aplicações Web Low Code** (UNIFECAF).

> Versão 0.9.6, em 29/12/2026. Histórico em [CHANGELOG.md](CHANGELOG.md).

## Links do projeto

| Título | Link |
|---|---|
| Acesse o app | https://personal-zsfcs1md-dev.outsystems.app/AIRAOS |
| Vídeo de apresentação | https://www.youtube.com/watch?v=oRGb8Xqt0RI |
| Parte teórica (PDF) | [AI-RAOS-parte-teorica.pdf](AI-RAOS-parte-teorica.pdf) |
| Código e documentação no GitHub | https://github.com/tpalomaai/UNIFECAF-AI-RAOS-Remote-Assistance-Operational-System |

## O que há neste repositório

| Item | Conteúdo |
|---|---|
| [Parte teórica](AI-RAOS-parte-teorica.pdf) | Decisões do projeto, em PDF |
| [Como foi criado](PROCESSO.md) | Resumo do processo de criação e desenvolvimento |
| [Histórico de versões](CHANGELOG.md) | O que mudou em cada versão |
| [Prints](prints) | Telas da aplicação |
| [Extras](extras) | Wireframes e tema visual |

## Usuários para teste

| Perfil | E-mail | Senha |
|---|---|---|
| Cliente | airaos.clienteteste@gmail.com | Cliente123456 |
| Assistente | airaos.assistenteteste@gmail.com | Assistente123456 |
| Gestor | tpaloma.ai@gmail.com | Gestor123456 |

São contas de demonstração, com dados fictícios. A aplicação está no ambiente de desenvolvimento.

## Como acessar e testar

1. Abrir o link **Acesse o app**.
2. Na tela de login, informar o e-mail e a senha do perfil desejado.
3. Para trocar de perfil, sair da conta antes, ou usar uma janela anônima.

Roteiro sugerido:

1. **Cliente:** em Nova solicitação, escolher categoria, prazo e assistente (Assistente Teste) e enviar uma vez. O pedido aparece no Início como *Não iniciada*.
2. **Assistente:** no Painel, abrir a solicitação e mudar o status para *Em andamento*.
3. **Cliente:** no Início, conferir o novo status.
4. **Cliente:** na Agenda, criar um compromisso e depois mudar o horário.
5. **Gestor:** ver o gráfico no Dashboard e, em Cadastros, registrar um cliente com um e-mail ainda não usado.

## Problema

Pedidos, prazos e comprovantes ficam espalhados em mensagens e anotações. Isso causa esquecimento, atraso e falta de acompanhamento.

O público são brasileiros que moram no Japão, a maioria trabalhadores de fábrica.

## Solução

Um serviço de assistente pessoal remoto: um só lugar para pedir o serviço, acompanhar o andamento e organizar compromissos.

Serviços: agendamento de consultas e exames, organização financeira doméstica, compras e entregas, burocracias, agenda e lembretes.

## Funcionalidades

| Perfil | Funcionalidade | Situação |
|---|---|---|
| Todos | Login com acesso por perfil | Publicado |
| Cliente | Nova solicitação, detalhe, comentários e anexos | Publicado; criação testada |
| Cliente | Agenda com calendário semanal e próximos compromissos | Testado criar e editar; excluir ainda não |
| Assistente | Painel com as solicitações e mudança de status | Testado |
| Gestor | Dashboard com gráfico de solicitações por status | Publicado |
| Gestor | Cadastro de cliente num passo só | Testado |
| Gestor | Cadastro de assistente num passo só, com desativar e reativar | Publicado; cadastro **ainda não testado** |
| Cliente | **Criar conta**: o próprio cliente se cadastra, com consentimento, e cria a senha com um código recebido por e-mail | Publicado; **ainda não testado de ponta a ponta** |

## Fluxo principal

1. O cliente abre a solicitação, escolhe categoria, prazo e assistente.
2. O sistema define a prioridade pelo prazo.
3. O assistente atende e muda o status.
4. O cliente acompanha o andamento. Depois de iniciada, a solicitação não pode mais ser editada nem cancelada por ele.

## Prints

Todos com dados fictícios.

| Cliente cria a solicitação | Assistente muda o status |
|---|---|
| ![Início do cliente com a solicitação criada](prints/01-cliente-solicitacao-criada.jpg) | ![Detalhe da solicitação em andamento](prints/02-assistente-muda-status.jpg) |

| Cliente vê o novo status | Agenda do cliente |
|---|---|
| ![Início do cliente com status em andamento](prints/03-cliente-ve-status.jpg) | ![Agenda semanal com um compromisso](prints/04-cliente-agenda.jpg) |

| Painel do assistente | Dashboard do gestor |
|---|---|
| ![Painel do assistente](prints/05-assistente-painel.jpg) | ![Dashboard do gestor com gráfico](prints/06-gestor-dashboard.jpg) |

## Arquitetura

Arquitetura em camadas (Architecture Canvas) no OutSystems Developer Cloud (ODC).

| Camada | Aplicação | Conteúdo |
|---|---|---|
| Interface | `AIRAOS` | Telas de cada perfil, tema e login |
| Core | `AIRAOS_Core` | Entidades, listas fixas, *service actions* e timers |
| Foundation | `AIRAOS_Foundation` | Biblioteca reutilizável: bloco `StatusPill` e ação `DataHoraJapao` |

`AIRAOS` usa o Core e a Foundation; nenhuma camada de baixo depende da de cima.

Duas escolhas fogem do modelo, para evitar retrabalho no prazo:

- Criar o acesso e enviar e-mails são regras que ficaram no `AIRAOS`.
- O tema visual continua no `AIRAOS`, e não na Foundation.

## Regras principais

- Um só tipo de registro, a **Solicitação**, para todos os serviços.
- A prioridade é definida automaticamente pelo prazo.
- Solicitações são canceladas, nunca apagadas.
- O cliente vê apenas os próprios registros.
- O cliente pode criar a própria conta, sempre com o perfil de cliente e com consentimento obrigatório. Assistentes só são cadastrados pelo gestor ou pelo administrador.
- Cada usuário tem no máximo um perfil ativo entre cliente e assistente.
- Cadastros são desativados, nunca apagados.
- O app não movimenta dinheiro, e o gestor nunca define nem vê a senha do cliente.

## Automação

| Automação | Situação |
|---|---|
| Prioridade automática pelo prazo (Alta até 2 dias, Média de 3 a 7, Baixa acima de 7) | Testada |
| Criação do usuário e do perfil no cadastro feito pelo gestor | Testada |
| Criação do perfil no cadastro feito pelo próprio cliente | Publicada, não testada |
| E-mails de boas-vindas e de código para criar a senha | Publicados, não testados |
| Timers diários (solicitações atrasadas e lembrete de compromisso) | Publicados, não testados |

## Tecnologias

- OutSystems Developer Cloud (ODC): ODC Studio e Mentor
- OutSystems UI e OutSystems Charts
- Componente do Forge: `EventCalendar` 1.6.0, de António Pereira (licença MIT)
- IA no desenvolvimento: Mentor e Claude Code (análise, modelagem e construção assistida)
- IA nas imagens: ilustrações e diagramas gerados no ChatGPT, com revisão

## Protótipos

Wireframes por perfil em [`extras/wireframes`](extras/wireframes). São anteriores à construção e mostram também ideias que não entraram nesta versão.

## Limitações conhecidas

- O bloqueio de acesso aos registros de outros clientes é feito nas telas; as entidades do Core permitem leitura por usuários autenticados.
- A marca de solicitação atrasada é atualizada uma vez por dia.
- O cadastro pelo próprio cliente e o recebimento do código por e-mail ainda não foram testados.
- Algumas listas de seleção começam com `0`, em vez de "Selecione".
