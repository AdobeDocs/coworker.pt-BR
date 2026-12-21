---
title: Executar Consulta SQL do Distiller no Colaborador
description: Saiba como executar consultas SQL do Distiller somente leitura no Coworker, entender os limites de execução e solucionar problemas de resultados e falhas de consultas.
keywords: Colaborador, Executar consulta, SQL, Serviço de consulta, consultas somente leitura
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# Executar Consulta SQL do Distiller no Colaborador

>[!AVAILABILITY]
>
>Executar Distiller SQL Query estará disponível com capacidade limitada até 1º de fevereiro de 2027. Se precisar de acesso antes disso, entre em contato com a equipe de conta.

Para responder uma pergunta sobre seus dados do Adobe Experience Platform, faça-a no Adobe CX Enterprise Coworker. Você pode revisar o SQL e usar Executar Consulta Distiller SQL para obter a resposta na mesma conversa. Executar Consulta Distiller SQL executa consultas somente leitura no Serviço de consulta.

Por exemplo, pergunte &quot;Quantos registros há no meu conjunto de dados `web_events`?&quot; Revise o SQL gerado pelo Co-worker e peça ao Co-worker para executá-lo. A consulta retorna uma linha que contém o número total de registros no conjunto de dados.

## Instruções suportadas {#read-only}

Executar Consulta SQL do Distiller aceita uma única instrução `SELECT` ou `WITH ... SELECT` por solicitação. Ele rejeita instruções que gravam ou alteram dados e solicitações que contêm mais de uma instrução.

| Declaração | Suportado |
| --- | --- |
| `SELECT` | Sim |
| `WITH` (expressão de tabela comum) seguido por um `SELECT` | Sim |
| `INSERT` | Não |
| `CREATE TABLE AS SELECT` (CTAS) | Não |
| `DROP` | Não |
| Outras instruções que gravam ou alteram dados | Não |
| Várias instruções em uma solicitação | Não |

A opção Executar Consulta SQL do Distiller não oferece suporte a gravações ou exportações grandes. Para salvar os resultados da consulta como um conjunto de dados do Experience Platform, consulte [Gerar conjuntos de dados de saída a partir dos resultados da consulta](https://experienceleague.adobe.com/pt-br/docs/experience-platform/query/ui/create-datasets).

## Limites {#limits}

Os limites a seguir se aplicam a Executar Consulta Distiller SQL.

### Tempo de execução {#runtime}

O colaborador aguarda até 10 minutos para um resultado de consulta. Se a consulta atingir esse tempo limite, o Colaborador fechará a conexão sem retornar um resultado. O tempo limite por si só não confirma se o Serviço de consulta cancelou a consulta.

Para reduzir o tempo de execução, adicione filtros, restrinja o intervalo de datas ou selecione apenas as colunas necessárias.

Executar Consulta SQL do Distiller é executado em um cluster de Serviço de Consulta interativo quente a um custo negligenciável. Criar um público-alvo e executar cada atualização de público-alvo agendada consome horas de computação do Data Distiller.

### Tamanho do resultado {#result-size}

Enquanto você refina uma consulta, a habilidade [Preparo de Dados SQL](../data-management/sql-data-prep.md) pode visualizar até cinco linhas. Quando você executa a consulta com Executar Consulta Distiller SQL, os seguintes limites se aplicam ao resultado.

| Configuração | Valor |
| --- | --- |
| Limite de linha padrão | 1.000 linhas |
| Limite máximo de linhas | 10.000 linhas |

Se a consulta produzir mais linhas de resultado do que o limite permite, o Co-worker retornará apenas as linhas até esse limite. Um resultado com exatamente quantas linhas quanto o limite ainda pode ser concluído.

Se você precisar do número total de registros correspondentes, peça ao Co-worker para executar uma consulta de `COUNT(*)` com os mesmos filtros. Para ver os totais por categoria, agregue os dados com `GROUP BY`. Para inspecionar registros individuais, refine a consulta com um filtro. Para salvar os resultados da consulta como um conjunto de dados, consulte [Gerar conjuntos de dados de saída a partir dos resultados da consulta](https://experienceleague.adobe.com/pt-br/docs/experience-platform/query/ui/create-datasets).

### Simultaneidade {#concurrency}

Executar Consulta SQL do Distiller e a interface do usuário do Serviço de Consulta compartilham o pool de sessões interativas para a sandbox. Os queries de qualquer interface podem usar todas as sessões disponíveis.

Se o pool estiver cheio, o Co-worker aguardará e tentará novamente uma vez automaticamente.

## Acesso aos dados e permissões {#data-access}

Você pode consultar somente os dados que já tem permissão para acessar no Adobe Experience Platform.

## Solução de problemas de execução SQL {#troubleshoot}

Use essa tabela se a consulta falhar ou retornar menos linhas do que o esperado.

| Problema | Causa | O que fazer |
| --- | --- | --- |
| O colaborador rejeita a instrução SQL | A solicitação contém várias instruções ou uma instrução não compatível. | Reescreva a consulta como uma única instrução `SELECT` ou `WITH ... SELECT`. Consulte [Instruções com suporte](#read-only). |
| O colega de trabalho atinge o tempo limite após 10 minutos sem retornar um resultado | O colega atingiu seu limite de espera e fechou a conexão. | Adicione filtros, restrinja o intervalo de datas ou selecione menos colunas antes de executar a consulta revisada. |
| Você recebe menos linhas do que o esperado | A consulta pode ter produzido mais linhas do que o [limite de resultados](#result-size) permite. | Para um total, peça ao Colaborador para contar os registros correspondentes com `COUNT(*)` e os mesmos filtros. Para inspecionar registros individuais, restrinja a consulta. |
| A consulta falha porque o pool da sessão está cheio | Todas as sessões interativas estão em uso. | Execute a consulta novamente mais tarde. |

## Informações relacionadas {#related-information}

Para workflows relacionados do Colaborador, consulte os seguintes guias:

- [Preparar e gerenciar dados com o SQL](../data-management/sql-data-prep.md)
- [Criar um público-alvo com SQL no Co-worker](../audiences/create-audience.md)
