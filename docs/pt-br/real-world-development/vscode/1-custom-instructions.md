---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de uma forma específica, disponibilize essa orientação ao Copilot. Os [arquivos de instruções][instruction-files] fornecem contexto sobre a geração de código.

Neste exercício, você vai:

- explorar como o contexto específico do projeto, as diretrizes de codificação e os padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho.
- gerar a primeira parte da camada de dados para filtragem, um auxiliar de editoras, com as instruções atuais.
- adicionar um novo padrão para todo o repositório em `.github/copilot-instructions.md`.
- repetir o prompt e observar o código gerado adotar o novo padrão.
- confirmar as instruções e o trabalho de filtragem em `main` para que o Copilot use as orientações atualizadas no próximo exercício.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões definidos. O Copilot é não determinístico. O objetivo é observar a *tendência* de comportamento após atualizar as instruções, não obter um resultado idêntico em todos os detalhes.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes de desenvolvimento: a camada de dados precisa de testes unitários, a interface deve usar o modo escuro e ter uma aparência moderna, o código deve incluir comentários TSDoc e cada arquivo deve começar com um bloco de comentários que explique sua finalidade. Os arquivos de instruções fornecem esse contexto ao Copilot.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot. Você pode especificar convenções de codificação, bibliotecas e comentários preferidos. Crie instruções para todo o repositório ou para tipos específicos de arquivos e tarefas.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`, enviado ao Copilot em **todas** as solicitações do repositório e destinado a informações gerais do projeto.
- `.github/instructions/*.instructions.md`, que fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, instruções são usadas para gerar código no Copilot Chat, não para sugestões de conclusão de código ou de próxima edição.
>
> Copilot Chat, Copilot CLI e agente em nuvem usam as instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.
>
> O Copilot também oferece suporte a outros padrões, como AGENTS.md e CLAUDE.md.

Uma conversa completa sobre a criação desses arquivos está fora do escopo do workshop. Em geral:

- mantenha `copilot-instructions.md` focado nas orientações gerais do projeto.
- use `*.instructions.md` para tipos de arquivo e tarefas específicas.
- use linguagem natural clara e inclua exemplos.

Não há uma maneira única de criar instruções. Experimente para descobrir o que funciona no projeto.

> [!TIP]
> Um projeto que usa o GitHub Copilot deve ter um conjunto sólido de instruções. Neste repositório, há exemplos para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode gerar instruções; por exemplo, use **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para modelos, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções do projeto

1. Volte ao codespace.
2. No editor do Codespaces, abra `.github/copilot-instructions.md`.
3. Observe a descrição do projeto e as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação aninhada **GitHub Actions Workflows**.
4. Abra `.github/instructions` e examine as instruções para Astro, Drizzle, testes e outros tópicos.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define um glob para os arquivos abrangidos.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para instruções e arquivos do projeto, que permitem reutilizar orientações e exemplos.

> [!NOTE]
> **Code formatting requirements** em `copilot-instructions.md` descreve os padrões atuais, mas ainda não exige documentação no código. Você adicionará essa regra nas próximas etapas.

## Criar uma branch para as alterações

1. Volte ao codespace, abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) e crie uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel Copilot Chat, selecione **New Chat** para iniciar uma conversa limpa e confira o modo e o modelo indicados em cada etapa.

Primeiro, envie um prompt com as instruções atuais. Depois, atualize as instruções e envie o mesmo prompt para comparar o resultado.

1. Feche as guias do editor abertas em exercícios anteriores.
2. Abra `src/lib/publishers.ts` para indicar onde o auxiliar deve ficar.
3. Selecione **Agent** no seletor de agentes do Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)
4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará alterações, normalmente ao auxiliar e aos testes.
6. Observe que a função é tipada, recebe um cliente `db` e retorna uma matriz tipada de editoras, seguindo as convenções de `.github/instructions/drizzle.instructions.md`.
7. Observe que o código não tem comentários TSDoc nem cabeçalho de arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, talvez ele adicione comentários mesmo sem a instrução. Tudo bem: o objetivo é observar a melhoria de consistência após atualizar as instruções.

## Adicionar um novo padrão ao repositório

1. Reabra `.github/copilot-instructions.md` e localize **Code formatting requirements**, por volta da linha 27.
2. Adicione estas linhas de Markdown logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Salve o arquivo.

> [!TIP]
> Use `.github/copilot-instructions.md` para padrões gerais e `*.instructions.md` para linguagens, arquivos ou tarefas específicas.

## Repetir o prompt e observar a alteração

1. Volte ao Copilot Chat e selecione **New Chat** para limpar o contexto.
2. Selecione `src/lib/publishers.ts` novamente e envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. Observe que o arquivo proposto começa com um bloco de comentários, como:

   ```typescript
   /**
    * Auxiliares de acesso a dados de editoras da plataforma de financiamento coletivo Tailspin Toys.
    * Fornece funções para recuperar informações de editoras no banco de dados.
    */
   ```

4. Observe também que a função agora tem um comentário TSDoc, como:

   ```typescript
   /**
    * Retorna uma lista de todas as editoras com seus IDs e nomes.
    *
    * @param db - Cliente do banco de dados Drizzle.
    * @returns Uma promessa resolvida com uma matriz de objetos de editoras.
    */
   ```

Você orientou o Copilot a seguir um padrão do projeto e aplicá-lo ao código que será usado no próximo exercício.

## Confirmar as instruções e enviar a branch

1. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Confirme se as instruções e as alterações do auxiliar estão presentes:

   ```bash
   git status
   ```

3. Prepare e confirme as instruções e os arquivos alterados para o auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações de suporte (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar um pull request

Peça ao Copilot que encontre a issue relacionada às instruções, crie um PR vinculado a ela e depois faça a mesclagem.

> [!NOTE]
> O modelo do projeto já conecta as ferramentas do GitHub ao espaço de trabalho. Na primeira vez que o Copilot usar uma delas, o VS Code talvez peça que você entre no GitHub.

1. No Copilot Chat do codespace, pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a visualização e confirme que **Agent** está selecionado.
2. Peça ao Copilot que encontre a issue e abra um PR a partir da branch atual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. Quando solicitado, revise as ações do GitHub e selecione **Allow** conforme apropriado.
4. Depois da criação do PR, peça ao Copilot que o mescle e volte à branch principal:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

5. Revise as solicitações para executar ações do GitHub e comandos do shell antes de selecionar **Allow**.

## Resumo e próximas etapas

Você explorou como o Copilot obtém contexto dos arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o resultado com as instruções atuais.
- adicionar um padrão para todo o repositório a `.github/copilot-instructions.md`.
- repetir o prompt e observar o novo padrão no código.
- confirmar as instruções e a base do auxiliar em `main`.

Em seguida, você usará as instruções no [modo de agente][next-lesson] para adicionar um recurso à base de código.

## Recursos

- [Instruções personalizadas para o GitHub Copilot][instruction-files]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções melhores][copilot-instructions-five-tips]
- [Instruções pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
