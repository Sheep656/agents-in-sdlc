---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Explore os modos de agente: use Plan para definir a abordagem, Autopilot para implementar a filtragem a partir de uma issue e Interactive para revisar e verificar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Começamos adicionando um pequeno recurso ao projeto, mas alterações maiores exigem um processo mais robusto. Felizmente, o aplicativo GitHub Copilot foi desenvolvido para acompanhar o fluxo de trabalho existente da organização e ajudar a criar os recursos certos da maneira adequada. Nesta lição, você iniciará um processo típico de desenvolvimento orientado por agentes: usará uma issue para definir e criar um recurso, verificará o código e o comportamento e, mais adiante, fará o merge no projeto.

> [!NOTE]
> Você continuará o fluxo do recurso usando a mesma sessão. Normalmente, seriam usadas sessões ou PRs diferentes para vários tipos de arquivo, mas neste workshop vamos simplificar para manter o foco nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova sessão de agente a partir de uma issue do GitHub.
- definir os requisitos no modo **Plan**.
- implementar o recurso no modo **Autopilot**.
- revisar o código.
- validar manualmente o recurso em um canvas de navegador.

Ao continuar o trabalho, você atualizará as instruções do repositório, personalizará a skill `quality-checks` existente, adicionará a validação com MCP, criará um agente de QA e abrirá o PR do recurso.

## Cenário

O catálogo do Tailspin Toys está crescendo, e os visitantes precisam filtrar jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como combinar categorias precisam ser definidos antes de escrever o código. Você usará o modo Plan para tomar essas decisões e, em seguida, autorizará uma implementação com escopo definido pelo Autopilot.

## Contexto

Adicionar agentes de codificação de IA ao fluxo de desenvolvimento não muda os fundamentos — na verdade, eles se tornam ainda mais importantes. A maioria das pessoas desenvolvedoras segue um fluxo parecido com este:

1. Abrir uma issue registrada com os detalhes do trabalho necessário.
2. Criar um plano do que precisa ser implementado.
3. Desenvolver e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Depois da revisão do código e da aprovação das verificações de integração contínua, fazer merge.

> [!NOTE]
> Os detalhes exatos variam entre equipes e organizações, mas a maioria segue alguma variação desse processo.

Essa abordagem ajuda a garantir que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de revisão que o código escrito manualmente.

## Modos de sessão

O **modo de sessão** controla o nível de autonomia do agente. Você pode selecioná-lo no menu suspenso abaixo do campo de prompt e alterá-lo a qualquer momento:

- **Interactive**: você e o agente trabalham em conjunto. O agente sugere alterações e aguarda sua orientação antes de continuar.
- **Plan**: o agente cria um plano primeiro. Você revisa e aprova o plano antes que o agente o execute.
- **Autopilot**: o agente trabalha com autonomia total, escreve código, executa testes e itera sem aguardar instruções.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Iniciar uma sessão a partir da issue

Antes de começar, confirme que o PR das avaliações por estrelas foi integrado e que sua `main` local está atualizada.

1. Na barra lateral, selecione a pasta do repositório Tailspin Toys em **Sessions** e, na navegação superior, selecione **Issues**. Abra a issue **Allow users to filter games by category and publisher**. Essa issue já faz parte do backlog; não crie outra.
2. Selecione **New session** e escolha um **new working tree** com base na `main` atualizada.

    ![Visualização da issue no aplicativo GitHub Copilot com uma seta apontando para o botão New session](../../../_images/app-new-session-from-issue.png)

3. Confirme se a issue está anexada à sessão e selecione **Plan** no seletor de modo.

> [!NOTE]
> Se o Node.js ou o npm não forem encontrados, peça ao agente para executar `node --version` e `npm --version`. Se os comandos funcionarem no terminal, mas não na sessão, verifique o `PATH` do aplicativo ou a configuração do gerenciador de versões e feche e reabra o aplicativo completamente. Tente novamente a operação e as verificações com falha; não reinstale o npm apenas porque o agente não consegue encontrá-lo.

## Planejar o recurso de filtragem

