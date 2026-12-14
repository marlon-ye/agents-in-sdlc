---
title: "Exercício 3 - Testar seu recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar a funcionalidade de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ela funciona no navegador. Em vez de testar o aplicativo manualmente, conecte o **servidor MCP do Playwright** e deixe o Copilot controlar um navegador real. Depois, publique a branch e abra o PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como os servidores MCP ampliam os recursos do Copilot.
- adicionar o servidor MCP do Playwright ao espaço de trabalho.
- pedir ao Copilot que teste manualmente a filtragem no navegador.
- publicar a branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O modo de agente fica mais poderoso quando pode usar recursos além do editor. O Model Context Protocol (MCP) é um padrão que permite ao agente se comunicar com ferramentas e serviços externos, obter informações atualizadas e executar ações em seu nome.

![Diagrama da interação entre modo de agente, contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

As ferramentas e os recursos são acessados por um servidor MCP, que funciona como ponte entre o agente e serviços externos. Cada servidor oferece um conjunto diferente de ferramentas.

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: fornece acesso às APIs para gerenciar repositórios, issues e pull requests.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: permite automatizar o navegador com o Playwright.

O GitHub mantém um [registro de MCP](https://github.com/mcp) para facilitar a descoberta de servidores.

> [!CAUTION]
> Trate os servidores MCP como qualquer outra dependência. Revise o código-fonte, verifique o publicador e considere as implicações de segurança. Use somente servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações sensíveis.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste espaço de trabalho.

1. Abra `.vscode/mcp.json` no codespace.
2. Observe que já há um servidor `github` configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Essa entrada vem do modelo do projeto e permitiu que o Copilot acessasse o backlog. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server], portanto não há instalação local. O VS Code conecta-se por HTTP e solicita autenticação na primeira vez que o Copilot usa uma ferramenta.

## Adicionar o servidor MCP do Playwright

O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador controlável.

1. Em `.vscode/mcp.json`, adicione a entrada `playwright` junto com `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo. O servidor `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessária no codespace.

> [!NOTE]
> O projeto já usa o Playwright em testes de ponta a ponta, então o navegador normalmente está instalado. Se o Copilot informar que falta um navegador, peça para executar `npx playwright install chromium`.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda e pede que você confirme se confia neles.

1. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` para iniciar o servidor e confirmar a configuração.
2. Se o VS Code perguntar se você confia no servidor, revise a configuração e confirme para iniciá-lo.

É opcional iniciar o servidor manualmente. Caso contrário, o VS Code o iniciará quando o Copilot precisar das ferramentas.

## Testar o recurso de filtragem

Com o servidor conectado e o aplicativo em execução, envie ao Copilot um prompt para testar a filtragem:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Playwright MCP controla um navegador real, navega pelas páginas, aplica filtros e relata o que encontrou. Compare o relatório aos critérios de aceitação da issue e peça correções se necessário.

O servidor MCP do Playwright usa a árvore de acessibilidade da página, não capturas de tela. Assim, o agente trabalha com elementos rotulados, como botões, links e itens de lista, o que também serve como uma verificação básica de acessibilidade.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o antes de enviar o prompt. Na primeira utilização, o Playwright pode precisar baixar um navegador; se isso ocorrer, peça ao Copilot que execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e criar um pull request

1. Abra **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch ao repositório.

   ![Painel Source Control com as alterações](../../../_images/ex3-source-control-changes.png)

## Criar o pull request

O Copilot pode encontrar a issue apropriada e criar o PR associado a ela.

1. No painel Copilot Chat, selecione **New Chat**.
2. Confirme se **Agent** está selecionado para permitir o uso das ferramentas do GitHub.
3. Envie este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando necessário para permitir que o Copilot obtenha informações e execute ações. Na primeira utilização de uma ferramenta do GitHub, talvez seja necessário autenticar.
5. Revise o pull request criado, mas **não o mescle ainda**.

## Resumo e próximas etapas

Você aprendeu o que é MCP, adicionou o servidor MCP do Playwright, testou a filtragem em um navegador e publicou a branch com um pull request. Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando dele?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
