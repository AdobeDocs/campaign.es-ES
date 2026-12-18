---
title: Envíe una copia de sus mensajes a una dirección de CCO
description: Obtenga información sobre cómo activar el CCO del correo electrónico en Adobe Campaign
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 1%
---
# Envíe una copia de sus mensajes a una dirección de CCO {#bcc}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a habilitar el correo electrónico CCO en una plantilla de envíos y a seguir las protecciones para poder guardar una copia de los mensajes enviados en una dirección CCO, donde un sistema externo pueda procesarlos y archivarlos.

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## Acerca del CCO de correo electrónico {#gs-bcc}

Puede configurar Adobe Campaign para que conserve una copia de los correos electrónicos enviados desde su plataforma. Esta opción le permite enviar mensajes a una dirección de correo electrónico específica de CCO (copia oculta), desde la que se pueden procesar y archivar mediante un sistema externo.

>[!CAUTION]
>
>Por motivos de privacidad, los correos electrónicos CCO deben procesarse mediante un sistema de archivado capaz de almacenar información de identificación personal (PII) de forma segura.

Adobe Campaign no administra los archivos archivados. Los archivos .eml correspondientes a los correos electrónicos enviados se pueden transferir a un servidor remoto, como un servidor de correo electrónico SMTP.

El destino de archivado es la dirección de correo electrónico CCO que elija, que permanece invisible para los destinatarios de la entrega. Una vez definida la dirección de correo electrónico CCO, debe habilitar la opción dedicada en el nivel de [plantilla de envíos](create-templates.md).

>[!NOTE]
>
>Como usuario de Managed Cloud Services, [póngase en contacto con Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"} para comunicar la dirección de correo electrónico de CCO que se utilizará para el archivado.

## Activar CCO de correo electrónico {#enable-bcc}

Para habilitar BCC para una [plantilla de envíos](create-templates.md) específica, siga los pasos a continuación:

1. Desde el explorador de Campaign, vaya a la carpeta de plantillas de envío. De manera predeterminada, las plantillas de envío se almacenan en la carpeta **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**.
1. Edite la plantilla de envío para actualizarla con CCO.
1. Haga clic en el botón **[!UICONTROL Properties]**.
1. En la ficha **[!UICONTROL Delivery]**, marque la opción **[!UICONTROL Email BCC with Enhanced MTA]**.

   ![Pestaña Entrega de propiedades de entrega con CCO de correo electrónico con la opción Momentum mejorada resaltada](assets/email-bcc.png)

1. Haga clic en **[!UICONTROL Ok]** para confirmar.

Se enviará una copia de todos los mensajes enviados para cada envío en función de esta plantilla a la dirección de CCO de correo electrónico que se haya configurado para su plataforma.

## Protecciones y recomendaciones {#recommendations-bcc}

Al utilizar CCO del correo electrónico con Adobe Campaign, se aplican las siguientes protecciones y recomendaciones:

* Solo puede utilizar una dirección de correo electrónico CCO.

* Asegúrese de que la dirección de CCO tenga suficiente capacidad de recepción para archivar todos los correos electrónicos enviados.

* El correo electrónico CCO <!--with Enhanced MTA--> se envía a la dirección de correo electrónico CCO antes de enviarse a los destinatarios, lo que puede dar como resultado que se envíen mensajes CCO aunque los envíos originales puedan haber rebotado. Para obtener más información sobre las devoluciones, consulte [Comprender los errores de entrega](delivery-failures.md).

* No se debe abrir ni hacer clic en los mensajes de correo electrónico enviados a la dirección de CCO, ya que estas actividades se tienen en cuenta en **[!UICONTROL Total opens]** y **[!UICONTROL Clicks]** del análisis de envío. Esto puede provocar cálculos erróneos.

<!--Only successfully sent emails are taken in account, bounces are not.-->
