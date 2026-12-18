---
product: campaign
title: Administración de recursos de marketing
description: Obtenga información sobre cómo administrar los recursos de marketing
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4d91fb7d-f846-4644-b83d-5a6a988ae297
TQID: 'https://experienceleague.adobe.com/YowEClSN-SSHkR3yXX57hKjwXY-6JUjakGlccGKS6V8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 37%
---
# Administración de recursos de marketing{#managing-marketing-resources}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar, bloquear, aprobar y publicar recursos de marketing, y a vincularlos a campañas para que pueda realizar un seguimiento del estado y el historial de cada recurso en cualquier momento.

>[!ENDSHADEBOX]

Utilice Adobe Campaign para administrar y rastrear los recursos de marketing implicados en el ciclo de vida de la campaña. Estos recursos de marketing pueden ser un documento técnico, un archivo de datos, un logotipo o cualquier otro recurso relacionado con una campaña.

Puede rastrear el estado y el historial de cada recurso de marketing gestionado por Adobe Campaign en cualquier momento y consultar la versión actual.

De forma predeterminada, los recursos de marketing se almacenan en la carpeta **[!UICONTROL MRM > Marketing resources]** del explorador de Campaign.

## Añadir un recurso de marketing {#adding-a-marketing-resource}

Para añadir un recurso de marketing, siga los pasos a continuación:

1. Vaya a la ficha **[!UICONTROL Campaigns]** y seleccione **[!UICONTROL Marketing resouces]**.

1. Haga clic en el botón **[!UICONTROL Create]**.
   ![Lista de recursos de mercadotecnia en la ficha Campañas con el botón Crear resaltado.](assets/add-a-mkt-resource.png)
1. Arrastre y suelte el archivo en la ventana de recursos de marketing para cargarlo en el servidor de Campaign. También puede usar el vínculo **[!UICONTROL Upload file to server...]**.
   ![Ventana de creación de recursos de marketing con el vínculo Cargar archivo al servidor para agregar el archivo.](assets/mkt-resource-creation.png)

Una vez completada la carga, el recurso se añade a la lista de recursos disponibles.

## Administración de recursos de marketing {#manage-marketing-resources}

Una vez cargado, el recurso de marketing está disponible para todos los operadores de Adobe Campaign. Pueden verlo, realizar una copia para modificarlo o actualizar el archivo en el servidor.

![Panel de control de recursos de marketing con fichas de panel, edición y vista previa, estado, archivo y operador asignado.](assets/open-a-marketing-resource.png)

Utilice la lista desplegable **[!UICONTROL Assigned to]** de la ficha **[!UICONTROL Edit]** para seleccionar el operador responsable del recurso.

![Pestaña Editar de un recurso de marketing con la lista desplegable Asignado a de operadores abierta.](assets/assign-a-mkt-resource.png)

También puede seleccionar los operadores o grupos de operadores a cargo de la validación de recursos y la publicación de recursos. Para acceder a estas opciones, haga clic en el vínculo **[!UICONTROL Advanced parameters]**.

Se notifica a estos operadores por correo electrónico cuando se inicia el proceso de validación de recursos.

Si no hay ningún revisor seleccionado, el recurso **[!UICONTROL cannot be]** puede estar sujeto a aprobación.

Utilice la ficha **[!UICONTROL Audit]** para agregar un lector de pruebas y definir una fecha de disponibilidad para el recurso. Más allá de esta fecha, aparece con estado **[!UICONTROL Late]**.

>[!NOTE]
>
>La pestaña **[!UICONTROL History]** contiene el registro de descargas y actualizaciones del recurso. El botón **[!UICONTROL Details]** permite ver la versión seleccionada.
>
>La pestaña **[!UICONTROL Audit]** le permite monitorizar cualquier acción llevada a cabo sobre el recurso: aprobaciones, denegaciones de aprobación, comentarios relacionados o publicaciones.

### Bloqueo/desbloqueo de un recurso {#locking-unlocking-a-resource}

Una vez creados, los recursos están disponibles en el panel de control de recursos de marketing y los operadores pueden editarlos y modificarlos.

