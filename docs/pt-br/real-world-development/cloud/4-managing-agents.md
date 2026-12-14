---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente em nuvem do Copilot que executasse três tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, ainda é importante monitorar essas tarefas.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente em nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você vê as tarefas dos agentes com pull requests (PRs) abertos, explora as operações executadas e orienta uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente em nuvem.
- orientar uma sessão em andamento e solicitar uma funcionalidade adicional.

## Cenário

Depois que o agente recebeu a tarefa de criar um modo de alto contraste, a equipe percebeu que também seria útil adicionar um modo claro. Como o agente já estava atualizando o estilo do site e adicionando controles de alternância, você orientará o trabalho para incluir o modo claro e o de alto contraste.

## Revisar as tarefas do agente em nuvem

Vamos conferir o estado das tarefas atribuídas ao agente em nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Ela deve incluir:
   - atualização da documentação da base de código.
   - geração de APIs para modificar jogos.
   - adição do modo de alto contraste ao site.
3. Selecione uma tarefa em andamento e revise as operações executadas pelo Copilot, como:
   - obter o código do repositório.
   - criar o ambiente de trabalho.
   - configurar servidores MCP.
   - executar etapas para concluir a tarefa.

> [!NOTE]
> As etapas exibidas variam de acordo com o estado do trabalho e a abordagem do Copilot.

4. Observe também o painel de pull requests à direita, que permite acompanhar o PR e os arquivos alterados.

## Orientar o agente em nuvem

Agora que você conhece as tarefas ativas, peça ao Copilot que inclua um controle para o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão que adiciona o modo de alto contraste. O título exato depende do nome escolhido pelo Copilot e do estado do trabalho.

   ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Aguarde alguns minutos, até que a sessão indique que a configuração terminou e o trabalho começou.
3. No diálogo **Steer active session while Copilot is working**, adicione este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarefa do agente em nuvem na página de agentes, com o diálogo de orientação da sessão ativa destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe que o Copilot reconhece a solicitação e a incorpora ao trabalho.

## Deixar o Copilot trabalhar

O Copilot incorporará a nova solicitação ao fluxo depois de concluir a etapa em andamento quando você enviou a mensagem. Isso levará alguns minutos; aproveite para refletir sobre o que aprendeu até aqui.

## Resumo e próximas etapas

Você explorou a página de agentes do Copilot, o centro de controle para monitorar e orientar tarefas do agente em nuvem. Nela, é possível acompanhar tarefas ativas e concluídas, revisar o trabalho e redirecionar uma tarefa em andamento. Você:

- usou o centro de controle e a página de agentes para monitorar tarefas.
- redirecionou uma sessão em andamento para solicitar outra funcionalidade.

Enquanto o Copilot conclui os recursos de acessibilidade, vamos [iterar sobre os pull requests criados por ele][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
