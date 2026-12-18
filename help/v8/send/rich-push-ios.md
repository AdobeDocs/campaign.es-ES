---
audience: end-user
title: Diseño de un envío push enriquecido para iOS
description: Aprenda a diseñar una entrega de notificaciones push enriquecidas con iOS con Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 75a57ddb-558e-4dd2-a684-e63e51545554
TQID: 'https://experienceleague.adobe.com/dsY9ca4rRoixG-P-u6SG4gjfRCcT4xtjST7H7ZEiS70'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1373'
ht-degree: 23%
---
# Diseño de un envío push enriquecido para iOS {#rich-push}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir contenido push enriquecido de iOS con las plantillas Predeterminada, Básica, Carrusel y Temporizador, y a establecer opciones avanzadas, de sonido e insignias para que pueda personalizar aún más las notificaciones push.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Antes de diseñar una notificación push enriquecida, primero debe configurar el conector V2. Consulte [esta página](https://experienceleague.adobe.com/es/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application) para ver el procedimiento detallado.

## Definición del contenido de una notificación de iOS {#push-message}

Una vez creado el envío push, puede definir su contenido con una de las siguientes plantillas:

* **Predeterminado** le permite enviar notificaciones con un icono simple y una imagen adjunta.

* **Básico** puede incluir texto, imágenes y botones en las notificaciones.

* **Carrusel** le permite enviar notificaciones con texto e imágenes múltiples que los usuarios pueden deslizar.

Desplácese por las pestañas siguientes para obtener más información sobre cómo personalizar estas plantillas.

>[!BEGINTABS]

>[!TAB Predeterminado]

1. Elija **[!UICONTROL General notification (Alert, Sound, Badge)]** como su **[!UICONTROL Notification type]**.

1. Del desplegable **[!UICONTROL Notification Type]**, seleccione **[!UICONTROL Default]**.

   ![Pestaña General con la lista desplegable Tipo de notificación predeterminada, Básica, Carrusel y Temporizador](assets/rich_push_ios_default_1.png)

1. En el campo **[!UICONTROL Title]**, introduzca la etiqueta del título que desea que aparezca en la lista de notificaciones disponibles en el centro de notificaciones.

   Este campo permite definir el valor del parámetro **title** de la carga útil de notificación de iOS.

1. Opcionalmente, agregue **[!UICONTROL Subtitle]**, que corresponde al parámetro **subtitle** de la carga útil de notificaciones de iOS.

1. Escriba el contenido del mensaje en la sección **[!UICONTROL Message content]** del asistente.

   ![Ficha general con tipo de notificación, título y contenido de mensaje predeterminados rellenados](assets/rich_push_ios_default_2.png)