Cuando un operador comienza a trabajar en un recurso, la práctica recomendada es bloquearlo para evitar que otros operadores lo modifiquen al mismo tiempo. A continuación, el recurso se reserva: permanece accesible, pero otro operador no lo puede publicar ni actualizar en el servidor.

Un recurso de marketing solo se puede bloquear si no se ha aprobado.

Para bloquear un recurso, debe hacer clic en el botón **[!UICONTROL Lock]** del panel de recursos.

![Panel de recursos de marketing con una flecha que señala al botón Bloquear.](assets/lock-a-resource.png)


Cuando se haya actualizado el recurso, haga clic en el botón **[!UICONTROL Lock]** del panel de recursos para que todos los operadores estén disponibles de nuevo.

Un mensaje especial notifica a los operadores que intentan acceder a él:

![Editar mensaje de la ficha que indica que el archivo está en el servidor y que otro operador lo está editando.](assets/mkt-resource-locked.png)

La ficha **[!UICONTROL Tracking]** indica el nombre del operador que ha bloqueado el recurso.

![Pestaña Auditoría de un recurso de marketing con el lector de pruebas, la fecha de disponibilidad, el propietario y la entrada de bloqueo en el diario.](assets/mkt-resource-audit-tab.png)


>[!NOTE]
>
>Solo el operador que ha bloqueado el recurso y los operadores con derechos de administrador están autorizados a desbloquear un recurso.

### Foros de debate {#discussion-forums}

La pestaña **[!UICONTROL Forum]** de cada recurso permite que los participantes compartan información.

![Cuadro de diálogo de foro de debate sobre un recurso de marketing con Asunto, Mensaje y Operador para notificar campos.](assets/mkt-resource-forum.png)

Obtenga más información en la sección [Foros de debate](discussion-forums.md).

### Proceso de aprobación {#approval-process}

La fecha de disponibilidad prevista se muestra en los detalles del recurso si dicha fecha se especificó en la pestaña **[!UICONTROL Tracking]**. Una vez que llegue esta fecha, puede ejecutar el proceso de aprobación mediante el botón **[!UICONTROL Submit for approval]** del panel de control de recursos. El estado del recurso cambia a **[!UICONTROL Approval in progress]**.

Para aprobar un recurso, haga clic en el botón **[!UICONTROL Approve the resource]** de su panel.

![Panel de recursos de marketing con una flecha que señala al botón Aprobar el recurso.](assets/mkt-resouce-approve.png)

Los operadores autorizados pueden aceptar o rechazar la aprobación. Esta acción se puede realizar a través del mensaje de correo electrónico enviado (haciendo clic en el vínculo en el mensaje de notificación) o a través de la consola del cliente (haciendo clic en el botón **[!UICONTROL Approve]** ).

La ventana de aprobación permite introducir un comentario.

![Acción en el cuadro de diálogo de recursos con las opciones Aceptar y Rechazar, un campo Comentario y el botón Aprobación.](assets/mkt-resource-approval-confirmation.png)

Vaya a la pestaña **[!UICONTROL Tracking]** para comprobar las aprobaciones.

>[!NOTE]
>
>Además del revisor designado para cada recurso de marketing, los operadores con derechos de administrador y el gestor de recursos tienen autorización para aprobar un recurso de marketing.

### Publicación de un recurso {#publishing-a-resource}

Cuando se aprueba, el recurso de marketing debe publicarse. El proceso de publicación debe estar sujeto a una implementación específica según los requisitos de la empresa. Esto significa que los recursos se pueden publicar en una extranet o en cualquier otro servidor, se puede enviar información específica a un proveedor de servicios externos, etc.

Para publicar un recurso, haga clic en el botón **[!UICONTROL Publish]** en el área de edición del panel de control de recursos de marketing.

![Panel de recursos de marketing aprobado con una flecha que señala al botón Publicar.](assets/mkt-resource-publish.png)

También puede automatizar la publicación de un recurso mediante un flujo de trabajo.

La publicación de un recurso implica que está disponible para su uso (por ejemplo, por otra tarea). La publicación como tal varía según la naturaleza del recurso: para un folleto, la publicación puede significar la entrega del archivo a una imprenta; para una agencia web, puede significar publicarlo en un sitio web, etc.

