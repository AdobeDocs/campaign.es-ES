---
title: SMS para seleccionar la audiencia
description: Obtenga información sobre cómo configurar la audiencia de un envío de SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '563'
ht-degree: 14%
---
# Select: audiencia de su envío de SMS {#sms-audience}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a seleccionar un destino de la base de datos de Adobe Campaign y a agregar filtros de restricción, o a utilizar un archivo externo para poder realizar una entrega a una audiencia que no esté en su base de datos.

>[!ENDSHADEBOX]

Antes de seleccionar la audiencia, [obtenga más información acerca de la audiencia aquí](../../audiences/gs-audiences.md).

En la mayoría de los casos, el objetivo principal de una entrega se extrae de la base de datos de Adobe Campaign (modo predeterminado). Sin embargo, la audiencia también se puede almacenar en un archivo externo. [Obtenga más información en esta sección](#external-audience).

## Audiencia en Adobe Campaign

Para seleccionar la audiencia de su envío, siga los pasos a continuación:

1. En el editor de envíos, haga clic en el vínculo **[!UICONTROL To]**. Se abrirá una ventana de **[!UICONTROL Select target]**

1. Dado que la audiencia está almacenada en la base de datos de Adobe Campaign, en la pestaña **[!UICONTROL Main target]**, elija la opción **[!UICONTROL Defined in the database]**.

   ![Cuadro de diálogo de destino de Select con la opción Definido en la base de datos seleccionada, abierta desde el vínculo Para](assets/audience_to.png){zoomable="yes"}

1. Select **[!UICONTROL Target mapping]** en la lista desplegable. La asignación de destino predeterminada de Adobe Campaign es Recipients, según el esquema **[!UICONTROL nms:recipient]**.

   Están disponibles otras asignaciones de destino, y algunos pueden relacionarse con la configuración específica. Para obtener más información sobre las asignaciones de destino, consulte [Trabajar con asignaciones de destino](../../audiences/target-mappings.md).

1. Haga clic en el botón **[!UICONTROL Add]** para definir los filtros de restricción.

   A continuación, se puede seleccionar el tipo de filtrado que desee aplicar:

   ![Cuadro de diálogo del elemento de destino de Select que enumera los tipos de destino y los filtros de usuario entre los que elegir](assets/audience_filters.png){zoomable="yes"}

   Para usar un tipo de destino, selecciónelo y haga clic en el botón **[!UICONTROL Next]**.

   Estos son los tipos de objetivos ofrecidos de forma predeterminada:

   * **[!UICONTROL Filtering conditions]**: permite definir una consulta y mostrar el resultado.
   * **[!UICONTROL A list of recipients]**: le permite seleccionar una lista que haya preparado y que contenga su audiencia
   * **[!UICONTROL A recipient]**: permite seleccionar directamente un destinatario en la tabla.
   * **[!UICONTROL Recipients included in a folder]**: permite seleccionar una carpeta en el árbol de navegación del explorador
   * **[!UICONTROL Recipients of a delivery]**: permite seleccionar la audiencia de un envío anterior
   * **[!UICONTROL Recipients of deliveries belonging to a folder]**: permite seleccionar la audiencia de todas las entregas de una carpeta determinada
   * **[!UICONTROL Subscribers of an information service]**: esta opción permite seleccionar un boletín informativo al que se deben suscribir los destinatarios para ser objetivos de la entrega que se está creando.
   * **[!UICONTROL User filters]**: permite utilizar los filtros predefinidos.

   La opción **[!UICONTROL Exclude recipients from this segment]** permite dirigirse a los destinatarios que no cumplan con los criterios de objetivo definidos. Para utilizar esta opción, seleccione el cuadro apropiado y, a continuación, aplique los objetivos, según lo definido anteriormente, para excluir los perfiles resultantes.

1. Introduzca el nombre de la audiencia en el campo de etiqueta y haga clic en el botón **[!UICONTROL Finish]** para validar la audiencia.

   ![La definición del elemento de destino con la etiqueta móvil no está vacía; se resaltó un filtro en móvil y un botón Finalizar](assets/audience_finish.png){zoomable="yes"}

   Puede agregar tantas poblaciones objetivo como necesite haciendo clic nuevamente en el botón **[!UICONTROL Add]**. También puede eliminar algunos de ellos haciendo clic en la cruz situada después de su etiqueta.

## Audiencia en un archivo externo {#external-audience}

Puede utilizar Adobe Campaign para realizar una entrega a una audiencia que no esté en su base de datos, sino en un archivo externo.

Estos son los pasos para esto:

1. En el editor de envíos, haga clic en el vínculo **[!UICONTROL To]**. Se abrirá una ventana de **[!UICONTROL Select target]**

1. Elija la opción **[!UICONTROL Defined in an external file]**.

   ![Cuadro de diálogo de destino de Select con la opción Definido en un archivo externo seleccionada y el vínculo de definición de formato de archivo](assets/audience_externalfile.png){zoomable="yes"}

1. De forma predeterminada, los destinatarios se importan en la base de datos. Debe seleccionar **[!UICONTROL Target mapping]** en ese caso. Para obtener más información sobre las asignaciones de destino, consulte [Trabajar con asignaciones de destino](../../audiences/target-mappings.md).

   De lo contrario, también puede elegir **[!UICONTROL Do not import the recipients into the database]**.

1. Al importar el archivo, haga clic en el vínculo **[!UICONTROL File format definition…]** para seleccionar y configurar el archivo externo.

1. Haga clic en el botón **[!UICONTROL Finish]** para validar la audiencia.
