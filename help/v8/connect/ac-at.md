---
title: Trabajo con Campaign y Adobe Target
description: Aprenda a trabajar con Campaign y Adobe Target
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1285'
ht-degree: 42%
---
# Trabajo con Campaign y Adobe Target

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a insertar una imagen dinámica desde Adobe Target, crear ofertas de redireccionamiento y audiencias, y crear una actividad de segmentación de experiencias para que pueda mostrar una versión dinámica del contenido cuando un destinatario abra un correo electrónico.

>[!ENDSHADEBOX]

Conecte Campaign y Target para incluir una oferta de Adobe Target en una entrega de correo electrónico de Adobe Campaign.

Esta integración le ayuda a implementar casos de uso de la siguiente manera: cuando un destinatario abre un correo electrónico enviado a través de Adobe Campaign, una llamada a Adobe Target le permite mostrar una versión dinámica del contenido. Esta versión dinámica se calcula según las reglas especificadas previamente al crear el correo electrónico.

>[!NOTE]
>* La integración solo admite imágenes estáticas. Los otros tipos de contenido no se pueden personalizar.
>
>* Como usuario de Managed Cloud Services, [póngase en contacto con Adobe](../start/campaign-faq-comprehensive.md#support) para implementar Experience Cloud déclencheur con Campaign.

Adobe Target puede utilizar los siguientes tipos de datos:

* Datos de la base de datos de Adobe Campaign
* Segmentos vinculados al ID de visitante en Adobe Target, solo si los datos utilizados no están sujetos a limitaciones legales
* Datos de Adobe Target: agente de usuario, dirección IP, datos de geolocalización

## Inserción de contenido dinámico

En el siguiente ejemplo, aprenderá a integrar **una oferta dinámica** de Adobe Target en un correo electrónico de Adobe Campaign.

Se busca crear un mensaje con una imagen que cambie de forma dinámica según el país del destinatario. Los datos se envían con cada solicitud mbox y dependen de la dirección IP del visitante.

En este correo electrónico, queremos que una de las imágenes cambie de manera dinámica según las siguientes experiencias de los usuarios:

* El correo electrónico se abre en Francia.
* El correo electrónico se abre en Estados Unidos.
* Si no se aplica ninguna de estas condiciones, se muestra una imagen predeterminada.

![Variantes de correo electrónico por audiencia: de forma predeterminada se muestra un avión, la Torre Eiffel francesa, la Estatua de la Libertad americana](assets/target_4.png)

Se deben lograr los siguientes pasos en Adobe Campaign y Adobe Target:

1. [Inserción de la oferta dinámica en un correo electrónico](#inserting-dynamic-offer)
1. [Creación de ofertas de redireccionamiento](#create-redirect-offers)
1. [Crear públicos](#audiences-target)
1. [Creación de una actividad de segmentación de experiencias](#creating-targeting-activity)
1. [Previsualización y envío del mensaje](#preview-send-email)

### Inserción de la oferta dinámica en un correo electrónico {#inserting-dynamic-offer}

En Adobe Campaign, defina el destinatario y el contenido del correo electrónico. Puede insertar una imagen dinámica desde Adobe Target.

Para ello, especifique la URL de la imagen predeterminada, el nombre de la ubicación y los campos que desee transferir a Adobe Target.

En Adobe Campaign, hay dos formas de insertar una imagen dinámica desde Target en un mensaje de correo electrónico:

* Si utiliza el editor de contenido digital, elija una imagen existente y seleccione **[!UICONTROL Insert]** > **[!UICONTROL Dynamic image served by Adobe Target]** en la barra de herramientas.

  ![Editor de contenido digital con imagen dinámica proporcionada por Adobe Target seleccionado en el menú de la barra de herramientas de imágenes](assets/target_5.png)

* Si está utilizando el editor estándar, coloque el cursor donde desee insertar la imagen y, en el menú desplegable de personalización, seleccione **[!UICONTROL Include]** > **[!UICONTROL Dynamic image served by Adobe Target...]**.

  ![Editor estándar con Incluir y luego imagen dinámica ofrecida por Adobe Target seleccionada en el menú de personalización](assets/target_12.png)

A continuación, puede definir los parámetros de imagen:

* La dirección URL de **[!UICONTROL Default image]** es la imagen que se mostrará cuando no se cumpla ninguna de las condiciones. También puede seleccionar una imagen de su biblioteca de activos.
* **[!UICONTROL Target location]** es el nombre de la ubicación de su oferta dinámica. Debe seleccionar esta ubicación en la actividad de Adobe Target.
* **[!UICONTROL Landing Page]** le permite redirigir la imagen predeterminada a una página de aterrizaje predeterminada. Esta URL solo se aplica cuando la imagen predeterminada se muestra en el correo electrónico final. Es opcional.
* **[!UICONTROL Additional decision parameters]** define la asignación entre los campos definidos en los segmentos de Adobe Target y los campos de Adobe Campaign. Los campos de Adobe Campaign utilizados deben haberse especificado en el “rawbox”. En el ejemplo, añadimos el campo País.

Si utiliza permisos de empresa en la configuración de Adobe Target, añada la propiedad correspondiente en este campo. Obtenga más información acerca de los permisos de empresa de Target en [Documentación de Adobe Target](https://experienceleague.adobe.com/en/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}.

![Inserte una imagen servida por el cuadro de diálogo de Adobe Target con la imagen predeterminada, la ubicación de destino, la página de aterrizaje y los parámetros de decisión](assets/target_13.png)

### Creación de ofertas de redireccionamiento {#create-redirect-offers}

En Adobe Target, puede crear diferentes versiones de la oferta. Según cada experiencia de usuario, se puede crear una oferta de redireccionamiento y puede especificar la imagen que desee mostrar.

En este caso, necesitamos dos ofertas de redirección, la tercera (la predeterminada) se define en Adobe Campaign.

1. Para crear una nueva oferta de redirección en Target Standard, en la pestaña **[!UICONTROL Content]**, haga clic en **[!UICONTROL Code offers]**.

1. Haga clic en **[!UICONTROL Create]**, luego en **[!UICONTROL Redirect Offer]**.

   ![Pestaña Ofertas de Adobe Target, Ofertas de código, con el menú Crear abierto y la oferta de redireccionamiento resaltada](assets/target_9.png)

1. Introduzca un nombre para la oferta y la URL de su imagen.

   ![Adobe Target Cree un formulario de oferta de redireccionamiento con el campo Nombre establecido en la audiencia francesa y el campo URL de redireccionamiento](assets/target_6.png)

1. Siga el mismo procedimiento para la oferta de redirección restante. Para obtener más información, consulte esta [documentación de Adobe Target](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=es#experiences){target="_blank"}.

### Crear públicos {#audiences-target}

En Adobe Target, debe crear las dos audiencias en las que se clasifican las personas que visitan la oferta para enviarles los diferentes contenidos. Para cada público, añada una regla para definir quién puede ver la oferta.

1. Para crear una nueva audiencia en Target, en la pestaña **[!UICONTROL Audiences]**, haga clic en **[!UICONTROL Create Audience]**.

   ![Pestaña Audiencias de Adobe Target con el botón Crear audiencia resaltado](assets/audiences_1.png)

1. Añada un nombre a su público.

   ![Cuadro de diálogo Nueva audiencia de Adobe Target con el campo Nombre de audiencia y el botón Agregar regla](assets/audiences_2.png)

1. Haga clic en **[!UICONTROL Add a rule]** y seleccione una categoría. La regla utiliza criterios específicos para dirigirse a los visitantes. Puede restringir las reglas añadiendo condiciones o creando nuevas reglas en otras categorías.

1. Siga el mismo procedimiento para los públicos restantes.

### Creación de una actividad de segmentación de experiencias {#creating-targeting-activity}

En Adobe Target, es necesario crear una actividad de segmentación de experiencias, definir las diferentes experiencias y asociarlas a las ofertas correspondientes.

Primero debe definir la audiencia:

1. Para crear una actividad de segmentación de experiencias, en la pestaña **[!UICONTROL Activities]**, haga clic en **[!UICONTROL Create Activity]** y, a continuación, en **[!UICONTROL Experience Targeting]**.

   ![Pestaña Actividades de Adobe Target con el menú Crear actividad abierto y Segmentación de experiencias resaltado](assets/target_10.png)

1. Seleccione **[!UICONTROL Form]** como **[!UICONTROL Experience Composer]**.

1. Haga clic en el botón **[!UICONTROL Change audience]** para elegir un público.

   ![Nuevo paso de experiencias de actividad con la opción Cambiar audiencia seleccionada en el menú Todos los visitantes](assets/target_10_2.png)

1. Seleccione el público que se creó en los pasos anteriores.

   ![Elija el cuadro de diálogo Audiencia que enumera la Biblioteca de audiencias con Todos los visitantes y otras audiencias](assets/target_10_3.png)

1. Para crear otra experiencia, haga clic en **[!UICONTROL Add Experience Targeting]**.

A continuación, añada contenido para cada audiencia:

1. Seleccione el nombre de la ubicación que eligió al insertar la oferta dinámica en Adobe Campaign.

   ![Actividad de segmentación de experiencias con la ubicación v_rawbox seleccionada en la lista Ubicación de Select](assets/target_15.png)

1. Haga clic en el botón desplegable y seleccione **[!UICONTROL Change Redirect Offer]**.

   ![Menú de contenido de la actividad con oferta de redireccionamiento de cambio resaltada](assets/target_content.png)

1. Seleccione la oferta de redirección que había creado anteriormente.

   ![Cuadro de diálogo de oferta de redireccionamiento de Select con la oferta de audiencia en francés seleccionada y el botón Guardar](assets/target_content_2.png)

1. Siga el mismo procedimiento para la segunda experiencia.

La ventana de **[!UICONTROL Target]** resume la actividad. Si es necesario, puede añadir otras experiencias.

![Paso de destino que enumera la audiencia francesa como Experiencia A y la audiencia americana como Experiencia B con Agregar experiencia](assets/target_experience.png)

La ventana de **[!UICONTROL Goal & Settings]** permite personalizar la actividad estableciendo una prioridad, un objetivo o una duración.

La sección **[!UICONTROL Reporting Settings]** permite seleccionar una acción y editar los parámetros que determinan cuándo se logra el objetivo.

Paso ![Objetivo y configuración con la métrica de objetivo establecida en Conversión y visualizó un mbox para v6_rawbox](assets/target_experience_2.png)

## Previsualización y envío del mensaje {#preview-send-email}

En Adobe Campaign, ahora puede previsualizar el correo electrónico y probar su renderizado en distintos destinatarios.

Observe que la imagen cambia según las diferentes experiencias creadas.

Ya está listo para enviar su correo electrónico, incluida una oferta dinámica de Target.

![Vista previa por correo electrónico de Marie Dupont que muestra la imagen de la Torre Eiffel ofrecida por Adobe Target para el público francés](assets/target_20.png)