Para que Adobe Campaign publique, se debe crear un flujo de trabajo adecuado y vincularlo al recurso. Para ello, abra el cuadro **[!UICONTROL Advanced settings...]** del recurso y seleccione el flujo de trabajo deseado en el campo **[!UICONTROL Post-processing]**.

![Cuadro de diálogo Parámetros avanzados con el campo Flujo de trabajo de posprocesamiento en Publicación de recursos.](assets/mkt-resource-post-processing-wf.png)

Se ejecuta el flujo de trabajo:

* Cuando el revisor haga clic en el vínculo **[!UICONTROL Publish resource]** (o, si no se ha definido ningún revisor, la persona responsable del recurso).
* Si el recurso se administra mediante una tarea de creación de recursos de marketing, el flujo de trabajo se ejecutará cuando la tarea esté configurada como **[!UICONTROL Finished]**, siempre y cuando se active la casilla **[!UICONTROL Publish the marketing resource]** en la tarea. [Más información](creating-and-managing-tasks.md#marketing-resource-creation-task))

Si un flujo de trabajo no se inicia inmediatamente (si el flujo de trabajo se detiene, por ejemplo), el estado del recurso cambia a **[!UICONTROL Pending publication]**. Una vez iniciado el flujo de trabajo, el estado del recurso cambia a **[!UICONTROL Published]**. Este estado no tiene en cuenta los posibles errores en el proceso de publicación. Compruebe el estado del flujo de trabajo para asegurarse de que se ha ejecutado correctamente.

## Vinculación de recursos a una campaña {#linking-a-resource-to-a-campaign}

### Referencia a un recurso de marketing {#referencing-a-marketing-resource}

Los recursos de marketing se pueden asociar a las campañas, siempre que esta característica se haya seleccionado en la [plantilla de campaña](../campaigns/marketing-campaign-templates.md).

Vaya a la pestaña **[!UICONTROL Edit > Documents > Resources]** en el panel de campañas y luego haga clic en **[!UICONTROL Add]** para seleccionar el recurso que desee.

![Pestaña Recursos de una campaña con el botón Agregar y el cuadro de diálogo de selección de recursos de marketing.](assets/link-a-mkt-resource-to-a-campaign.png)

Puede filtrar los recursos por estado, naturaleza o tipo, o aplicar un filtro personalizado.

Utilice el botón **[!UICONTROL Details]** para editar y previsualizar el recurso.

### Adición de un recurso de marketing a una descripción del envío {#adding-a-marketing-resource-to-a-delivery-outline}

Los recursos de marketing se pueden asociar a los envíos a través de las descripciones de entrega.

Obtenga más información acerca de los esquemas de entrega en [envíos de campañas de marketing](../campaigns/marketing-campaign-deliveries.md).

Para ello, haga clic con el botón derecho en un esquema de entrega y seleccione **Nuevo > Recurso**.

![Menú contextual de descripción de entrega con Nuevo y la opción Recurso seleccionada.](assets/mkt-resource-add-in-del-outline.png)

Introduzca el nombre del recurso y selecciónelo en la lista desplegable **Recurso de marketing**.

![Lista desplegable de recursos de marketing de descripción de entrega que muestra los recursos disponibles para seleccionar.](assets/mkt-resource-select-in-del-outline.png)


## Gestión de stock {#stock-management}

Puede asociar un recurso de marketing con uno o más inventarios de existencias para administrar los suministros y mostrar una advertencia en el panel de control en caso de que no haya existencias suficientes.


Para asociar un recurso de marketing a un inventario de stock, siga los pasos a continuación:

1. Edite un inventario o cree uno nuevo. Más información sobre las existencias en [Gestión de existencias](../campaigns/providers-stocks-and-budgets.md#stock-management).

1. Añada una línea de stock y seleccione el recurso de marketing correspondiente.

   ![Cuadro de diálogo de línea de existencias con el campo Recurso de marketing, existencias iniciales y nivel de alerta.](assets/mkt-resource-in-a-stock-line.png)

   Puede editar el recurso seleccionado mediante el icono **[!UICONTROL Edit the link]** ubicado a la derecha del recurso una vez que se ha seleccionado.

1. Especifique las existencias iniciales y las existencias de advertencia y, a continuación, guárdelo.

Las existencias se indican en la ficha **Existencias** del recurso de marketing.
