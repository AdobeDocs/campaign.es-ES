---
title: Cambio de la tabla de destinatarios predeterminada
description: Aprenda a utilizar una tabla de destinatarios personalizada
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# Usar una tabla de destinatarios personalizada{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cuándo usar una tabla de destinatarios personalizada para evitar cualquier flujo de actualización desde y hacia la base de datos de Campaign, cómo configurar la instancia y qué recomendaciones y limitaciones se aplican.

>[!ENDSHADEBOX]

Adobe Campaign incluye una tabla de perfil integrada: **nmsRecipient**. Esta tabla tiene una serie de campos predefinidos y tablas que se pueden ampliar fácilmente. Obtenga más información acerca de esta tabla en [Tabla de perfiles integrada](datamodel.md#ootb-profiles).

La extensión de tabla integrada ofrece flexibilidad, pero no permite eliminar algunos campos o vínculos que no se utilicen. Como consecuencia, el uso de una tabla de destinatarios personalizada puede ser una buena opción cuando el modelo de datos difiere drásticamente de la estructura de tablas de destinatarios integrada de Campaign o si tiene un gran número de perfiles.  Sin embargo, este método requiere ciertas precauciones a la hora de implementarlo.

El uso de una tabla de destinatarios personalizada (o externa) permite a Campaign procesar los datos de una base de datos externa como un conjunto de perfiles para las entregas. Le permite hacer lo siguiente:

* Evite cualquier flujo de actualización hacia y desde la base de datos de Campaign: los datos de esta tabla se pueden actualizar directamente a través del motor de base de datos que la aloja.
* No modifique los procesos que operan en la base de datos existente.
* Utilice una base de datos de perfiles con una estructura no estándar y envíela a perfiles guardados en varias tablas con varias estructuras mediante una sola instancia.
* Evite realizar cambios o tareas de mantenimiento cuando se actualice la base de datos de Campaign.
* Evite la tabla de destinatarios integrada cuando no necesite la mayoría de sus campos o cuando el modelo de base de datos no esté centrado en los destinatarios. Con un gran número de perfiles, una tabla con pocos campos también es más eficiente.

Para comprender el material presentado en esta sección, se requiere un buen conocimiento de los principios de diseño de pantalla y esquema.

## Configuración de la instancia {#configure-custom-recipient}

Las siguientes páginas describen los puntos clave para asignar las tablas en Campaign, la configuración que se aplicará para ejecutar envíos basados en cualquier tabla y cómo proporcionar a los usuarios interfaces de consulta tan prácticas como las disponibles con la tabla de destinatarios integrada:

* [Características del esquema](../configuration/schema-characteristics.md)
* [Asignación de destino](../configuration/target-mapping.md)
* [Configuración de la interfaz](../configuration/configuring-the-interface.md)
* [Direcciones semilla](../configuration/seed-addresses.md)
* [Creación de filtros](../configuration/creating-filters.md)
* [Creación de una lista de perfiles con un flujo de trabajo](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Administrar flujos de trabajo](../configuration/managing-workflows.md)
* [Administrar informes](../configuration/managing-reports.md)

## Recomendaciones y limitaciones {#recommendations-and-limitations}

El uso de una tabla de destinatarios personalizada tiene las siguientes limitaciones:

* Campaign no admite varios esquemas de destinatarios, conocidos como esquemas de segmentación, vinculados a los mismos esquemas de &quot;broadlog&quot; o de &quot;log&quot; de seguimiento. De lo contrario, esto puede provocar anomalías en la reconciliación de datos posteriormente.

  El gráfico siguiente detalla la estructura relacional necesaria para cada esquema de destinatario personalizado:

  ![](assets/custom_recipient_limitation.png)

  Recomendamos:

  * Dedicando los esquemas **[!UICONTROL nms:BroadLogRcp]** y **[!UICONTROL nms:TrackingLogRcp]** a **[!UICONTROL nms:Recipientschema]** de forma predeterminada. Estas dos tablas de registro no deben vincularse a ninguna tabla de destinatarios personalizada adicional.
  * Definición de esquemas de &quot;broadlog&quot; y de &quot;log&quot; de seguimiento personalizados específicos para cada nuevo esquema de destinatario personalizado. Esto se puede hacer automáticamente al configurar la asignación de destino. Consulte [Asignación de destino](../configuration/target-mapping.md).

* No puede usar el estándar **[!UICONTROL Services and Subscriptions]** ofrecido en el producto. Por lo tanto, la operación general detallada en [esta sección](../start/subscriptions.md) no es aplicable.

* El vínculo con la tabla **[!UICONTROL visitor]** no funciona. Para utilizar el módulo **[!UICONTROL Social Marketing]**, debe configurar el paso de almacenamiento para hacer referencia a la tabla correcta. Del mismo modo, cuando se utilizan funciones de recomendación, se debe adaptar la plantilla de transferencia de mensaje inicial estándar.

* No puede añadir perfiles manualmente a una lista. Por lo tanto, el procedimiento detallado en [esta sección](../audiences/create-audiences.md) no es aplicable sin una configuración adicional.

  >[!NOTE]
  >
  >Puede seguir creando listas de destinatarios mediante flujos de trabajo. Ver [Crear una lista de perfiles con un flujo de trabajo](../configuration/creating-a-profile-list-with-a-workflow.md).

Compruebe también los valores predeterminados utilizados en las diferentes configuraciones predeterminadas: según las funcionalidades que utilice, se deben llevar a cabo varias adaptaciones. Por ejemplo:

* Algunos informes estándar, en particular los ofrecidos por **Interaction** y **Mobile Applications**, deben ser redesarrollados. Ver [Administrar informes](../configuration/managing-reports.md).
* Las configuraciones predeterminadas de ciertas actividades de flujo de trabajo hacen referencia a la tabla de destinatarios estándar (**[!UICONTROL nms:recipient]**). Cambie estas configuraciones cuando utilice una tabla de destinatarios externa. Consulte [Administrar flujos de trabajo](../configuration/managing-workflows.md).
* Se debe adaptar el bloque personalizado estándar **[!UICONTROL Unsubscription link]**.
* Se debe modificar la asignación de destino de las plantillas de envío estándar.
* Los formularios V4 no son compatibles con una tabla de destinatarios externa: debe utilizar aplicaciones web.