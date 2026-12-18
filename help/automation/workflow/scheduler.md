---
product: campaign
title: Planificador
description: Descubra más información sobre la actividad del flujo de trabajo Planificador
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ed70d2d3-251e-4ee8-84d4-73ad03e8dd35
TQID: 'https://experienceleague.adobe.com/QFp1owJ-ko4nfjjyAyc0pBWsWpMzSmjULhLziXQzWR0'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 33%
---
# Planificador {#scheduler}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a aplicar las prácticas recomendadas del Planificador, como limitar la frecuencia para evitar el rendimiento degradado del sistema y la congestión de la base de datos, y configurar la frecuencia de activación y el período de validez de la actividad del Planificador.

>[!ENDSHADEBOX]

El **Scheduler** es una tarea persistente que activa su transición en el momento especificado por su programación.

La actividad del **[!UICONTROL Scheduler]** debe considerarse como un inicio programado. Las reglas de colocación de actividad dentro del gráfico son las mismas que para la actividad **[!UICONTROL Start]**. Esta actividad no debe tener una transición entrante.

## Prácticas recomendadas {#best-practices}

**Reinicie el flujo de trabajo después de cambiar el horario del programador** - Al cambiar el horario programado de la actividad **[!UICONTROL Scheduler]**, es importante reiniciar el flujo de trabajo. Esto garantiza que el flujo de trabajo se ejecute en los momentos actualizados. Sin reiniciarlo, el flujo de trabajo seguirá ejecutándose según la programación antigua.

**Limitar la frecuencia del programador**: evite programar flujos de trabajo para que se ejecuten con una frecuencia superior a 15 minutos. Ejecutarlos con mayor frecuencia puede degradar el rendimiento del sistema y provocar una congestión de la base de datos.

**Use un Planificador por rama**: cada rama del flujo de trabajo solo debe tener una actividad **[!UICONTROL Scheduler]**. Para obtener más información sobre las prácticas recomendadas para usar actividades en flujos de trabajo, consulte la [página de prácticas recomendadas de flujo de trabajo](workflow-best-practices.md#using-activities).

**Impedir ejecuciones simultáneas en un flujo de trabajo**: si un programador activa un flujo de trabajo, tenga en cuenta que se podrían ejecutar varias instancias del flujo de trabajo al mismo tiempo. Por ejemplo, si un planificador procesa el flujo de trabajo cada hora, pero este déclencheur tarda más de una hora, podría terminar con ejecuciones superpuestas.Para evitarlo, considere la posibilidad de configurar comprobaciones para evitar ejecuciones simultáneas múltiples. [Aprenda a evitar ejecuciones simultáneas de varios flujos de trabajo](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions).

**Cuenta para transiciones retrasadas**: las transiciones activadas por el programador pueden retrasarse si el flujo de trabajo ejecuta tareas de larga ejecución (como importaciones) o si el módulo wfserver se ha detenido temporalmente. Para mitigar esto, restrinja los tiempos de activación del planificador para garantizar que las tareas se ejecuten dentro de un intervalo de tiempo definido.

## Configuración de la actividad Planificador {#configuring-scheduler-activity}

El planificador define la programación de activación de la transición. Para configurarlo, haga doble clic en el objeto gráfico y, a continuación, haga clic en **[!UICONTROL Change...]**.

![Cuadro de diálogo de actividad del programador con el botón Cambiar utilizado para definir la frecuencia de ejecución](assets/s_user_segmentation_scheduler.png)

Un asistente le permite definir la frecuencia y el periodo de validez de la actividad. Los pasos de configuración son los siguientes:

1. Seleccione la frecuencia de activación y haga clic en **[!UICONTROL Next]**.

   ![Asistente de edición de programación, tipo de frecuencia de Select: varias veces al día, diario, semanal, mensual, una vez](assets/s_user_segmentation_scheduler2.png)

1. Indique las horas y días de activación. Los parámetros de este paso dependen de la frecuencia seleccionada en el paso anterior. Si elige iniciar la actividad varias veces al día, las opciones de configuración serán las siguientes:

   ![Asistente para programar la edición, muchas veces al día: selección de horas en las horas seleccionadas y selección de días con los días laborables](assets/s_user_segmentation_scheduler3.png)

1. Defina el periodo de validez de la programación o especifique cuántas veces se va a ejecutar.

   ![Asistente de edición de programación, Período de validez: validez permanente, Fechas de Válido desde y Hasta o Número máximo de iteraciones](assets/s_user_segmentation_scheduler4.png)

1. Compruebe la configuración y haga clic en **[!UICONTROL Finish]** para guardar.

   ![Asistente de edición de programación, resumen: descripción de programación y lista de horas de inicio siguientes, con el botón Finalizar](assets/s_user_segmentation_scheduler5.png)
