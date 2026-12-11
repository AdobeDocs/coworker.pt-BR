---
description: Um guia passo a passo para gerar uma campanha de email no Adobe CX Enterprise Coworker para equipes, desde escrever prompts até revisar e exportar sua campanha.
title: Criar uma campanha de email
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: 2ceb60f43620f379feed75325d9b61ef2aa3aa31
workflow-type: tm+mt
source-wordcount: '1168'
ht-degree: 0%
---
# Criar uma campanha de email {#create-an-email-campaign}

Saiba como gerar e revisar campanhas de email completas em minutos.

## Antes de começar

Verifique se você tem:

* Uma Adobe CX Enterprise Coworker ativa para a conta de equipes ([inscreva-se aqui](https://coworker-campaigns.experience.adobe.com/){target="_blank"} se você ainda não tiver uma).

* Sua marca adicionada em **Contexto** > **Marcas**.

* (Opcional, mas recomendado) Um modelo de email do HTML carregado em **Contexto** > **Modelos de email**.

* Um CSV de público-alvo pronto para upload.

* Uma ideia clara do objetivo da campanha (por exemplo, &quot;conquistar clientes antigos&quot; ou &quot;convidar usuários de avaliação para um webinário&quot;).

## Etapa 1: iniciar um novo chat

Na home page, você tem três maneiras de começar:

**Opção 1**: digite um prompt na barra de prompts central.

_Quando usar: Quando você souber exatamente o que deseja._

**Opção dois**: escolha um modelo pronto na seção **Modelos de campanha** abaixo da barra de prompts.

_Quando usar: quando você não tem certeza do que deseja._

**Opção três**: use a opção &quot;Ajude-me a avisar&quot; na lista suspensa na barra de prompts para que o Colaborador das equipes o oriente a escrever seu prompt.

_Quando usar: quando você tiver uma ideia do que deseja, mas quiser alguma ajuda (ou use &quot;Surpreenda-me&quot; para se surpreender)._

![Tela inicial mostrando as três opções diferentes para começar](./assets/create-an-email-campaign-1.png){width="800" zoomable="yes"}

## Etapa 2: criar seu prompt

Um forte alerta de Colaborador para equipes inclui:

* A meta da campanha (o que você está tentando alcançar).
* O público-alvo (para quem são ou de onde vêm os dados do público-alvo).
* O formato e a estrutura (número de emails, cadência, tom).
* Sinalizações de marca ou contexto (referências à sua marca, produto ou campanha).

Exemplo:

`"Create a single-touch win-back email campaign for customers who bought last year but haven't returned. Use the CSV I am uploading. Make sure the content feels seasonal."`

>[!TIP]
>
>Para obter mais exemplos, consulte o artigo _Casos de uso_.

>[!NOTE]
>
>Se você já tiver um resumo da campanha, faça upload dele junto com o prompt como contexto adicional para o plano que ele gerará para você.

![Digitando seu próprio prompt](./assets/create-an-email-campaign-2.png)

Quando o prompt estiver pronto, clique no ícone de seta para cima. O colaborador das equipes irá:

* Gerar uma estratégia de campanha estruturada.
* Pergunte pelo seu público-alvo, que também será usado para personalização de conteúdo.
* Conteúdo de email personalizado de rascunho para cada etapa.
* Crie dinamicamente a jornada ao longo do caminho.
* Reúna tudo em um único quadro de campanha.

## Etapa 3: atualizar o público

Os públicos-alvo são carregados por CSV. Todos os públicos-alvo são específicos para suas respectivas campanhas (eles não são armazenados em nenhum outro lugar do seu ambiente no momento).

1. Depois de enviar seu prompt, o Colaborador para equipes (geralmente) gera um público-alvo de amostra para você. Caso contrário, será solicitado que você importe um público-alvo.

1. Importe seu próprio público carregando um arquivo CSV ou trazendo dados de um conector disponível.

   >[!NOTE]
   >
   >Embora o Colaborador das equipes permita que você continue criando sua campanha usando uma amostra de público, é necessário adicionar um público real para iniciar sua campanha.

   >[!IMPORTANT]
   >
   >Exclua todos os contatos para os quais você não deseja enviar um email (usuários que cancelaram a inscrição, endereços internos, contas de teste) antes de fazer upload. Embora progressivamente possamos habilitar a funcionalidade para excluir usuários específicos ou adicionar atributos durante o curso da avaliação, ela não está imediatamente disponível a partir da data de lançamento.

## Etapa 4: revisar e refinar o Campaign Assets

Para fazer alterações no email, navegue até a direita. Em _Campaign Assets_, clique em **Abrir editor**.

![](./assets/create-an-email-campaign-3.png)

Há duas maneiras de atualizar seu conteúdo.

* Faça manualmente as alterações desejadas selecionando várias seções no email (por exemplo: substitua a linha de assunto, atualize uma imagem etc.).

-ou-

* Use a interface conversacional para fazer alterações conversando diretamente com o colega de trabalho das equipes. Alguns exemplos incluem:

  * &quot;Torne a linha de assunto mais urgente.&quot;
  * &quot;Encurte a cópia do corpo.&quot;
  * &quot;Torne a call to action mais forte.&quot;

Clique em **Configurações do remetente** para usar os botões de IA para ajudar a refinar o assunto ou o pré-cabeçalho do seu email.

![](./assets/create-an-email-campaign-4.png){width="600" zoomable="yes"}

>[!TIP]
>
>Pressione a tecla Escape sempre que estiver em um colega de trabalho para o editor de equipes ou diálogo (campanhas, jornada, etc.) para sair rapidamente.

### Ações no editor

**Exibição de desktop e dispositivo móvel**

Select o ícone móvel ou da área de trabalho para ver como seu email é renderizado em cada formato e fazer alterações conforme necessário.

![](./assets/create-an-email-campaign-5.png)

**Histórico de versões**

Clique no ícone Version history para revisar todas as versões anteriores do email e reverter para uma, se desejado.

![](./assets/create-an-email-campaign-6.png)

**Gerar imagens e texto**

Select uma imagem ou corpo de texto e clique no ícone de IA para gerar ou gerar novamente o conteúdo.

**Imagens**: insira um aviso para criar ou editar uma imagem para você.

![](./assets/create-an-email-campaign-7.png)

**Texto**: tornar o texto mais curto ou mais longo, atualizar seu tom ou reescrevê-lo completamente. Você também pode inserir instruções personalizadas.

![](./assets/create-an-email-campaign-8.png)

**Editar imagens no Adobe Express**

Use o Adobe Express para editar suas imagens no Co-worker para equipes. Você pode usá-lo com ou sem uma licença.

![](./assets/create-an-email-campaign-9.png)

**Usuários com uma licença**: você tem acesso total ao editor da Web do Adobe Express, o que permite ajustar as configurações do ativo, gerar conteúdo com o Firefly, adicionar texto e aplicar personalizações adicionais. Para obter detalhes completos, consulte a [documentação do Adobe Express](https://helpx.adobe.com/br/express/web.html).

**Usuários sem licença**: você pode usar qualquer uma das seguintes ferramentas:

* Redimensionar imagem
* Remover plano de fundo
* Cortar imagem
* Converter em JPEG ou PNG

## Etapa 5: enviar um email de teste

Antes de iniciar, envie a campanha para você mesmo para analisá-la em uma caixa de entrada real. Use essa opção para garantir que o email esteja renderizando da maneira que você deseja, que os links funcionem, que qualquer personalização seja precisa etc.

>[!NOTE]
>
>No momento, você só pode enviar um email de teste para si mesmo, e apenas um de cada vez.

![](./assets/create-an-email-campaign-10.png)

## Etapa 6: iniciar a campanha

Agora você está pronto para [iniciar sua campanha](/help/coworker-for-teams/launch-manage-campaign.md#launch-a-campaign).

## Perguntas frequentes

**Por que a primeira resposta demora tanto?**

Isso está gerando uma campanha inteira para você, incluindo a estratégia, o público-alvo necessário, o fluxo de trabalho etc. O tempo médio da primeira resposta com seu conteúdo gerado normalmente é de cerca de um minuto.

**O que devo fazer se o resultado do Colaborador para equipes não estiver totalmente correto?**

Clique no ícone de feedback no cabeçalho e informe-nos para que possamos melhorar a plataforma.

**É possível editar emails diretamente ou somente via chat?**

Você pode fazer ambos.

**Como salvar uma campanha sem iniciá-la?**

Todas as campanhas são salvas automaticamente. Se você precisar de acesso a conversas recentes, elas estarão disponíveis na janela à esquerda (em **Bate-papos** se você não tiver criado sua campanha, em **Campanhas** se você tiver criado).

**Há um limite de tamanho de arquivo para o meu upload de CSV?**

Sim, o limite de tamanho é de 8 MB.

**E se o CSV do meu público-alvo retornar erros?**

Verifique se o arquivo CSV não contém caracteres ocultos &quot;avançados&quot;.

**Como faço para compartilhar uma campanha de rascunho com um colega de equipe para revisão?**

Não há nenhum botão &quot;compartilhar&quot; neste momento. No entanto, você pode baixar o conteúdo como HTML ou exportá-lo como um documento do PDF ou do Word.

**O Adobe preserva as credenciais nas imagens?**

Sim, a exportação ou o download preserva suas credenciais de conteúdo, e qualquer email que chegue à caixa de entrada do usuário final (enviando um email de teste ou iniciando uma campanha) preserva as credenciais de conteúdo. [Saiba mais](/help/coworker-for-teams/c2pa-metadata.md)
