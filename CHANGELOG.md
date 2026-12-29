# Histórico de versões

Versionamento semântico: **MAIOR.MENOR.CORREÇÃO**.

- **MAIOR:** `1.0.0` é a versão entregue na disciplina.
- **MENOR:** funcionalidade ou tela nova.
- **CORREÇÃO:** ajuste de erro ou de visual, sem funcionalidade nova.

Cada publicação no ODC leva a versão no início da mensagem, por exemplo: `v0.3.0 - Tela de clientes do administrador`.

## 0.9.6 — 29/12/2026

- Repositório reorganizado: PDF e prints na raiz, wireframes e tema em `extras`.
- Novo arquivo `PROCESSO.md`, com o resumo do processo.

## 0.9.5 — 29/12/2026

- Parte teórica em PDF na pasta `docs`, com link no README.

## 0.9.4 — 29/12/2026

- README: links do projeto, usuários de teste e como testar, no início.

## 0.9.3 — 28/12/2026
`AIRAOS` revisão 33 · `AIRAOS_Core` revisão 6 · `AIRAOS_Foundation` 0.1.0

- Botão **Continuar** do cadastro deixa de ser cortado em telas baixas.

## 0.9.2 — 28/12/2026

- Primeira tentativa de correção do botão cortado, sem efeito.

## 0.9.1 — 28/12/2026

- O cadastro do cliente pede só os campos obrigatórios: nome, sobrenome, e-mail e consentimento.

## 0.9.0 — 28/12/2026
`AIRAOS_Core` revisão 6

- Tela **Criar conta**: o próprio cliente se cadastra e cria a senha com um código recebido por e-mail. Substitui a tela Definir senha.
- Pendente: o cadastro ainda não foi testado de ponta a ponta.

## 0.8.0 — 27/12/2026
`AIRAOS` revisão 29 · `AIRAOS_Core` revisão 5 · `AIRAOS_Foundation` 0.1.0

- Tela **Novo assistente** num passo só, no mesmo modelo do Novo cliente.
- Menu do gestor com **Novo cliente** e **Novo assistente**.
- Prioridade automática pelo prazo testada (Alta, Média e Baixa).
- Pendente: cadastrar um assistente pela tela nova ainda não foi testado.

## 0.7.0 — 26/12/2026
`AIRAOS` revisão 28 · `AIRAOS_Core` revisão 5 · `AIRAOS_Foundation` 0.1.0

- **Agenda do cliente** com calendário semanal (componente `EventCalendar` 1.6.0 do Forge), próximos compromissos e formulário para criar, editar e excluir. Criar e editar testados; excluir ainda não.
- **Fluxo principal testado:** o cliente cria a solicitação, o assistente muda o status e o cliente vê o novo status.
- Banner do painel do assistente com números legíveis.
- Pendente: a tela **Definir senha** segue sem teste; listas de seleção ainda começam com `0`.

## 0.6.0 — 26/12/2026
`AIRAOS` revisão 26 · `AIRAOS_Core` revisão 5 · `AIRAOS_Foundation` 0.1.0

- Arquitetura em três camadas: nova biblioteca `AIRAOS_Foundation`, com o bloco `StatusPill` (usado na lista de clientes) e a ação `DataHoraJapao`.
- Publicada a tela **Definir senha** e os e-mails de código e boas-vindas. **Ainda não testados.**

## 0.5.0 — 25/12/2026
`AIRAOS` revisão 24 · `AIRAOS_Core` revisão 5

- Novo cliente numa tela própria, com cadastro num passo só: o gestor informa nome, sobrenome e e-mail, e o app cria o usuário com o perfil de cliente.
- As listas de clientes mostram também quem ainda não criou a senha.
- Falta: e-mail de boas-vindas e tela para definir a senha.

## 0.4.1 — 25/12/2026

Banner, menu e título Dashboard no painel do gestor, seguindo o wireframe.

## 0.4.0 — 24/12/2026

- Painel do gestor com o gráfico de solicitações por status, montado no ODC Studio.

## 0.3.0 — 24/12/2026
`AIRAOS` revisão 17 · `AIRAOS_Core` revisão 4

- Nova tela do administrador com a lista de clientes cadastrados, montada no ODC Studio.

## 0.2.1 — 24/12/2026
`AIRAOS` revisão 16 · `AIRAOS_Core` revisão 4

- Correção: o administrador passa do login e entra em Cadastros.

## 0.2.0 — 24/12/2026
`AIRAOS` revisão 15 · `AIRAOS_Core` revisão 4

- Cadastro em abas, com desativar e reativar.
- Bloqueio de perfil duplo (cliente e assistente).
- Proteção contra clique duplo e tempo limite de 30 segundos.
- Botão único de anexo e novo layout da nova solicitação.

## 0.1.0 — 23/12/2026

- Primeira publicação: login por perfil, cadastro, nova solicitação, detalhe e painel do assistente.
- Tema próprio e imagens.
