---
title: Añadir un vínculo a la página espejo
description: Aprenda a añadir y administrar el vínculo a la página espejo
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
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
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '525'
ht-degree: 46%
---
# Vínculo a la página espejo {#mirror-page}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar un vínculo a la página espejo, administre su generación y compruébelo en busca de un destinatario para que pueda permitir que los usuarios vean su correo electrónico en línea si experimentan problemas de procesamiento o imágenes rotas en su bandeja de entrada.

>[!ENDSHADEBOX]

## Acerca de la página espejo {#about-mirror-page}

La página espejo es una versión en línea de su correo electrónico.

Aunque la mayoría de los clientes de correo electrónico procesan las imágenes sin problemas, algunos ajustes preestablecidos pueden evitar mostrar las imágenes por motivos de seguridad. Los usuarios pueden navegar a la página espejo de un correo electrónico, por ejemplo, si están experimentando problemas de renderización o imágenes rotas al intentar verlo en su bandeja de entrada. También se recomienda proporcionar una versión en línea por motivos de accesibilidad o para fomentar el uso compartido en redes sociales.

La página espejo generada por Adobe Campaign contiene todos los datos de personalización.

![ejemplo de vínculo espejo](assets/mirror-page-link.png){width="600"}

## Añadir un vínculo a la página espejo {#link-to-mirror-page}

Se recomienda insertar un vínculo a la página espejo. Este vínculo puede ser, por ejemplo, “Ver este correo electrónico en su navegador” o “Leer esto en línea”. A menudo se encuentra en el encabezado o pie de página del correo electrónico.

En Adobe Campaign, puede insertar un vínculo a la página espejo en el contenido del correo electrónico mediante el **bloque de personalización** específico. El bloque de personalización integrado **Vínculo a página espejo** inserta el siguiente código en el contenido del correo electrónico: `<%@ include view='MirrorPage' %>`.

![Menú de personalización del editor de correo electrónico con Incluir y luego Vínculo a la página espejo seleccionada](assets/mirror-page-insert.png){width="800"}


Para obtener más información sobre cómo insertar bloques de contenido personalizado, consulte [Bloques de personalización](personalization-blocks.md).

## Administrar la generación de páginas espejo {#mirror-page-generation}

De forma predeterminada, Adobe Campaign genera automáticamente la página espejo si el contenido del correo electrónico no está vacío y si contiene un vínculo a la página espejo (también conocido como vínculo espejo).

Puede controlar el modo de generación de la página espejo del correo electrónico. Las opciones están disponibles en las propiedades del envío. Para acceder a estas opciones:

1. Vaya a la pestaña **[!UICONTROL Validity]** de las propiedades de correo electrónico.
1. En la sección **Administración de páginas espejo**, marque la lista desplegable **[!UICONTROL Mode]**.

![Pestaña Validez con la lista desplegable Modo de administración de página espejo que enumera cuatro opciones de generación](assets/mirror-page-generation.png){width="800"}

Además del modo predeterminado, están disponibles las siguientes opciones:

* **[!UICONTROL Force the generation of the mirror page]**: utilice este modo para generar la página espejo aunque no se inserte ningún vínculo a la página espejo en la entrega.
* **[!UICONTROL Do not generate the mirror page]**: utilice este modo para evitar generar una página espejo, aunque el vínculo esté presente en la entrega.
* **[!UICONTROL Generates a mirror page accessible using only the message identifier]**: cuando el vínculo de la página espejo no esté presente en el contenido del correo electrónico, utilice esta opción para habilitar el acceso al contenido de la página espejo, en la ventana del registro de envíos, como se detalla a continuación.

## Buscar un destinatario en la página espejo {#mirror-page-access}

Puede acceder al contenido de la página espejo de un destinatario específico de una entrega, con datos de personalización.

Para acceder a esta página espejo:

1. Una vez entregado el envío, ábralo y navegue hasta su pestaña **[!UICONTROL Delivery]**.

1. Seleccione un destinatario Select y haga clic en el vínculo **[!UICONTROL Display the mirror page for this message...]**.

   ![Registros de envío con un registro seleccionado y el vínculo Mostrar la página espejo de este mensaje en la parte inferior izquierda](assets/mirror-page-display.png){width="800"}

   La página espejo se muestra en una pantalla dedicada, con datos de personalización para el destinatario seleccionado.
