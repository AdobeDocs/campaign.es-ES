---
title: Publicación de mensajes en X (Twitter) con Adobe Campaign
description: Aprenda a utilizar el módulo Adobe Campaign Social Marketing para publicar mensajes en X (anteriormente conocido como Twitter) y enviar mensajes directos a sus seguidores
role: User
level: Beginner, Intermediate
exl-id: 0783e289-ae8e-4bb7-80f1-f90937a528c1
TQID: 'https://experienceleague.adobe.com/VWrEUKs-J0gBHkhpyqKOQie5DFcweMywIzxq-dhW4AE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '937'
ht-degree: 19%
---
# Publicación de mensajes en X (Twitter) con Adobe Campaign {#post-tw-messages}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear y publicar una publicación X, compruébela con una prueba, envíe mensajes directos a los seguidores y acceda a los datos de seguimiento para poder obtener una representación exacta en una página privada de prueba X antes de publicarla.

>[!ENDSHADEBOX]

Adobe Campaign viene con un módulo **Marketing social** que le permite interactuar con sus clientes y clientes potenciales a través de X (anteriormente conocido como Twitter).

Una vez configurada la integración, puede:

* Envíe mensajes directos a sus seguidores
* Publica en tu cuenta X
* Recopile nuevos contactos mediante la recuperación de los datos de perfil, lo que le permite llevar a cabo campañas de objetivos y, cuando sea posible, implementar estrategias multicanal. Esta acción requiere el consentimiento del usuario.


Los pasos de configuración para integrar su cuenta X con Adobe Campaign se describen en [Trabajar con Campaign y X (Twitter)](../connect/ac-tw.md).

## Creación y publicación de una publicación X {#publish-on-tw}

Siga los pasos a continuación para publicar un mensaje en su cuenta X:

1. Creación de una entrega X

   Cree una nueva entrega basada en la plantilla de envíos de **[!UICONTROL Tweet (twitter)]**.

   ![Nuevo cuadro de diálogo de envío con la plantilla de envíos de Tweet (twitter) seleccionada en la lista de plantillas](assets/tw-new-delivery.png)

1. Selección del objetivo principal

   Select las cuentas a las que desea enviar publicaciones.

   ![Cuadro de diálogo de destino de Select en la ficha Destino principal con el destino de cuenta de Twitter y el botón Agregar resaltado](assets/tw-define-target.png)

   1. Haga clic en el vínculo **[!UICONTROL To]**.
   1. Haga clic en el botón **[!UICONTROL Add]**.
   1. Seleccione **[!UICONTROL A Twitter account]**.
   1. En el campo **[!UICONTROL Folder]**, seleccione la carpeta de servicio que contiene la cuenta X. A continuación, seleccione la cuenta X a la que desee enviar el tweet.

