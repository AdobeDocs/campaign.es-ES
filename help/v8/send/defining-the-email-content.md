---
product: campaign
title: Definición del contenido del correo electrónico en Adobe Campaign
description: Obtenga información acerca de cómo definir el contenido del correo electrónico al utilizar Adobe Campaign
feature: Email Design
role: User
version: Campaign v8, Campaign Classic v7
exl-id: c3e107b5-6d2e-408f-9c7d-a81a4756b4ef
TQID: 'https://experienceleague.adobe.com/9TXL-RQE41IZCKWoh7jvGNLfBonStPosLB7qkIHZdKo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2529'
ht-degree: 73%
---
# Definición del contenido del correo electrónico {#defining-the-email-content}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir el contenido del remitente, asunto y mensaje, insertar emoticonos e imágenes, agregar un código de barras personalizado y, a continuación, comprobar el contenido en la pestaña Vista previa para evitar errores.

>[!ENDSHADEBOX]

## Remitente {#sender}

Para definir el nombre y la dirección del remitente que aparece en el encabezado de los mensajes enviados, haga clic en el vínculo **[!UICONTROL From]**.

![El cuadro de diálogo Parámetros de encabezado de correo electrónico se abrió desde el vínculo Desde, con el menú de personalización en el campo Desde](assets/s_ncs_user_wizard_email02.png)

Esta ventana permite introducir toda la información necesaria para crear los encabezados de los mensajes de correo electrónico. Dicha información puede personalizarse. Para ello, utilice los botones a la derecha de los campos de entrada para insertar campos personalizados.

Para saber cómo insertar y usar campos personalizados, consulte [Introducción a la personalización](personalize.md).

>[!NOTE]
>
>* La dirección del remitente se utiliza en las respuestas de forma predeterminada.
>* Los parámetros de encabezado no deben estar vacíos. De forma predeterminada, contienen los valores introducidos al configurar el asistente de implementación.
>* La dirección del remitente es obligatoria para permitir que se envíe un mensaje de correo electrónico (estándar RFC).
>* Adobe Campaign comprueba la sintaxis de las direcciones de correo electrónico introducidas.

>[!CAUTION]
>
>Para evitar problemas de entregabilidad, las cuentas de correo electrónico que corresponden con las direcciones especificadas para envíos y respuestas deben existir y monitorizarse. Consulte con el administrador del sistema de mensajería.

## Asunto del mensaje {#message-subject}

El asunto del mensaje se configura en el campo correspondiente. Puede introducirlo directamente en el campo o hacer clic en el vínculo **[!UICONTROL Subject]** para introducir una secuencia de comandos. El vínculo personalizado permite insertar campos de base de datos en el asunto.

>[!IMPORTANT]
>
>El asunto del mensaje es obligatorio.

![Cuadro de diálogo Editar asunto del mensaje con el menú de personalización abierto en Destinatario para insertar Nombre](assets/s_ncs_user_wizard_email_object.png)

El contenido del campo se sustituye por el valor del perfil de destinatario cuando se envía el mensaje.

Por ejemplo, en el mensaje anterior, el asunto del mensaje está personalizado para cada destinatario con datos de su perfil.

>[!NOTE]
>
>El uso de los campos de personalización se presenta en [Introducción a la personalización](personalize.md).

También puede insertar iconos gestuales en la línea de asunto con la ventana emergente **[!UICONTROL Insert emoticon]**.

## Contenido del mensaje {#message-content}

>[!IMPORTANT]
>
>Por razones de privacidad, recomendamos utilizar HTTPS para todos los recursos externos.

