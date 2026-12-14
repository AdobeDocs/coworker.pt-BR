---
title: Conector externo do Databricks Genie One
description: Saiba como configurar o conector externo do Databricks Genie One no CX Enterprise Coworker com logon OAuth por pessoa e os escopos necessários para o acesso a dados.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="Este conector está na versão beta."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Conector externo do Databricks Genie One {#databricks-genie}

Use o conector externo do [!DNL Databricks Genie One] para fazer perguntas sobre seus dados do [!DNL Databricks] em linguagem simples no Adobe CX Enterprise Coworker. [!DNL Genie One] grava o SQL e retorna as respostas no chat. O conector vincula o Colaborador ao servidor MCP [!DNL Genie One] no espaço de trabalho [!DNL Databricks].

>[!AVAILABILITY]
>
>O conector externo [!DNL Databricks Genie One] está na versão beta. A documentação e a funcionalidade estão sujeitas a alterações.

## Configuração do conector {#connector-configuration}

O processo de configuração do conector tem duas partes separadas:

* **Configuração da organização:** um administrador conecta o Coworker a um espaço de trabalho [!DNL Databricks] e configura a conexão do aplicativo OAuth.
* **Acesso de membro:** cada membro entra com sua própria identidade [!DNL Databricks]. O Access segue as permissões dessa pessoa.

Cada pessoa faz logon com sua própria conta. O conector usa a autorização U2M (user-to-machine) do OAuth. Não há suporte para entrada no serviço de organização principal.

O colega de trabalho não concede [!DNL Databricks] permissões adicionais. [!DNL Databricks] impõe [!DNL Unity Catalog] permissões em cada solicitação usando a identidade da pessoa conectada.

## Pré-requisitos {#prerequisites}

Este conector funciona com [!DNL Databricks Genie One]. Não há suporte para URLs MCP de espaço [!DNL Genie] herdadas. Para conectar outro servidor MCP [!DNL Databricks], como um servidor [!DNL Databricks SQL], adicione-o separadamente como uma integração.

Antes de começar, verifique se você tem o seguinte:

* **Para configuração de organização:** uma conta com permissão para gerenciar conectores de organização no Colaborador.
* **Para o espaço de trabalho [!DNL Databricks]:** O nome de host de um espaço de trabalho em que [!DNL Genie One] está disponível. Você também precisa da ID do espaço de trabalho ao se conectar por meio de um URL regional personalizado ou herdado.
* **Para entrada por pessoa:** uma conexão de aplicativo OAuth [!DNL Databricks] e sua ID de cliente. Você também precisa de um administrador [!DNL Databricks] que possa registrar a URL de redirecionamento do Colaborador.
* **Para escopos OAuth:** O escopo `ai-gateway` para acesso de [!DNL Genie One] e `offline_access` para tokens de atualização.
* **Para [!DNL Databricks], acesse:** Workspace, [!DNL Genie] e permissões de dados para cada membro. O colega de trabalho não concede essas permissões.

>[!IMPORTANT]
>
>Nunca compartilhe segredos do cliente, tokens de acesso ou outras credenciais em capturas de tela, bate-papos ou tíquetes de suporte.

Para obter instruções, consulte a seguinte documentação do [!DNL Databricks]:

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Habilitar ou desabilitar aplicativos OAuth de parceiros](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Autorizar acesso de usuário aos Databricks com OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Configurar o conector do para sua organização {#configure-organization}

Os administradores disponibilizam o conector [!DNL Databricks Genie One] para todos na organização. As alterações na página da organização se aplicam a todos os usuários da organização. Somente um administrador da organização pode adicionar esta conexão. Os membros não podem configurá-lo no modo de exibição **[!UICONTROL Usuário]**.

1. Abra **[!UICONTROL Personalizações]**, selecione **[!UICONTROL Org]** e **[!UICONTROL Conectores Externos]**. No cartão **[!UICONTROL Databricks Genie One]**, selecione **[!UICONTROL Configurar]**.

1. Na caixa de diálogo **[!UICONTROL Configurar Databricks Genie One]**, conclua as **[!UICONTROL Configurações de conexão]**:

   | Configuração | Descrição |
   | --- | --- |
   | **[!UICONTROL hostname do Workspace]** | Obrigatório. Seu nome de host de espaço de trabalho, como `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` ou `<workspace>.azuredatabricks.net`. |
   | **[!UICONTROL Workspace ID]** | Opcional para URLs por espaço de trabalho. Necessário ao conectar por meio de uma URL regional herdada ou personalizada do [!DNL Databricks]. |

   O colega de trabalho preenche a **[!UICONTROL URL do Servidor]** automaticamente nas configurações do espaço de trabalho. Não insira uma URL MCP herdada de espaço [!DNL Genie].

1. Em **[!UICONTROL Autenticação]**, insira as credenciais para o aplicativo OAuth do espaço de trabalho. Cada membro autoriza o aplicativo com sua própria identidade [!DNL Databricks].

   | Configuração | Descrição |
   | --- | --- |
   | **[!UICONTROL ID do cliente]** | Obrigatório. A ID do cliente que [!DNL Databricks] mostra depois de criar a conexão de aplicativo. O colega de trabalho a utiliza para enviar cada pessoa à página de entrada [!DNL Databricks]. |
   | **[!UICONTROL Segredo do cliente]** | Opcional. Insira o segredo somente se tiver criado a conexão de aplicativo como um cliente confidencial. Sem um segredo do cliente, o aplicativo usa uma configuração de cliente pública. |

   O conector solicita o escopo `ai-gateway` para acesso de [!DNL Genie One] e `offline_access` para tokens de atualização. Um token com o escopo `genie` retorna HTTP 403 de [!DNL Genie One]. Não use `genie` no lugar de `ai-gateway`.

   Para obter instruções de registro, selecione **[!UICONTROL Workspace OAuth app setup]**. Siga o processo de aprovação do aplicativo OAuth pela sua organização e o acesso que ele solicitar.

   ![Configure a caixa de diálogo Databricks Genie One com uma URL de servidor gerada automaticamente, campos de ID de espaço de trabalho e nome de host de espaço de trabalho, credenciais de cliente OAuth por pessoa, protocolo MCP e um tempo limite de leitura de 300 segundos.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. Revise **[!UICONTROL Detalhes da conexão]** e selecione **[!UICONTROL Salvar conexão]**. O protocolo é MCP e o tempo limite de leitura é de 300 segundos.

1. Abra a configuração de conexão salva para entrar e testar suas ferramentas.

O conector fornece as seguintes ferramentas:

| Ferramenta | Descrição |
| --- | --- |
| `genie_ask` | Faça uma pergunta a [!DNL Genie]. |
| `genie_poll_response` | Verifique o status de uma resposta que ainda esteja em andamento. |
| `genie_get_query_result` | Recuperar resultados da consulta. |
| `genie_cancel_response` | Cancelar uma resposta. |

Um teste bem-sucedido não confirma se cada membro tem as [!DNL Databricks] permissões necessárias.

## Usar o conector como um membro {#use-as-member}

Depois que um administrador configurar o conector, abra-o a partir da sua própria visualização de **[!UICONTROL Personalizações]**. Os membros podem exibir e testar a conexão, mas não podem alterá-la ou removê-la.

1. Abra **[!UICONTROL Personalizações]**, selecione **[!UICONTROL Usuário]** e selecione **[!UICONTROL Conectores Externos]**.

1. Localize o cartão **[!UICONTROL Databricks Genie One]**. Se sua organização não tiver configurado o conector, o cartão mostrará **[!UICONTROL Não configurado]** e **[!UICONTROL Ainda não disponível. Seu administrador precisa configurar isto.]** Não há nenhum botão **[!UICONTROL Configurar]** para membros, portanto, peça ao administrador para [configurar o conector](#configure-organization).

1. Quando o cartão exibir **[!UICONTROL Entrada necessária]**, abra o conector, inicie a entrada e entre no [!DNL Databricks] com a conta desejada. Conclua todas as etapas necessárias de logon único (SSO) ou autenticação multifator (MFA).

1. Depois de retornar ao Colaborador, confirme se o conector mostra **[!UICONTROL Conectado]**. Revise as ferramentas que o administrador habilitou e selecione **[!UICONTROL Testar conexão]** se necessário.

   Um teste bem-sucedido mostra **[!UICONTROL Conexão bem-sucedida]** e o número de ferramentas disponíveis.

A exibição do membro é somente leitura. Ela mostra o status da conexão e as ferramentas que o administrador ativou. Você não insere o segredo do cliente OAuth da organização ou altera a seleção da ferramenta. Se a conexão falhar, os detalhes do conector mostrarão um erro e detalhes técnicos. Copie os detalhes técnicos e compartilhe-os com o administrador.

Um status conectado não garante acesso a dados específicos. [!DNL Databricks] espaço de trabalho, [!DNL Genie] e permissões de dados ainda se aplicam.

## Solução de problemas de acesso {#troubleshoot-access}

Se a configuração, o logon ou o acesso falhar, verifique o seguinte com o administrador:

| Problema | O que verificar |
| --- | --- |
| O URL do servidor não resolve | Insira o nome de host do espaço de trabalho correto. Inclua a ID do espaço de trabalho ao usar um URL regional personalizado ou herdado. O colega gera o URL do servidor a partir dessas configurações. |
| Falha no logon OAuth ou o URL de redirecionamento não corresponde | A conexão de aplicativo OAuth [!DNL Databricks] tem a URL de redirecionamento registrada para o ambiente de trabalho de colaboração pretendido. A ID do cliente e, se usada, o segredo do cliente estão corretos. |
| [!DNL Genie One] retorna HTTP 403 | O token OAuth tem o escopo `ai-gateway`, não o escopo `genie`. O conector também solicita `offline_access` para atualizar tokens. |
| Entrada bem-sucedida, mas [!DNL Genie] solicitações falham | O membro conectado tem o espaço de trabalho necessário, [!DNL Genie] e permissões de dados. O administrador pode revisar os detalhes técnicos e as ferramentas ativadas. |
| Um membro não pode ver ou configurar o conector | Um administrador deve configurar [!DNL Databricks Genie One] na exibição **[!UICONTROL Org]** primeiro. Os membros não podem criar esta conexão. |