O planejamento permite revisar a abordagem antes que o Copilot escreva o código. Como você iniciou a sessão pela issue, o Copilot já tem a solicitação como contexto. Envie:

```plaintext
Build this feature.
```

Responda às perguntas do Copilot e compare o plano com os critérios de aceitação da issue. Confirme se ele inclui a filtragem por categoria e editora, controles acessíveis, alterações no acesso a dados e testes. Discuta os comportamentos que não estiverem claros, como combinar várias categorias ou o que acontece quando nenhum jogo corresponde.

O plano deve incluir lint, testes de unidade, testes E2E e verificação de tipos, usando as ferramentas existentes no projeto. Mantenha o escopo em implementar e testar a filtragem; você criará o PR depois de concluir o fluxo de qualidade. Peça alterações no plano antes de aprová-lo e mantenha à mão o URL da issue e os esclarecimentos definidos para validar o resultado.

## Aprovar explicitamente o Autopilot

Quando estiver satisfeito com o plano, selecione **Approve and implement this plan** ou uma opção equivalente na versão instalada. Não presuma que a aprovação muda o modo: confirme se o indicador mostra **Autopilot**.

O Copilot começará a implementar o recurso. Ele seguirá o plano, gerará código e executará testes de forma iterativa.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto, revise o plano antes. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas. Interrompa somente os servidores que você iniciou.

## Revisar e verificar a implementação

Depois que o código for gerado, revise-o antes de fazer merge, como faria com qualquer outro código.

1. Abra **Changes** e examine a implementação da filtragem e os testes.
2. Compare o resultado com a issue e os esclarecimentos aprovados, incluindo combinações de categorias e editoras. Confirme se as alterações seguem as instruções existentes do repositório.
3. Examine a saída de lint, testes de unidade, testes E2E e verificação de tipos. Uma verificação ignorada não conta como aprovação.
4. Resolva falhas e execute novamente as verificações afetadas antes de aceitar a implementação. A configuração E2E do Playwright cria e serve uma versão de pré-visualização e pode reutilizar um servidor local. Confirme que o servidor testado pertence a este worktree, não a uma lição anterior.

## Explorar a nova funcionalidade

O código parece correto, mas será que funciona? Vamos iniciar o aplicativo e abrir o site em um canvas de navegador.

1. Envie este prompt para pedir ao Copilot que inicie o aplicativo e abra a página no canvas:

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. Em alguns instantes, o aplicativo será iniciado e uma janela do navegador aparecerá dentro do aplicativo Copilot.
3. Selecione uma categoria e confirme se os resultados correspondem a ela. Limpe o filtro e selecione uma editora para conferir os resultados.
4. Combine filtros de categoria e editora e compare os resultados com a issue e o plano aprovado. Se houver suporte a várias categorias, verifique se a combinação segue o comportamento acordado.
5. Teste uma combinação sem jogos correspondentes e examine o estado vazio. Limpe ou redefina os filtros e confirme se a lista completa volta a aparecer.
6. Quando terminar, peça ao Copilot para interromper o servidor de desenvolvimento e fechar o canvas:

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## Manter esta sessão para as próximas lições

Ainda não crie nem integre o PR de filtragem. Mantenha esta sessão, o worktree e a branch para as Lições 4 a 8. Em seguida, você aplicará instruções personalizadas ao código de filtragem e adicionará melhorias à skill e ao perfil de QA antes de criar e integrar o PR combinado na Lição 8. Você pode deixar a sessão ociosa depois de parar o servidor de desenvolvimento e voltar a ela na próxima lição.

## Resumo e próximos passos

Você usou diferentes modos de agente para criar e revisar um recurso. Nesta lição, você:

- iniciou uma sessão de agente a partir de uma issue do GitHub.
- definiu os requisitos no modo **Plan**.
- implementou o recurso no modo **Autopilot**.
- revisou o código.
- validou manualmente o recurso em um canvas de navegador.

Em seguida, vamos examinar mais a fundo como o código é gerado e garantir que ele siga as práticas documentadas [usando instruções personalizadas][next-lesson].

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
