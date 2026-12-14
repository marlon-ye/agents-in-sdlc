---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em tarefas para melhorar a experiência de usuário e adicionar funcionalidades. Você pediu que o Copilot documentasse o código, criasse uma funcionalidade de jogos relacionados para a equipe de design e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Vamos revisar as alterações e, se necessário, orientar o Copilot para melhorá-las.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Vamos revisar as sugestões do GitHub Copilot para a documentação, os jogos relacionados e a acessibilidade antes de habilitar a revisão pela equipe.

## Segurança e agente em nuvem do GitHub Copilot

Como o agente em nuvem executa tarefas de forma assíncrona e sem supervisão, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** à branch usada para as alterações.
- O agente em nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Workflows do GitHub Actions precisam de aprovação humana antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Vamos examinar o primeiro pull request (PR) criado pelo agente em nuvem para adicionar documentação ao código.

> [!NOTE]
> O PR pode mostrar um aviso de que o Copilot foi bloqueado por um firewall. Isso é **esperado**: o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Se quiser, você pode [personalizar ou desabilitar o firewall do agente em nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o PR com um título semelhante a **Add missing documentation**. Se ainda estiver em andamento, haverá a indicação **[WIP]**; aguarde a conclusão.
4. Selecione **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado e os comentários TSDoc. Observe as convenções de TypeScript e os cabeçalhos, derivados dos arquivos de instruções revisados no Exercício 2.
6. Na guia **Conversation**, role a página. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

7. Aguarde as verificações do projeto para o aplicativo Astro serem concluídas.

## Solicitar alterações ao GitHub Copilot

Você também pode mencionar o Copilot em comentários do PR ou comentários em linha no código. Ele verá os comentários e iniciará outra sessão. Como os resultados não são determinísticos, não há um texto único a usar. Você pode pedir, por exemplo:

- cabeçalhos de comentário nos arquivos de código com uma breve descrição.
- comentários TSDoc em arquivos TypeScript e Astro.
- um README que descreva a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração à documentação gerada e mencione **@copilot**.
2. Selecione **View Session** para acompanhar a nova sessão.
3. Selecione **Back to pull request** para voltar ao PR.

   ![Botão para voltar ao pull request](../../../_images/ex7-back-to-pr.png)
4. Quando a alteração for concluída, revise o novo commit na guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, converta o PR de rascunho em pronto para revisão e faça a mesclagem na branch principal.

![Converter PR em pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar a funcionalidade de jogos relacionados

Agora revise o PR da issue para exibir jogos relacionados na página de detalhes.

1. No GitHub.com, abra **Pull Requests** e selecione o PR com título semelhante a **Show related games on the game details page**.
2. Na guia **Files changed**, revise o código.
3. Volte à guia **Conversation**. Se houver workflows aguardando aprovação, selecione **Approve and run workflows** e aguarde as verificações.
4. **Opcional:** teste o recurso no Codespace. No terminal, substitua `<branch-name>` pelo nome da branch criada pelo Copilot e execute:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Você também pode pedir ao agente que altere a quantidade de jogos relacionados ou adicione cabeçalhos e comentários TSDoc. Faça isso com um novo comentário na guia **Conversation**.

## Revisar os recursos de acessibilidade

Por fim, revise o PR do agente personalizado de acessibilidade. Ele deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro solicitado no centro de controle no Exercício 4.

1. No GitHub.com, abra **Pull Requests** e selecione o PR com título semelhante a **Add high contrast mode to website**. Se ainda estiver em andamento, aguarde.
2. Na guia **Files changed**, revise:
   - os controles de interface para alternar os modos.
   - o uso de armazenamento local para persistir as preferências.
   - as alterações de CSS para os modos de alto contraste e claro.
   - os atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - o código JavaScript/TypeScript que gerencia os modos.
3. Na guia **Conversation**, aprove os workflows, se necessário, e aguarde a aprovação das verificações.
4. **Opcional:** faça checkout da branch no Codespace e teste os controles no navegador, incluindo a persistência após recarregar a página.

O agente personalizado de acessibilidade orientou a implementação de acordo com práticas recomendadas. Se encontrar problemas, mencione **@copilot** em um comentário para solicitar alterações.

## Exercício opcional — continuar delegando

O agente em nuvem é útil para trabalhar em itens reais do backlog. Crie mais issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes de um jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o roteiro do agente em nuvem. Ao longo das lições, você:

- **Inspecionou os arquivos de instruções personalizadas** do repositório para observar seu efeito no trabalho do agente.
- **Atribuiu issues ao agente em nuvem do Copilot** e observou a configuração do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** de acessibilidade com modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como centro de controle** para monitorar e orientar a sessão.
- **Revisou e ajustou pull requests do agente em nuvem**, mencionando `@copilot` e aprovando workflows.

## Revisão e próximas etapas

Os outros roteiros complementam o que você praticou:

- [Roteiro do VS Code](../../vscode/): explore o modo de agente do Copilot Chat e a integração MCP no IDE.
- [Roteiro do CLI](../../cli/): entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente de QA, Playwright MCP, Agent Merge e a delegação opcional por `/delegate`.

No seu repositório, experimente também:

- atribuir ao agente em nuvem uma issue de refatoração ou cobertura de testes.
- criar um agente personalizado para outro domínio.
- configurar `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente em nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente em nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
