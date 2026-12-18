---
product: campaign
title: Publicación del paquete de campaña
description: Publicación del paquete de campaña
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 2cd1981d-f192-41dc-b2f2-4fcd60493079
TQID: https://experienceleague.adobe.com/cikc1fFIGeRzZ-mas4mqGqMsuMCSDOHhBT2g4tf8fZw
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 66%
---
# Publicación del paquete de campaña{#publishing-the-campaign-package}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a asignar un revisor, agregar otros revisores, establecer la cronología de aprobación con recordatorios y aprobarla mediante la consola del cliente para que pueda publicar las campañas que desee ofrecer a entidades locales.

>[!ENDSHADEBOX]

Los operadores de entidad central publican las campañas que desean ofrecer a las entidades locales en la **[!UICONTROL list of campaign packages]**.

Antes de poder publicar los paquetes en la lista de paquetes de campañas, la entidad central debe aprobarlos. Para ello, se puede especificar un revisor o un grupo de revisores a través del vínculo **[!UICONTROL Approval parameters]** del paquete de campañas.

## Asignar un revisor {#assigning-a-reviewer}

Para seleccionar un revisor, haga clic en el vínculo **[!UICONTROL Approval parameters]** del paquete de campaña y elija el revisor correspondiente en la lista desplegable.

![Cuadro de diálogo de parámetros de aprobación de un paquete de campaña con el campo Revisor establecido en un grupo de administración central.](assets/s_advuser_mkg_dist_define_valid.png)

A continuación, puede iniciar el proceso de aprobación haciendo clic en **[!UICONTROL Submit for approval]**.

![Panel del paquete de campaña que muestra el mensaje enviado para su aprobación y el botón Approve the package.](assets/s_advuser_mkg_dist_valid_process.png)

Hecho esto, se envía un mensaje de notificación al revisor para confirmar la disponibilidad de este paquete de campaña. El mensaje contiene un vínculo para aceptar o rechazar la aprobación mediante el acceso a la web.

![Correo electrónico de aprobación con el vínculo Aceptar o rechazar que abre la acción en la página del paquete con las opciones Aceptar y Rechazar.](assets/s_advuser_mkg_dist_valid_process1.png)

>[!NOTE]
>
>En el nivel de la entidad organizativa, también puede especificar los revisores que deben aprobar las solicitudes. Para obtener más información, consulte [Entidades organizativas](about-distributed-marketing.md#organizational-entities).

## Añadir otros revisores {#adding-other-reviewers}

Puede añadir otros revisores desde el vínculo **[!UICONTROL Edit...]** que se encuentra en la pestaña **[!UICONTROL Approval parameters...]** del paquete de campaña.

![Editar vínculo en los parámetros de aprobación al abrir la ventana Editar revisores con revisores adicionales y Programación de aprobación.](assets/s_advuser_mkg_dist_select_op_valid.png)

## Cronología de aprobación {#approval-periods}

De forma predeterminada, los revisores tienen tres días a partir de la fecha de envío para procesar la aprobación.

En la ventana de edición de revisores, también puede definir recordatorios que envían uno o varios mensajes si no se ha aprobado un paquete de campañas. Para ello, haga clic en el vínculo **[!UICONTROL Add reminder]** y luego en el botón **[!UICONTROL Add]**.

Los recordatorios pueden enviarse en una fecha determinada o **x** días después de la fecha de presentación. El tipo de recordatorio se puede configurar en la primera columna de la tabla de recordatorios. En el siguiente ejemplo, los revisores recibirán un mensaje recordatorio el 11/01/2023, es decir, dos días antes de la fecha seleccionada en la columna **[!UICONTROL Date]** y un segundo recordatorio un día antes del final del periodo de aprobación, por ejemplo, dos días después de la fecha de envío para la aprobación.

![Editar ventana de revisores con un retraso de aprobación 3d y dos recordatorios: Retraso desde la fecha límite de aprobación y Fecha determinada.](assets/s_advuser_mkg_dist_reminder_planning.png)

Una vez definido y enviado el paquete para su aprobación, la programación de ejecución se muestra en la pestaña **[!UICONTROL Audit]**. Muestra la fecha límite de procesamiento calculada en función de la configuración anterior, así como las fechas de todos los recordatorios configurados.

## Aprobación mediante la consola de cliente {#approving-via-the-adobe-campaign-console}

Si no se ha especificado ningún revisor o si ninguno de los operadores de notificación ha aprobado el paquete, el botón **[!UICONTROL Approve the package]** le permite aprobarlo un paquete de campañas directamente desde el **[!UICONTROL Dashboard]** o desde la información general de los paquetes.

![Apruebe el botón del paquete abriendo el cuadro de diálogo Acción en el paquete con las opciones Aceptar o Rechazar y un campo Comentario.](assets/s_advuser_mkg_dist_valid_button.png)

Una vez realizada la aprobación, la campaña se publica, se añade a la lista y, en cuanto se alcanza su fecha de disponibilidad, las entidades locales pueden utilizarla. Si se han especificado las entidades locales al crear la campaña, se envía un mensaje a los operadores en el grupo de notificación para que sepan que la campaña está disponible. Si no se especificó ninguna entidad con anterioridad, la campaña está disponible para todas las entidades locales de forma predeterminada. Para obtener más información, consulte [Entidades organizativas](about-distributed-marketing.md#organizational-entities).
