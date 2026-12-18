---
title: Configuración de vínculos rastreados
description: Obtenga información sobre cómo configurar los vínculos rastreados en las entregas
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '654'
ht-degree: 66%
---
# Configuración de vínculos rastreados {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a mostrar direcciones URL, establecer el modo de seguimiento y la categoría de cada vínculo, y encierre direcciones URL en delimitadores para poder realizar un seguimiento del comportamiento del destinatario y evitar vínculos rotos.

>[!ENDSHADEBOX]

Para cada entrega, puede hacer un seguimiento de la recepción de mensajes y la activación de los vínculos insertados en el contenido del mensaje. Esto permite hacer un seguimiento del comportamiento de los destinatarios haciendo un seguimiento de las acciones de entrega para las que se segmentaron.

>[!NOTE]
>
>Los vínculos del contenido del correo electrónico que contienen personalización necesitan una sintaxis específica para poder rastrearse. Obtenga más información sobre cómo agregar vínculos en correos electrónicos que se pueden personalizar y que admiten el seguimiento en [Seguimiento de vínculos personalizados](personalized-links.md).

El seguimiento de mensajes está habilitado de forma predeterminada. Para personalizar cómo se realiza el seguimiento de las direcciones URL, siga los pasos a continuación:

1. Seleccione la opción **[!UICONTROL Display URLs]** en la sección inferior del asistente de envíos, bajo el contenido del mensaje.

   ![Contenido de HTML de entrega con la opción Mostrar URL debajo del contenido, aún no seleccionado](assets/s_ncs_user_email_del_display_urls.png)

   Al seleccionar una dirección URL de la lista de direcciones URL rastreadas, se resalta en el contenido de la entrega, excepto en el vínculo en la página espejo y el vínculo de cancelación de la suscripción que se proporciona de forma predeterminada.

   ![Lista de direcciones URL rastreadas con una dirección URL seleccionada y su vínculo correspondiente resaltado en el contenido de la entrega](assets/s_ncs_user_email_del_show_urls.png)

1. Seleccione si desea activar o no el seguimiento para cada URL del mensaje.

   >[!IMPORTANT]
   >
   >Cuando la dirección URL del vínculo se utiliza como etiqueta, se recomienda desactivar el seguimiento para evitar riesgos de rechazo por suplantación de identidad.
   >
   >Por ejemplo, si la dirección URL de www.adobe.com se inserta en el mensaje y el seguimiento está activado, el contenido del vínculo de hipertexto se modifica a https://nlt.adobe.net/r/?id=xxxxxx. Esto significa que los clientes del mensaje de destinatario podrían considerarse fraudulentos.

1. Si es necesario, cambie la etiqueta del seguimiento, haga doble clic en la etiqueta e introduzca una nueva.

   >[!NOTE]
   >
   >Las etiquetas de las direcciones URL rastreadas y las etiquetas se pueden modificar para simplificar la lectura de la información al rastrear las entregas. Se añaden dos direcciones URL o dos etiquetas con el mismo nombre al calcular el recuento de clics.

1. Si es necesario, cambie el modo de seguimiento y seleccione un nuevo modo en la columna **[!UICONTROL Tracking]** que coincida con el vínculo de destino, como se muestra a continuación:

   ![La lista desplegable de la columna de seguimiento enumera los modos de seguimiento de una dirección URL, desde Habilitado a Página espejo](assets/s_ncs_user_select_tracking_mode.png)

   Para cada URL individual, puede definir el modo de seguimiento en uno de estos valores:

   * **[!UICONTROL Enabled]**: activa el seguimiento en esta dirección URL.
   * **[!UICONTROL Not tracked]**: desactiva el seguimiento en esta dirección URL.
   * **[!UICONTROL Always enabled]**: siempre activa el seguimiento de esta dirección URL. Esta información se guarda de manera que la próxima vez, si la URL aparece de nuevo en el contenido de un mensaje futuro, el seguimiento se activa automáticamente.
   * **[!UICONTROL Never tracked]**: nunca activa el seguimiento de esta dirección URL. Esta información se guarda de modo que la próxima vez, si la URL aparece de nuevo en un mensaje futuro, su seguimiento se desactiva automáticamente.
   * **[!UICONTROL Opt-out]**: considera esta URL como una URL de exclusión o de baja.
   * **[!UICONTROL Mirror page]**: considera esta dirección URL como una dirección URL de página espejo.

1. Además, puede seleccionar una categoría para cada URL rastreada en la lista desplegable de la columna **[!UICONTROL Category]**. Estas categorías se pueden mostrar en los informes, como en el informe **[!UICONTROL URLs and click streams]** (vea [URL y flujos de clics](../reporting/delivery-reports.md#urls-and-click-streams)). Las categorías se definen en una enumeración específica: **[!UICONTROL urlCategory]**. Obtenga más información acerca de cómo trabajar con enumeraciones en [Administrar enumeraciones](../config/enumerations.md).

## Prácticas recomendadas para delimitadores de URL {#url-delimiters}

Se recomienda enfáticamente incluir direcciones URL en delimitadores en la pestaña **[!UICONTROL Text content]** antes de aplicar la fórmula de seguimiento. Adobe Campaign utiliza los delimitadores de URL que introduce en esta pestaña para identificar las direcciones URL dentro de las cadenas de caracteres. Puede utilizar estos pares de delimitadores:

* Paréntesis ( )
* Corchetes cuadrados [ ]
* Corchetes { }

En este ejemplo, la dirección URL https://www.adobe.com/es va seguida de un punto y coma. Los clientes de correo electrónico del destinatario pueden interpretar el punto y coma como parte de la dirección URL. Como resultado, el vínculo puede estar roto. Para evitar este problema, puede incluir la URL en delimitadores de una de las siguientes maneras:

* (https://www.adobe.com/es);
* [https://www.adobe.com/es];
* {https://www.adobe.com/es};
