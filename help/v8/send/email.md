---
title: Envío de correos electrónicos con Adobe Campaign
description: Introducción a los correos electrónicos en Adobe Campaign. Envíe correos electrónicos personalizados a una población de destino.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 21%
---
# Diseño y envío de correos electrónicos

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un envío de correo electrónico con datos personalizados, un vínculo rastreado y una página espejo, y después pruébelo y valide para que pueda enviar correos electrónicos personalizados a la población objetivo.

>[!ENDSHADEBOX]

Con Adobe Campaign, cree envíos de correo electrónico para enviar correos electrónicos personalizados al público destinatario. [Más información](../send/send.md)

>[!NOTE]
>
>Para crear correos electrónicos cautivadores y personalizados individualmente, ve a la [interfaz de usuario web](../start/campaign-ui.md#ac-web-ui). Adobe Campaign viene con el Designer de correo electrónico, una intuitiva interfaz de arrastrar y soltar, que le permite diseñar y refinar todo el contenido de cada correo electrónico.


Conozca los pasos clave para crear y configurar un envío en [Cree su primer envío](../start/create-message.md).

## Creación de una entrega de correo electrónico

Cree correos electrónicos personalizados y relevantes para el contexto que sean coherentes con el resto de la experiencia del cliente.

![Editor de envíos de correo electrónico con un asunto, contenido de HTML y la lista de direcciones URL rastreadas que se muestra a continuación](assets/new-email-content.png)


En el siguiente ejemplo, se muestran los pasos para diseñar una entrega de correo electrónico en Adobe Campaign que contenga datos personalizados, vínculos a una dirección URL externa y un vínculo a la página espejo.

1. **Crear la entrega**

   Para crear una entrega nueva, vaya a la pestaña **Campaigns**, haga clic en **Deliveries** y haga clic en el botón **Create** situado sobre la lista de entregas existentes.

   ![Lista de envíos en la pestaña Campañas con el nodo Envíos y el botón Crear resaltado](assets/delivery_step_1.png)

1. **Select cambió la plantilla**

   Seleccione una plantilla de envío y asigne un nombre a la entrega. Este nombre solo está visible para los usuarios de la consola de Adobe Campaign y no para los destinatarios. Sin embargo, este título se muestra en la lista de envíos. Haga clic **[!UICONTROL Continue]**.

   ![Nuevo cuadro de diálogo de envío con la plantilla de envío de correo electrónico seleccionada, una etiqueta introducida y, a continuación, Continuar](assets/dce_delivery_model.png)

1. **Importe su contenido**

   Haga clic en la ficha **Source** para pegar el contenido de HTML.

   ![Editor de envíos de correo electrónico con la pestaña Source abierta que muestra el código HTML que se va a pegar](assets/paste-content.png)

   >[!NOTE]
   >
   >Para evitar problemas de rendimiento, las imágenes incluidas en los correos electrónicos no pueden superar los 100 KB.

1. **Personaliza tu mensaje**

   * Adición del nombre y los apellidos de los destinatarios

     Para insertar el nombre y los apellidos de los perfiles de destino en el contenido del mensaje, coloque el cursor donde desee insertarlos, haga clic en el último icono de la barra de herramientas, luego haga clic en **[!UICONTROL Include]** y seleccione **[!UICONTROL Greetings]**.

     ![Menú Personalization con Incluir y Saludos seleccionado en el contenido de HTML de correo electrónico](assets/include-greetings.png)

     Vaya a la pestaña preview para comprobar la personalización seleccionando un destinatario.

     ![Pestaña Vista previa con un destinatario seleccionado y el saludo personalizado resaltado en el texto del correo electrónico](assets/perso-check.png)

     Más información sobre las opciones de personalización en [Introducción a la personalización](personalize.md).

   * Inserción de un vínculo rastreado

     Para transferir los destinatarios de envíos a una dirección externa a través de una imagen o un texto, selecciónelo y haga clic en el icono **[!UICONTROL Add a link]** de la barra de herramientas.

     Introduzca la dirección URL del vínculo en el campo **URL** con el formato **https://www.myURL.com** y, a continuación, confirme la acción.

     ![Cuadro de diálogo Agregar vínculo de hipertexto con una dirección URL especificada y el botón Agregar, sobre el texto seleccionado](assets/add-a-link.png)

   * Adición de una página espejo

     Para permitir que los destinatarios vean el contenido de su envío en un explorador web, agregue un vínculo a la [página espejo](mirror-page.md) del mensaje.

     Coloque el cursor donde desee insertar este vínculo y haga clic en el último icono de la barra de herramientas; a continuación, haga clic en **[!UICONTROL Include]** y seleccione **[!UICONTROL link to mirror page]**.

     Obtenga más información acerca de la administración de la página espejo en [Agregar un vínculo a la página espejo](mirror-page.md#link-to-mirror-page).

1. Puede definir parámetros adicionales para el correo electrónico, como enviar una copia de los mensajes a una dirección de CCO, cambiar el formato del mensaje, configurar una codificación específica, etc. Obtenga más información en [Parámetros de correo electrónico en Adobe Campaign](email-parameters.md).

1. Una vez que el contenido esté listo, haga clic en **Guardar**: ahora se mostrará en la lista de envíos, en la pestaña **[!UICONTROL Campaigns > Deliveries]**.

Su primer envío de correo electrónico está listo. Ahora debe definir la audiencia, validar la entrega y enviarlo.

Aprenda a crear un flujo de trabajo para importar un contenido de correo electrónico en este [caso de uso](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=es){target="_blank"}.

>[!MORELIKETHIS]
>
>* [Crear un envío](../start/create-message.md)
>* [Crear y usar una plantilla de correo electrónico](create-templates.md)
>* [Select envía a la audiencia de tu correo electrónico](../audiences/gs-audiences.md)
>* [Validar una entrega y enviar pruebas](preview-and-proof.md)
>* [Configurar y realizar la entrega](configure-and-send.md)
>* [Prácticas recomendadas sobre los envíos](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=es){target="_blank"}

## Prueba y validación de correos electrónicos

Campaign ofrece varias formas de probar y validar los correos electrónicos antes de enviarlos a sus audiencias. Obtenga información sobre cómo obtener una vista previa y probar el contenido de su correo electrónico en [Obtener una vista previa y probar su correo electrónico](../send/preview-and-proof.md).

Se puede:

* [Envío de pruebas](preview-and-proof.md)
* [Adición de direcciones semilla](../audiences/test-profiles.md)
* [Comprobación de registros de análisis de envío](delivery-analysis.md)

