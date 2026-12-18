---
product: campaign
title: Actualización de listas
description: Actualización de listas
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 78%
---
# Actualización de listas{#list-update}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a almacenar una población en una lista de destinatarios, a crear la lista con un nombre calculado y a purgarla o agregarla para que pueda controlar el contenido de la lista en cada actualización.

>[!ENDSHADEBOX]

Una actividad **List update** almacena la población especificada en la transición a una lista de destinatarios.

![Editor de actividades de actualización de lista con Especificado seleccionado explícitamente, la carpeta Listas y las opciones de tipo de guardado.](assets/s_user_segmentation_update_group.png)

La lista se puede seleccionar de la lista de grupos existentes.

También se puede crear con las opciones **[!UICONTROL Create the list if necessary (Computed name)]** y **[!UICONTROL Create the list if necessary (Computed Folder and Name)]**. Estas opciones permiten seleccionar la etiqueta que desee para crear una lista y, posteriormente, la carpeta en la que se guardará. La etiqueta también se puede generar automáticamente insertando campos dinámicos o un script. Los distintos campos dinámicos están disponibles en el menú desplegable situado a la derecha de la etiqueta.

![Actividad de actualización de lista con la opción Crear la lista si es necesario (Nombre calculado) seleccionada y un script de etiqueta calculado.](assets/s_user_segmentation_update_list_calc.png)

Si la lista ya existe, los destinatarios se añaden al contenido existente, a no ser que marque la opción **[!UICONTROL Purge the list if it exists (otherwise add to the list)]**. En este caso, el contenido de la lista se elimina antes de la actualización.

Si desea que la lista creada o actualizada utilice una lista distinta a la del destinatario, marque la opción **[!UICONTROL Create or use a list with its own table]**.

Para utilizar la opción, dichas tablas específicas deben haberse configurado en su instancia de Adobe Campaign.

Por lo general, guardar un destino en una lista indica el final de un flujo de trabajo. De forma predeterminada, la actividad **[!UICONTROL List update]** no tiene una transición saliente. Marque la opción **[!UICONTROL Generate an outbound transition]** para agregar una.

![Icono del botón de reproducción para el vínculo de vídeo.](assets/do-not-localize/how-to-video.png) [Descubra cómo crear una lista de destinatarios desde Explorer en vídeo](#video)

## Ejemplo: actualización de lista {#example--list-update}

En el ejemplo siguiente, la actividad de actualización de la lista sigue una consulta destinada a los hombres de más de 30 años que viven en Francia. La lista se creará inicialmente a partir de los resultados de la consulta. A continuación, se actualizará cada vez que se inicie desde el flujo de trabajo. Por ejemplo, se puede utilizar con regularidad para ofertas promocionales de objetivos para campañas.

1. Añada una **[!UICONTROL list update activity]** directamente después de una consulta para abrirla y editarla.

   Para obtener más información sobre la creación de una consulta en el flujo de trabajo, consulte [Consulta](query.md).

1. Puede seleccionar una etiqueta para la actividad.
1. Seleccione la opción **[!UICONTROL Create the list if necessary (Calculated name)]** para mostrar que la lista se cree una vez que se haya ejecutado el primer flujo de trabajo y se haya actualizado con las siguientes ejecuciones.
1. Seleccione la carpeta en la que desea guardar la lista.
1. Introduzca una etiqueta para la lista. Puede insertar campos dinámicos para generar automáticamente el nombre de la lista. En este ejemplo, la lista tiene el mismo nombre que la consulta para identificar fácilmente su contenido.
1. Deje activada la opción **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** para eliminar destinatarios que no coincidan con los criterios de direccionamiento y para insertar los nuevos en la lista.
1. También deje la opción **[!UICONTROL Create or use a list with its own table]** marcada.
1. Deje la opción **[!UICONTROL Generate an outbound transition]** sin marcar.
1. Haga clic en **[!UICONTROL Ok]** y comience el flujo de trabajo.

   ![Actividad de actualización de lista establecida para crear la lista M_WestUS_18-30 en la carpeta Listas, con la opción de purga y reutilización activada.](assets/s_user_segmentation_update_list_calc_example.png)

   A continuación, se crea o actualiza la lista de destinatarios coincidentes.

## Parámetros de entrada {#input-parameters}

* tableName
* esquema

Identifique la población que se va a guardar en el grupo.

## Parámetros de salida {#output-parameters}

* groupId: identificador de grupo.

## Tutorial en vídeo {#video}

Este vídeo muestra cómo crear una lista de destinatarios desde Explorer.

>[!VIDEO](https://video.tv.adobe.com/v/27504?captions=spa)

Puede encontrar disponibles más vídeos de procedimientos para Campaign [aquí](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=es){target="_blank"}.