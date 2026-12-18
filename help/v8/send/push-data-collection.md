---
title: Configuración de notificaciones push con recopilación de datos
description: Introducción a las notificaciones push en Campaign
feature: Push
role: Developer
level: Intermediate
badge: label="Disponibilidad limitada" type="Informative"
exl-id: 0f22b17c-ed01-4add-8300-8689b8a9f963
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1694'
ht-degree: 13%
---
# Configuración de notificaciones push revisada {#push-notifications-config}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una superficie de aplicación, configurar la configuración de la aplicación en Adobe Campaign y configurar una propiedad móvil en Recopilación de datos para que pueda enviar notificaciones push con el servicio Campaign v8.5 y esperar una escala y fiabilidad más altas.

>[!ENDSHADEBOX]

La versión 8.5 de Campaign presenta nuestro último servicio de notificaciones push, con una estructura sólida basada en una tecnología moderna de vanguardia. Este servicio está diseñado para desbloquear nuevos niveles de escalabilidad, lo que garantiza que las notificaciones puedan llegar a una audiencia más grande con una eficiencia perfecta. Con nuestra infraestructura mejorada y los procesos optimizados, puede esperar una mayor escala y fiabilidad, lo que le permite interactuar y conectarse con los usuarios de sus aplicaciones móviles como nunca antes.

>[!AVAILABILITY]
>
> Esta función es accesible exclusivamente para los nuevos clientes a partir de la versión 8.5 de Campaign y se implementa progresivamente en un conjunto de clientes seleccionados. Si su entorno se aprovisionó antes de junio de 2023, esta página no se aplica a usted y debe seguir los procedimientos detallados [en esta página](push-settings.md).

En el contexto de esta implementación actualizada, para enviar notificaciones push en Adobe Campaign, siga estos pasos:

