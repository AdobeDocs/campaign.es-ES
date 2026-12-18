---
product: campaign
title: Trabajo con plantillas de envío
description: Obtenga información sobre cómo crear y utilizar plantillas de envío en Campaign
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 43%
---
# Trabajo con plantillas de envío {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a duplicar una plantilla integrada, convertir una entrega, crear una plantilla desde cero y usar plantillas para poder reutilizar una configuración con el fin de facilitar y estandarizar la implementación.

>[!ENDSHADEBOX]

## Introducción a las plantillas de envío

Cada entrega se crea en función de una plantilla. Una plantilla es una configuración que se puede reutilizar para facilitar y estandarizar la implementación. Puede utilizar una plantilla integrada o personalizada.

Una plantilla puede incluir ajustes de configuración parciales o completos, como:

* [Reglas de tipología](../../automation/campaign-opt/campaign-typologies.md)
* Direcciones de remitente y respuesta
* [bloques de personalización](../send/personalization-blocks.md) básicos
* Vínculos a [páginas espejo](../send/mirror-page.md) y vínculos de baja
* Contenido, logotipo de una compañía o firma
* Otras propiedades del envío, como la validez de los recursos, los parámetros de reintento o la configuración de cuarentena.

![Icono de reproducción para el vínculo del vídeo](assets/do-not-localize/how-to-video.png) [Descubra esta característica en el vídeo](#delivery-template-video)

Las plantillas de envío se almacenan en la carpeta **[!UICONTROL Resources > Templates > Delivery templates]** del explorador. En Adobe Campaign, puede trabajar con dos tipos de plantillas:

1. Plantillas de envío **incorporadas** de Adobe Campaign: las plantillas integradas están disponibles para cada canal. NO DEBEN modificarse ni eliminarse. Incluyen una configuración básica para cada canal de envío. Como administrador, puede establecer valores predeterminados o restringir determinadas funciones a los usuarios finales, como modificar los parámetros de seguimiento, las direcciones de correo electrónico del remitente, etc. Las plantillas integradas aparecen en negrita en la lista de plantillas.

1. **Plantillas de envío personalizadas**: como administrador de Adobe Campaign, puede crear nuevas plantillas de envío. Una práctica recomendada es duplicar y actualizar una plantilla integrada en lugar de crear una plantilla desde cero. Por ejemplo, se puede configurar una plantilla de envíos por correo electrónico. Cuando los usuarios creen un envío a partir de esta plantilla, solo tendrán que introducir el texto o el contenido de HTML. Todas las demás configuraciones ya están definidas.

>[!NOTE]
>
>Las plantillas disponibles dependen de los derechos de acceso, de la configuración de la instancia y del contexto. Por ejemplo, al crear un servicio informativo, puede vincular una plantilla de envío a los mensajes de confirmación: así solo puede acceder a las plantillas cuyo destino de mapeo sea la asignación de suscripción. Otras plantillas no son visibles en este contexto. Para obtener más información, consulte [Trabajar con asignaciones de destino](../audiences/target-mappings.md) y [Administrar suscripciones y bajas](../start/subscriptions.md).


## Creación de una plantilla {#create-a-delivery-template}

Para crear una plantilla de envío, puede duplicar una plantilla integrada o convertir una entrega existente en una plantilla. También puede crear una plantilla de envíos desde cero, pero no es recomendable. Estos métodos se detallan a continuación.

### Duplicación de una plantilla existente{#copy-an-existing-template}

Campaign viene con un conjunto de plantillas integradas para cada canal: correo electrónico, push, SMS, correo directo y más.

La forma más sencilla de crear una plantilla de envíos es duplicar y personalizar una plantilla integrada.

Para duplicar una plantilla de envíos, siga estos pasos:

1. Vaya a **[!UICONTROL Resources > Templates > Delivery templates]** en el explorador de Adobe Campaign.
1. Select es una plantilla de envíos integrada. Las plantillas integradas aparecen en negrita en la lista.
1. Haga clic con el botón derecho y seleccione **[!UICONTROL Duplicate]**.

   ![Lista de plantillas de envío con el menú contextual abierto y Duplicado seleccionado en una plantilla integrada](assets/duplicate-built-in-template.png)

1. Defina la configuración de la plantilla y guarde la nueva plantilla.

   ![Propiedades de una plantilla de correo electrónico duplicada con su etiqueta, dirección de origen, asunto y contenido de HTML](assets/delivery-template-new.png)

La plantilla se añade a la lista de plantillas de envío. Ahora puede seleccionarlo al crear un nuevo envío.

![Plantillas de envío con lista desplegable de plantillas integradas y el nuevo anuncio de plantilla personalizada Envío por correo electrónico](assets/select-the-new-template.png)

### Conversión de un envío existente en una plantilla {#convert-an-existing-delivery}

Puede convertir un envío en una plantilla y usarla con las nuevas acciones de envío repetidas.

Para convertir un envío en una plantilla, siga los pasos a continuación:

1. Select realizó la entrega desde la lista de entrega, a la que se puede acceder mediante el nodo **[!UICONTROL Campaign management]** del explorador de Campaign.

1. Haga clic con el botón derecho y seleccione **[!UICONTROL Actions > Save as template...]**.

   ![Menú contextual de lista de envío con Acciones y Guardar como plantilla seleccionada](assets/save-as-template.png)

1. Edite las propiedades de la entrega y seleccione la carpeta donde debe guardarse la nueva plantilla (en el campo **[!UICONTROL Folder]**) y la carpeta donde deben crearse las entregas basados en esta plantilla (en el campo **[!UICONTROL Execution folder]**).

   ![Propiedades de entrega con los campos Carpeta de ejecución, Carpeta y Enrutamiento para la nueva plantilla](assets/template-select-folders.png)

### Creación de una nueva plantilla {#create-a-new-template}

>[!NOTE]
>
>Para evitar errores de configuración, Adobe recomienda [duplicar una plantilla integrada](#copy-an-existing-template) y modificar sus propiedades en lugar de crear una nueva plantilla.

Para configurar una plantilla de envíos desde cero, siga los pasos a continuación:

1. Vaya a la carpeta **Resources** en el explorador de Campaign, seleccione **Templates** y luego **Delivery templates**.
1. Haga clic en **Nueva** en la barra de herramientas para crear una nueva plantilla de envío.
1. Establezca **Label** y **Internal name** de la carpeta.
1. Guarde la plantilla y vuelva a abrirla.
1. En el botón **Propiedades**, adapte la configuración.
1. En la pestaña **General**, confirme o cambie las ubicaciones seleccionadas en los menús desplegables **Carpeta de ejecución**, **Carpeta** y **Enrutamiento**.
1. Rellene la categoría **parámetros de correo electrónico** con el asunto del correo electrónico y la población objetivo.
1. Añada su **contenido de HTML** para personalizar su plantilla. Puede mostrar un [vínculo de página espejo](../send/mirror-page.md) y un vínculo para darse de baja.
1. Seleccione la pestaña **Preview.** En el menú desplegable **Personalización de prueba**, seleccione **Destinatario** para previsualizar la plantilla como el perfil elegido.
1. Haga clic en **Save**. La plantilla ya está lista para utilizarse en una entrega.


## Uso de plantillas {#use-a-delivery-template}

### Creación de una entrega a partir de una plantilla {#create-a-delivery-from-a-template}

Para crear una entrega basada en una plantilla existente, seleccione la plantilla de la lista de plantillas de entrega disponibles.

![Plantillas de envío con lista desplegable de plantillas integradas y el nuevo anuncio de plantilla personalizada Envío por correo electrónico](assets/select-the-new-template.png)

Si no puede ver la plantilla, haga clic en la carpeta **[!UICONTROL Select link]** a la derecha del campo para examinar las carpetas de Campaign.

![Cuadro de diálogo de selección de carpetas que muestra plantillas de entrega, abierto desde el campo Plantilla de entrega](assets/browse-templates.png)

Seleccione el directorio que desee en el campo **[!UICONTROL Folder]** o haga clic en el icono **[!UICONTROL Display sub-levels]** para mostrar el contenido de los directorios en los subárboles del directorio actual.

Seleccione la plantilla de envíos que va a utilizar y haga clic en **[!UICONTROL Ok]**.

### Ejecución de una plantilla {#execute-a-template}

Puede iniciar la ejecución de una plantilla directamente desde la lista de plantillas sin tener que crear primero una entrega. La plantilla de envío se puede ejecutar manualmente, como se detalla a continuación, o activarse mediante un evento (ejecutado a una hora determinada, cuando un archivo está disponible en el servidor, etc.), como se explica en [esta sección](https://experienceleague.adobe.com/es/docs/campaign/automation/workflows/wf-activities/action-activities/delivery).

Para ejecutar una plantilla manualmente, siga estos pasos:

1. Select selecciona la plantilla que se va a ejecutar y hace clic con el botón derecho. Seleccione **[!UICONTROL Actions>Execute the delivery template...]**.

   También puede usar **[!UICONTROL File>Actions>Execute the delivery template...]**.

   ![Lista de plantillas de envío con la opción de menú Execute the delivery template seleccionada](assets/execute-delivery-template.png)

1. Introduzca los parámetros de envío y haga clic en **[!UICONTROL Send]**.

Esta acción genera una entrega en la carpeta asociada a la plantilla. El nombre de este envío es el nombre de la plantilla de envío desde la que se creó.

## Tutoriales en vídeo {#delivery-template-video}

### Configuración de una plantilla de envíos

En el siguiente vídeo se muestra cómo configurar una plantilla para un envío ad hoc.

>[!VIDEO](https://video.tv.adobe.com/v/3409244?captions=spa&quality=12)

### Configuración de propiedades de plantillas de envíos

El siguiente vídeo muestra cómo configurar las propiedades de las plantillas de envíos y explica cada propiedad en detalle.

>[!VIDEO](https://video.tv.adobe.com/v/3443404?captions=spa&quality=12)

### Implementación de una plantilla de envíos ad-hoc

En este vídeo se explica cómo implementar una plantilla de envíos de correo electrónico ad-hoc, y se explica la diferencia entre un envío de correo electrónico y un flujo de trabajo de envío.

>[!VIDEO](https://video.tv.adobe.com/v/3444960?captions=spa&quality=12)

Puede encontrar disponibles más vídeos de procedimientos para Campaign [aquí](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=es){target="_blank"}.
