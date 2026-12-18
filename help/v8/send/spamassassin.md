---
product: campaign
title: SpamAssassin
description: Obtenga información sobre cómo configurar la detección de correo no deseado con SpamAssassin
feature: Email, Deliverability
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8be6836d-f7dc-4199-b2b2-b6a9cac9d162
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '354'
ht-degree: 68%
---
# SpamAssassin{#spamassassin}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a seleccionar un destinatario en la pestaña Vista previa y lea la sección Puntos / Regla / Descripción para que pueda puntuar correos electrónicos y ver si un mensaje corre el riesgo de ser considerado como correo no deseado.

>[!ENDSHADEBOX]

Adobe Campaign se puede configurar para que funcione con [SpamAssassin](https://spamassassin.apache.org){target="_blank"}, un servicio de terceros que se utiliza para el filtrado masivo de correo no deseado. Esto le permite puntuar correos electrónicos para determinar si un mensaje corre el riesgo de que las herramientas de filtrado de correo no deseado utilizadas durante la recepción lo consideren como no deseado.

SpamAssassin aprovecha diversas técnicas de detección de correo no deseado para ahorrar tiempo, entre las que se incluyen:

* Detección de correo no deseado basado en DNS y en suma de comprobación incorrecta
* Filtrado bayesiano
* Programas externos
* Listas de bloqueados
* Bases de datos en línea

>[!NOTE]
>
>SpamAssassin debe instalarse y configurarse en el servidor de aplicaciones de Adobe Campaign. Para obtener más información, póngase en contacto con su representante de Adobe.
>
>Las reglas que rigen si un elemento es correo no deseado o no se administran mediante SpamAssassin y un administrador con privilegios puede editarlas.

## Uso de SpamAssassin en Campaign {#using-spamassassin}

Una vez que haya creado su envío de correo electrónico y haya definido su contenido, siga los pasos a continuación para evaluar los riesgos.

Para obtener más información sobre cómo crear y diseñar una entrega, consulte esta [página](defining-the-email-content.md).


1. Vaya a la pestaña **[!UICONTROL Preview]**.
1. Seleccione un destinatario para obtener una previsualización de la entrega.

   ![Pestaña Delivery Preview con la lista de destinatarios abierta para elegir un destinatario para la comprobación de correo no deseado](assets/s_tn_del_preview_spamassassin_recipient.png)

   >[!NOTE]
   >
   >Si no selecciona ningún destinatario, no se puede realizar la comprobación de correo no deseado.

1. Un mensaje de advertencia le muestra el resultado de la prueba. Si se detecta un alto nivel de riesgo, se muestra el siguiente mensaje de advertencia:

   ![Advertencia de la ficha de vista previa: la comprobación de correo no deseado ha detectado un alto riesgo para este correo electrónico, con el vínculo Más](assets/s_tn_del_preview_spamassassin_ko.png)

1. Haga clic en el vínculo **[!UICONTROL More...]** situado junto a la advertencia.
1. Seleccione la pestaña **[!UICONTROL Anti-spam checking]** .
1. Vaya a la sección **[!UICONTROL Points / Rule / Description]** para ver las causas de este riesgo.

   ![Pestaña de comprobación de correo no deseado con puntuación de correo no deseado, puntuación máxima autorizada y la lista de puntos/regla/descripción](assets/s_tn_del_msg_spamassassin_ko.png)

>[!NOTE]
>
>Cada vez que hace clic en **[!UICONTROL Anti-spam checking]**, se llama al servicio SpamAssassin y se vuelve a analizar la detección del mensaje como correo no deseado. Compruebe que ha modificado el contenido antes de volver a ejecutar el análisis de correo no deseado.
