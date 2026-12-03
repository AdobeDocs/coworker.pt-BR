---
title: Gerenciar Créditos no Colaborador
description: Saiba como visualizar o uso de crédito, definir limites de crédito mensais para usuários e entender alertas no Adobe CX Enterprise Coworker. Monitore o consumo e controle os gastos de sua organização.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
hide: true
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 08b78e73c4ae2442996a0c20f9b9ea628ece287f
workflow-type: tm+mt
source-wordcount: '1131'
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
1. Abra o menu de perfil e selecione **[!UICONTROL Configurações de administração]**.
1. **[!UICONTROL Créditos]** do Select.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

<!-- FLAG: The PRD uses "Admin Settings > Credits > Credit usage". The demo used "Credit management". Confirm the card, page, and tab names. -->

## Exibir uso de crédito {#view-credit-usage}

Use a exibição de uso para monitorar o consumo da sua organização e de cada usuário. Os dados de uso são atualizados em quatro horas, portanto, as atividades recentes podem não aparecer ainda.

1. Abra o gerenciamento de crédito. Para obter instruções, consulte [Abrir gerenciamento de crédito](#open-credit-management).
1. Revise o resumo da organização, que mostra:

   * **[!UICONTROL Licenciado]:** os créditos incluídos em seu contrato.
   * **[!UICONTROL Consumido]:** Os créditos de colega de trabalho que sua organização usou.
   * **[!UICONTROL Disponível]:** Os créditos restantes (licenciados menos consumidos).
   * **[!UICONTROL Uso %]:** o compartilhamento de créditos licenciados que você usou.
   * **Período do contrato:** as datas de início e término do seu contrato.

   Os créditos consumidos são redefinidos no aniversário da data de início da sua licença. Os créditos não utilizados não são transferidos.

   <!-- FLAG: Confirm exact UI labels (PRD: Licensed, Consumed, Available, Usage %, contract start/end). Demo used "total license credits", "credits used", "remaining credits". -->

1. Revisar uso de crédito ao longo do tempo. Alterne entre exibições mensais e cumulativas e escolha um período de 3, 6 ou 12 meses ou um intervalo personalizado. A exibição cumulativa mostra uma linha de créditos licenciada, para que você possa ver se está no caminho certo para o seu contrato.

   <!-- FLAG: PRD V4 is marked Done and describes the monthly/cumulative toggle and periods. Confirm default view. The demo also mentioned daily usage. -->

1. Revise a tabela de usuários para ver quantos créditos cada usuário usou este mês, seu limite e a porcentagem de seu limite usada. Pesquise, classifique e filtre a tabela e exporte-a como um arquivo CSV. A tabela mostra quando os dados foram atualizados pela última vez.

   <!-- FLAG: PRD V1 lists columns user, credits this month, limit, % of limit. Confirm final columns and filters (PRD says filter by group, status, date, but groups aren't in the December release). -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

>[!NOTE]
>
>Os créditos mostrados em Colaborador contam apenas os créditos de Colaborador. O total de créditos de IA no uso de licença [!DNL Adobe Experience Platform] também inclui créditos de outros agentes, como aqueles em [!DNL Adobe Experience Manager]. Os dois números diferem por essa razão.

## Definir limites de crédito mensais {#set-credit-limits}

Defina um limite de crédito mensal para controlar quantos créditos cada usuário pode gastar. É possível definir limites para um usuário, uma seleção de usuários ou todos listados. Os limites são redefinidos no início de cada mês (UTC), independentemente do período do contrato.

1. Abra o gerenciamento de crédito. Para obter instruções, consulte [Abrir gerenciamento de crédito](#open-credit-management).
1. Abra a lista de usuários.

   A lista inclui usuários e contas técnicas (serviço) que têm acesso ao Colaborador. Os usuários bloqueados do Colaborador não estão qualificados e não recebem créditos.

   <!-- FLAG: Confirm the name of the control or tab for limits. PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select para um ou mais usuários. Se sua organização tiver muitos usuários, use a pesquisa ou os filtros para encontrá-los.
1. Select **[!UICONTROL Defina limite]** e escolha uma das seguintes opções:

   * **[!UICONTROL Limite sugerido]:** O parceiro calcula um limite mensal para cada usuário. Para obter detalhes, consulte [Como o limite sugerido é calculado](#suggested-limit).
   * **[!UICONTROL Limite personalizado]:** Insira o número de créditos que os usuários selecionados podem gastar a cada mês. Por exemplo, insira 100 para limitar 50 usuários selecionados a 100 créditos por mês cada um. Digite 0 para permitir que um usuário abra o Coworker, mas impeça-o de enviar prompts.
   * **[!UICONTROL Sem limite]:** Isentar os usuários selecionados do limite. O uso delas ainda é rastreado. Use essa opção para usuários que precisam explorar o que o Colaborador pode fazer, como executivos ou administradores.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Revise o resumo da sua seleção.
1. Selecione **[!UICONTROL Aplicar]**.

   A lista de usuários mostra o limite mensal para cada usuário selecionado. Os novos usuários obtêm o limite padrão a partir da primeira utilização, se você definir um.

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
