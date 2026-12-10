---
title: Gerenciar Créditos no Colaborador
description: Saiba como visualizar o uso de crédito, definir limites de crédito mensais para usuários e entender alertas no Adobe CX Enterprise Coworker. Monitore o consumo e controle os gastos de sua organização.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Gerenciar créditos no Colaborador {#manage-credits}

Use o gerenciamento de crédito no Adobe CX Enterprise Coworker para ver quantos créditos sua organização e cada usuário gastam e para definir limites de crédito mensais para os usuários. Os limites de crédito ajudam a manter o uso do Colaborador dentro da sua licença.

>[!NOTE]
>
>A gestão de crédito está a ser gradualmente lançada. Se você não vir **[!UICONTROL Créditos]** em **[!UICONTROL Configurações de administração]**, sua organização ainda não o tem.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Antes de começar {#before-you-begin}

Você deve ser um administrador de Colaborador para exibir o uso de crédito ou definir limites de crédito. Você não precisa de uma licença do Adobe Experience Platform para usar o gerenciamento de crédito.

* Sua organização deve ter uma licença de Colaborador que inclua créditos.
* Você deve ser um **[!UICONTROL Administrador do Sistema]** para sua organização ou um **[!UICONTROL Administrador do Produto]** de [!DNL Adobe Experience Platform] em [!DNL Adobe Admin Console]. Para obter detalhes, consulte [Controle de acesso para colaborador](./access-control.md#add-coworker-admins).

Os usuários que não são administradores não veem **[!UICONTROL Configurações de administração]**.

## Como funciona o gerenciamento de crédito {#how-credits-work}

Cada organização tem um número total de créditos de licença para seu período de contrato. O colega de trabalho usa os créditos conforme as pessoas o usam. O gerenciamento de crédito oferece aos administradores os seguintes controles:

* **Visibilidade:** veja os créditos licenciados, consumidos e disponíveis para sua organização, uso ao longo do tempo e uso para cada usuário.
* **Limites:** Defina um limite de crédito mensal para cada usuário.
* **Alertas:** usuários e administradores recebem notificações quando o uso se aproxima de um limite.
* **Imposição:** quando um usuário atinge um limite, o Colaborador bloqueia novos prompts desse usuário até que o limite seja redefinido ou você o aumente.

Os limites estão desativados por padrão. Até que você defina um limite, nada muda para seus usuários. Os limites de crédito se aplicam a usuários individuais. Os limites para grupos de usuários ainda não estão disponíveis.

## Abrir gerenciamento de crédito {#open-credit-management}

1. Abra a experiência do Colaborador. Para obter instruções, consulte [Entrar no Colaborador](/help/chat/ui-guide.md#sign-in).
1. Abra o menu de perfil e clique em **[!UICONTROL Configurações de administração]**.
1. Clique em **[!UICONTROL Créditos]**.

   A página **[!UICONTROL Créditos]** é aberta com duas guias: **[!UICONTROL Visão geral]** e **[!UICONTROL Uso de crédito]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## Exibir uso de crédito {#view-credit-usage}

Use a exibição de uso para monitorar o consumo da sua organização e de cada usuário. Os dados de uso são atualizados em quatro horas, portanto, as atividades recentes podem não aparecer ainda.

1. [Abrir gerenciamento de crédito](#open-credit-management).

   ![Página de créditos mostrando os gráficos de uso, uso do contrato para o período selecionado e uso.](./assets/credits-overview.png)

1. Clique em **[!UICONTROL Visão geral]**.
1. Select um tipo de ponto no primeiro menu suspenso, por exemplo, **[!UICONTROL Mês]**.
1. Select um ponto usando as setas ou o segundo menu suspenso.

   Todas as datas estão em UTC. A página mostra a data em que os dados são executados.

1. Revise o **[!UICONTROL Uso do contrato]**, que mostra seu uso para todo o período do contrato.

   * Uma barra de andamento mostra os créditos usados do total de créditos de contrato, por exemplo, 3.297 de 40.000 créditos usados (8%), e os créditos restantes.
   * Um indicador de status mostra se você está dentro do seu limite, por exemplo, **[!UICONTROL Dentro do limite]**.
   * A fonte de dados (**[!UICONTROL Uso da licença]**) e a data e hora da última atualização aparecem abaixo da barra de progresso.

1. Revise os cartões de resumo do período selecionado.

   * **[!UICONTROL Créditos do contrato]** mostra os créditos incluídos no seu contrato, com as datas inicial e final do período do contrato.
   * **[!UICONTROL Usado]** mostra os créditos usados no período selecionado, com uma comparação com o período anterior.
   * **[!UICONTROL Restante]** mostra os créditos restantes em seu contrato, com o uso médio diário para o período selecionado.

   Os créditos consumidos são redefinidos no aniversário da data de início da sua licença. Os créditos não utilizados não são transferidos.

1. Revise os gráficos de uso.

   * **[!UICONTROL Uso cumulativo]** mostra a soma acumulada de créditos usada no período selecionado.
   * **[!UICONTROL Uso diário]** mostra os créditos usados por dia no período selecionado. Uma linha tracejada mostra a média diária.
   * **[!UICONTROL Totais mensais]** mostra os créditos usados em cada mês do seu período de contrato. Select um mês para visualizá-lo. O primeiro mês pode cobrir apenas parte do mês se o período do contrato começar parcialmente.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Clique em **[!UICONTROL Uso do crédito]**.
1. Revise a tabela de usuários.

   A página mostra a data em que o uso é redefinido e a data e a hora em que os limites foram atualizados pela última vez. A tabela tem as seguintes colunas.

   * **[!UICONTROL Usuário]** mostra o nome e o endereço de email de cada usuário. Clique no cabeçalho da coluna para classificar a tabela.
   * **[!UICONTROL Créditos deste mês]** mostra os créditos que o usuário usou este mês.
   * **[!UICONTROL Limite mensal]** mostra o limite do usuário ou **[!UICONTROL Nenhum limite]** se o usuário for isento.
   * **[!UICONTROL % do limite]** mostra a porcentagem do limite que o usuário usou, com uma barra de progresso.
   * **[!UICONTROL Status]** mostra se o usuário está **[!UICONTROL Ativo]**, **[!UICONTROL Inativo]** ou se atingiu o limite (**[!UICONTROL Limite atingido]**).

   Um contador acima da tabela mostra quantos usuários estão listados, por exemplo, 50 de 126. Para localizar um usuário, digite um nome ou endereço de email em **[!UICONTROL Pesquisar]**.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

Para ir para as configurações de limite, clique em **[!UICONTROL Gerenciar limites]** na guia **[!UICONTROL Visão geral]**.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>Os créditos mostrados em Colaborador contam apenas os créditos de Colaborador. O total de créditos de IA no uso de licença [!DNL Adobe Experience Platform] também inclui créditos de outros agentes, como aqueles em [!DNL Adobe Experience Manager]. Os dois números diferem por essa razão.

## Definir limites de crédito mensais {#set-credit-limits}

Defina um limite de crédito mensal para controlar quantos créditos cada usuário pode gastar. É possível definir limites para um usuário, uma seleção de usuários ou todos os usuários. Os limites são redefinidos no início de cada mês (UTC), independentemente do período do contrato. A guia **[!UICONTROL Uso de crédito]** mostra a data da próxima redefinição.

1. [Abrir gerenciamento de crédito](#open-credit-management).
1. Clique em **[!UICONTROL Uso do crédito]**.

   ![Guia de uso de crédito mostrando a tabela de usuários com seus limites mensais e o botão Definir limite para todos os usuários.](./assets/credit-usage.png)

   A tabela lista usuários e contas técnicas (serviço) que têm acesso ao Colaborador. Os usuários bloqueados do Colaborador não estão qualificados e não recebem créditos.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select permite que os usuários definam um limite para.

   * Para selecionar um usuário, clique no ícone de edição na linha do usuário.
   * Para selecionar vários usuários, marque a caixa de seleção ao lado de cada usuário e clique em **[!UICONTROL Definir limite]**. Para localizar usuários, digite um nome ou endereço de email em **[!UICONTROL Pesquisar]**.
   * Para selecionar todos os usuários, clique em **[!UICONTROL Definir limite para todos os usuários]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Escolha uma das opções a seguir.

   * **[!UICONTROL Limite sugerido]:** O parceiro calcula um limite mensal para cada usuário. Para obter detalhes, consulte [Como o limite sugerido é calculado](#suggested-limit).
   * **[!UICONTROL Limite personalizado]:** Insira o número de créditos que os usuários selecionados podem gastar a cada mês. Por exemplo, insira 100 para limitar 50 usuários selecionados a 100 créditos por mês cada um. Digite 0 para permitir que um usuário abra o Coworker, mas impeça-o de enviar prompts.
   * **[!UICONTROL Sem limite]:** Isentar os usuários selecionados do limite. O uso delas ainda é rastreado. Use essa opção para usuários que precisam explorar o que o Colaborador pode fazer, como executivos ou administradores.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Revise o resumo da sua seleção.
1. Clique em **[!UICONTROL Aplicar]**.

   A lista de usuários agora mostra o limite mensal para cada usuário selecionado. Os novos usuários obtêm o limite padrão a partir da primeira utilização, se você definir um.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### Como o limite sugerido é calculado {#suggested-limit}

O limite sugerido divide os créditos que você tem disponíveis a cada mês pelo número de usuários elegíveis e arredonda o resultado para os 100 créditos mais próximos. Os créditos disponíveis a cada mês são os créditos remanescentes para o período do contrato atual divididos pelos meses restantes no contrato. Usuários qualificados são usuários que têm acesso ao Colaborador e não são isentos. O Colaborador recalcula a sugestão quando seu contrato é renovado.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Entender alertas e limites {#alerts-and-enforcement}

O colega de trabalho notifica os usuários e administradores quando o uso se aproxima de um limite mensal e impõe o limite quando um usuário o atinge. Os alertas só começam depois que você define um limite.

| Uso | O que os usuários veem | O que os administradores recebem |
| --- | --- | --- |
| 80% ou 90% do limite | Um aviso acima da barra de prompts e uma notificação, uma vez por limite a cada mês. | Quando o primeiro usuário em sua organização atingir 80%, os administradores receberão uma notificação imediata. Os usuários posteriores aparecem em um resumo semanal. |
| 100% do limite | Novos prompts estão bloqueados. A barra de prompts está desativada e uma mensagem mostra quem contatar. | O resumo semanal inclui usuários que atingiram o limite. |

Lembre-se do seguinte:

* Um prompt que já foi iniciado sempre é finalizado, mesmo que leve o usuário além do limite. O colaborador verifica o limite antes de cada prompt ser iniciado.
* Um bloco pode ter efeito em até 20 minutos depois que um usuário ultrapassa o limite.
* O resumo semanal é enviado na segunda-feira às 9:00 UTC. Ela mostra o número de usuários a 80% ou mais de seu limite e o número a 100%, sem nomes individuais. Você não pode mudar o dia ou a hora.
* As notificações vão para os canais que cada pessoa selecionou em suas preferências de notificação. Usuários e administradores não recebem um email dedicado.
* Os alertas no nível da organização, por exemplo, quando toda a organização atinge 80% de seus créditos licenciados, ainda não estão disponíveis.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

Quando um usuário é bloqueado, ele pode abrir uma caixa de diálogo que lista os administradores da sua organização com seus nomes e endereços de email. Para permitir que o usuário continue, [aumente ou remova seu limite mensal](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## Mais ajuda sobre este tópico {#more-help}

* [Controle de acesso para colaborador](./access-control.md)
* [Auditoria de Eventos de Colaborador](./audit.md)
