---
product: campaign
title: Flujo de trabajo de entrega por canales cruzados
description: Descubra más información sobre los flujos de trabajo de entrega por canales cruzados
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 67%
---
# Flujo de trabajo de entrega por canales cruzados{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una audiencia, crear un correo electrónico con una oferta y segmentar destinatarios por comportamiento para que pueda enviar un correo electrónico a un grupo y un mensaje SMS a otro grupo.

>[!ENDSHADEBOX]

Este caso de uso presenta un ejemplo que implica un flujo de trabajo de envío por canales cruzados. En [esta sección](cross-channel-deliveries.md) se presenta el concepto general de envíos por canales cruzados.

El objetivo es segmentar a un público de los destinatarios de la base de datos en grupos diferentes con el fin de enviar un correo electrónico a un grupo y un mensaje SMS a otro grupo.

Los pasos de implementación principales para este caso de uso son los siguientes:

1. Creación de una actividad **[!UICONTROL Query]** para dirigirse al público.
1. Creación de una actividad **[!UICONTROL Email delivery]** que contenga un vínculo a una oferta.
1. Uso de una actividad **[!UICONTROL Split]** para:

   * Enviar otro correo electrónico a los destinatarios que no hayan abierto el primer correo electrónico.
   * Enviar un SMS a los destinatarios que abrieron el correo electrónico pero que no hicieron clic en el vínculo de la oferta.
   * Agregar a la base de datos los destinatarios que abrieron el correo electrónico e hicieron clic en el vínculo.

![Flujo de trabajo de una consulta de miembros Gold y correo electrónico, a través de Esperar y Dividir, a un correo electrónico de recordatorio, SMS y actualización de lista](assets/wkf_cross-channel_7.png)

## Paso 1: Creación de la audiencia {#step-1--build-the-audience}

Para definir el objetivo, cree una consulta para identificar los destinatarios.

1. Cree una campaña. Más información en [Crear campañas de marketing](../campaigns/marketing-campaign-create.md).
1. En la pestaña **[!UICONTROL Targeting and workflows]** de la campaña, añada una actividad **Query** al flujo de trabajo. Para obtener más información sobre esta actividad, consulte [esta sección](query.md).
1. Defina los destinatarios que recibirán las entregas. Por ejemplo, seleccione miembros “Gold” como el entorno objetivo.
1. Agregue condiciones de filtro a la consulta. En este ejemplo, seleccione destinatarios que tengan una dirección de correo electrónico y un número de móvil.

   ![La ventana de filtro para los miembros de la lista Gold con condiciones El correo electrónico no está vacío y el móvil no está vacío](assets/wkf_cross-channel_3.png)

1. Guarde los cambios.

## Paso 2: Crear un correo electrónico que incluya una oferta {#step-2--create-an-email-including-an-offer}

1. Creación de una entrega de correo electrónico.
1. Diseñe el mensaje e inserte un vínculo que incluya una oferta en el contenido.

   ![Ventana de administración de ofertas con las opciones de selección de ofertas, el campo Espacio de ofertas y Excluir destinatarios no elegibles](assets/wkf_cross-channel_1.png)

   Para obtener más información sobre cómo integrar una oferta en el cuerpo de un mensaje, consulte [Enviar correos electrónicos con Adobe Campaign](../../v8/send/email.md).

1. Guarde los cambios.
1. Haga clic con el botón derecho en la actividad **[!UICONTROL Email delivery]** para abrirla.
1. Seleccione la opción **[!UICONTROL Generate an outbound transition]** para recuperar la población y los registros de seguimiento.

   ![Actividad de envío de correo electrónico con la opción Generar una transición saliente seleccionada](assets/wkf_cross-channel_2.png)

   Esto permite utilizar dicha información para efectuar otro envío según los comportamientos de los destinatarios al recibir el primer correo electrónico.

1. Agregue una actividad **[!UICONTROL Wait]** para que los destinatarios tengan unos días para abrir el correo electrónico.

   ![Actividad de espera con el campo Duración establecido en 3d](assets/wkf_cross-channel_4.png)

## Paso 3: Segmentar la audiencia resultante {#step-3--segment-the-resulting-audience}

Una vez identificado el objetivo y que se haya creado el primer envío, se debe segmentar el objetivo en diferentes poblaciones utilizando condiciones de filtrado.