>[!IMPORTANT]
>
>La versión 8.9.3 incluye una actualización de la lista de permitidos de URL externa. Asegúrese de que los dominios utilizados en el contenido del mensaje se añadan a la lista de permitidos aprobada de la instancia para que los recursos se sigan cargando sin interrupción. Como administrador de Campaign, utilice el Panel de control para añadir y administrar las URL incluidas en la lista de permitidos. Consulte [Adición de permisos de URL](https://experienceleague.adobe.com/es/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} para conocer los pasos.

>[!IMPORTANT]
>
>No use la etiqueta HTML `<base>` en el contenido del correo electrónico. Por motivos de seguridad, esta etiqueta no es compatible y puede evitar que el contenido se cargue en el editor de contenido. En su lugar, utilice direcciones URL absolutas para los vínculos y los recursos externos.

El contenido del mensaje se define en la sección inferior de la ventana de configuración de entrega.

Los mensajes se envían en formato HTML o texto de forma predeterminada, según las preferencias del destinatario. Se recomienda crear contenido en ambos formatos para garantizar que los mensajes se puedan visualizar correctamente en cualquier sistema de correo. Para obtener más información, consulte [Seleccionar formatos de mensajes](email-parameters.md#selecting-message-formats).

* Para importar contenido de HTML, use el botón **[!UICONTROL Open]**. También puede pegar el código de fuente directamente en la subpestaña **[!UICONTROL Source]**.

  Si está usando el Editor de contenido digital (DCE), consulte [Paso 3: Selección de contenido](../dev/web/use-case-creating-an-email-delivery.md#step-3---selecting-a-content).

  >[!IMPORTANT]
  >
  >El contenido HTML debe crearse de antemano y luego importarse en Adobe Campaign. El editor HTML no está diseñado para creación de contenido.

  La subpestaña **[!UICONTROL Preview]** permite ver la renderización de cada contenido para un destinatario. Los campos personalizados y los elementos condicionales del contenido se sustituyen por la información correspondiente del perfil seleccionado.

  Los botones de la barra de herramientas proporcionan acceso a las acciones estándar y a los parámetros de formato de la página HTML.

  ![Pestaña Contenido de HTML con la barra de herramientas de formato y el botón Insertar vínculo de hipertexto resaltado](assets/s_ncs_user_wizard_email01_138.png)

  Puede insertar imágenes en mensajes desde un archivo local o desde una biblioteca de imágenes en Adobe Campaign. Para ello, haga clic en el icono **[!UICONTROL Image]** y seleccione las opciones deseadas.

  ![Menú de botón de imagen en la barra de herramientas de HTML con las opciones Desde un archivo local y Desde la biblioteca](assets/s_ncs_user_wizard_email01_18.png)

  Se puede acceder a las imágenes de biblioteca a través de la carpeta **[!UICONTROL Resources>Online>Public resources]** en el árbol de carpetas. Consulte también [Añadir imágenes](#adding-images).

  El último botón de la barra de herramientas permite insertar campos personalizados.

  >[!NOTE]
  >
  >El uso de los campos de personalización se presenta en [Introducción a la personalización](personalize.md).

  Las pestañas situadas en la parte inferior de la página permiten mostrar el código HTML de la página que se está creando y ver la renderización del mensaje con su personalización. Para iniciar esta pantalla, haga clic en **[!UICONTROL Preview]** y seleccione un destinatario con el botón **[!UICONTROL Test personalization]** de la barra de herramientas. Puede seleccionar un destinatario de los objetivos definidos o elegir otro destinatario.

  ![Vista previa en la ficha de contenido de HTML: menú de personalización para elegir un destinatario, dirección semilla o población objetivo](assets/s_ncs_user_wizard_email01_139.png)

  Puede validar el mensaje HTML. También puede ver el contenido del encabezado del correo electrónico.

  ![Vista previa de HTML para un destinatario seleccionado, con contenido y asunto personalizados y encabezado De, Asunto y Tamaño](assets/s_ncs_user_wizard_email01_140.png)

* Para importar un contenido de texto, utilice el botón **[!UICONTROL Open]** o la pestaña **[!UICONTROL Text Content]** para introducir el contenido del mensaje cuando se muestre en formato de texto. Utilice los botones de la barra de herramientas para acceder a las acciones de los contenidos. El último botón permite insertar los campos personalizados.

  ![Pestaña de contenido de texto con el origen de mensaje de texto sin formato y los campos personalizados](assets/s_ncs_user_wizard_email01_141.png)

  En cuanto al formato HTML, haga clic en la pestaña **[!UICONTROL Preview]** en la parte inferior de la página para ver la renderización del mensaje con su personalización.

  ![Vista previa del contenido de texto de un destinatario seleccionado, con texto personalizado y la página espejo y bloques para darse de baja](assets/s_ncs_user_wizard_email01_142.png)


## Definición del contenido interactivo {#amp-for-email-format}

Adobe Campaign le permite probar el nuevo formato interactivo [AMP para correo electrónico](https://amp.dev/es/about/email/), que le permite enviar correos electrónicos dinámicos en ciertas condiciones.

Para obtener más información, consulte [Definir contenido interactivo en Adobe Campaign](defining-interactive-content.md).

## Uso de la administración de contenido {#using-content-management}

Puede definir el contenido del envío mediante los formularios de administración de contenido directamente en el asistente de envíos. Para ello, debe hacer referencia a la plantilla de publicación de la administración de contenido que se va a utilizar, en la pestaña **[!UICONTROL Advanced]** de las propiedades de entrega.

![Pestaña Propiedades de entrega avanzadas con una plantilla de publicación seleccionada en el campo Plantilla](assets/s_ncs_content_in_delivery.png)

Una pestaña adicional permite introducir contenido que se integra y formatea automáticamente según las reglas de administración de contenido.

![Envío con una plantilla de contenido, que muestra la ficha Editar con los campos de contenido que se van a rellenar](assets/s_ncs_content_in_delivery_edition_tab.png)

>[!NOTE]
>
>Para obtener más información sobre la administración de contenido en Adobe Campaign, consulte [esta sección](../delivery/about-content-management.md).

## Inserción de emoticonos {#inserting-emoticons}

Puede insertar emoticonos en el contenido del correo electrónico.

1. Haga clic en el icono **[!UICONTROL Insert emoticon]**.
1. En la ventana emergente, seleccione un emoticono.

   ![Insertar emoticono en una ventana emergente con los emoticonos disponibles, con uno seleccionado para el contenido de HTML](assets/emoticon_4.png)

1. Haga clic en el botón **[!UICONTROL Close]** cuando termine.

Para personalizar la lista de emoticonos, consulte esta [página](customizing-emoticon-list.md).

## Adición de imágenes {#adding-images}

Los envíos de correo electrónico de formato HTML pueden contener imágenes. Desde el asistente de envíos, puede importar una página HTML que contenga imágenes o insertar imágenes directamente utilizando el editor HTML mediante el icono **[!UICONTROL Image]**.


### Mecanismos de protección {#img-guardrails}

Para evitar problemas de rendimiento, las imágenes incluidas en los correos electrónicos no pueden superar los 100 KB. Este límite, establecido de forma predeterminada, se puede cambiar desde la opción `NmsDelivery_MaxDownloadedImageSize`. Sin embargo, Adobe recomienda encarecidamente evitar imágenes grandes en los envíos de correo electrónico.

Obtenga más información sobre la lista de opciones de Campaign en [Documentación de Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=es#delivery).

### Tipos de imágenes {#img-types}

Las imágenes pueden ser:

* Una imagen local o una imagen obtenida desde un servidor
* Una imagen almacenada en la biblioteca de recursos públicos de Adobe Campaign

  Los recursos públicos son accesibles a través del nodo **[!UICONTROL Resources > Online]** de la jerarquía de Adobe Campaign. Se agrupan en una biblioteca y se pueden incluir en mensajes de correo electrónico, pero también se pueden utilizar para campañas o tareas, o para la administración de contenido.

* Un recurso compartido con Adobe Experience Cloud. Consulte [Compartir recursos con Adobe CX Enterprise](../integrations/sharing-assets-with-adobe-experience-cloud.md).

### Inserción y administración de imágenes {#manage-images}

El asistente de envíos permite añadir imágenes locales o imágenes almacenadas en la biblioteca al contenido de los mensajes. Para ello, haga clic en el botón **[!UICONTROL Image]** en la barra de herramientas HTML.

![Menú de botón de imagen en la barra de herramientas de HTML con la opción Desde la biblioteca seleccionada](assets/s_ncs_user_image_from_library.png)

>[!IMPORTANT]
>
>Para que los destinatarios puedan ver las imágenes incluidas en los mensajes que reciben, estos mensajes deben estar disponibles en un servidor accesible desde el exterior.

Para administrar las imágenes mediante el asistente de envíos:

1. En la barra de herramientas, haga clic en el icono **[!UICONTROL Tracking & Images]**.
   ![Botón de seguimiento e imágenes resaltado en la barra de herramientas de envío](assets/s_ncs_user_email_del_img_param.png)

1. Seleccione **[!UICONTROL Upload images]** en la **[!UICONTROL Images]** pestaña.
1. Puede elegir si desea incluir las imágenes en el mensaje de correo electrónico.
   ![Pestaña Imágenes con la opción Cargar imágenes seleccionada y la lista de imágenes detectadas con su estado Aún no en línea](assets/s_ncs_user_email_del_img_upload.png)

* Puede cargar imágenes manualmente sin esperar a la fase de análisis de entregas. Para ello, haga clic en el vínculo **[!UICONTROL Upload the images straightaway...]**.
* Puede especificar otra ruta para acceder a las imágenes en el servidor de seguimiento. Para ello, indíquela en el campo **[!UICONTROL Images URL]**. Este valor anula el valor definido en los parámetros del asistente de instalación.

Cuando se abre contenido HTML con imágenes incluidas en el asistente de envíos, un mensaje le da la opción de cargar las imágenes inmediatamente en función de los parámetros de envío.

![Preguntar si desea publicar ahora las imágenes relativas del archivo HTML abierto, con los botones Sí y No](assets/s_ncs_user_email_del_img_local.png)

>[!IMPORTANT]
>
> Las URL de imagen se modifican durante la carga manual o al enviar mensajes.
> 

### Caso de uso: envío de un mensaje con imágenes {#uc-images}

A continuación se muestra un ejemplo de envío con cuatro imágenes:

![Contenido de HTML de un envío con flechas que apuntan a sus cuatro imágenes](assets/s_ncs_user_images_in_delivery_wiz_1.png)

Estas imágenes provienen de un directorio local o sitio web que puede verificar desde la pestaña **[!UICONTROL Source]**.

![Pestaña Source de la entrega que muestra las rutas de imagen, desde un directorio local o sitio web, marcadas con flechas](assets/s_ncs_user_images_in_delivery_wiz_2.png)

Haga clic en el icono **[!UICONTROL Tracking & Images]** y, a continuación, en la pestaña **[!UICONTROL Images]** para comenzar a detectar imágenes en el mensaje.

Puede ver el estado de cada imagen detectada:

* Si una imagen se almacena localmente o se ubica en otro servidor, aunque este servidor sea visible desde el exterior (en un sitio de Internet, por ejemplo), se detecta como **[!UICONTROL Not yet online]**.
* Las imágenes se detectan como **[!UICONTROL Already online]** si se cargaron anteriormente antes de crear otro envío.
* En el asistente de implementación puede definir las direcciones URL para las que no se ha habilitado la detección de imágenes: la carga de estas imágenes pasa a estar **[!UICONTROL Skipped]**.

>[!NOTE]
>
>Las imágenes se identifican por su contenido y no por sus rutas de acceso. Esto significa que la imagen cargada previamente con un nombre diferente o en un directorio diferente se detecta como **[!UICONTROL Already online]**.

Durante la fase de análisis, las imágenes se cargan automáticamente en el servidor para poder acceder a ellas desde el exterior, excepto en las imágenes locales que deben cargarse de antemano.

Puede trabajar con previsión y cargar las imágenes para que puedan verlas otros operadores de Adobe Campaign. Esto resulta útil si trabaja de forma colaborativa. Para ello, haga clic en **[!UICONTROL Upload the images straightaway...]** para cargar las imágenes en el servidor.

![La pestaña Imágenes enumera las rutas de acceso de imágenes locales con el estado Aún no en línea y el vínculo Cargar las imágenes directamente](assets/s_ncs_user_images_in_delivery_wiz_3.png)

>[!NOTE]
>
>A continuación, se modifican las URL de las imágenes del mensaje de correo electrónico, además de sus nombres, concretamente.

Una vez que las imágenes están en línea, puede ver los cambios en los nombres y en las rutas a través de la pestaña **[!UICONTROL Source]** del mensaje.

![Source después de la carga, con las direcciones URL de la imagen reemplazadas por nuevas rutas marcadas con flechas](assets/s_ncs_user_images_in_delivery_wiz_4.png)

Si selecciona **[!UICONTROL Include the images in the email]** puede elegir las imágenes que desea incluir en la columna correspondiente.

![Pestaña Imágenes con Incluir las imágenes en el correo electrónico seleccionado e Incrustar en el correo electrónico para una imagen](assets/s_ncs_user_images_in_delivery_wiz_5.png)

>[!NOTE]
>
>Si las imágenes locales se incluyen en el mensaje, debe confirmar los cambios en el código de fuente del mensaje.

## Inserción de un código de barras personalizado{#insert-a-barcode}

El módulo de generación de códigos de barras permite crear varios tipos de códigos de barras que cumplan con muchos estándares habituales, incluidos códigos de barras 2D.

Es posible generar dinámicamente un código de barras como mapa de bits que utilice un valor definido con criterios de cliente. Se pueden incluir códigos de barras personalizados en las campañas de correo electrónico. El destinatario puede imprimir el mensaje y mostrarlo a la empresa emisora para escanearlo (por ejemplo, durante la comprobación).

Para insertar un código de barras en un correo electrónico, coloque el cursor en el contenido en el que desea mostrarlo y, a continuación, haga clic en el botón de personalización. Seleccione **[!UICONTROL Include > Barcode...]**.

![Menú Personalization en el editor de HTML con Incluir y la opción de código de barras seleccionada](assets/barcode_insert_14.png)

A continuación, configure los siguientes elementos para adaptarlos a sus necesidades:

1. Seleccione el tipo de código de barras.

   * Para el formato 1D, los siguientes tipos están disponibles en Adobe Campaign: Codabar, Code 128, GS1-128 (anteriormente EAN-128), UPC-A, UPC-E, ISBN, EAN-8, Code39, Interleaved 2 de 5, POSTNET y Royal Mail (RM4SCC).

     Ejemplo de código de barras 1D:

     ![Ejemplo de código de barras 1D con su número inferior](assets/barcode_insert_08.png)

   * Los tipos DataMatrix y PDF417 están relacionados con el formato 2D.

     Ejemplo de código de barras 2D:

     ![Ejemplo de código de barras de DataMatrix 2D](assets/barcode_insert_09.png)

   * Para insertar un código QR, seleccione este tipo e introduzca la tasa de corrección de errores que desee aplicar. Esta velocidad define la cantidad de información repetida y la tolerancia ante el deterioro.

     ![Configuración de código de barras con tipo de código QR, un valor con campo de personalización y corrección de errores del 30 %](assets/barcode_insert_06.png)

     Ejemplo de código QR:

     ![Ejemplo de código QR](assets/barcode_insert_12.png)

1. Introduzca el tamaño del código de barras que desea insertar en el correo electrónico: la configuración de la escala permite aumentar o reducir el tamaño del código de barras, de x1 a x10.
1. El campo **[!UICONTROL Value]** permite definir el valor del código de barras. Un valor puede coincidir con una oferta especial y puede ser la función de un criterio, puede ser el valor de un campo de base de datos vinculado a los clientes.

   Este ejemplo muestra un código de barras de tipo EAN-8 al que se ha añadido el número de cuenta de un destinatario. Para ello, haga clic en el botón de personalización a la derecha del campo **[!UICONTROL Value]** y seleccione **[!UICONTROL Recipient > Account number]**:

   ![Menú de personalización del campo Valor de código de barras con número de cuenta y destinatario seleccionado](assets/barcode_insert_15.png)

1. El campo **[!UICONTROL Height]** permite configurar la altura del código de barras sin cambiar su anchura, modificando la cantidad de espacio entre cada barra.

   No hay ningún control de entrada restrictivo en función del tipo de código de barras. Si un valor de código de barras es incorrecto, solo se puede ver en el modo de **Preview** donde el código de barras aparece tachado en rojo.

   >[!NOTE]
   >
   >El valor asignado a un código de barras depende de su tipo. Por ejemplo, un tipo EAN-8 debe tener exactamente 8 números.
   >
   >El botón de personalización situado a la derecha del campo **[!UICONTROL Value]** permite añadir datos además del propio valor. Esto enriquece el código de barras, siempre que el estándar de código de barras lo acepte.
   >
   >Por ejemplo, si está utilizando un código de barras de tipo GS1-128 y desea introducir el número de cuenta de un destinatario además del valor, haga clic en el botón de personalización y seleccione **[!UICONTROL Recipient > Account number]**. Si el número de cuenta del destinatario seleccionado se introduce correctamente, el código de barras lo tiene en cuenta.

Una vez configurados estos elementos, puede finalizar su el correo electrónico y enviarlo. Para evitar errores, asegúrese siempre de que el contenido se muestra correctamente antes de realizar una entrega haciendo clic en la pestaña **[!UICONTROL Preview]**.

![Vista previa de entrega con un código QR insertado al final del contenido personalizado del mensaje](assets/barcode_insert_10.png)

>[!NOTE]
>
>Si el valor de un código de barras es incorrecto, su mapa de bits se muestra tachado en rojo.

![Vista previa de un correo electrónico en el que un valor de código de barras no válido muestra el código de barras tachado en rojo](assets/barcode_insert_11.png)
