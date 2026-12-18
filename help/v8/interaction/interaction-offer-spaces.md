---
title: Interacción de campañas Espacios de ofertas
description: Obtenga información sobre cómo crear espacios de oferta
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: c116d86a-d3e2-47e3-a641-e2d7c8cc575c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/TKvl7xT7fg-r5vU8jW8sg0L-Xy-mC-JEvC2WeM4hmz4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1050'
ht-degree: 37%
---
# Creación de espacios de oferta{#creating-offer-spaces}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear espacios de ofertas, configurar el estado de la propuesta al crearla y al aceptarla, y previsualizar ofertas por espacio para que los informes de ofertas muestren la información que desea mostrar.

>[!ENDSHADEBOX]

El contenido del catálogo de ofertas se configura en espacios de oferta. De forma predeterminada, el contenido puede incluir los campos siguientes: **[!UICONTROL Title]**, **[!UICONTROL Destination URL]**, **[!UICONTROL Image URL]**, **[!UICONTROL HTML content]** y **[!UICONTROL Text content]**. La secuencia de campos se configura en el espacio de oferta.

Como **administrador técnico**, puede crear espacios de ofertas en el entorno Design. Debe tener acceso a la subcarpeta del espacio de ofertas. Una vez creados, estos espacios de oferta se duplican automáticamente en el entorno Live durante la aprobación de la oferta.

El procesamiento de HTML se crea mediante una función de procesamiento. La secuencia de los campos definidos en la función de renderización debe ser idéntica a la secuencia configurada en el contenido.

![Propiedades del espacio de ofertas con los campos obligatorios Dirección URL de imagen, Dirección URL de destino, Título y una función de representación de HTML coincidente](assets/offer_space_create_009.png)

Para crear un nuevo espacio de oferta, siga los pasos a continuación:

1. En la lista de espacios de ofertas, haga clic en **[!UICONTROL New]**.

   ![Lista de espacios de ofertas con el botón Nuevo resaltado y un espacio de ofertas de correo electrónico seleccionado](assets/offer_space_create_001.png)

1. Seleccione el canal que desee utilizar y cambie la etiqueta del espacio de oferta.

   ![Pestaña Propiedades del espacio de ofertas con la etiqueta establecida en Correo electrónico/clientes y el canal establecido en Correo electrónico](assets/offer_space_create_002.png)

1. Marque la opción **[!UICONTROL Enable unitary mode]**.

1. Vaya a la ventana **[!UICONTROL Content field]** y haga clic en **[!UICONTROL Add]**.

   ![Propiedades del espacio de ofertas con el botón Agregar junto a la lista de campos de contenido de ofertas](assets/offer_space_create_003.png)

1. Vaya al nodo **[!UICONTROL Content]** y seleccione los campos en el siguiente orden: **[!UICONTROL Title]**, luego **[!UICONTROL Image URL]**, **[!UICONTROL HTML content]**, y **[!UICONTROL Destination URL]**.

   ![Select creó un cuadro de diálogo de expresión que enumera los campos de Contenido, como URL de imagen, Contenido de texto y Título](assets/offer_space_create_004.png)

1. Marque la opción **[!UICONTROL Required]** para que cada campo sea obligatorio.

   >[!NOTE]
   >
   >Esta opción se utiliza en la vista previa y ofrece espacios de oferta no válidos al publicar si falta uno de los campos obligatorios en la oferta. Sin embargo, si una oferta ya está en directo en un espacio de oferta, estos criterios no se tienen en cuenta.

   ![Lista de campos de contenido de ofertas con título, dirección URL de imagen, contenido de HTML y dirección URL de destino, todos obligatorios](assets/offer_space_create_005.png)