1. [Crear una superficie de aplicación en la recopilación de datos de Adobe Experience Platform](#create-app-surface)

1. [Configuración de la aplicación en Adobe Campaign](#push-config-campaign)

1. [Creación y configuración de una propiedad móvil en la recopilación de datos de Adobe Experience Platform](#create-mobile-property)

1. [Agregar extensión de Adobe Experience Platform Assurance](https://developer.adobe.com/client-sdks/documentation/platform-assurance-sdk/){target="_blank"}(recomendado)

1. [Añada Campaign Classic a su aplicación móvil](#campaign-mobile-ap)

1. [Cree una entrega para iOS y Android](##push-create)

>[!NOTE]
>
> La recopilación de datos no es compatible con FCM y APNS p12 heredados.

## Crear una superficie de aplicación en la recopilación de datos de Adobe Experience Platform {#create-app-surface}

Debe agregar sus credenciales de inserción de la aplicación móvil en [!DNL Adobe Experience Platform Data Collection].

Se requiere el registro de credenciales push de aplicaciones móviles para autorizar a Adobe a enviar notificaciones push en su nombre. Consulte los pasos detallados a continuación:

1. En [!DNL Adobe Experience Platform Data Collection], seleccione la ficha **[!UICONTROL App Surfaces]** en el panel izquierdo.

1. Haga clic en **[!UICONTROL Create App Surface]** para crear una nueva configuración.

   ![Lista de superficies de aplicación en la recopilación de datos con el botón Crear superficie de aplicación resaltado](assets/push-config-1.png)

1. Escriba un **[!UICONTROL Name]** para la configuración.

1. En **[!UICONTROL Mobile Application Configuration]**, seleccione el sistema operativo:

>[!BEGINTABS]

>[!TAB iOS]

![Crear una superficie de aplicación para Apple iOS: ID de aplicación, conmutador de credenciales push y zona de colocación de archivos de clave p8](assets/push-config-2.png)

1. Escriba la aplicación móvil **Id. de paquete** en el campo **[!UICONTROL App ID (iOS Bundle ID)]**.

   El identificador del paquete de aplicaciones se encuentra en la ficha **General** del destino principal en **XCode** de tu cuenta de desarrollador de Apple.

1. Active **[!UICONTROL Push Credentials]** para agregar sus credenciales.

1. Arrastre y suelte su archivo .p8 de clave de autenticación de notificaciones push de Apple.

   Esta clave se puede adquirir desde las páginas de **Certificados**, **Identificadores** y **Perfiles** de su cuenta de desarrollador de Apple.

1. Proporcione la **ID de clave**. Es una cadena de 10 caracteres asignada durante la creación de la clave de autenticación p8.

   Se encuentra en la pestaña **Keys** de las páginas **Certificados**, **Identificadores** y **Perfiles** de su cuenta de desarrollador de Apple.

1. Proporcione el **ID de equipo**. Es un valor de cadena que se encuentra en la ficha **Pertenencia**.

1. Haga clic en **[!UICONTROL Save]** para crear la configuración de su aplicación.

>[!TAB Android]

![Crear una superficie de aplicación para Android: ID de aplicación (nombre de paquete de Android), conmutador de credenciales push y zona de colocación de clave JSON](assets/push-config-3.png)

1. Proporcione **[!UICONTROL App ID (Android package name)]**. Normalmente, el nombre del paquete es el ID de la aplicación que hay en el archivo `build.gradle`.

1. Active **[!UICONTROL Push Credentials]** para agregar sus credenciales.

1. Arrastre y suelte las credenciales push de FCM. Para obtener más información sobre cómo obtener las credenciales push, consulte [Documentación de Google](https://firebase.google.com/docs/admin/setup#initialize-sdk){target="_blank"}.

1. Haga clic en **[!UICONTROL Save]** para crear la configuración de su aplicación.

>[!ENDTABS]

## Configuración de la aplicación en Adobe Campaign{#push-config-campaign}

### Crear un servicio {#create-service}

Antes de enviar notificaciones push, debe definir la configuración de la aplicación de iOS y Android en Adobe Campaign.

Las notificaciones push se envían a los usuarios de la aplicación a través de un servicio dedicado. Cuando los usuarios instalan la aplicación, se suscriben a este servicio: Adobe Campaign depende de este servicio para dirigirse únicamente a los suscriptores de la aplicación. En este servicio, debe agregar sus aplicaciones de iOS y Android para enviarlas en dispositivos iOS y Android.

Para crear un servicio para enviar notificaciones push, siga los pasos a continuación:

1. Vaya a la ficha **[!UICONTROL Profiles and Targets > Services and Subscriptions]** y haga clic en **[!UICONTROL Create]**.

   ![Nuevo cuadro de diálogo de servicio con etiqueta, nombre interno, tipo de aplicación móvil y asignación de destino de aplicaciones de suscriptor](assets/push-config-4.png){width="800"}

1. Escriba **[!UICONTROL Label]** y **[!UICONTROL Internal name]** y seleccione un tipo **[!UICONTROL Mobile application]**.

   >[!NOTE]
   >
   >La asignación de destino predeterminada **[!UICONTROL Subscriber applications (nms:appSubscriptionRcp)]** está relacionada con la tabla de destinatarios. Si desea utilizar una asignación de destinatario diferente, debe crear una nueva e introducirla en el campo **[!UICONTROL Target mapping]** del servicio. Obtenga más información acerca de las asignaciones de destino en [Trabajar con asignaciones de destino](../audiences/target-mappings.md).

1. A continuación, utilice el icono **[!UICONTROL Add]** de la derecha para definir las aplicaciones móviles que utilizan este servicio.

   ![Cuadro de diálogo de servicio con el icono Agregar resaltado para definir las aplicaciones móviles que utilizan el servicio](assets/push-config-5.png)

### Creación de una aplicación móvil {#create-sapp}

Después de crear el servicio, debe definir las aplicaciones móviles que lo utilizarán.

>[!BEGINTABS]

>[!TAB iOS]

Para crear una aplicación para dispositivos iOS, siga estos pasos:

1. En el servicio, haga clic en **[!UICONTROL Add]** y luego seleccione **[!UICONTROL Create an iOS application]**. Haga clic en **[!UICONTROL Next]**.

   ![Asistente para la creación de aplicaciones móviles con la opción Crear una aplicación iOS seleccionada](assets/push-config-6.png)

1. En la ventana **[!UICONTROL Launch app configurations list]**, seleccione la superficie de aplicación creada anteriormente en esta sección. Haga clic **[!UICONTROL Next]**.

   ![Iniciar lista de configuraciones de aplicación con la superficie de aplicación de demostración que se debe seleccionar](assets/push-config-7.png)

1. (opcional) Puede enriquecer el contenido de un mensaje push con **[!UICONTROL Application variables]**. Son totalmente personalizables y una parte de la carga útil de mensajes se envía al dispositivo móvil.

   En el ejemplo siguiente, se agregan las variables **mediaURl** y **mediaExt** para crear notificaciones push enriquecidas y, a continuación, proporcionar a la aplicación la imagen que se mostrará en la notificación.

   ![Parámetros generales con las variables de aplicación mediaURL y mediaExt agregadas](assets/push-config-8.png)

1. Vaya a la pestaña **[!UICONTROL Subscription parameters]** para definir la asignación con una extensión del esquema **[!UICONTROL Subscriber applications (nms:appsubscriptionRcp)]**.

1. Vaya a la ficha **[!UICONTROL Sounds]** para definir un sonido para reproducir. Haga clic en **[!UICONTROL Add]** y rellene el campo **[!UICONTROL Internal name]** que debe contener el nombre del archivo incrustado en la aplicación o el nombre del sonido del sistema.

1. Haga clic en **[!UICONTROL Next]** para comenzar a configurar la aplicación de desarrollo.

1. **[!UICONTROL Integration key]** es específico de cada aplicación. Vincula la aplicación móvil a Adobe Campaign y se utiliza al configurar la extensión de Campaign.

   Asegúrese de que se ha definido el mismo **[!UICONTROL Integration key]** en Adobe Campaign y en el código de la aplicación a través de SDK.

   Obtenga más información en [la documentación para desarrolladores](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configuration-keys){target="_blank"}


   >[!NOTE]
   >
   > **[!UICONTROL Integration key]** es totalmente personalizable con un valor de cadena, pero debe ser exactamente igual al especificado en el SDK.
   >
   > No puede utilizar el mismo certificado para la versión de desarrollo (entorno limitado) y la versión de producción de la aplicación.

   ![Paso de aplicación de desarrollo con los campos Integration key y Application icon para iOS](assets/push-config-9.png)

1. Haga clic en el icono de Select en el campo **[!UICONTROL Application icon]** para personalizar la aplicación móvil en el servicio.

1. Haga clic en **[!UICONTROL Next]** para configurar la aplicación de producción y siga los mismos pasos detallados anteriormente. Tenga en cuenta que no puede usar el mismo **[!UICONTROL Integration key]** para la versión de desarrollo (entorno limitado) y la versión de producción de la aplicación.

1. Haga clic en **[!UICONTROL Finish]**.

La aplicación de iOS ya está lista para su uso en Campaign.

>[!TAB Android]

Para crear una aplicación para dispositivos Android, siga estos pasos:

1. En el servicio, haga clic en **[!UICONTROL Add]** y luego seleccione **[!UICONTROL Create an Android application]**. Haga clic en **[!UICONTROL Next]**.

   ![Asistente para la creación de aplicaciones móviles con la opción Crear una aplicación Android seleccionada](assets/push-config-10.png)

1. En la ventana **[!UICONTROL Launch app configurations list]**, seleccione la superficie de aplicación creada en esta sección y haga clic en **[!UICONTROL Next]**.

   ![Iniciar la lista de configuraciones de aplicaciones con la superficie de aplicación de demostración para la aplicación Android](assets/push-config-11.png)

1. La clave de integración es específica para cada aplicación. Vincula la aplicación móvil a Adobe Campaign y se utiliza al configurar la extensión de Campaign.

   Asegúrese de que se ha definido el mismo **[!UICONTROL Integration key]** en Adobe Campaign y en el código de la aplicación a través de SDK.

   Obtenga más información en [la documentación para desarrolladores](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configuration-keys){target="_blank"}

   >[!NOTE]
   >
   > **[!UICONTROL Integration key]** es totalmente personalizable con un valor de cadena, pero debe ser exactamente igual al especificado en el SDK.

   ![Parámetros generales de Android con la clave de integración, el icono de aplicación y las variables de aplicación](assets/push-config-12.png)

1. Select el icono del campo **[!UICONTROL Application icon]** para personalizar la aplicación móvil en el servicio.

1. (opcional) Si es necesario, puede enriquecer el contenido de un mensaje push con **[!UICONTROL Application variables]**. Son totalmente personalizables y una parte de la carga útil de mensajes se envía al dispositivo móvil.

1. Vaya a la pestaña **[!UICONTROL Subscription parameters]** para definir la asignación con una extensión del esquema **[!UICONTROL Subscriber applications (nms:appsubscriptionRcp)]**.

1. Haga clic en **[!UICONTROL Finish]**, luego en **[!UICONTROL Save]**.

La aplicación de Android ya está lista para su uso en Campaign.

>[!ENDTABS]

A continuación se muestran los nombres de carga útil de FCM para personalizar aún más la notificación push:

| Tipo de mensaje | Elemento de mensaje configurable (nombre de carga útil de FCM) | Opciones configurables (nombre de carga útil de FCM) |
|:-:|:-:|:-:|
| mensaje de datos | N/A | validate_only |
| mensaje de notificación | title, body, android_channel_id, icon, sound, tag, color, click_action, image, ticker, sticky, visibility, notification_priority, notification_count <br> | validate_only |

## Configuración de una propiedad móvil en la recopilación de datos de Adobe Experience Platform {#create-mobile-property}

1. En la página de inicio de la recopilación de datos, acceda al menú Etiquetas.

1. Haga clic **[!UICONTROL New Property]**.

   ![Lista de propiedades de etiquetas en la recopilación de datos con el botón Nueva propiedad resaltado](assets/push-config-13.png)

1. Escriba un nombre para la propiedad y seleccione **[!UICONTROL Mobile]** como plataforma.

   ![Crear formulario de propiedad con un nombre ingresado y la plataforma móvil seleccionada](assets/push-config-14.png)

1. Haga clic en **[!UICONTROL Save]** para crear la propiedad móvil.

1. Acceda a la propiedad móvil recién creada.

1. Desde el panel de propiedades móviles, acceda al menú **[!UICONTROL Extensions]** y luego a la pestaña **[!UICONTROL Catalog]**.

   ![Página de extensiones de propiedades móviles con la ficha Catálogo resaltada](assets/push-config-15.png)

1. Instale la extensión **[!DNL Adobe Campaign Classic]**. [Más información sobre la extensión de Campaign](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configure-campaign-classic-extension)

   ![Catálogo de extensiones con el botón Instalar resaltado en la extensión de Adobe Campaign Classic](assets/push-config-16.png)

1. Rellene los detalles de la instancia:

   * Las direcciones URL **[!UICONTROL Registration endpoint]** o **[!UICONTROL Tracking endpoint]** se pueden encontrar en el menú **[!UICONTROL Tools]** > **[!UICONTROL Advanced]** > **[!UICONTROL Deployment wizard]** de Campaign.
   * **[!UICONTROL Integration keys]** se encuentra en la aplicación móvil configurada en [esta sección](#create-app).

   ![Instalar página de extensión con extremos de registro y seguimiento y claves de integración de iOS y Android](assets/push-config-17.png)

1. Haga clic en **[!UICONTROL Save]**.

1. Ahora necesita publicar la configuración desde el menú **[!UICONTROL Publishing flow]**. [Más información](https://developer.adobe.com/client-sdks/documentation/getting-started/create-a-mobile-property/#publish-the-configuration)

Su propiedad móvil ahora se sincronizará automáticamente con el flujo de trabajo técnico de **[!UICONTROL Adobe Experience Platform Data Collection]**. [Más información](../../automation/workflow/technical-workflows.md#list-technical-workflows)

## Añada Campaign Classic a su aplicación móvil {#campaign-mobile-app}

Adobe Experience Platform Mobile SDK ayuda a impulsar las soluciones y los servicios de [!DNL Adobe CX Enterprise] en sus aplicaciones móviles. La configuración de los SDK se administra mediante la interfaz de usuario de recopilación de datos para lograr una configuración flexible e integraciones ampliables basadas en reglas.

[Obtenga más información en la documentación de Adobe Developer](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#add-campaign-classic-to-your-app){target="_blank"}.

## Creación de la notificación push{#push-create}

Una vez que haya configurado correctamente la aplicación móvil en Recopilación de datos, ahora puede crear y enviar notificaciones push en Adobe Campaign.

Consulte [Crear la primera notificación push](push.md#push-create) para ver los elementos detallados específicos para la entrega de notificaciones de iOS y Android.