1. Agregue una actividad **Split** al flujo de trabajo y ábrala. Para obtener más información sobre esta actividad, consulte [esta sección](split.md).
1. Cree tres segmentos a partir de la población calculada de forma ascendente en la consulta.

   ![Dividir la pestaña de subconjuntos de actividades con tres subconjuntos: no se abrió el correo electrónico, se abrió pero no se hizo clic en el vínculo, se hizo clic](assets/wkf_cross-channel_6.png)

1. Para el primer subconjunto, seleccione la opción **[!UICONTROL Add a filtering condition on the inbound population]** haciendo clic en **[!UICONTROL Edit]**.

   ![El subconjunto dividido no abrió el correo electrónico con Agregar una condición de filtrado en la población entrante y el vínculo Editar](assets/wkf_cross-channel_8.png)

1. Seleccione **[!UICONTROL Recipients of a delivery]** como filtro de restricción y haga clic en **[!UICONTROL Next]**.

   ![Ventana de dimensión de segmentación y filtrado con Destinatarios de una entrega seleccionados en la lista de filtros restringidos](assets/wkf_cross-channel_9.png)

1. En la configuración del filtro, seleccione **[!UICONTROL Recipients who have not opened or clicked (email)]** en la lista desplegable **[!UICONTROL Behavior]** y seleccione el correo electrónico que incluye la oferta que desea enviar desde la lista de envío. Haga clic **[!UICONTROL Finish]**.

   ![Ventana del elemento de destino con el comportamiento establecido en Destinatarios que no han abierto ni hecho clic (correo electrónico) y una entrega seleccionada](assets/wkf_cross-channel_10.png)

1. Proceda de forma similar para el segundo subconjunto y seleccione **[!UICONTROL Recipients who have not clicked (email)]** en la lista desplegable **[!UICONTROL Behavior]**.

   ![Lista de comportamiento abierta con Destinatarios que no han hecho clic (correo electrónico) en la selección](assets/wkf_cross-channel_11.png)

1. Para el tercer subconjunto, después de seleccionar el **[!UICONTROL Add a filtering condition on the inbound population]** y hacer clic en **[!UICONTROL Edit]**, seleccione la opción **[!UICONTROL Use a specific filtering dimension]**.
1. Seleccione **[!UICONTROL Recipient tracking log]** en la lista desplegable **[!UICONTROL Filtering dimension]**, resalte **[!UICONTROL Filtering conditions]** en el **[!UICONTROL List of restriction filters]** y haga clic en **[!UICONTROL Next]**.

   ![Use una dimensión de filtrado específica seleccionada con dimensión de filtrado establecida en Registro de seguimiento de destinatarios](assets/wkf_cross-channel_12.png)

1. Seleccione las condiciones de filtrado como se indica a continuación:

   ![Condiciones de filtro: escriba igual a clic en el correo electrónico, etiqueta de entrega igual a correo electrónico con oferta de invierno y oferta de invierno](assets/wkf_cross-channel_13.png)

1. Haga clic en **[!UICONTROL Finish]** para guardar los cambios.

## Paso 4: Finalizar del flujo de trabajo {#step-4--finalize-the-workflow}

1. Agregue las actividades relevantes al flujo de trabajo después de los tres subconjuntos resultantes de la actividad **[!UICONTROL Split]**:

   * Agregue una actividad **[!UICONTROL Email delivery]** para enviar un correo electrónico recordatorio al primer subconjunto.
   * Agregue una actividad **[!UICONTROL Mobile delivery]** para enviar un mensaje SMS al segundo subconjunto.
   * Agregue una actividad **[!UICONTROL List update]** para añadir los destinatarios correspondientes a la base de datos.

1. Haga doble clic en las actividades de envío del flujo de trabajo para editarlas.
1. Haga doble clic en la actividad de **[!UICONTROL List update]** y seleccione la opción **[!UICONTROL Generate an outbound transition]**.
1. Haga clic en el botón **Inicio** de la barra de acciones para ejecutar el flujo de trabajo.

La población a la que se dirige la actividad **Consulta** se segmenta para recibir un correo electrónico o un SMS según los comportamientos de los destinatarios. La población restante se agregará a la base de datos utilizando la actividad **[!UICONTROL List update]**.
