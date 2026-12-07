---
title: Memória do colega
description: Saiba mais sobre as preferências compatíveis com a Memória do Colaborador e seu uso em conversas. Explore padrões de trabalho, estilos de resposta e limites de escopo de memória.
role: User, Developer
level: Beginner, Intermediate
last-substantial-update: 2026-09-22
jira: KT-22451
source-git-commit: 9efe06fee621cfb7c86ba6c05a12ba40803671b7
workflow-type: tm+mt
source-wordcount: '677'
ht-degree: 0%
---

# Memória no Colaborador

Use a Memória no Adobe CX Enterprise Coworker para salvar as preferências profissionais compatíveis e os padrões de trabalho nas conversas. Peça explicitamente ao Colaborador para lembrar de uma preferência para que você não precise repeti-la.

O colega aplica as preferências salvas automaticamente quando relevante para uma conversa posterior. Ele não cria automaticamente memórias de hábitos inferidos ou conversação comum.

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

## Preferências suportadas {#understanding-memory}

Salve as preferências nesses quatro grupos. Cada exemplo solicita explicitamente uma preferência para uso futuro.

| Grupo de preferências | Conteúdo compatível | Exemplo de solicitação |
| --- | --- | --- |
| Função e identidade | Função profissional, cargo, equipe ou nome preferencial. | Lembre-se de que sou um estrategista de marketing. |
| Contexto de trabalho / Padrões | Espaço de trabalho, sandbox, conjunto de dados, visualização de dados, conjunto de relatórios, ambiente ou fuso horário padrão, além de preferências de relatórios. | Lembre-se de que meu fuso horário padrão é América/Denver. |
| Estilo de resposta/interação | Tom, brevidade, detalhes da explicação ou estrutura de resposta. | Sempre me dê uma breve visão geral antes da explicação detalhada. |
| Formatação de Saída e de Artefato | Formato de entrega preferencial, como tabela, gráfico ou arquivo. | Lembre-se de que eu prefiro resultados em uma tabela. |

A função e a identidade abrangem o contexto profissional, não informações pessoais irrestritas.

## Salvar uma preferência {#storing-preferences-in-memory}

Declarar a preferência que você deseja que o Colaborador mantenha, em vez de assumir que ele aprenderá com um comentário transmitido.

1. Peça ao Colaborador para lembrar de uma preferência compatível, como sua sandbox padrão ou formato de saída preferencial.
1. Revise o cartão de confirmação ou a notificação no chat quando o Coworker salvar, atualizar ou remover uma memória.

O parceiro avalia se uma preferência solicitada é válida antes de salvá-la.

## Conteúdo de memória não suportado {#unsupported-memory-content}

Uma solicitação explícita não expande o que a Memória suporta. O conteúdo a seguir está fora do escopo de memória desta versão:

| Conteúdo | Exemplo |
| --- | --- |
| Regras ou lógica de negócios | Uma definição de negócios de churn como 90 dias de inatividade. |
| Mapeamentos de glossário ou terminologia | Um mapeamento de pedidos online para uma métrica de análise específica. |
| Workflows ou procedimentos reutilizáveis | Um procedimento permanente para preparar e publicar um relatório de campanha. |

Mantenha os padrões de trabalho separados do significado comercial. Uma visualização de dados padrão identifica onde você geralmente trabalha. Ela não define uma métrica, cálculo ou mapeamento de terminologia.

## Preferências salvas em conversas {#saved-preferences-in-conversations}

O colaborador aplica as preferências salvas quando elas são relevantes. Nem todas as preferências afetam todas as respostas.

Por exemplo, salve a visualização de dados padrão e sua preferência por tabelas. Em uma conversa posterior do Analytics, o Colaborador pode usar essas preferências ao selecionar o contexto de trabalho e apresentar resultados.

Esse exemplo aborda o formato padrão e de apresentação da visualização de dados, não uma definição de métrica ou cálculo de negócios salvo.

Você também pode solicitar preferências de relatórios para conjuntos de dados, conjuntos de relatórios, dimensões e filtros. O colaborador avalia se cada preferência solicitada é válida. Essas preferências não expandem o escopo da memória para regras de negócios ou mapeamentos de terminologia.

## Gerencie suas memórias {#managing-memory}

Gerenciar memórias no nível do usuário. Vá para **[!UICONTROL Personalizações]** > **[!UICONTROL Memória]** para exibir as memórias salvas, excluí-las ou desabilitar a Memória.

Para editar uma preferência salva, peça ao Colaborador para atualizá-la no chat. Por exemplo, peça para lembrar que agora você prefere tabelas em vez de gráficos.

Revise o cartão de confirmação ou a notificação no chat quando o Colaborador atualizar ou remover uma memória.

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## Histórico de memória e conversa {#memory-vs-conversation-history}

Use o histórico de conversas para retornar a um bate-papo anterior e analisar o que aconteceu. Use a Memória para transmitir as preferências selecionadas para conversas posteriores.

A memória não é um registro de todas as conversas. Salvar uma preferência não preserva um relatório, uma análise ou um fluxo de trabalho de campanha inteiro para execução posterior.

## Memória e Contexto Comercial {#memory-vs-business-context}

Use Memória para suas preferências suportadas e padrões de trabalho. O contexto de negócios diz respeito ao significado organizacional compartilhado, em vez de preferências de resposta individuais.

A memória não substitui fontes de dados organizacionais, permissões ou controles de governança. Não o use como uma base de conhecimento organizacional.

## Limites de memória {#important-considerations}

Trate a memória como personalização, não como um sistema de registro. Não confie neles como fonte oficial para dados do cliente, desempenho da campanha, requisitos legais ou decisões de segurança.

As memórias salvas não expiram por padrão.

Um padrão salvo não concede acesso a produtos ou dados do Adobe, fornece permissões adicionais ou substitui controles de governança. Siga as políticas e a orientação do administrador de sua organização.
