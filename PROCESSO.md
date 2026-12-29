# Como o AI RAOS foi criado

Projeto da disciplina Desenvolvimento de Aplicações Web Low Code (UniFECAF), feito de 14 a 29/12/2026.

## Etapas

| Etapa | O que foi feito |
|---|---|
| 1. Entender o problema | Público (brasileiros no Japão), dificuldades e personas |
| 2. Planejar | Escopo, fluxo da solicitação, regras de negócio, arquitetura em camadas e modelo de dados |
| 3. Desenhar | Wireframes por perfil, paleta, tema e ilustrações |
| 4. Construir | Core com entidades e regras, depois as telas, o painel do gestor, a agenda, a Foundation e o cadastro |
| 5. Testar | Fluxo cliente → assistente → cliente, agenda e prioridade pelo prazo |
| 6. Documentar | README, histórico de versões, parte teórica em PDF e vídeo |

## Decisões que marcaram o caminho

- **ODC** como plataforma, só aplicação web.
- **Um só registro, a Solicitação**, para todos os tipos de serviço.
- **Escopo reduzido** para entregar o fluxo principal funcionando dentro do prazo.
- **Cadastro pelo próprio cliente**, para que ninguém defina a senha de outra pessoa.

## Ferramentas

- **OutSystems ODC** (ODC Studio e Mentor): construção da aplicação.
- **Claude Code:** análise, planejamento, construção assistida e documentação.
- **ChatGPT:** ilustrações.
- **Canva:** PDF e vídeo.

## Dificuldades e aprendizados

- O envio de e-mail depende de um servidor SMTP configurado; sem isso, o código de criação de senha não chegou nos testes.
- Parte das telas precisou ser ajustada à mão no ODC Studio.
- Reduzir o escopo cedo ajudou a terminar com o que funciona, e a registrar o que ficou pendente.

As versões publicadas estão no [histórico de versões](CHANGELOG.md).