1. Haga clic en **[!UICONTROL Edit functions]** para crear una función de renderización.

   Estas funciones se utilizan para generar representaciones de oferta en un espacio de oferta. Existen varios formatos posibles: HTML o texto.

   **Nota**: el formato XML está restringido a interacciones entrantes que no están disponibles en esta versión del producto. [Más información](../start/v7-to-v8.md#gs-unavailable-features)

   ![Propiedades del espacio de ofertas con el vínculo Editar funciones bajo Funciones de procesamiento resaltadas](assets/offer_space_create_006.png)_

1. Vaya a la pestaña **[!UICONTROL HTML rendering]** y seleccione **[!UICONTROL Overload the HTML rendering function]**.
1. Inserte la función de renderización.

   ![Pestaña HTML rendering con la opción Overload the HTML rendering function y una función de ejemplo](assets/offer_space_create_007.png)

## Estados de propuesta de oferta {#offer-proposition-statuses}

El estado de la propuesta de oferta varía en función de las interacciones con la población de destino. El módulo Campaign Interaction viene con un conjunto de valores que se pueden aplicar a la propuesta de oferta durante todo su ciclo de vida. Se debe configurar la plataforma para que el estado cambie cuando se cree y acepte la propuesta de oferta.

>[!NOTE]
>
>La actualización de estado es un proceso **asincrónico**. Se lleva a cabo mediante el flujo de trabajo de seguimiento, que se activa cada hora.

### Lista de estado de oferta {#status-list}

Los estados de oferta disponibles son:

* **[!UICONTROL Accepted]**
* **[!UICONTROL Scheduled]**
* **[!UICONTROL Generated]**
* **[!UICONTROL Interested]**
* **[!UICONTROL Presented]**
* **[!UICONTROL Rejected]**

Estos valores no se aplican de forma predeterminada: deben configurarse.

>[!NOTE]
>
>El estado de una propuesta de oferta se cambia automáticamente a “Presented” si la oferta está vinculada a una entrega con el estado “Sent”.

### Estado de la oferta cuando se crea la propuesta {#configuring-the-status-when-the-proposition-is-created}

Cuando se **crea** una propuesta de oferta, su estado se actualiza.

En el entorno **[!UICONTROL Design]**, para cada espacio de oferta, configure el estado para que se aplique cuando se cree una propuesta, según la información que desee mostrar en los informes de oferta.

Para realizar esto, siga los pasos a continuación:

1. Vaya a la pestaña **[!UICONTROL Storage]** del espacio deseado.
1. Select especifica el estado que se aplicará a la propuesta cuando se cree.

   ![Pestaña Almacenamiento con la lista Estado de la propuesta abierta y el estado Presentado seleccionado](assets/offer_update_status_001.png)

### Estado de la oferta cuando se acepta la propuesta {#configuring-the-status-when-the-proposition-is-accepted}

Una vez que se haya **aceptado** una propuesta de oferta, use uno de los valores proporcionados de forma predeterminada para configurar el nuevo estado de la propuesta. La actualización se aplica cuando un destinatario hace clic en un vínculo de la oferta.

Para realizar esto, siga los pasos a continuación:

1. Vaya a la pestaña **[!UICONTROL Storage]** del espacio deseado.
1. Seleccione el estado que desea aplicar a la propuesta cuando se acepte.

   ![Pestaña Almacenamiento con la lista Estado de aceptación abierta y el estado Aceptado seleccionado](assets/offer_update_status_002.png)


**Interacción entrante**

La pestaña **[!UICONTROL Storage]** permite definir los estados para oferta **proposed** y **accepted** únicamente. Para la interacción entrante, el estado de las propuestas de oferta debe especificarse directamente en la dirección URL para llamar al motor de oferta, en lugar de a través de la interfaz. De este modo, se puede especificar qué estado aplicar en otros casos, por ejemplo si se rechaza una propuesta de oferta.

```xml
<BASE_URL>?a=UpdateStatus&p=<PRIMARY_KEY_OF_THE_PROPOSITION>&st=<NEW_STATUS_OF_THE_PROPOSITION>&r=<REDIRECT_URL>
```

Por ejemplo, la propuesta (identificador **40004**) que coincide con la oferta de **Home insurance** mostrada en el sitio **Neobank** contiene la siguiente dirección URL:

```xml
<BASE_URL>?a=UpdateStatus&p=<40004>&st=<3>&r=<"http://www.neobank.com/insurance/subscribe.html">
```

En cuanto un visitante hace clic en la oferta y, por lo tanto, en la dirección URL, el estado **[!UICONTROL Accepted]** (valor **3**) se aplica a la propuesta y el visitante se redirige a una nueva página del sitio **Neobank** para obtener el contrato de seguro.

>[!NOTE]
>
>Si se desea especificar otro estado en la dirección URL (por ejemplo, si se rechaza una propuesta de oferta), se debe utilizar el valor correspondiente al estado deseado. Ejemplo: **[!UICONTROL Rejected]** = &quot;5&quot;, **[!UICONTROL Presented]** = &quot;1&quot; y así sucesivamente.
>
>Los estados y sus valores se pueden recuperar en el esquema de datos **[!UICONTROL Offer propositions (nms)]**. Para obtener más información, consulte [Crear un nuevo esquema en Campaign](../dev/create-schema.md).

**Interacción saliente**

Puede aplicar automáticamente el estado **[!UICONTROL Interested]** a una propuesta de oferta cuando la entrega contenga un vínculo. Simplemente añada el valor **_urlType=&quot;11&quot;** al vínculo:

```xml
<a _urlType="11" href="<DEST_URL>">Link inserted into the delivery</a>
```

## Vista previa de oferta por espacio {#offer-preview-per-space}

En la pestaña **[!UICONTROL Preview]**, puede ver las ofertas para las que el destinatario es elegible mediante un método elegido. En el siguiente ejemplo, el destinatario es elegible para las tres propuestas de oferta por correo electrónico.

![Pestaña Vista previa del espacio de ofertas con tres ofertas elegibles clasificadas por peso y el contenido de oferta procesado](assets/offer_space_overview_002.png)

Si un destinatario no es elegible para ninguna oferta, esto se muestra en la vista previa.

![Pestaña Vista previa del espacio de ofertas que muestra el mensaje Ninguna oferta es elegible](assets/offer_space_overview_001.png)


La vista previa puede omitir los contextos cuando están restringidos a un espacio. Este es el caso cuando el esquema de interacción se ha ampliado para añadir campos a los que se hace referencia en un espacio mediante un canal entrante.

Para obtener más información, consulte este ejemplo en [Ejemplo de extensión](extension-example.md).