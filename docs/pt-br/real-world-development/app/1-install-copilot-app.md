---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento orientado por agentes. Ele é baseado no GitHub Copilot CLI e se integra nativamente ao GitHub, para que seus repositórios, branches e pipelines de CI funcionem sem configuração adicional. O aplicativo foi desenvolvido para fluxos em que você orienta vários agentes em paralelo, cada um no próprio espaço de trabalho isolado, e automatiza tarefas repetitivas. Com o Node.js instalado e a cópia do projeto pronta, agora você instalará o aplicativo e conectará o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta.
- adicionar seu projeto ao aplicativo por meio do repositório no GitHub.
- conhecer o espaço de trabalho e o backlog criado pelo modelo.
- experimentar um chat rápido para saber mais sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e fazer merge de pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou um plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instalar e configurar o aplicativo GitHub Copilot

Para usar o aplicativo GitHub Copilot, primeiro instale-o. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar a conta e adicionar o repositório Tailspin Toys.

1. No navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe o nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, primeiro conclua a integração com sua conta na nuvem. Depois, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga o [guia de entrada no Enterprise Server][ghes-sign-in] para autorizar o aplicativo no navegador.

5. Se o processo inicial oferecer a seleção de repositórios, selecione o repositório Tailspin Toys criado a partir do modelo. Você também pode pular essa etapa e adicionar o projeto depois.
6. Escolha um tema quando solicitado e conclua a configuração inicial.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Informe o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório como `tailspin-toys` ficam agrupadas em **Sessions**, com as sessões individuais abaixo de cada repositório.

## Conhecer o espaço de trabalho

Com o projeto conectado, conheça o espaço de trabalho. O aplicativo organiza os recursos em algumas áreas na barra lateral:

- **New**: inicie uma nova sessão de chat com o Copilot.
- **Pull requests**: navegue e filtre seus pull requests, confira o status de CI e revise PRs sem sair do aplicativo.
- **Issues**: navegue e filtre issues e inicie uma sessão a partir de uma issue.
- **Automations**: tarefas de agente salvas que são executadas em uma agenda ou sob demanda. Elas ajudam a gerenciar listas de tarefas, manutenção regular do projeto e outras atividades repetitivas. O resumo do workshop apresenta links para automações como próximos passos, não como outro exercício.
- **Customize**: adicione recursos ao aplicativo Copilot, como servidores MCP, plugins, skills e outros componentes. Você usará essa área para configurar o MCP do Playwright.
- **Chats**: conversas rápidas para perguntas e brainstorming que não precisam de uma branch nem de um espaço de trabalho próprio. Essa seção aparece depois do primeiro chat. Se não estiver visível, selecione **+** ao lado de **Sessions** para iniciar um chat.
- **Sessions**: agrupa as pastas de repositório e as sessões de agente. Selecione o nome do repositório, como `tailspin-toys`, para abrir a visualização do repositório, ou selecione uma sessão para voltar à conversa. Cada sessão é executada em um espaço de trabalho isolado, permitindo trabalhar em várias ao mesmo tempo sem misturar as alterações. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você explorará o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, peça orientação ao Copilot.

### Localizar o backlog criado pelo modelo

Quase todo projeto tem um backlog, e o Tailspin Toys não é exceção. Vamos examinar o backlog criado quando você usou o modelo.

1. Na barra lateral, selecione a pasta do repositório Tailspin Toys em **Sessions**, não uma sessão individual. Depois, selecione **Issues** na navegação superior do repositório.
2. Localize estas issues pelo título, sem presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de concluir uma primeira alteração rápida.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar apenas itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimentar um chat rápido

Uma ótima maneira de conhecer o aplicativo é usá-lo para aprender sobre o *próprio aplicativo*. O **chat rápido** permite fazer perguntas ou trocar ideias sem criar uma branch ou worktree, por isso é ideal para uma pergunta rápida e descartável.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar o primeiro chat; a seção **Chats** aparecerá depois.
2. Pergunte ao aplicativo como as sessões funcionam:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na visualização da conversa. Você verá que cada sessão é executada em um worktree Git isolado, o que permite trabalhar com vários agentes em paralelo sem misturar as alterações. Você pode continuar a conversa ou iniciar outro chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e conheceu o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub.
- adicionar um projeto por meio do repositório no GitHub.
- conhecer o espaço de trabalho e localizar o backlog criado em **Issues**.
- usar um chat rápido para fazer uma pergunta pontual.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e exibirá avaliações por estrelas nos cards dos jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
