---
product: campaign
title: Consulta incremental
description: Descubra más información sobre la actividad del flujo de trabajo Consulta incremental
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 80%
---
# Consulta incremental{#incremental-query}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a programar una consulta incremental y a establecer su historial en días para que pueda seleccionar periódicamente un objetivo basado en un criterio y, al mismo tiempo, excluir a las personas que ya fueron destinadas.

>[!ENDSHADEBOX]

Una consulta incremental le permite seleccionar periódicamente un objetivo basado en un criterio, al mismo tiempo que excluye las personas que ya fueron destinadas por este criterio.

La población segmentada se almacena en la memoria por instancia de flujo de trabajo y por actividad, es decir, dos flujos de trabajo iniciados desde la misma plantilla no comparten el mismo registro. Por otro lado, dos tareas basadas en la misma consulta incremental para la misma instancia de flujo de trabajo utilizarán el mismo registro.

La consulta se define de la misma manera que para las consultas estándar, pero su ejecución está programada.

**Temas relacionados:**

* [Caso de uso: Actualización de lista trimestral con una consulta incremental](quarterly-list-update.md)
* [Creación de una consulta](query.md#creating-a-query)

>[!CAUTION]
>
>Si el resultado de una consulta incremental es igual a **0** durante una de sus ejecuciones, el flujo de trabajo se detiene hasta la siguiente ejecución programada de la consulta. Por lo tanto, las transiciones y actividades que siguen a la consulta incremental no se procesan antes de la siguiente ejecución.

Para ello:

1. En la pestaña **[!UICONTROL Scheduling & History]** , seleccione la opción **[!UICONTROL Schedule execution]** . La tarea permanece activa una vez que se ha creado y solo se activará en los tiempos especificados por la programación para ejecutar la consulta. Sin embargo, si la opción está desactivada, la consulta se ejecuta inmediatamente **y en una misma vez**.
1. Haga clic en el botón **[!UICONTROL Change]**.

   En la ventana **[!UICONTROL Schedule editing wizard]** puede configurar el tipo de frecuencia, la periodicidad del evento y el periodo de validez del evento.

   ![Asistente para la edición de programación: frecuencia semanal, jueves seleccionado y período de validez con fecha Válido desde y Hasta.](assets/s_user_segmentation_wizard_11.png)

1. Haga clic en **[!UICONTROL Finish]** para guardar la programación.

   ![Página de resumen del asistente de edición de programación con la descripción de la programación, la lista de horas de inicio y el botón Finalizar.](assets/s_user_segmentation_wizard_valid.png)

1. La sección inferior de la pestaña **[!UICONTROL Scheduling & History]** permite seleccionar el número de días que se deben tener en cuenta en el historial.

   ![Pestaña Programación e historial de consultas incrementales con la ejecución de plan seleccionada y el campo Historial en días establecido en 10.](assets/edit_request_inc.png)

   * **[!UICONTROL History in days]**

     Los destinatarios ya seleccionados pueden registrarse un número máximo de días desde el día en que fueron seleccionados. Si este valor es cero, los destinatarios nunca se eliminan del registro.

   * **[!UICONTROL Keep history when starting]**

     Esta opción le permite no purgar el registro cuando la actividad está habilitada.

   * **[!UICONTROL SQL table name]**

     Este parámetro permite sobrecargar la tabla SQL predeterminada que contiene los datos del historial.

## Parámetros de salida {#output-parameters}

* tableName
* esquema
* recCount

Este conjunto de tres valores identifica la población objetivo de la consulta. **[!UICONTROL tableName]** es el nombre de la tabla que registra los identificadores de destinatario, **[!UICONTROL schema]** es el esquema de la población (normalmente, nms:recipient) y **[!UICONTROL recCount]** es el número de elementos de la tabla.
