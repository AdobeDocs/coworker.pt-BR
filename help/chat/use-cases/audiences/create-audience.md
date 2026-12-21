---
title: Criar um público-alvo com SQL no Co-worker
description: Saiba como definir e dimensionar um público-alvo do SQL no Colaborador, confirmar um build do Data Distiller e agendar atualizações de público-alvo.
keywords: Colaborador, Criar público, SQL, Distiller de dados, atualização de público
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 69cece8cc09f3233b13d8ece6227f7777f98f473
workflow-type: tm+mt
source-wordcount: '1699'
ht-degree: 1%
---
# Criar um público-alvo com SQL no Co-worker

>[!AVAILABILITY]
>
>Criar público-alvo estará disponível com capacidade limitada até 1º de fevereiro de 2027. Se precisar de acesso antes disso, entre em contato com a equipe de conta.

Transforme os dados do cliente em seu data lake em um público-alvo da Adobe Experience Platform para uma campanha. No Adobe CX Enterprise Coworker, descreva quem deve qualificar ou fornecer seu próprio SQL. Você pode verificar os critérios de associação e o tamanho estimado do público sem consumir horas de computação do Data Distiller antes de [criar o público](#create-an-audience).

Para manter a participação atual à medida que os clientes se qualificam ou desistem, [agende atualizações recorrentes](#keep-updated).

## Pré-requisitos {#prerequisites}

Antes de criar um público-alvo, confirme o seguinte:

- Sua organização deve ter um direito ao Data Distiller e acesso à criação de público-alvo SQL no Co-worker.
- Os campos usados para definir a associação de público devem estar presentes em um ou mais conjuntos de dados do data lake que você pode consultar com o Serviço de consulta. Um campo disponível somente no Perfil do cliente em tempo real não pode ser usado na consulta.
- A saída `SELECT` deve incluir a identidade como uma coluna de cadeia de caracteres de nível raiz. Um campo de origem aninhado pode servir como identidade se a consulta o projetar em um alias de cadeia de caracteres de nível raiz. O colaborador converte IDs numéricas em sequência de caracteres automaticamente.

## Quando usar Criar público-alvo {#when-to-use}

Use Criar público-alvo para as seguintes tarefas.

### Criar lógica complexa

Use o SQL para definir a associação entre conjuntos de dados e cálculos. Por exemplo:

- Localize clientes cujo valor médio de pedido nos últimos seis meses esteja entre os 10% superiores de sua região (funções de janela e percentis).
- Encontre clientes que compraram na categoria A, mas nunca na categoria B, em dois conjuntos de dados de transação separados (junção de vários conjuntos de dados com uma antiassociação).
- Encontre residências onde dois ou mais membros fizeram uma compra (agregação em uma chave que não é o perfil).

### Criar públicos-alvo a partir de dados brutos no data lake

Os dados de transação importados de sistemas de ERP (Enterprise Resource Planning, planejamento de recursos corporativos) ou POS (Point-of-Sale, ponto de venda) podem ajudá-lo a identificar compradores obsoletos. Para identificar visitantes da loja, associe os dados de visita da loja com os registros do cliente do sistema de gerenciamento de relacionamento com o cliente (CRM). Você também pode criar públicos-alvo com base em datas futuras, como proprietários de veículos devido a uma visita de serviço ou proprietários de animais cujos animais de estimação devem ser tratados em um determinado intervalo de datas.

### Manter um público-alvo recorrente atualizado

Escolha a frequência com que a associação de público-alvo será atualizada. Por exemplo, atualize diariamente para identificar clientes com aniversários nos próximos sete dias ou compradores que abandonaram um carrinho com valor superior a US$ 100 nas últimas 48 horas. Atualize mensalmente para identificar membros de fidelidade que descartaram um nível naquele mês.

## Quando não usar Criar público-alvo {#not-a-fit}

Use a tabela para ver quais tarefas exigem um fluxo de trabalho diferente e quais podem ser abordadas ajustando sua consulta ou agendamento de atualização.

| Necessidade | Por que não cabe | Alternativa |
| --- | --- | --- |
| Públicos-alvo em tempo real ou streaming | As criações são em lote e levam minutos, não segundos. | Use a segmentação de borda ou transmissão no Construtor de segmentos. |
| Editar a definição de um público-alvo existente no chat | O colega de trabalho não pode alterar uma definição existente. | Recrie o público com um novo nome. |
| Excluir um público do chat | A exclusão de públicos-alvo não está disponível no Colaborador. | Exclua o público na interface do usuário **[!UICONTROL Públicos-alvo]**. |
| Adicionar membros de forma incremental | Cada atualização substitui a associação de público-alvo completa pelo resultado da consulta. | Escreva a query para retornar todos que devem pertencer ao público após a atualização. |
| Identidade que permanece aninhada na saída `SELECT` | A plataforma requer uma coluna de cadeia de caracteres de nível raiz na saída. | Projete o campo de origem aninhado em um alias de cadeia de caracteres de nível raiz. O colaborador converte IDs numéricas em sequência de caracteres automaticamente. |
| Atualizar com mais frequência do que uma vez por hora | Não há suporte para atualizações sub-horárias. | Escolha uma cadência suportada, como diária, semanal ou mensal. |
| Públicos-alvo com base em regras nos atributos do perfil | Eles são criados com uma habilidade separada. | Use a habilidade de criação de público-alvo com base em regras, que funciona por meio do Construtor de segmentos. |

## Criar um público-alvo {#create-an-audience}

Você pode revisar e revisar os critérios de público-alvo antes de confirmar as horas de computação do Data Distiller. O colega de trabalho começa a criar o público-alvo somente após sua confirmação.

1. Em Colaborador, descreva o público-alvo que você deseja criar. Por exemplo:

   > Crie um público-alvo de clientes que compraram um produto na categoria Alimentos para cães nos últimos 90 dias, mas não fizeram nenhuma compra nos últimos 30 dias. Usar email como identidade.

   O parceiro identifica os conjuntos de dados relevantes e solicita que você confirme qual deles você quer dizer, caso o nome de um conjunto de dados seja ambíguo. Ele verifica quais colunas contêm dados antes de usá-las na query.

   Se você já tiver uma instrução `SELECT` que define a associação de público-alvo, cole-a na conversa.

1. Revise o filtro de associação e a contagem estimada.

   Verifique se o filtro corresponde à solicitação. Se uma coluna usada pelo filtro estiver populada de forma esparsa, o Colaborador relata quantas linhas contêm um valor. Isso pode ajudar a explicar uma contagem menor do que o esperado. Se o filtro não corresponder à sua solicitação, peça ao Colaborador para revisá-lo antes de continuar.

   O colega valida a sintaxe SQL com o Serviço de Consulta e usa `DISTINCT` ou `GROUP BY` para retornar uma linha por identidade. Ela aplica o filtro final e usa `COUNT(DISTINCT identity)` para estimar quantas identidades distintas se qualificam. Essa estimativa não consome horas de computação do Data Distiller.

1. Forneça os detalhes do público.

   O colaborador solicita todos os detalhes necessários na tabela abaixo que você ainda não tenha fornecido. Você também pode especificar um schema existente.

   | Detalhe | Descrição |
   | --- | --- |
   | Nome do público-alvo | Comece com uma letra ou um sublinhado. Use somente letras, dígitos e sublinhados após o primeiro caractere. Os nomes dos públicos-alvo são exclusivos e não diferenciam maiúsculas de minúsculas na sandbox. |
   | Coluna de identidade principal | A coluna da cadeia de caracteres de nível raiz na saída do `SELECT` que identifica uma pessoa, como email, ID de CRM, ECID, telefone ou ID do cliente. Para um campo de origem aninhado, use seu alias de saída. |
   | Namespace de identidade | Confirme o namespace que corresponde à coluna de identidade, como Email, ECID, CRMID, Telefone ou um namespace personalizado definido por sua organização. |
   | Esquema (opcional) | O título de um esquema XDM existente ao qual anexar o público-alvo. Se você deixá-lo em branco, a plataforma gerará um schema ad-hoc automaticamente. |

1. Confirme se você deseja que o Co-worker crie o público-alvo.

   Revise o nome do público-alvo, as configurações de identidade, o filtro de associação e a contagem estimada. Se o Colaborador relatar que o SQL restringe seus critérios, revise a diferença e solicite alterações antes de confirmar.

   A criação do público-alvo consome horas de computação do Data Distiller e começa somente após a confirmação. Atualizações recorrentes exigem aprovação separada.

   O colega retorna uma ID de consulta e executa a solicitação em segundo plano em um cluster dedicado do Data Distiller. A solicitação normalmente leva de 5 a 15 minutos, mas pode levar até cerca de 30 minutos. Você pode verificar o progresso na conversa, retornar mais tarde para obter uma atualização ou enviar outras solicitações de público-alvo em paralelo.

1. Revise o resultado em Colaborador.

   Se o Colaborador criar o público-alvo com sucesso, ele informará o nome do público-alvo e a ID do conjunto de dados criado. Para localizar o público no Adobe Experience Platform, abra **[!UICONTROL Públicos-alvo]**, filtre pela origem **[!UICONTROL Data Distiller]** e procure o nome do público-alvo relatado pelo Colaborador.

   Se a solicitação falhar, o Co-worker mostrará a mensagem de erro original, explicará o que deve ser alterado e oferecerá uma nova tentativa. Corrija o problema antes de tentar novamente. Para obter ajuda com erros comuns, consulte [Solução de problemas](#troubleshoot).

## Manter um público atualizado {#keep-updated}

Se as atualizações programadas estiverem ativadas para sua organização, você poderá solicitar que o Colaborador atualize o público-alvo após a criação inicial. Por exemplo, &quot;Atualize esse público-alvo diariamente às 06:00 UTC&quot;. O colaborador salva a instrução de atualização como um modelo de Serviço de Consulta.

Revise a frequência de atualização (por exemplo, diariamente, semanalmente ou mensalmente) e o horário agendado em UTC. Cada execução consome horas de computação do Data Distiller e substitui a associação completa de público-alvo pelo resultado da consulta atual. Os membros recém-qualificados são adicionados e os membros que não se qualificam mais são removidos.

O colaborador solicita uma aprovação separada antes das atualizações do agendamento. Se você escolher uma programação sem data final, confirme se deseja que ela seja executada até que você a interrompa.

Você pode pedir ao Colaborador para listar seus cronogramas, pausar um cronograma, alterar sua frequência, excluí-lo ou assinar alertas de falha. A exclusão de um agendamento interrompe atualizações futuras. O público-alvo em si permanece disponível.

## Solução de problemas {#troubleshoot}

Use esta tabela para identificar e resolver problemas comuns com os públicos-alvo SQL no Co-worker.

| Problema | Causa | O que fazer |
| --- | --- | --- |
| A contagem estimada é menor do que o esperado | Alguns registros podem não ter valor em uma coluna usada pelo filtro. | Verifique se há um aviso sobre valores ausentes. Se o filtro excluir registros que você esperava incluir, peça ao Colaborador para revisá-lo. |
| A build falha com &quot;coluna não encontrada&quot; | A consulta faz referência a uma coluna que não está no conjunto de dados. | Atualize a solicitação ou o SQL para usar uma coluna com colega confirmada nos dados. |
| A criação falha com um nome de público-alvo duplicado | Outro público-alvo na sandbox já usa o nome. Os nomes não diferenciam maiúsculas de minúsculas. | Use um nome de público-alvo diferente. |
| A criação falha devido à coluna de identidade | A coluna de identidade não é uma coluna de cadeia de caracteres de nível raiz na saída `SELECT`. | Projete a identidade em um alias de cadeia de caracteres de nível raiz na saída, mesmo se o campo de origem estiver aninhado. O colaborador converte IDs numéricas em sequência de caracteres automaticamente. |
| É necessário alterar uma definição de público-alvo | O colega de trabalho não pode editar uma definição existente. | Recrie o público com um novo nome. |
| É necessário excluir um público-alvo | O colega de trabalho não exclui públicos. | Exclua o público na interface do usuário **[!UICONTROL Públicos-alvo]**. |
| Falha ao iniciar a criação ou atualização de público-alvo | Sua organização pode não ter os direitos necessários do Data Distiller. | Revise o erro no Colaborador. Se não tiver certeza se sua organização tem o direito, peça ao administrador do Adobe para verificá-lo. |
| Você não pode criar públicos-alvo do SQL no Co-worker | Sua organização pode ter um direito ao Data Distiller, mas ainda precisar de acesso à criação de público-alvo SQL no Co-worker. | Durante o lançamento limitado, entre em contato com a equipe de conta da Adobe para solicitar acesso. |

## Informações relacionadas {#related-information}

Use estes guias para preparar e verificar o query que define seu público-alvo:

- [Preparação de Dados SQL no Colaborador](https://experienceleague.adobe.com/pt-br/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep) mostra como gravar, visualizar e refinar seu SQL.
- [Executar Consulta no Colaborador](../data-insights/sql-execution.md) mostra como executar uma consulta somente leitura e inspecionar os resultados antes de criar o público-alvo.
