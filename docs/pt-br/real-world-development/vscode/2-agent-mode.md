---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo uma alteração simples costuma envolver vários arquivos e tarefas, como executar testes. Um fluxo comum inclui localizar os arquivos, fazer as alterações, executar testes, depurar, descobrir o que faltou e tentar novamente. É nesse cenário que o modo de agente do Copilot pode ajudar.

O modo de agente trabalha com mais autonomia no IDE. Ele explora a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige problemas encontrados. Vamos usá-lo para adicionar funcionalidades ao site.

> [!NOTE]
> O modo de agente e o agente em nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente em nuvem trabalha de forma assíncrona como integrante da equipe e interage por meio de issues e pull requests.

Neste exercício, você aprenderá como:

- o modo de agente explora o projeto, identifica arquivos relevantes e coordena alterações.
- implementar funcionalidades na interface e na camada de dados.
- revisar alterações e testes antes de mesclar o código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir a filtragem por categoria e editora. No exercício anterior, você adicionou um auxiliar de editoras. Agora, concluirá o trabalho restante na camada de dados, na interface e nos testes usando o modo de agente.

## Executar o site Tailspin Toys

Antes de alterar o código, explore o site para entender sua funcionalidade atual. A Tailspin Toys é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. O aplicativo Astro gera HTML estático; as páginas consultam diretamente um banco de dados SQLite local no frontmatter com o Drizzle ORM. Não há API de back-end separada nem framework de interface no cliente. Os auxiliares de acesso a dados ficam em `src/lib/`; a interatividade usa pequenos elementos `<script>` do Astro com APIs padrão do DOM.

### Iniciar o site

O comando `npm run dev` inicia o servidor Astro no Codespace.

1. Volte ao codespace. Você deve estar na branch `main` após o exercício anterior.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie uma branch para a filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Quando o servidor Astro estiver pronto, mantenha pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, o link localhost do terminal é redirecionado para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor.

### Explorar o site

- **Página inicial**: lista jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: exibe mais informações, como título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

O modelo do projeto cria automaticamente um backlog de issues. Peça ao Copilot que as liste.

1. Selecione **Agent** no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> A inclusão de um modelo não representa uma preferência dos autores. Ele foi usado na criação do workshop para manter sugestões relativamente consistentes. Como os LLMs são probabilísticos, os resultados podem variar, o que é normal.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar outro comando MCP, mas ainda deve concluir a tarefa.

3. Envie este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para listar as issues e revise a lista priorizada pelo Copilot.

## Revisar os arquivos de instruções

Antes de solicitar a geração do código, examine `.github/instructions/ui.instructions.md`, que fornece contexto sobre como adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe a arquitetura, os princípios de design, testabilidade e acessibilidade, além dos links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e arquivos do projeto. Os caminhos são relativos ao próprio arquivo, o que permite reutilizar conteúdo e exemplos.

## Implementar a filtragem

A filtragem exige pelo menos três alterações: lógica na camada de dados (`src/lib/`), testes do comportamento e interface de filtragem na página de listagem. Os testes também precisam passar antes da mesclagem.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.

   ![Exemplo de seleção do arquivo de instruções de interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme se **Agent** está selecionado e se **Claude Sonnet 4.5** continua selecionado.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observe o Copilot explorar o projeto, localizar auxiliares, interface e testes, alterar arquivos e executar testes.

   ![Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

6. Quando solicitado, selecione **Continue** para executar os testes. Algumas execuções podem falhar durante o processo; o Copilot alterna entre geração de código e testes até concluir o trabalho.

   ![Diálogo no painel Copilot Chat pedindo confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

   ![Sessão concluída do Copilot Chat no modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)
7. Examine o código gerado.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

8. Volte ao navegador, teste a funcionalidade e, quando tudo estiver correto, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximas etapas

Você usou o modo de agente do GitHub Copilot para adicionar recursos ao site. Aprendeu como ele pode explorar o projeto, implementar alterações coordenadas na interface e na camada de dados e ajudar a revisar alterações e testes. Em seguida, [teste a funcionalidade com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício bônus — Implementar paginação

A lista de jogos poderá precisar de paginação. Peça ao Copilot para implementá-la e considere se o usuário poderá escolher o tamanho da página ou se ele será fixo. Forneça as orientações necessárias e itere sobre a implementação.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