1. Selección del destino de la prueba

   La pestaña **[!UICONTROL Target of the proofs]** le permite definir la cuenta X que se utilizará para las entregas de prueba antes de la entrega final.

   Como se detalla en los [pasos de configuración](../connect/ac-tw.md#tw-test-account), debe crear una cuenta privada de prueba X dedicada al envío de pruebas.

   >[!NOTE]
   >
   >Si está utilizando la misma cuenta de prueba X para todas las entregas, puede guardar el objetivo de prueba en la plantilla de entrega **[!UICONTROL Tweet]**, a la que se accede mediante el nodo **[!UICONTROL Resources > Templates > Delivery templates]**. El objetivo de la prueba se especifica de forma predeterminada para cada nueva entrega.

1. Defina el contenido de su publicación

   Escriba el contenido de su publicación en la ficha **[!UICONTROL Content]**.

   ![Pestaña Contenido de una entrega de Tweet con el texto de la publicación y un campo de personalización introducido](assets/tw-delivery-content.png)

   >[!CAUTION]
   >
   >Al publicar en X, se aplican las siguientes limitaciones:
   >
   >* El mensaje no puede superar los 140 caracteres.
   >* El formato HTML no es compatible.
   >

1. Previsualice la publicación

   Examine la ficha **[!UICONTROL Preview]** para comprobar la renderización de la publicación.

   ![Pestaña Vista previa de una entrega de Tweet que muestra el texto de publicación procesado con el nombre del servicio](assets/tw-delivery-preview.png)

   1. Haga clic en la pestaña **[!UICONTROL Preview]**.
   1. Haga clic en el menú desplegable **[!UICONTROL Test personalization]** y seleccione **[!UICONTROL Service]**.
   1. En el campo **[!UICONTROL Folder]**, seleccione la carpeta de servicio que contiene su cuenta X.

1. Envío de una prueba

   Antes de publicar el tweet, asegúrese de validarlo enviando una prueba de su publicación: puede obtener una representación exacta de la publicación en una página privada de prueba X.

1. Publicar el mensaje

   1. Una vez aprobado el contenido, haga clic en el botón **[!UICONTROL Send]**.
   1. Seleccione **[!UICONTROL Deliver as soon as possible]** y haga clic en el botón **[!UICONTROL Analyze]**.
   1. Una vez finalizado el análisis, compruebe el resultado.
   1. Haga clic en **[!UICONTROL Confirm delivery]**, luego en **[!UICONTROL Yes]**.

## Envío de mensajes directos a los seguidores {#direct-tw-messages}

El flujo de trabajo técnico **[!UICONTROL Synchronize Twitter accounts]** recupera la lista de X seguidores para que pueda enviarles mensajes directos. [Más información](../connect/ac-tw.md#synchro-tw-accounts)

Para enviar mensajes directos a sus seguidores, siga los pasos a continuación:

1. Cree una entrega X basada en la plantilla de envíos integrada **[!UICONTROL Tweet (Direct Message)]**.

1. Selección del objetivo principal

   ![Cuadro de diálogo de Select Target con asignación de suscripciones de visitante y el botón Agregar resaltado para un mensaje directo](assets/tw-dm-define-target.png)

   1. Select el vínculo **[!UICONTROL To]** y el botón **[!UICONTROL Add]**.

   1. Elija un tipo de objetivo

      * Select **[!UICONTROL Twitter subscribers]** para enviar un mensaje directo a todos sus seguidores.

      * Seleccione **[!UICONTROL Filter conditions]** para definir una consulta y ver su resultado. Aprenda a crear un filtro en [Filtros avanzados](../audiences/create-filters.md#advanced-filters).

1. Select cambió el destino de la prueba de la ficha **[!UICONTROL Target of the proofs]**: esta cuenta recibirá la prueba del mensaje directo.

   Como se detalla en los [pasos de configuración](../connect/ac-tw.md#tw-test-account), debe crear una cuenta privada de prueba X dedicada al envío de pruebas.


   >[!NOTE]
   >
   >Si desea enviar todas las pruebas de los mensajes directos a la misma cuenta X, puede guardar el objetivo de prueba en la plantilla de entrega **[!UICONTROL Tweet (Direct Message)]**, a la que se accede mediante el nodo **[!UICONTROL Resources > Templates > Delivery templates]**.

1. Escriba el contenido del mensaje en la ficha **[!UICONTROL Content]**.

   ![Pestaña Contenido de una entrega de mensaje directo de Twitter con texto de mensaje personalizado](assets/tw-dm-content.png)

   Los campos de personalización se pueden usar del mismo modo que para los envíos por correo electrónico, por ejemplo, para agregar el nombre del seguidor en el cuerpo del mensaje. Más información en [Introducción a la personalización](../send/personalize.md).

1. Previsualice el mensaje

   Examine la ficha **[!UICONTROL Preview]** para comprobar la renderización de la publicación.

   ![Pestaña Vista previa de un mensaje directo de Twitter que muestra el texto personalizado de un suscriptor seleccionado](assets/tw-dm-preview.png)

   1. Haga clic en la pestaña **[!UICONTROL Preview]**.
   1. Haga clic en el menú desplegable **[!UICONTROL Test personalization]** y seleccione **[!UICONTROL Visitor Subscription]**.
   1. Elija una cuenta X con la que desee probar la vista previa.

1. Envío de una prueba

   Antes de enviar el mensaje, asegúrese de validarlo [enviando una prueba a una cuenta de prueba](../send/preview-and-proof.md): a continuación, podrá obtener una representación exacta del mensaje en una cuenta X privada y comprobar el contenido y la personalización.

1. Envío del mensaje directo

   1. Una vez aprobado el contenido, haga clic en el botón **[!UICONTROL Send]**.
   1. Seleccione **[!UICONTROL Deliver as soon as possible]** y haga clic en el botón **[!UICONTROL Analyze]**.
   1. Una vez finalizado el análisis, compruebe el resultado.
   1. Haga clic en **[!UICONTROL Confirm delivery]**, luego en **[!UICONTROL Yes]**.

>[!CAUTION]
>
>No puede enviar más de 250 mensajes directos al día. Para evitar superar este umbral, puede realizar envíos en olas. Para obtener más información, consulte [esta sección](configure-and-send.md#sending-using-multiple-waves).


## Acceso a datos de seguimiento {#tw-tracking}

En la plantilla de envíos integrada **[!UICONTROL Tweet]**, el seguimiento está habilitado de manera predeterminada.

Los datos de seguimiento se pueden ver en los informes de entrega y en la pestaña **[!UICONTROL Edit > Tracking]** de la entrega y el servicio.

La configuración de seguimiento es la misma que para una entrega de correo electrónico. Más información sobre [seguimiento](tracking.md).

