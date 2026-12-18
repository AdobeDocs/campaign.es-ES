---
title: Añadir campos de personalización
description: Aprenda a insertar datos de personalización en el contenido del mensaje
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 14a741dd-794e-4760-bfa3-bafbe993a3f7
TQID: 'https://experienceleague.adobe.com/9TZEv5GZwgyl5SJkod5GRaWGgMJMls3iNSVqE09BT7M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 37%
---
# Añadir campos de personalización{#personalization-fields}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a escribir la sintaxis de la etiqueta de personalización, insertar un campo de personalización y personalizar el asunto y el cuerpo de un correo electrónico para que pueda enviar contenido personalizado de forma individualizada.

>[!ENDSHADEBOX]

Utilice los campos de personalización para ofrecer contenido personalizado de forma individual, según las reglas establecidas para cada destinatario.

Un campo de personalización es una referencia de campo de datos única que se utiliza al personalizar un envío para un destinatario específico. El valor real de los datos se inserta durante la fase de análisis del envío.

![ejemplo de personalización de mensaje](assets/perso-name-sample.png)

## Sintaxis

Una etiqueta de personalización siempre utiliza la siguiente sintaxis: `<%=table.field%>`.

Por ejemplo, para insertar el nombre del destinatario, almacenado en la tabla de destinatarios, el campo personalizado utiliza la sintaxis `<%= recipient.lastName %>`.

>[!CAUTION]
>
>El contenido de los campos de personalización no puede superar los 1024 caracteres.

## Insertar un campo de personalización {#insert-a-personalization-field}

Para insertar campos personalizados, haga clic en el icono desplegable al que se puede acceder desde cualquier campo de encabezado, asunto o cuerpo del mensaje.

![insertar un campo personalizado](assets/perso-field-insert.png)

Los campos personalizados se insertan y están listos para ser interpretados por Adobe Campaign: durante la preparación del mensaje, los campos se sustituyen por su valor para un destinatario determinado.

![campos de personalización en un correo electrónico](assets/perso-fields-in-msg.png)

Este reemplazo se puede probar en la ficha **[!UICONTROL Preview]**.

<!--Learn more about message preview in [this page]().-->

## Caso de uso: personalización del asunto del correo electrónico {#personalization-fields-uc}

En el siguiente caso de uso, aprenda a personalizar un asunto y un cuerpo del correo electrónico con los datos del destinatario:

1. Cree una nueva entrega o abra una entrega de correo electrónico existente.
1. Vaya al vínculo **[!UICONTROL Subject]** para editar el asunto del mensaje.
1. Introduzca “**Special offer for**” y utilice el botón de la barra de herramientas para insertar un campo de personalización. Seleccione **[!UICONTROL Recipients>Title]**.
1. Repita la operación para insertar el nombre del destinatario. Inserte espacios entre todos los campos personalizados.
1. Haga clic en **[!UICONTROL OK]** para validar.
1. Inserte la personalización en el cuerpo del mensaje. Para ello, haga clic en el contenido del mensaje y haga clic en el botón de inserción de campo.
1. Seleccione **[!UICONTROL Recipient>Other...]**.
1. Seleccione el campo con la información que se va a mostrar y haga clic en **[!UICONTROL OK]**.
1. Haga clic en la pestaña **[!UICONTROL Preview]** para ver el resultado personalizado. Se debe seleccionar un destinatario para mostrar el mensaje de dicho destinatario.



## Tutorial en vídeo {#personalization-field-video}

Obtenga información sobre cómo añadir un campo de personalización a la línea de asunto y el contenido de un envío de correo electrónico en el siguiente vídeo.

>[!VIDEO](https://video.tv.adobe.com/v/27466?captions=spa&quality=12)
