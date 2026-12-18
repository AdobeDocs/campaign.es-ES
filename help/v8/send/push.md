---
title: Envío de una notificación push con Adobe Campaign
description: Introducción a las notificaciones push en Campaign
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f04c6e0c-f2b9-496a-9697-04ef4c3411ee
TQID: 'https://experienceleague.adobe.com/p2PfMRhMJi7WEDptyTEzpSp6u6WVFjqSvaC9g8Qaq9g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1192'
ht-degree: 45%
---
# Creación y envío de notificaciones push{#push-notifications-create}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear notificaciones push de iOS y Android a partir de plantillas de envío e introduzca valores de variables de aplicación para que pueda definir el comportamiento de las notificaciones y, a continuación, probar, enviar y supervisar los envíos.

>[!ENDSHADEBOX]

Las entregas de aplicaciones móviles permiten enviar notificaciones a dispositivos iOS y Android.

Antes de empezar a enviar notificaciones push con Adobe Campaign, debe asegurarse de que las configuraciones e integraciones estén implementadas en la aplicación móvil y para las etiquetas en Adobe Experience Platform. [Más información acerca de la configuración de inserción.](push-settings.md).

>[!CAUTION]
>
>Algunos cambios importantes en el servicio Android Firebase Cloud Messaging (FCM) se lanzarán en 2024 y pueden afectar a su implementación de Adobe Campaign. Es posible que sea necesario actualizar la configuración de los servicios de suscripción para los mensajes push de Android a fin de que admitan este cambio. Ya puede comprobar y realizar acciones.

## Creación de la primera notificación push {#push-create}

En esta sección se detallan los elementos específicos para el envío de notificaciones en iOS y Android.

>[!IMPORTANT]
>
>En el contexto de una implementación [empresarial (FDAC)](../architecture/enterprise-deployment.md), el registro móvil es ahora **asincrónico**. [Más información](../architecture/staging.md)


Para crear una entrega nueva, vaya a la pestaña **[!UICONTROL Campaigns]**, haga clic en **[!UICONTROL Deliveries]** y luego en el botón **[!UICONTROL Create]** situado sobre la lista de entregas existentes.

![Lista de envíos en la pestaña Campañas con el vínculo Envíos resaltado y una flecha en el botón Crear](assets/delivery_step_1.png)


De forma predeterminada, Adobe Campaign incluye dos plantillas de envío: una para iOS y otra para Android. Puede duplicarlas para definir su propia configuración. A continuación se detallan los pasos para configurar una entrega push basada en estas plantillas.

>[!BEGINTABS]

>[!TAB iOS]

Para enviar notificaciones en dispositivos iOS, siga estos pasos:

1. Seleccione la plantilla de envíos **[!UICONTROL Deliver on iOS]**.

   ![Lista de plantillas de envío con la opción Enviar en iOS (ios) seleccionada antes de hacer clic en Continuar](assets/push_ios_1.png)

1. Para definir el objetivo de la notificación, haga clic en el enlace **[!UICONTROL To]** y, luego, en **[!UICONTROL Add]**.

   ![Cuadro de diálogo de destino de Select con asignación de aplicaciones de suscriptor y el botón Agregar en Población de destinatarios de envío](assets/push_ios_2.png)

1. Select **[!UICONTROL Subscribers of an iOS mobile application (iPhone, iPad)]**, seleccione el servicio correspondiente a su aplicación móvil y, a continuación, seleccione la versión de iOS de la aplicación.

   Paso ![Tipo de destino con suscriptores de una aplicación móvil de iOS (iPhone, iPad) seleccionados](assets/push_ios_3.png)

1. Elija su **[!UICONTROL Notification type]** entre **[!UICONTROL General notification (Alert, Sound, Badge)]** o **[!UICONTROL Silent notification]**.

   ![Pestaña General con tipo de notificación: notificación general (alerta, sonido, distintivo) o notificación silenciosa](assets/push_ios_4.png)

   >[!NOTE]
   >
   >El modo **Push silenciosa** permite enviar una notificación “silenciosa” a una aplicación móvil. No se avisa al usuario de la llegada de la notificación. Esta se transfiere directamente a la aplicación.

