---
product: campaign
title: Aprobación local
description: Aprobación local
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 172b6827-ddfc-4c6e-87c9-eb49e73ab3ab
TQID: 'https://experienceleague.adobe.com/wVcQzhDcvinh3rooWklkMsf-KQvWepqYcgcgrHlbdXg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 69%
---
# Aprobación local{#local-approval}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar la actividad de Aprobación local para las notificaciones de aprobación de destinatario y los informes de comentarios de entrega, y a aprobar una entrega de flujo de trabajo, de modo que pueda configurar un proceso de aprobación de destinatario antes de realizar la entrega.

>[!ENDSHADEBOX]

Cuando se integra en un flujo de trabajo de objetivos, la actividad **[!UICONTROL Local approval]** permite configurar un proceso de aprobación de destinatarios antes de la entrega.

![Actividad de aprobación local con acción de notificación de aprobación de destino, administración de aprobación y opción Generate complement.](assets/local_validation_0.png)

>[!CAUTION]
>
>Para utilizar esta actividad, debe haber adquirido el módulo de Distributed Marketing, que es una opción de la campaña. Compruebe el acuerdo de licencia.

Para ver un ejemplo de la actividad **[!UICONTROL Local approval]** con una plantilla de distribución, consulte [Uso de la actividad de aprobación local](local-approval-activity.md).

Comience introduciendo una etiqueta para la actividad y el campo **[!UICONTROL Action to execute]**:

![Etiqueta de actividad de aprobación local y acción a realizar: notificación de aprobación de destino o informe de comentarios de entrega.](assets/local_validation_1.png)

* Seleccione la opción **[!UICONTROL Target approval notification]** para enviar un correo electrónico de notificación a los supervisores locales antes de la entrega para pedirles que aprueben los destinatarios asignados a ellos.

* **Incremental query**: permite realizar una consulta y planificar su ejecución. Consulte la sección [Consulta incremental](incremental-query.md).

  ![Página web de validación local con una lista de comentarios de entrega de destinatarios por sexo y su estado: enviado, abierto, hecho clic](assets/local_validation_intro_3.png)

## Notificación de aprobación del objetivo {#target-approval-notification}

En este caso, la actividad **[!UICONTROL Local approval]** se coloca entre el objetivo ascendente y la entrega:

![Flujo de trabajo con la actividad de validación local colocada entre la Consulta 1 y la Entrega.](assets/local_validation_2.png)

Los campos que se deben ingresar en caso de una notificación para la aprobación del objetivo son los siguientes:

![Campos de aprobación locales para una notificación de aprobación de destino: contexto de distribución, tipo de aprobación, plantilla, recordatorio.](assets/local_validation_3.png)

* **[!UICONTROL Distribution context]**: seleccione la opción **[!UICONTROL Specified in the transition]** si utiliza una actividad de tipo **[!UICONTROL Split]** para limitar la población objetivo. En este caso, la plantilla de distribución se introduce en la actividad dividida. Si no limita la población objetivo, seleccione la opción **[!UICONTROL Explicit]** aquí e introduzca la plantilla de distribución en el campo **[!UICONTROL Data distribution]**.

  Para obtener más información sobre la creación de una plantilla de distribución de datos, consulte [Limitación del número de registros de subconjuntos por distribución de datos](split.md#limit-the-number-of-subset-records-per-data-distribution).

* **[!UICONTROL Approval management]**

  * Seleccione la plantilla de envío y el asunto que se utilizará para la notificación por correo electrónico. Hay disponible una plantilla predeterminada: **[!UICONTROL Local approval notification]**. También puede añadir una descripción que aparecerá sobre las listas de destinatarios en las notificaciones de aprobación y comentarios.
  * Especifique el **[!UICONTROL Approval type]** correspondiente a la fecha límite de aprobación (fecha o fecha límite desde el inicio de la aprobación). En esta fecha, el flujo de trabajo se inicia nuevamente y los destinatarios que no se hayan aprobado no se tienen en cuenta para los objetivos. Una vez enviadas las notificaciones, la actividad se pone en cola para que los supervisores locales puedan aprobar sus contactos.

    >[!NOTE]
    >
    >De forma predeterminada, cuando se inicia el proceso de aprobación, la actividad queda pendiente durante tres días.

    También puede añadir uno o más recordatorios para informarles a los supervisores locales que la fecha límite se acerca. Para ello, haga clic en el vínculo **[!UICONTROL Add a reminder]**.

* **[!UICONTROL Complementary set]**: la opción **[!UICONTROL Generate complement]** permite generar un segundo conjunto que incluya todos los objetivos no aprobados.

  >[!NOTE]
  >
  >Esta opción está desactivada de forma predeterminada.

## Informe de comentarios de la entrega {#delivery-feedback-report}

En este caso, la actividad **[!UICONTROL Local approval]** se coloca después de la entrega:

![Flujo de trabajo con una actividad Wait and a Local validation 2 colocada después de la actividad Delivery.](assets/local_validation_4.png)

En caso de un informe de comentarios de la entrega, se deben ingresar los siguientes campos:

![Aprobación local establecida en Informe de comentarios de entrega, con la opción de entrega Especificado en la transición y la plantilla.](assets/local_validation_workflow_4.png)

* Seleccione la opción **[!UICONTROL Specified in the transition]** si la entrega se ha ingresado durante una actividad anterior. Seleccione **[!UICONTROL Explicit]** para especificar la entrega en la actividad de aprobación local.
* Seleccione la plantilla de envío y la finalidad del correo electrónico de notificación. Hay una plantilla predeterminada: **[!UICONTROL Local approval notification]**.

## Ejemplo: Aprobación de una entrega de flujo de trabajo {#example--approving-a-workflow-delivery}

Este ejemplo muestra la configuración de un proceso de aprobación para una entrega de flujo de trabajo. Para obtener más información sobre la creación de los flujos de trabajo de la entrega, consulte la sección [Ejemplo: flujo de trabajo de envíos](delivery.md#example--delivery-workflow).

Un operador puede aprobar una entrega de una de las dos maneras siguientes: mediante la página web vinculada en el mensaje de correo electrónico o a través de la consola del cliente.

* Aprobación en la web

  El correo electrónico enviado a los operadores del grupo Administrador permite aprobar el objetivo de la entrega. El mensaje utiliza el texto definido y la expresión JavaScript se sustituye por el valor calculado (en este caso, “574”).

  Para aprobar la entrega, haga clic en el vínculo correspondiente e inicie sesión en la consola del cliente de Adobe Campaign.

  ![Correo electrónico de solicitud de aprobación que pregunta si se aprueban los 574 destinatarios, con un vínculo Haga clic aquí para responder.](assets/new-workflow-valid-webaccess.png)

  Seleccione y haga clic en el botón **[!UICONTROL Submit]**.

  ![Página web de aprobación con un campo de comentarios, la opción Sí y No y el botón Enviar.](assets/new-workflow-valid-webaccess-confirm.png)

* Aprobación mediante la consola de cliente

  En la estructura de árbol, el nodo **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]** contiene la lista de tareas que debe aprobar el operador conectado actualmente. La lista debe mostrar una línea. Haga doble clic en esta línea para responder. Se muestra la siguiente ventana:

![Nodo de aprobaciones pendientes en la consola del cliente y en la ventana de aprobación de la tarea con la opción Sí seleccionada y el botón Aprobar.](assets/new-workflow-7.png)

Seleccione **Yes** y haga clic en **[!UICONTROL Approve]**. Un mensaje le informará de que la respuesta se ha registrado.

Vuelva a la pantalla de flujo de trabajo: Después de unos diez segundos, el diagrama se muestra de la siguiente manera:

![Diagrama de flujo de trabajo después de la aprobación: envío, aprobación, control de envío y finalización, con la rama Yes seguida.](assets/new-workflow-8.png)

El flujo de trabajo ha ejecutado la tarea **[!UICONTROL Delivery control]**, que en este caso implica iniciar la entrega creada previamente. El flujo de trabajo ha finalizado sin errores.
