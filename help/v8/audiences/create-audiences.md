---
title: Creación de audiencias de perfil en Campaign
description: Obtenga información sobre cómo crear listas y audiencias
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 6fbe5616-7b8b-4504-988b-2bbbfd062548
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/FOcEqR6kXaTUyLHSjaxXk2AhErFunD7JNokBzNiOJVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1026'
ht-degree: 28%
---
# Creación de una audiencia en una lista {#create-segments}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una lista de contactos, convertir contactos filtrados en una lista y crear una lista con un flujo de trabajo para poder crear un conjunto estático de contactos para segmentar en las acciones de envío.

>[!ENDSHADEBOX]

Utilice las listas de Campaign para crear y organizar sus audiencias.

Una lista es un conjunto estático de contactos que puede centrarse en acciones de envío o actualizarse durante una importación u otra acción de flujo de trabajo. Por ejemplo, una población extraída de la base de datos mediante una consulta se puede almacenar como una lista.

Las listas se crean y administran mediante el vínculo **[!UICONTROL Lists]** en la ficha **[!UICONTROL Profiles and targets]**. Estas listas se basan en la tabla de perfil de Adobe Campaign predeterminada (nms:recipient). [Más información](../dev/datamodel.md#ootb-profiles)

![Página de listas en Perfiles y destinos que muestra listas existentes y el botón Crear](assets/list-dashboard.png)

Puede crear una lista con la actividad **Actualizar lista** en un flujo de trabajo. Esta actividad almacena la población resultante en una lista. Utilícela para crear una lista nueva o actualizar una existente. Para crear listas que contengan otros tipos de datos que no sean la tabla de perfil integrada, debe ejecutar un flujo de trabajo. Por ejemplo: si utiliza una consulta en la tabla del visitante y luego actualiza la lista, puede crear una lista de visitantes. [Más información](#create-a-list-wf).

Vea este vídeo para obtener más información sobre la administración de listas en Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3426458?captions=spa&quality=12)


## Creación de una lista de contactos {#create-a-list-of-contacts}

Para crear una lista de contactos, siga los pasos a continuación:

1. Haga clic en el botón **[!UICONTROL Create]** y seleccione **[!UICONTROL New list]**.

   ![Crear menú en la página Listas con la opción de lista Nueva](assets/new-list.png)

1. Introduzca la información en la ficha **[!UICONTROL Edit]**, en la ventana de creación de lista.

   ![Ficha Edit de la ventana de creación de lista con los campos Label, Internal name, List type, Schema y Folder](assets/list-details.png)

   * Introduzca el nombre de la lista en el campo **[!UICONTROL Label]** y, si es necesario, cambie el nombre interno.
   * Añada una descripción para esta lista.
   * Puede especificar una fecha de caducidad: cuando se llegue a esta fecha, la lista se depura y se elimina automáticamente.


1. En la ficha **[!UICONTROL Content]**, haga clic en **[!UICONTROL Add]** para seleccionar los perfiles pertenecientes a la lista.

   ![Agregar destinatarios al cuadro de diálogo de lista con varios destinatarios seleccionados de la carpeta Conjunto de datos](assets/add-profiles-to-a-list.png)

   Puede crear un nuevo perfil y agregarlo a la lista directamente desde esta ventana utilizando el icono **[!UICONTROL Create]**. El perfil se añadirá a la base de datos.

1. Haga clic en **[!UICONTROL Save]** para guardar la lista. A continuación, se añade a la descripción general de las listas.


## Convertir contactos filtrados en una lista {#convert-data-to-a-list}

Puede seleccionar perfiles y añadirlos a una lista. Para realizar esto, siga los pasos a continuación:

1. En el explorador de Campaign, seleccione perfiles y haga clic con el botón derecho.

   Estos perfiles se pueden filtrar para satisfacer criterios específicos.

1. Seleccione **[!UICONTROL Actions > Associate selection with a list...]**.

   ![Menú Acciones con la opción Asociar selección con una lista para los destinatarios seleccionados](assets/add-selection-to-a-list.png)

1. Select una lista existente o cree una lista nueva, y haga clic en **[!UICONTROL Next]**.

   ![Paso de lista de Select del Asistente para destinatarios y listas con una lista seleccionada y el botón Siguiente](assets/select-the-list.png)

1. Haga clic en el botón **[!UICONTROL Start]**.

   ![Grabar en un paso de lista del asistente con la opción Volver a crear la lista y el botón Inicio](assets/record-a-list.png)

Select cambió la opción **[!UICONTROL Recreate the list]** para eliminar el contenido existente de la lista y optimizar la creación de la lista (no se necesita ninguna consulta para comprobar si los perfiles ya están vinculados a la lista).

Si desactiva la opción **[!UICONTROL No trace of this job is saved in the database]**, puede seleccionar (o crear) la carpeta de ejecución en la que se almacenará la información vinculada a este proceso.

La sección superior de la ventana permite monitorizar la ejecución. El botón **[!UICONTROL Stop]** permite detener el proceso. Los contactos que ya se han procesado se vincularán a la lista.

Una vez finalizada la ejecución, acceda al menú **[!UICONTROL Profiles and Targets > Lists]** y seleccione la lista: la pestaña **[!UICONTROL Content]** muestra los perfiles vinculados a esta lista.


## Creación de una lista con un flujo de trabajo  {#create-a-list-wf}

Puede utilizar la actividad **[!UICONTROL List update]** para crear una lista o agregar una población a una lista de destinatarios.

En el ejemplo siguiente, se crea una lista de todos los destinatarios entre 25 y 40.

1. Select **[!UICONTROL Profiles and targets]** y **[!UICONTROL Targeting workflows]**; a continuación, cree un nuevo flujo de trabajo a partir del botón **[!UICONTROL Create]**.
1. Escriba una etiqueta para este flujo de trabajo, por ejemplo &#39;25-40 contactos&#39;, agregue una descripción y haga clic en **[!UICONTROL Next]**.

   ![Nuevo cuadro de diálogo de flujo de trabajo en flujos de trabajo de segmentación con la etiqueta y la descripción completadas para 25-40 contactos](assets/targeting-wf-sample.png)

1. Inserte una actividad **[!UICONTROL Query]** para definir la población objetivo y edite la consulta.

   ![Actividad de consulta con el vínculo de consulta Edit y el paso Targeting and filtering dimension with Filtering conditions](assets/targeting-wf-edit-query.png)

1. Defina las condiciones de filtro como se muestra a continuación:

   ![Paso de filtro de la consulta con una edad mayor o igual que 25 y menor o igual que 40](assets/targeting-wf-age-filter.png)

   Aprenda a crear una consulta en un flujo de trabajo en [esta sección](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=es){target="_blank"}.

1. Añada una etiqueta para esta consulta y guarde los cambios.
1. Agregue una actividad **[!UICONTROL List update]** y edítela.

   ![Configuración de actividad de actualización de lista en el flujo de trabajo, con opciones de creación de lista y carpeta y el botón Aceptar](assets/list-update-activity.png)

1. Introduzca una etiqueta para la actividad.
1. Seleccione la opción **[!UICONTROL Create the list if necessary (Computed name)]** para mostrar que la lista se cree una vez que se haya ejecutado el primer flujo de trabajo y se haya actualizado con las siguientes ejecuciones.
1. Select crea una carpeta e introduce una etiqueta para la lista.
1. Select **[!UICONTROL Database of the targeting dimension]** para almacenar la tabla.
1. Deje activada la opción **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** para eliminar destinatarios que no coincidan con los criterios de objetivo y para insertar los nuevos en la lista.
1. También deje la opción **[!UICONTROL Create or use a list with its own table]** marcada.
1. Deje la opción **[!UICONTROL Generate an outbound transition]** sin marcar.
1. Haga clic en **[!UICONTROL Ok]** y guarde el flujo de trabajo.
1. Inicie el flujo de trabajo.

   A continuación, se crea la lista de destinatarios coincidentes. Puede acceder a esta lista desde la entrada **[!UICONTROL Lists]** de la página principal.

   ![Listas que muestran la nueva lista de 25 a 40 contactos en la parte superior, a la que se ha llegado desde la entrada Listas](assets/access-new-list.png)

   Puede hacer que este flujo de trabajo sea recurrente si agrega un planificador al flujo de trabajo. [Más información](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/flow-control-activities/scheduler.html?lang=es){target="_blank"}.

## Eliminación de perfiles de una lista {#remove-a-profile-from-a-list}

Para quitar un perfil de una lista, edite la lista, selecciónelo en la ficha **[!UICONTROL Content]** y, a continuación, haga clic en el icono **[!UICONTROL Delete]**.

## Eliminación de una lista de perfiles {#delete-a-list-of-profiles}

Para eliminar una lista, navegue hasta ella desde el Explorador de Campaign, selecciónela y haga clic con el botón derecho del ratón. Elija **[!UICONTROL Delete]**. Un mensaje de advertencia le pedirá que confirme la eliminación.

>[!NOTE]
>
>Cuando se elimina una lista, los perfiles de la lista no se ven afectados; no obstante, los datos del perfil se actualizan.
