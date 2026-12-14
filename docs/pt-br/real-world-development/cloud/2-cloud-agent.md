---
title: "Exercício 2 - Agente em nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não enfrentam dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de recursos esquecidas no backlog por falta de tempo. O agente em nuvem do GitHub Copilot executa tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele cria um PR de rascunho para revisão por uma pessoa desenvolvedora. Assim, é possível delegar tarefas repetitivas, acelerar o desenvolvimento e se concentrar em questões mais abrangentes.

Neste exercício, você explorará como:

- personalizar o ambiente de geração de código.
- garantir que as operações sejam executadas com segurança.
- criar issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver algumas dívidas técnicas. Os prestadores de serviço que criaram a primeira versão do site não incluíram documentação. Como primeira etapa, a equipe quer comentários TSDoc em todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. A página de detalhes de cada jogo deve mostrar jogos relacionados — outros títulos da mesma categoria — para que as pessoas continuem navegando. Por enquanto, a equipe quer uma implementação que permita testar a experiência de usuário, sem exigir um acabamento final. Como há issues mais prioritárias, esse trabalho pode ser adiado.

Esses são exemplos de tarefas que costumam perder prioridade e que podem ser atribuídas ao agente em nuvem do Copilot. Enquanto ele trabalha de forma assíncrona, você pode cuidar de outras tarefas e depois revisar o resultado.

## Apresentação do agente em nuvem do GitHub Copilot

O [agente em nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano de forma semelhante a uma pessoa desenvolvedora. Você pode iniciar o trabalho de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode inspecionar a sessão durante a execução ou depois dela. Quando a solução estiver pronta para revisão, o Copilot mencionará você no pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot: ainda é preciso pensar. Mesmo tarefas aparentemente simples podem ter complexidades escondidas. [Defina cuidadosamente o escopo das tarefas para o agente em nuvem][cloud-agent-best-practices]. Trate-o como um parceiro de programação com IA: trabalhe por etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram instruções personalizadas. Se você já fez o exercício prático, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para examiná-lo. Antes de atribuir trabalho ao agente em nuvem, leia os arquivos de instruções existentes para observar seu efeito mais tarde.

Abra estes arquivos na interface Web do GitHub ou em um codespace:

- `.github/copilot-instructions.md`: examine **Code standards**, principalmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que aplica as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário. Essas orientações vêm dos arquivos de instruções.

## Configurar o ambiente de desenvolvimento do agente em nuvem

Criar código normalmente exige um ambiente específico e scripts de configuração. O mesmo vale ao atribuir tarefas ao Copilot.

O agente em nuvem usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo com um [workflow de configuração][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho do agente. O workflow preparado para este laboratório disponibiliza Node.js, dependências do projeto, navegadores para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido para o aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para *suas etapas*. O Copilot receberá seu próprio token para as operações dele.
    permissions:
      # Para clonar o repositório nas etapas de configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Caso contrário, o Copilot fará isso automaticamente depois que as etapas forem concluídas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      # Configuração do front-end/aplicativo: Node.js (todo o aplicativo agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      # Migra e preenche o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com qualquer workflow do GitHub, mas há alguns pontos importantes:

- Ele contém um único job, `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- O gatilho `workflow_dispatch` permite executar o workflow manualmente na guia **Actions** do repositório. Isso é útil para testar o workflow antes de esperar que o Copilot o execute.

## Adicionar documentação

Muitos projetos têm informações desatualizadas ou nenhuma documentação, o que reduz a produtividade e dificulta a manutenção do código e a integração de novas pessoas. O Copilot pode gerar documentação, por isso a issue é adequada para atribuição ao agente em nuvem. Você voltará em um exercício futuro para revisar o resultado.

1. Em uma nova guia do navegador, acesse o repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir o diálogo de criação de issue e, em seguida, **Blank issue**.
4. Defina **Title** como `Code lacks documentation`.
5. Defina **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecione **Create** para criar a issue.
7. À direita, selecione **Assign to Copilot** para abrir o diálogo de atribuição e depois **Assign**.

    ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

    ![Detalhes da atribuição da issue ao Copilot](../../../_images/ex4-assign-copilot-details.png)

8. Selecione a guia **Pull Requests**.
9. Abra o pull request (PR) criado, provavelmente chamado `[WIP]: Code lacks documentation`. Se não aparecer, aguarde um pouco e atualize a janela.
10. Depois de alguns minutos, verifique se o Copilot criou uma lista de tarefas.

> [!NOTE]
> A lista de tarefas pode levar alguns minutos para aparecer. O Copilot está configurando o ambiente com o workflow descrito anteriormente, analisando o projeto e determinando a melhor abordagem.

11. Revise a lista e as tarefas que o Copilot pretende executar.
12. Na linha do tempo do pull request, procure uma atualização indicando que o Copilot começou a trabalhar na issue.
13. Selecione o botão **View session**.

    ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

14. Percorra a sessão ao vivo e observe como o Copilot resolve o problema: explora o código, entende o estado do projeto, reflete sobre a abordagem e cria código.

Isso pode levar alguns minutos. Um dos objetivos do agente em nuvem é executar tarefas de forma assíncrona, liberando você para cuidar de outras atividades. Vamos aproveitar esse recurso atribuindo outra tarefa e, em seguida, desenvolvendo uma funcionalidade no aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes

Uma vantagem do agente em nuvem é dividir o trabalho: você pode se concentrar em uma tarefa enquanto o agente cuida de outra. Vamos atribuir a ele a adição de jogos relacionados.

1. Volte ao repositório no github.com. Selecione **Issues**, **New issue** e **Blank issue**.
2. Defina **Title** como `Show related games on the game details page`.
3. Defina **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

4. Selecione **Create**. À direita, selecione **Assign to Copilot** e depois **Assign**.

    ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

Pouco depois, um conjunto de 👀 no primeiro comentário da issue indica que o Copilot está trabalhando.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando no segundo pedido. Como o agente em nuvem funciona de forma semelhante a uma pessoa desenvolvedora, não é necessário monitorá-lo continuamente; revise o resultado quando terminar. Agora, vamos criar e usar agentes personalizados.

## Resumo e próximas etapas

Você explorou o [agente em nuvem do GitHub Copilot][copilot-agents]. Com ele, é possível atribuir issues para execução assíncrona, resolver dívida técnica, criar funcionalidades ou ajudar a migrar código entre frameworks. Você:

- personalizou o ambiente de geração de código.
- considerou como executar operações com segurança.
- aprendeu a importância de delimitar as issues com clareza.
- atribuiu issues ao Copilot.

Enquanto o agente trabalha, você pode criar e usar agentes personalizados. O [agente em nuvem também pode usar servidores MCP][cloud-agent-mcp] e instruções personalizadas, explorados nos módulos anteriores.

## Recursos

- [Sobre o agente em nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente em nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
