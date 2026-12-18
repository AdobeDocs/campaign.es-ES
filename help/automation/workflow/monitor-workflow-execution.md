---
product: campaign
title: Monitorización de la ejecución del flujo de trabajo
description: Monitorización de la ejecución del flujo de trabajo
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: bc13d706-7888-42eb-9116-5538e68cd515
TQID: 'https://experienceleague.adobe.com/Rk6eyM-0GkwgC4yiewGSiB-6zr3x1ySJI6S72KzHNb0'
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
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2314'
ht-degree: 79%
---
# Monitorización de la ejecución del flujo de trabajo {#monitoring-workflow-execution}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a mostrar el progreso, leer registros, controlar errores, evitar ejecuciones simultáneas y eliminar datos obsoletos para evitar el crecimiento exponencial de la base de datos.

>[!ENDSHADEBOX]

Esta sección presenta información sobre cómo monitorizar la ejecución de los flujos de trabajo.

También está disponible en [Caso de uso: supervisar sus flujos de trabajo](workflow-supervision.md#supervising-workflows) un caso de uso sobre cómo crear un flujo de trabajo que le permita monitorizar el estado de un conjunto de flujos de trabajo que están &quot;en pausa&quot;, &quot;detenidos&quot; o &quot;con errores&quot;.

Además, los administradores de la instancia pueden utilizar la **pista de auditoría** para comprobar las actividades y las últimas modificaciones realizadas en los flujos de trabajo y el estado de los mismos. Obtenga más información sobre la pista de auditoría en esta [página](../../v8/reporting/audit-trail.md){target="_blank"}.

## Visualización del progreso {#displaying-progress}

Puede monitorizar la ejecución mediante la visualización del progreso con el icono correspondiente de la barra de herramientas.

El icono **[!UICONTROL Display progress information]** permite mostrar el estado y el resultado de la actividad en la pantalla de ejecución.

![Mostrar icono de información de progresión en la barra de herramientas del flujo de trabajo](assets/s_user_segmentation_toolbar_progr.png)

Cuando se selecciona esta opción, las actividades ejecutadas se muestran en azul, las actividades pendientes parpadean, las advertencias se muestran en naranja y los errores en rojo. Esta opción también muestra el resultado de las actividades en su transición saliente, seguido de la etiqueta del resultado como se establece en las propiedades de la actividad y la duración del trabajo si esta es superior a un segundo

![Diagrama de flujo de trabajo con recuentos de resultados y etiquetas mostradas en las transiciones salientes de las actividades](assets/s_user_segmentation_results.png)

## Visualización de registros {#displaying-logs}

El “log” contiene el historial o la pista de auditoría del flujo de trabajo. Registra todas las acciones del usuario, todas las operaciones realizadas y los errores encontrados. Se puede:

* Seleccione la pestaña **[!UICONTROL Tracking]** en los detalles. Esta lista contiene todos los mensajes del flujo de trabajo.

  ![Lista de flujo de trabajo con la ficha Auditoría del flujo de trabajo seleccionado que muestra mensajes en el diario](assets/new-workflow-display-log-tab.png)

* Filtrado de los mensajes de “log” por actividad. Para ello, haga clic en **[!UICONTROL Display the tasks and the log]** en la barra de herramientas situada encima del diagrama para mostrar las pestañas **[!UICONTROL Log]** y **[!UICONTROL Tasks]** debajo del diagrama. Seleccione una actividad para ver todos los mensajes relacionados. Esta lista contiene todos los mensajes cuando no hay actividad seleccionada.

  ![Diagrama de flujo de trabajo con la actividad de aprobación seleccionada y la ficha Diario filtrada en esa actividad](assets/new-workflow-display-log-activity.png)

  >[!NOTE]
  >
  >Haga clic en el fondo del diagrama para anular la selección de todos los elementos.

* Visualice solo los mensajes vinculados a una tarea determinada. Para ello, seleccione la pestaña **[!UICONTROL Tasks]** y elija una actividad en el diagrama para restringir la lista. Haga doble clic en una tarea para mostrar la información; la última pestaña de la ventana contiene el “log”.

  ![Diagrama de flujo de trabajo con la actividad de aprobación seleccionada y la ficha Tareas con sus tareas](assets/new-workflow-display-tasks-activity.png)

  El botón **[!UICONTROL Details...]** permite mostrar toda la información adicional sobre la ejecución de la actividad. Por ejemplo, puede ver el operador de validación y, cuando corresponda, el comentario que ha introducido durante la aprobación.

>[!NOTE]
>
>El “log” no se depura cuando se reinicia un flujo de trabajo. Todos los mensajes se mantienen. Si desea descartar los mensajes de una ejecución anterior, debe depurar el historial.

El “log” muestra la lista de mensajes de ejecución relacionados con las actividades de flujo de trabajo de objetivos.

* “Log” de una campaña de objetivos

  Una vez que se ha ejecutado una campaña de objetivos, haga clic en la pestaña **[!UICONTROL Tracking]** para ver el historial de ejecución.

  ![Vista de auditoría de un flujo de trabajo que enumera mensajes en el diario con fecha, nombre de actividad y mensaje](assets/s_user_segmentation_journal.png)

  Se muestran todos los mensajes de campaña: campañas realizadas, así como advertencias o errores.

* “Log” de una actividad

  También puede ver el “log” de ejecución y los detalles de cada actividad. Hay dos formas de hacerlo:

  1. Seleccione la actividad de objetivo y haga clic en el icono **[!UICONTROL Display the tasks and the log]**.

     ![Mostrar las tareas y el icono de registro en la barra de herramientas del flujo de trabajo](assets/s_user_segmentation_show_logs.png)

     La sección inferior del diagrama muestra dos pestañas: Logs y Tasks.

     Las actividades seleccionadas dentro del diagrama actúan como filtros en la lista de “logs” y tareas.

     ![Diagrama de flujo de trabajo con las fichas de diario y tareas debajo, filtrado en la actividad seleccionada](assets/s_user_segmentation_logs.png)

  1. Haga clic con el botón derecho del ratón en la carpeta y seleccione **[!UICONTROL Display logs]**.

     ![Menú contextual de una actividad con la opción Mostrar registros resaltada](assets/s_user_segmentation_logs_menu.png)

     El registro se muestra en una ventana independiente.

## Depuración de registros {#purging-the-logs}

El historial del flujo de trabajo no se purga automáticamente: todos los mensajes se mantienen de forma predeterminada. El historial se puede eliminar a través del menú **[!UICONTROL File > Actions]**&#x200B;**[!UICONTROL Actions]** o haciendo clic en el botón ubicado en la barra de herramientas situada encima de la lista. Seleccione **[!UICONTROL Purge history]**. Las opciones disponibles en el menú **[!UICONTROL Actions]** se detallan en la sección [Barra de herramientas de acciones](start-a-workflow.md).

![Menú de acciones de la lista de flujos de trabajo con la opción Purgar historial resaltada](assets/purge_historique.png)

## Esquema de tablas de trabajo y flujo de trabajo {#worktables-and-workflow-schema}

El flujo de trabajo transmite tablas de trabajo que se pueden manipular mediante determinadas actividades. Adobe Campaign le permite, a través de las actividades de gestión de datos, modificar, cambiar el nombre y enriquecer las columnas de las tablas de trabajo del flujo de trabajo, por ejemplo, para alinearlas con la nomenclatura dependiendo de las necesidades del cliente, para recoger información adicional sobre el cobeneficiario de un contrato, etc.

También es posible crear vínculos entre diferentes dimensiones de trabajo y definir los cambios de dimensión. Por ejemplo, para cada contrato registrado en la base de datos, diríjase al titular principal y utilice los datos del copropietario en la información adicional.

Las tablas de trabajo del flujo de trabajo se eliminan automáticamente cuando el flujo de trabajo se pasiva. Si desea mantener una tabla de trabajo, guárdela en una lista a través de la actividad **[!UICONTROL List update]** (consulte [Actualización de listas](list-update.md)).

## Administración de errores {#managing-errors}

Cuando se produce un error, el flujo de trabajo se detiene y la actividad que se está ejecutando cuando se produce el error parpadea en rojo. En la descripción general del flujo de trabajo, en la pestaña **[!UICONTROL Monitoring]** del vínculo **[!UICONTROL Workflows]**, puede mostrar solo los flujos de trabajo con errores, como se muestra a continuación.

![Pestaña Supervisión, página Flujos de trabajo con la lista desplegable de estado y la opción Error seleccionada](assets/wf-global-view_filter_only_errors.png)

En Adobe Campaign Explorer, la lista de flujos de trabajo muestra una columna **[!UICONTROL Failed]** de forma predeterminada.

![Lista de flujo de trabajo en el Explorador con la columna Error resaltada](assets/wf-explorer_errors_col.png)

Cuando un flujo de trabajo sufre un error, se notifica por correo electrónico a los operadores que pertenecen al grupo de supervisión del flujo de trabajo, siempre y cuando su dirección de correo electrónico se muestre en su perfil. Este grupo está seleccionado en el campo **[!UICONTROL Supervisor(s)]** de las propiedades del flujo de trabajo.

![Propiedades del flujo de trabajo, ficha General, con la lista de campos Supervisor(s) y Workflow supervisors seleccionados](assets/wf-properties_select-supervisors.png)

El contenido de la notificación está configurado en la plantilla predeterminada **[!UICONTROL Workflow manager notification]**: Esta plantilla está seleccionada en la pestaña **[!UICONTROL Execution]** de las propiedades del flujo de trabajo. La notificación muestra el nombre del flujo de trabajo de error y la tarea correspondiente.

Ejemplo de notificación:

![Correo electrónico de notificación de error que indica que el flujo de trabajo está detenido, con un vínculo de clic aquí al detalle del flujo de trabajo](assets/wf-notification_error-msg.png)

El vínculo le permite acceder a la consola del cliente de Adobe Campaign en el modo web y trabajar con el flujo de trabajo del error una vez que haya iniciado sesión.

![Página de la consola web que muestra El flujo de trabajo ha fallado, con los botones Iniciar el flujo de trabajo y Detener](assets/wf-notification_error-console.png)

Puede configurar el flujo de trabajo para que no se detenga y continúe la ejecución en caso de errores. Para ello, edite **[!UICONTROL Properties]** del flujo de trabajo y, en la sección **[!UICONTROL Error management]**, seleccione la opción **[!UICONTROL Ignore]** del campo **[!UICONTROL In case of error]**. Puede especificar el número de errores consecutivos que se pueden omitir antes de que se ponga en pausa el proceso.

En este caso, se anula la tarea de error. Este modo es especialmente apropiado para los flujos de trabajo diseñados para volver a probar la campaña más tarde (acciones periódicas).

![Propiedades del flujo de trabajo, ficha Ejecución, sección Administración de errores con En caso de error establecido en Omitir](assets/wf_edit_properties_for_error_mgt.png)

>[!NOTE]
>
>Puede aplicar esta configuración individualmente para cada actividad. Para ello, edite las propiedades de la actividad y seleccione el modo de administración de errores en la pestaña **[!UICONTROL Advanced]**.

## Procesamiento de errores {#processing-errors}

En cuanto a las actividades, la opción **[!UICONTROL Process errors]** muestra una transición específica que se habilita si se genera un error. En este caso, el flujo de trabajo no se abre en modo de error y la ejecución continúa.

Los errores que se tienen en cuenta son los errores del sistema de archivos (el archivo no se puede mover, no se puede acceder a un directorio, etc.).

Esta opción no procesa los errores relacionados con la configuración de la actividad, es decir, valores no válidos. Los errores relacionados con una configuración defectuosa no habilitan esta transición (el directorio no existe, etc.).

Si un flujo de trabajo está en pausa (manual o automáticamente después de un error), el botón **[!UICONTROL Start]** reinicia la ejecución del flujo de trabajo en la que se detuvo. La actividad errónea (o actividad pausada) se vuelve a ejecutar. Las actividades anteriores no se vuelven a ejecutar.

Para volver a ejecutar todas las actividades de flujo de trabajo, utilice el botón **[!UICONTROL Restart]**.

Si modifica las actividades que ya se han ejecutado, los cambios no se tienen en cuenta al reiniciar la ejecución del flujo de trabajo.

Si modifica las actividades no ejecutadas, estas se tienen en cuenta cuando se reinicia la ejecución del flujo de trabajo.

Si modifica las actividades en pausa, los cambios no se tienen en cuenta correctamente cuando se reinicia el flujo de trabajo.

Si es posible, se recomienda reiniciar el flujo de trabajo después de realizar las modificaciones.

## Supervisión de la instancia {#instance-supervision}

La página **[!UICONTROL Instance supervision]** permite ver la actividad del servidor de Adobe Campaign y mostrar la lista de flujos de trabajo y entregas con errores.

Para acceder a esta página, vaya a la pestaña **[!UICONTROL Monitoring]** y haga clic en el vínculo **[!UICONTROL General view]**.

![Página de instancia de monitorización con la lista de procesos y los paneles Flujos de trabajo y Envíos](assets/wf-monitoring_from-homepage.png)

Para mostrar todos los flujos de trabajo, haga clic en el vínculo **[!UICONTROL Workflows]**. Utilice la lista desplegable para mostrar los flujos de trabajo en la plataforma según su estado.

![Página Flujos de trabajo de la ficha Supervisión con la lista desplegable de estado y Error seleccionado](assets/wf-monitoring_edit-wf.png)

Haga clic en el vínculo de un flujo de trabajo con errores para abrirlo y ver su “log”.

![Se ha abierto un flujo de trabajo con errores desde la lista, mostrando su diagrama con la actividad con errores y su mensaje del diario](assets/wf-monitoring_edit-task-wf.png)

## Prevención de las ejecuciones múltiples simultáneas {#preventing-simultaneous-multiple-executions}

Un único flujo de trabajo puede tener varias ejecuciones a la vez. En algunos casos debe evitar que esto ocurra.

Por ejemplo, puede hacer que un programador active la ejecución del flujo de trabajo cada hora, pero a veces la ejecución del flujo de trabajo completo tarda más de una hora. Puede preferir omitir la ejecución si el flujo de trabajo ya se está ejecutando.

Si tiene una actividad de señal al comienzo del flujo de trabajo, puede que desee omitir la señal si el flujo de trabajo se está ejecutando.

El principio general es el siguiente:

![Principio de bloqueo: si el bloqueo está establecido, omitir; si no, poner bloqueo, ejecutar pasos protegidos y, a continuación, liberar bloqueo](assets/workflow-reentrancy-protection-principle.png)

La solución consiste en utilizar una variable de instancia. Las variables de instancia se comparten en todas las ejecuciones paralelas de los flujos de trabajo.

A continuación se muestra un sencillo flujo de trabajo de prueba:

![Flujo de trabajo con un Planificador, una actividad de Prueba denominada Continuar, una actividad de Espera y dos actividades Fin](assets/wkf_simultaneous_execution1.png)

**[!UICONTROL Scheduler]** activa un evento cada minuto. La siguiente actividad **[!UICONTROL Test]** prueba la variable de instancia **isRunning** para decidir si debe continuar o no la ejecución:

![Actividad de prueba con la condición yes !instance.vars.isRunning y la rama predeterminada etiquetada como no](assets/wkf_simultaneous_execution2.png)

>[!NOTE]
>
>**isRunning** es un nombre de variable elegido para este ejemplo. Esta no es una variable integrada.

La actividad inmediatamente posterior a **[!UICONTROL Test]** en la rama **yes** debe establecer la variable de instancia en la **Secuencia de comandos de inicialización**:

```
instance.vars.isRunning = true
```

La última actividad en la rama **sí** debe revertir la variable para establecerla en “falso” en la **Secuencia de comandos de inicialización**:

```
instance.vars.isRunning = false
```

Tenga en cuenta que:

* Puede comprobar el valor actual de la variable de instancia mediante la pestaña **Variables** en el flujo de trabajo **Propiedades**.
* Las variables de instancia se restablecen al reiniciar un flujo de trabajo.
* En JavaScript, un valor indefinido es falso en una prueba, lo que permite probar la variable de instancia incluso antes de haberla inicializado.
* Se pueden monitorizar las actividades que no se procesan debido a este mecanismo con tan solo añadir una instrucción de registro a la secuencia de comandos de inicialización del final “no”.

  ```
  logInfo("Workflow already running, parallel execution not allowed.");
  ```

En esta sección se presenta un caso de uso: [Coordinación de las actualizaciones de datos](coordinate-data-updates.md).

## Mantenimiento de la base de datos {#database-maintenance}

Los flujos de trabajo utilizan muchas tablas de trabajo que consumen espacio y terminan por ralentizar la plataforma completa si no se realiza un mantenimiento.

El flujo de trabajo **Limpieza de la base de datos**, accesible a través del nodo **Administración, Producción, Flujos de trabajo técnicos**, permite eliminar datos obsoletos para evitar el crecimiento exponencial de la base de datos. El flujo de trabajo se activa automáticamente sin intervención del usuario.

También puede crear flujos de trabajo técnicos específicos para depurar los datos innecesarios que consumen espacio. Consulte y esta [sección](#purging-the-logs).

## Gestión de los flujos de trabajo en pausa {#handling-of-paused-workflows}

De forma predeterminada, si un flujo de trabajo está en pausa, sus tablas de trabajo nunca se depuran. Desde la versión 8880, los flujos de trabajo en estado pausado durante demasiado tiempo se detienen automáticamente y se depuran sus tablas de trabajo. Este comportamiento se activa de la siguiente manera:

* Los flujos de trabajo que llevan en pausa más de siete días aparecen como advertencia en el tablero de monitorización (y la API de monitorización) y se envía una notificación al grupo del supervisor.
* Lo mismo ocurre cada semana, cuando se activa el flujo de trabajo técnico **[!UICONTROL cleanupPausedWorkflows]**. Para obtener más información sobre los flujos de trabajo, consulte [esta sección](delivery.md).
* Después de cuatro notificaciones (por ej., un mes en estado pausado de forma predeterminada), el flujo de trabajo se detiene sin condiciones. Aparece un registro en el flujo de trabajo una vez que se ha detenido. Las tablas se depuran en el siguiente flujo de trabajo de ejecución **[!UICONTROL cleanup]**.

Estos periodos se pueden configurar mediante la opción NmsServer_PausedWorkflowPeriod.

Se notifica a los supervisores del flujo de trabajo. También reciben una notificación el creador y el último usuario que modificó el flujo de trabajo. Los administradores no reciben notificaciones.

## Filtrado de flujos de trabajo según su estado {#filtering-workflows-status}

La interfaz de Campaign Classic permite monitorizar el estado de ejecución de todos los flujos de trabajo de la instancia mediante **vistas** predefinidas. Para acceder a estas vistas, abra el nodo **[!UICONTROL Administration]** / **[!UICONTROL Audit]** / **[!UICONTROL Workflows Status]**.

Estas son las opciones disponibles:

* **[!UICONTROL Running]**: enumera todos los flujos de trabajo en ejecución.
* **[!UICONTROL Paused]**: enumera todos los flujos de trabajo pausados.
* **[!UICONTROL Failed]**: enumera todos los flujos de trabajo con errores.
* ** ).

![Árbol del explorador, Administración > Auditoría > Estado de flujos de trabajo con las vistas En ejecución, Inicio pendiente, En pausa y Error](assets/workflow-monitoring-views.png)

De forma predeterminada, se puede acceder a estas vistas en la carpeta **[!UICONTROL Audit]**. Sin embargo, puede volver a crearlas en la ubicación que elija en el árbol de carpetas. De esta manera, van a estar disponibles para los usuarios estándar sin derecho de administración.

Para ello:

1. Haga clic derecho en la carpeta donde desee añadir la vista.
1. En **[!UICONTROL Add new folder]** / **[!UICONTROL Administration]**, seleccione la vista que desee añadir.
1. Una vez añadida la carpeta al árbol, asegúrese de configurarla como una vista para que muestre todos los flujos de trabajo, independientemente de la carpeta de origen. Para obtener más información sobre cómo configurar vistas, consulte [Convertir una carpeta en una vista](../../v8/audiences/folders-and-views.md#turn-a-folder-to-a-view).

Además de estas vistas, puede configurar carpetas de filtros que le permitan filtrar la lista de flujos de trabajo según su estado de ejecución. Para ello, haga lo siguiente:

1. Acceda a una carpeta de tipo de flujo de trabajo y seleccione el menú **[!UICONTROL Filters]** / **[!UICONTROL Advanced filter]**.
1. Configure el filtro para que el campo **[!UICONTROL @status]** del flujo de trabajo sea igual al estado que elija.
1. Guarde y asigne un nombre al filtro. Luego va a estar disponible directamente desde la lista de filtros.

![Diálogo de filtro avanzado con la condición Estado real (@status) igual a Suspendido y el icono de guardar resaltado](assets/workflow-monitoring-filter.png)

Para obtener más información, consulte estas secciones:
