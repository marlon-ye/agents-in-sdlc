---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora a base de código, propõe alterações, edita arquivos e executa comandos. Como o trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra as chamadas de ferramentas e as edições conforme acontecem. Você pode revisar cada diff, aceitar ou rejeitar alterações e orientar a conversa com prompts de acompanhamento sem sair do editor.

Neste exercício, você vai:

- monitorar em tempo real o trabalho do agente de acessibilidade.
- revisar e aceitar as edições propostas.
- orientar o agente durante a sessão para adicionar um controle do modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design solicita também um controle de modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de começar uma nova conversa, você orientará a sessão existente.

## Monitorar o progresso do Copilot

A visualização Copilot Chat mostra as etapas executadas pelo agente: arquivos explorados, comandos executados e edições propostas. Cada edição aparece na conversa com um diff e os controles **Keep** e **Undo**.

1. Volte à visualização Copilot Chat do Exercício 4.
2. Acompanhe as chamadas de ferramentas, leituras e edições de arquivos e comandos do terminal solicitados.
3. Para cada edição proposta:
   - selecione **Keep** para aceitar a alteração.
   - selecione **Undo** para revertê-la e permitir outra tentativa.
4. Abra **Files changed** na parte superior do Chat para ver todos os arquivos alterados.

> [!NOTE]
> Se uma chamada de ferramenta pedir permissão, por exemplo para executar um comando do terminal, o agente aguardará sua resposta em **Allow**. Aprove apenas comandos que você considera seguros.

5. Aguarde a conclusão do modo de alto contraste e leia o resumo final do agente.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, amplie a mesma conversa para adicionar um controle de modo claro. Como você continuará na mesma sessão, o agente mantém o contexto dos componentes, dos estilos e do padrão de armazenamento local utilizado.

1. Envie este prompt de acompanhamento no Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente examinará as alterações feitas e proporá adições para o modo claro.
3. Revise cada nova edição e selecione **Keep** ou **Undo**.
4. Para interromper uma abordagem indesejada, como refatorar os controles de modo, selecione **Stop** ao lado da entrada do Chat e envie uma mensagem esclarecedora.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar de novo. Use prompts de acompanhamento para pedir ajustes, corrigir a direção ou ampliar o escopo.

## Revisar o conjunto de alterações

Antes de confirmar o trabalho, revise o que o agente alterou.

1. Abra **Source Control** no VS Code.
2. Revise a lista de arquivos alterados, que deve incluir componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme se as práticas de acessibilidade do agente — atributos ARIA, navegação por teclado, HTML semântico e persistência no armazenamento local — foram aplicadas.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximas etapas

Você usou o modo de agente do Copilot Chat para monitorar e orientar uma sessão em andamento: revisou cada edição, aceitou ou rejeitou alterações e enviou prompts de acompanhamento sem perder o contexto. Nesta lição, você:

- monitorou o trabalho do agente em tempo real.
- aceitou ou rejeitou edições individuais.
- orientou a sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade em um pull request e revisará as alterações produzidas pelo agente personalizado local.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