1. Vaya a la pestaña **[!UICONTROL Sound and Badge]** para personalizar configuraciones adicionales, como opciones de sonido e insignias para las notificaciones. [Más información](#sound-badge)

   ![Pestaña Sonido e insignia con la opción Limpiar insignia activada, el modo de alerta crítica y el nombre del sonido](assets/rich_push_ios_default_3.png)

1. En la pestaña **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** se añaden automáticamente. Permiten definir el comportamiento de las notificaciones: por ejemplo, se puede configurar una pantalla específica de la aplicación que aparece cuando el usuario activa la notificación.

1. Para seguir personalizando, explore **[!UICONTROL Advanced options]** disponibles para sus notificaciones push. [Más información](#push-advanced)

   ![Pestaña Avanzadas con campos de ID de subproceso, categoría, ID de contenido de destino, imagen de lanzamiento y puntuación de relevancia](assets/rich_push_ios_default_4.png)

1. Una vez configurada la notificación, haga clic en la pestaña **[!UICONTROL Preview]** para previsualizar la notificación.

>[!TAB Básico]

1. Elija **[!UICONTROL General notification (Alert, Sound, Badge)]** como su **[!UICONTROL Notification type]**.

1. Del desplegable **[!UICONTROL Notification Type]**, seleccione **[!UICONTROL Basic]**.

   ![Menú desplegable Tipo de notificación con Básico seleccionado, agregando los campos Título ampliado y Mensaje ampliado](assets/rich_push_ios_basic_1.png)

1. Para redactar el mensaje, escriba el texto en los campos **[!UICONTROL Title]**, **[!UICONTROL Expanded message]**, **[!UICONTROL Message]** y **[!UICONTROL Expanded message]**.

   El texto **[!UICONTROL Message]** aparece en la vista contraída mientras que **[!UICONTROL Expanded message]** se muestra cuando se expande la notificación.

   ![Notificación básica con los campos Título, Título ampliado, Mensaje y Mensaje ampliado](assets/rich_push_ios_basic_2.png)

1. Opcionalmente, agregue **[!UICONTROL Subtitle]**, que corresponde al parámetro **subtitle** de la carga útil de notificaciones de iOS.

1. Vaya a la pestaña **[!UICONTROL Sound and Badge]** para personalizar configuraciones adicionales, como opciones de sonido e insignias para las notificaciones. [Más información](#sound-badge)

1. En la pestaña **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** se añaden automáticamente. Permiten definir el comportamiento de las notificaciones: por ejemplo, se puede configurar una pantalla específica de la aplicación que aparece cuando el usuario activa la notificación.

1. Para seguir personalizando, explore **[!UICONTROL Advanced options]** disponibles para sus notificaciones push. [Más información](#push-advanced)

   ![Pestaña Avanzadas con campos de ID de subproceso, categoría, ID de contenido de destino, imagen de lanzamiento y puntuación de relevancia](assets/rich_push_ios_default_4.png)

1. En el menú **[!UICONTROL Color options]**, escriba códigos de color hexadecimales para **[!UICONTROL Title]**, **[!UICONTROL Message]** y **[!UICONTROL Background]**.

   ![Ficha Opciones de color con los campos Color de título, Color de mensaje y Color de fondo](assets/rich_push_ios_basic_3.png)

Una vez definido el contenido del mensaje, puede utilizar los suscriptores de prueba para previsualizar y probar el mensaje.

>[!TAB Carrusel]

1. Elija **[!UICONTROL General notification (Alert, Sound, Badge)]** como su **[!UICONTROL Notification type]**.

1. Del desplegable **[!UICONTROL Notification Type]**, seleccione **[!UICONTROL Carousel]**.

   ![Menú desplegable Tipo de notificación con Carrusel seleccionado, agregando las pestañas Opciones de color y Opciones de carrusel](assets/rich_push_ios_carousel_1.png)

1. Para redactar el mensaje, escriba el texto en los campos **[!UICONTROL Title]**, **[!UICONTROL Expanded Title]** y **[!UICONTROL Message]**.

   ![Notificación de carrusel con los campos Título, Título ampliado y Mensaje rellenados](assets/rich_push_ios_carousel_2.png)

1. Vaya a la pestaña **[!UICONTROL Sound and Badge]** para personalizar configuraciones adicionales, como opciones de sonido e insignias para las notificaciones. [Más información](#sound-badge)

1. En la pestaña **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** se añaden automáticamente. Permiten definir el comportamiento de las notificaciones: por ejemplo, se puede configurar una pantalla específica de la aplicación que aparece cuando el usuario activa la notificación.

   ![Pestaña Avanzadas de una notificación de carrusel con campos de ID de subproceso, ID de contenido de destino y acción de clic](assets/rich_push_ios_carousel_4.png)

1. Para seguir personalizando, explore **[!UICONTROL Advanced options]** disponibles para sus notificaciones push. [Más información](#push-advanced)

1. En el menú **[!UICONTROL Color options]**, escriba códigos de color hexadecimales para **[!UICONTROL Title]**, **[!UICONTROL Message]** y **[!UICONTROL Background]**.

1. Elija cómo funciona **[!UICONTROL Carousel]** en la ficha **[!UICONTROL Carousel options]**:

   * **[!UICONTROL Auto]**: recorre automáticamente las imágenes como diapositivas, realizando la transición a intervalos predefinidos.
   * **[!UICONTROL Manual]**: permite a los usuarios deslizar manualmente entre diapositivas para navegar por las imágenes.

1. Haga clic en **[!UICONTROL Add image]** e introduzca sus **[!UICONTROL Image URL]**, **[!UICONTROL Text]** y **[!UICONTROL Action URL]**.

   Asegúrese de incluir un mínimo de tres imágenes y un máximo de cinco.

   ![Pestaña Opciones de carrusel con modo de operación manual y una lista de imágenes con URI de acción](assets/rich_push_ios_carousel_3.png)

Una vez definido el contenido del mensaje, puede utilizar los suscriptores de prueba para previsualizar y probar el mensaje.

>[!TAB Temporizador]

1. Elija **[!UICONTROL General notification (Alert, Sound, Badge)]** como su **[!UICONTROL Notification type]**.

1. Del desplegable **[!UICONTROL Notification Type]**, seleccione **[!UICONTROL Timer]**.

   ![Menú desplegable Tipo de notificación con Timer seleccionado, agregando las fichas Opciones de color y Opciones de temporizador](assets/rich_push_ios_timer_1.png)

1. Para redactar el mensaje, escriba el texto en los campos **[!UICONTROL Title]**, **[!UICONTROL Expanded title]**, **[!UICONTROL Message]** y **[!UICONTROL Expanded message]**.

   El texto **[!UICONTROL Message]** aparece en la vista contraída mientras que **[!UICONTROL Expanded message]** se muestra cuando se expande la notificación.

   ![Notificación del temporizador con los campos Título, Título ampliado y Mensaje rellenados](assets/rich_push_ios_timer_2.png)

1. Opcionalmente, agregue **[!UICONTROL Subtitle]**, que corresponde al parámetro **subtitle** de la carga útil de notificaciones de iOS.

1. Vaya a la pestaña **[!UICONTROL Sound and Badge]** para personalizar configuraciones adicionales, como opciones de sonido e insignias para las notificaciones. [Más información](#sound-badge)

1. En la pestaña **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** se añaden automáticamente. Permiten definir el comportamiento de las notificaciones: por ejemplo, se puede configurar una pantalla específica de la aplicación que aparece cuando el usuario activa la notificación.

1. Para seguir personalizando, explore **[!UICONTROL Advanced options]** disponibles para sus notificaciones push. [Más información](#push-advanced)

1. En el menú **[!UICONTROL Color options]**, escriba códigos de color hexadecimales para **[!UICONTROL Title]**, **[!UICONTROL Message]** y **[!UICONTROL Background]**.

   ![Ficha Opciones de color con los campos Color de título, Color de mensaje, Color de fondo y Color del temporizador](assets/rich_push_ios_timer_4.png)

1. En la ficha **[!UICONTROL Timer]**, establezca su **[!UICONTROL Timer duration]** en segundos o el **[!UICONTROL Timer end timestamp]** en una marca de tiempo de época específica.

1. Escriba el texto y la imagen que se mostrarán después de que caduque el temporizador en los campos **[!UICONTROL Alternate title]**, **[!UICONTROL Alternate message]** y **[!UICONTROL Alternate image]**.

   ![Ficha Opciones del temporizador con los campos Título alternativo, Duración del temporizador, Imagen alternativa y Mensaje alternativo](assets/rich_push_ios_timer_3.png)

Una vez definido el contenido del mensaje, puede utilizar los suscriptores de prueba para previsualizar y probar el mensaje.

>[!ENDTABS]

## Configuración avanzada de notificación push {#push-advanced}

### Opciones de sonido e insignia {#sound-badge}

| Parámetro | Descripción |
|---------|---------|
| **[!UICONTROL Clean Badge]** | Active esta opción para actualizar el valor del distintivo. |
| **[!UICONTROL Value]** | Establezca un número que se utilizará para mostrar directamente en el icono de la aplicación la cantidad de información nueva no leída. |
| **[!UICONTROL Critical alert mode]** | Active esta opción para agregar sonido a la notificación incluso si el teléfono del usuario está activado o si el iPhone está silenciado. |
| **[!UICONTROL Name]** | Select indica el sonido que el terminal móvil debe reproducir cuando reciba la notificación. |
| **[!UICONTROL Volume]** | Establece el volumen del sonido de 0 a 100. Los sonidos deben incluirse en la aplicación y definirse cuando se cree el servicio. |

### Opciones avanzadas {#notification-options}

| Parámetro | Descripción |
|---------|---------|
| **[!UICONTROL Mutable content]** | Active esta opción para permitir que la aplicación móvil descargue contenido multimedia. |
| **[!UICONTROL Thread-id]** | Establezca el identificador utilizado para agrupar las notificaciones relacionadas. |
| **[!UICONTROL Category]** | Establezca el nombre de su ID de categoría, que mostrará botones de acción. Estas notificaciones proporcionan al usuario una forma más rápida de realizar distintas tareas en respuesta a una notificación sin necesidad de abrir ni navegar por la aplicación. |
| **[!UICONTROL Target content ID]** | Establezca un identificador utilizado para destinar la ventana de aplicación que se reenvía cuando se abre la notificación. |
| **[!UICONTROL Launch image]** | Configure el nombre del archivo de imagen de lanzamiento para que se muestre. Si el usuario decide iniciar la aplicación, se mostrará la imagen seleccionada en lugar de la pantalla de inicio de la aplicación. |
| **[!UICONTROL Click action]** | Configure la acción asociada con un clic del usuario en la notificación. |
| **[!UICONTROL Interruption level]** | <ul><li>Activo: de forma predeterminada, el sistema presenta la notificación inmediatamente, ilumina la pantalla y puede reproducir un sonido. Las notificaciones no rompen los modos de Enfoque.</li><li>Pasivo: el sistema añade la notificación a la lista de notificaciones sin iluminar la pantalla ni reproducir un sonido. Las notificaciones no rompen los modos de Enfoque.</li><li> Con distinción de tiempo: el sistema presenta la notificación inmediatamente, enciende la pantalla, puede reproducir un sonido y atravesar los modos de Enfoque. Este nivel no requiere un permiso especial de Apple.</li><li>Esencial: el sistema presenta la notificación inmediatamente, enciende la pantalla y evita el interruptor silencioso o los modos de enfoque. Tenga en cuenta que este nivel requiere un permiso especial de Apple.</li></ul> |
| **[!UICONTROL Relevance score]** | Establezca una puntuación de relevancia de 0 a 100. El sistema utiliza esto para ordenar las notificaciones en el resumen de notificaciones. |