1. En el campo **[!UICONTROL Title]**, introduzca la etiqueta del título que desea que aparezca en la lista de notificaciones disponibles en el centro de notificaciones.

   Este campo permite definir el valor del parámetro **title** de la carga útil de notificación de iOS.

1. Puede agregar un **[!UICONTROL Subtitle]**, valor del parámetro **subtitle** de la carga útil de notificaciones de iOS.

1. Escriba el contenido del mensaje en la sección **[!UICONTROL Message content]** del asistente.

1. En la pestaña **[!UICONTROL Sound and Badge]**, puede editar las siguientes opciones:

   * **[!UICONTROL Clean Badge]**: habilite esta opción para actualizar el valor del distintivo.

   * **[!UICONTROL Value]**: establezca un número que se utilizará para mostrar directamente en el icono de la aplicación la cantidad de información nueva no leída.

   * **[!UICONTROL Critical alert mode]**: habilite esta opción para agregar sonido a la notificación incluso si el teléfono del usuario está activado o si el iPhone está silenciado.

   * **[!UICONTROL Name]**: seleccione el sonido que el terminal móvil debe reproducir cuando reciba la notificación.

   * **[!UICONTROL Volume]**: volumen de su sonido de 0 a 100.

     >[!NOTE]
     > 
     >Los sonidos deben incluirse en la aplicación y definirse cuando se cree el servicio.
     >

   ![Pestaña Sonido e insignias con valor de insignia, insignia limpia, modo de alerta crítica y configuración de nombre de sonido](assets/push_ios_5.png)

1. En la pestaña **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** se añaden automáticamente. Permiten definir el comportamiento de las notificaciones: por ejemplo, se puede configurar una pantalla específica de la aplicación que aparece cuando el usuario activa la notificación.

1. En la pestaña **[!UICONTROL Advanced]**, puede editar las siguientes opciones generales:

   * **[!UICONTROL Mutable content]**: active esta opción para permitir que la aplicación móvil descargue contenido multimedia.

   * **[!UICONTROL Thread-id]**: identificador utilizado para agrupar las notificaciones relacionadas.

   * **[!UICONTROL Category]**: nombre de su ID de categoría que mostrará botones de acción. Estas notificaciones proporcionan al usuario una forma más rápida de realizar distintas tareas en respuesta a una notificación sin necesidad de abrir ni navegar por la aplicación.

   ![Pestaña Avanzadas con contenido mutable, ID de subproceso y campos de categoría resaltados](assets/push_ios_6.png)

1. Para las notificaciones con distinción de tiempo, puede especificar las siguientes opciones:

   * **[!UICONTROL Target content ID]**: identificador utilizado para destinar la ventana de aplicación que se reenvía cuando se abre la notificación.

   * **[!UICONTROL Launch image]**: nombre del archivo de imagen de lanzamiento que se va a mostrar. Si el usuario decide iniciar la aplicación, se mostrará la imagen seleccionada en lugar de la pantalla de inicio de la aplicación.

   * **[!UICONTROL Interruption level]**:

     * **[!UICONTROL Active]**: de forma predeterminada, el sistema presenta la notificación inmediatamente, ilumina la pantalla y puede reproducir un sonido. Las notificaciones no rompen los modos de Enfoque.

     * **[!UICONTROL Passive]**: el sistema agrega la notificación a la lista de notificaciones sin iluminar la pantalla ni reproducir un sonido. Las notificaciones no rompen los modos de Enfoque.

     * **[!UICONTROL Time sensitive]** El sistema presenta la notificación inmediatamente, enciende la pantalla, puede reproducir un sonido y atravesar los modos de Enfoque. Este nivel no requiere un permiso especial de Apple.

     * **[!UICONTROL Critical]** El sistema presenta la notificación inmediatamente, enciende la pantalla y evita el interruptor silencioso o los modos de enfoque. Tenga en cuenta que este nivel requiere un permiso especial de Apple.

   * **[!UICONTROL Relevance score]**: establezca una puntuación de relevancia de 0 a 100. El sistema utiliza esto para ordenar las notificaciones en el resumen de notificaciones.

   ![Se ha rellenado la pestaña Avanzadas con el ID de contenido de Target, la imagen de Launch, el nivel de interrupción y la puntuación de relevancia](assets/push_ios_7.png)

