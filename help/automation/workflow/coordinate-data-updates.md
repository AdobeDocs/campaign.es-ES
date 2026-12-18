---
product: campaign
title: Coordinación de actualizaciones de datos
description: Coordinación de actualizaciones de datos
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9faf7ee7-07c1-415b-b234-a945994792c7
TQID: 'https://experienceleague.adobe.com/DmafsXGIr-CWPruj9mDR-XmcnWHeMk75-Sm-70-aCk4'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 76%
---
# Coordinación de actualizaciones de datos{#coordinating-data-updates}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo generar un flujo de trabajo con un Planificador, una actividad de prueba y una variable de instancia para que pueda comprobar que el proceso de actualización ha finalizado antes de ejecutar otra operación de actualización.

>[!ENDSHADEBOX]

Este caso de uso detalla la creación de un flujo de trabajo que permite administrar las actualizaciones integradas simultáneas cuando se utilizan varias ejecuciones de un flujo de trabajo.

El objetivo es comprobar que el proceso de actualización ha finalizado antes de ejecutar otra operación de actualización. Para ello, se configura una variable de instancia y se deja que el flujo de trabajo pruebe si la instancia se está ejecutando para decidir si continuar o no con la ejecución del flujo de trabajo y realizar la actualización.

![Flujo de trabajo: Planificador, ¿en ejecución? prueba que termina en Sí o Consulta, Actualizar datos y Finalizar 2 en No.](assets/uc_dataupdate_wkf.png)

Este flujo de trabajo consta de:

* una actividad **Planificador**, que ejecuta el flujo de trabajo en una frecuencia específica.
* una actividad **Prueba** que comprueba si el flujo de trabajo ya se está ejecutando.
* Las actividades **Consulta** y **Actualización de datos** en caso de que el flujo de trabajo no se esté ejecutando, seguidas de una actividad **Fin** que reinicia la variable de la instancia de flujo de trabajo en falso.
* Una actividad **Fin** si el flujo de trabajo ya se está ejecutando.

Para crear un flujo de trabajo, siga los pasos siguientes:

1. Agregue una actividad **Planificador** y, a continuación, configure su frecuencia según sus necesidades.
1. Agregue una actividad **Prueba** para comprobar si el flujo de trabajo ya se está ejecutando y, a continuación, configúrelo como se muestra a continuación.

   >[!NOTE]
   >
   >“isRunning” es el nombre de la variable de instancia que se ha elegido para este ejemplo. Esta no es una variable integrada.

   ![&#x200B; se está ejecutando? actividad de prueba con la condición Yes instance.vars.isRunning y la rama predeterminada denominada No.](assets/uc_dataupdate_test.png)

1. Agregue una actividad **Fin** a la bifurcación **No.** De este modo, no se ejecuta nada si el flujo de trabajo ya se está ejecutando.
1. Agregue las actividades deseadas a la bifurcación **Sí.** En este caso, las actividades **Consulta** y **Actualización de datos**
1. Abra la primera actividad y luego añada el comando **instance.vars.isRunning = true** en la pestaña **[!UICONTROL Advanced]**. De este modo, la variable de instancia se establece como en ejecución.

   ![Pestaña Avanzadas de la actividad Consulta con el script de inicialización instance.vars.isRunning = true.](assets/uc_dataupdate_query.png)

1. Agregue una actividad **Fin** al final de la bifurcación **[!UICONTROL Yes]** luego añada el comando **instance.vars.isRunning = false** en la pestaña **[!UICONTROL Advanced]**.

   De este modo, no se ejecutará ninguna acción mientras se esté ejecutando el flujo de trabajo.

   ![Pestaña Avanzadas de la actividad Fin 2 con el script de inicialización instance.vars.isRunning = false.](assets/uc_dataupdate_end.png)

**Temas relacionados:**

* [Prevención de las ejecuciones múltiples simultáneas](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions)
* [Actividad Actualizar datos](update-data.md)