1. Una vez configurada la notificación, haga clic en la pestaña **[!UICONTROL Preview]** para previsualizar la notificación.

   ![Pestaña Vista previa que muestra el título y el mensaje de las notificaciones push de iOS en una maqueta para teléfono](assets/push-ios-preview.png)


>[!TAB Android]

Para enviar notificaciones en dispositivos Android, siga estos pasos:

1. Seleccione la plantilla de envíos **[!UICONTROL Deliver on Android (android)]**.

   ![Lista de plantillas de envío con la opción Enviar en Android (android) seleccionada antes de hacer clic en Continuar](assets/push-template-android.png)

   >[!NOTE]
   > 
   >Con las API de FCM más recientes (HTTP v1), debe actualizar las **plantillas de envío** para las notificaciones push de Android a fin de aumentar el número de mensajes por lotes. Para ello, vaya a las propiedades de la plantilla de envíos de Android y, en la pestaña **Envío**, establezca [Cantidad de lotes de mensajes](../../v8/send/configure-and-send.md#delivery-batch-quantity) en **256**. Aplique este cambio a todas las plantillas de envíos utilizadas para sus envíos de Android y a todas las entregas de Android existentes.


1. Para definir el objetivo de la notificación, haga clic en el enlace **[!UICONTROL To]** y, luego, en **[!UICONTROL Add]**.

   ![Cuadro de diálogo de destino de Select con asignación de aplicaciones de suscriptor y el botón Agregar para la entrega de Android](assets/push-android-select-target.png)

1. Seleccione **[!UICONTROL Subscribers of an Android mobile application]**, elija el servicio correspondiente a su aplicación móvil (Neotrips, en este caso), y luego seleccione la versión de Android de la aplicación.

   Paso ![Tipo de destino con suscriptores de una aplicación móvil de Android seleccionada](assets/push-android-subscribers.png)

1. A continuación, introduzca el contenido de la notificación.

   ![Pestaña Contenido de entrega de Android con opciones de Tipo de mensaje, texto de mensaje y tabla de variables de aplicación](assets/push-android-content.png)

1. Haga clic en el icono **[!UICONTROL Insert emoticon]** para insertar emoticonos en la notificación push.

1. En el campo **[!UICONTROL Application variables]**, introduzca el valor de cada variable. Por ejemplo, puede configurar una pantalla de aplicación específica para que se muestre cuando el usuario active la notificación.

1. Una vez configurada la notificación, haga clic en la pestaña **[!UICONTROL Preview]** para previsualizar la notificación.

   <!--![](assets/push-android-preview.png)-->

>[!ENDTABS]


## Prueba, envío y monitorización de las notificaciones push {#push-test}

Para enviar una prueba y realizar la entrega final, utilice el mismo proceso que para los demás envíos.

Aprenda a validar un envío en [Previsualizar y probar el correo electrónico](preview-and-proof.md).

Aprenda a confirmar y enviar la entrega en [Envíe y supervise sus correos electrónicos](send.md)

Después de enviar mensajes, puede monitorizar y realizar un seguimiento de las entregas. Obtenga más información acerca de los motivos de error en la entrega de notificaciones push en [Tipos de error de notificaciones push](delivery-failures.md#push-error-types).

