---
product: campaign
title: Creación y administración de tareas
description: Creación y administración de tareas
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 730d1712-53a6-4bf7-9aac-523b06bd0d0a
TQID: 'https://experienceleague.adobe.com/LggpejZ5h1fYPh3efYx2f7x3DEhqVlvPndjgNkNUUCs'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '4600'
ht-degree: 69%
---
# Creación y administración de tareas{#creating-and-managing-tasks}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear tareas, asignar participantes y revisores, y usar los diferentes tipos de tareas para que pueda desglosar la implementación de programas y campañas en tareas asignadas a operadores o proveedores de servicios externos.

>[!ENDSHADEBOX]

Adobe Campaign le permite crear tareas y gestionar su ciclo de vida completo directamente desde la aplicación. La implementación de programas y campañas se puede dividir en tareas asignadas a operadores de Adobe Campaign o a proveedores de servicios externos. Este modo de operación le permite crear un entorno de colaboración abierto que incluye todos los participantes del programa y participantes externos.

Se pueden crear, ver y monitorizar las tareas de la lista de tareas o del panel de control de campañas. También se pueden consultar y rastrear en las programaciones del plan de marketing, programas y campañas.

Las tareas se adjuntan a la campaña y pueden tener dependencias, es decir, tareas asociadas. Cada tarea tiene un estado, prioridad, carga estimada y costes relacionados.

Todas las tareas se agrupan en una lista accesible a través de la pestaña **Campañas**. Para obtener más información, consulte [Acceder a tareas](#accessing-tasks).

Pueden mostrarse en la programación del programa al que pertenecen.

![Cronología del calendario de campañas que muestra la campaña de invierno y la campaña de marketing con la tarea 1, la tarea 2 y la tarea 3.](assets/campaign-calendar.png)

## Tareas de acceso {#accessing-tasks}

### Mostrar tareas {#displaying-tasks}

Las tareas se muestran en la lista de tareas a la que se puede acceder mediante la pestaña **[!UICONTROL Campaigns]**.

![Lista de tareas en Campañas con el botón Crear, filtros y tres tareas que muestran el estado y el progreso.](assets/campaign-task-dashboard.png)

Puede ver todas las tareas del operador actual.

Para obtener más información sobre esto, consulte [Estado de ejecución de una tarea](#execution-status-of-a-task) y [Progreso del estado de una tarea](#progress-status-of-a-task).

### Filtrar tareas {#filtering-tasks}

Cuando muestra esta vista, se filtra automáticamente para mostrar solo las **tareas actuales del operador**. También puede filtrar las tareas utilizando los campos de la parte superior de la ventana.

### Editar tareas {#editing-tasks}

Haga clic en una tarea para editarla.

![Ventana de resumen de la tarea para la tarea 3 que muestra el estado, la prioridad, la programación, el usuario asignado y la campaña, con un botón Cancelar.](assets/edit-a-task.png)

## Creación de una tarea nueva {#creating-a-new-task}

Para crear una tarea, siga los pasos a continuación:

1. Vaya al vínculo **[!UICONTROL Tasks]** en la ficha **[!UICONTROL Campaigns]** y haga clic en **[!UICONTROL Create]**.

   ![Lista de tareas con una flecha que señala al botón Crear usado para agregar una tarea nueva.](assets/create-a-task-from-dashboard.png)

1. Introduzca el nombre de la tarea y seleccione la campaña a la que está vinculada.
1. Establecer las fechas de inicio y finalización.
1. Haga clic en **[!UICONTROL Save]** para crear la tarea.

   ![Nuevo formulario de tarea con plantilla, etiqueta, usuario asignado, campaña, fechas de inicio y finalización, carga de trabajo y descripción, además de Guardar.](assets/new-task-edit.png)

También puede crear una tarea a través del panel de control de una campaña: en este caso, se vincula automáticamente a la campaña a partir de la cual se creó.

![Panel de campañas con una flecha que señala al vínculo Add a task situado encima de la lista de tareas de la campaña.](assets/add-a-task-in-a-campaign.png)

Después de crear una tarea, esta se agrega a la programación de campañas, al panel de campañas y a la lista de tareas. Para editar una tarea, haga clic en su nombre en la lista de tareas o selecciónela en la programación o en el panel de campañas y haga clic en **[!UICONTROL Open]**.

Una vez creada, puede configurar la tarea definiendo:

* El gerente y los participantes. [Más información](#manager-and-participants)
* La programación de creación. [Más información](#execution-schedule)
* Los costes comprometidos. [Más información](#expenses-and-revenues)

También puede agregar [revisores](#reviewers) y [documentos de referencia](#documents-referenced).

El ciclo de vida de la tarea se presenta en [Ciclo de vida](#life-cycle).

### Administrador y participantes {#manager-and-participants}

De forma predeterminada, la tarea se asigna al operador que la creó. Se notifica a este operador cuando se requiere una acción para esa tarea.

Puede seleccionar un operador diferente de la lista desplegable **[!UICONTROL Assigned to]**.

![Se ha abierto la ficha General de tarea con la lista desplegable Asignado a para seleccionar un operador diferente.](assets/task-assigned-to.png)

>[!NOTE]
>
>La administración del operador se detalla en [Introducción a los permisos en Campaign v8](../../v8/start/gs-permissions.md).
>
>Solo el operador de cargo de una tarea puede cerrarla.

Puede especificar más operadores implicados en la realización de la tarea. Estos operadores no pueden cerrar la tarea: solo pueden aprobar la tarea que se les ha asignado.

Para agregar operadores de tareas, siga los pasos a continuación:

1. Haga clic en el icono **[!UICONTROL Resources]** en la barra de herramientas de tareas.

   ![Ficha General de tarea con una flecha que señala al icono Recursos de la barra de herramientas.](assets/add-task-resources.png)

1. Haga clic en **[!UICONTROL Add]** y seleccione los operadores que le interesen.
1. Introduzca la tasa de uso: esto representa la carga de trabajo asignada al operador durante la ejecución de la tarea. Esta tasa es solo indicativa y se expresa como un porcentaje.

   La ventana ![Recursos enumera operadores con tasa de uso, carga de trabajo planificada y carga de trabajo realizada.](assets/define-operator-task-workload.png)

   Por ejemplo, para una tarea cuya programación de ejecución esté configurada a 10 días, un operador cuya tasa de uso es del 50 % se moviliza en relación con esta tarea para la mitad de su jornada de trabajo durante los 10 días.

   Para cada operador, puede introducir una carga de trabajo programada y una carga de trabajo real. Estas duraciones también son únicamente para fines informativos.

1. Puede configurar un recordatorio desde el vínculo **[!UICONTROL Add a reminder...]**. Se envía una notificación por correo electrónico a todos los operadores implicados en la tarea antes de su fecha de finalización.

   ![Ventana de recursos con la lista de recordatorios y una lista desplegable que ofrece un retraso desde la fecha límite de aprobación o la fecha indicada.](assets/task-op-add-a-reminder.png)

1. También puede enviar una notificación antes de que se inicie la tarea. Para configurar esto, seleccione la fecha en el campo **[!UICONTROL Initial notification]**.
1. Cuando se llega a la fecha de finalización y la tarea no está cerrada, se puede enviar una notificación al usuario o grupo de usuarios asignados seleccionados en la lista desplegable **[!UICONTROL Assignee]**.


El tablero del operador permite comprobar la carga de trabajo (otras tareas en curso).

![Panel de operadores con la lista de tareas asignadas a operadores que muestra cada tarea y su estado.](assets/operator-dashboard.png)

### Aprobación de tareas {#reviewers}

Además de los participantes, puede definir operadores que revisen la tarea una vez que se haya cerrado.

Para ello, haga clic en la opción **[!UICONTROL Enable task approval]** en la sección inferior de la ventana **[!UICONTROL Resources]**. Puede ser un operador individual, un grupo de operadores o una lista de operadores.

Para especificar una lista de operadores, haga clic en el enlace **[!UICONTROL Edit...]** a la derecha del primer revisor y añada tantos operadores como sea necesario, como se muestra a continuación:

![Ventana de recursos con la opción Habilitar aprobación de tareas seleccionada y el cuadro de diálogo Editar revisores que enumera revisores adicionales.](assets/enable-task-approval.png)

Puede definir una programación de aprobación para la tarea en la sección inferior de la ventana de configuración. De forma predeterminada, los revisores tienen tres días a partir de la fecha de envío para aprobar la tarea. También puede añadir un recordatorio, que se envía a los operadores correspondientes automáticamente antes de la fecha límite de aprobación.

La persona responsable de la tarea puede asignarse la tarea de aprobarla, incluso si ya se han asignado otros operadores para hacerlo. Si no se ha definido ningún revisor, las notificaciones se envían a la persona responsable de la tarea. Todos los demás operadores de Adobe Campaign con derechos de **[!UICONTROL Administrator]** también pueden aprobar la tarea. Sin embargo, no reciben notificaciones.

### Documentos de referencia {#documents-referenced}

Puede agregar [documentos y recursos de marketing](managing-marketing-resources.md) a una tarea.

Para realizar esto:

1. Abra la tarea y haga clic en el icono **[!UICONTROL Documents]** en la barra de herramientas de tareas.

   ![Ficha General de tarea con una flecha que señala al icono Documentos de la barra de herramientas.](assets/add-documents-to-a-task.png)

1. Haga clic en **[!UICONTROL Add]** y seleccione el documento que desea añadir a la tarea. Aplique el mismo proceso para los recursos de marketing.


Los documentos de referencia se añaden a las notificaciones enviadas a los operadores implicados en la tarea. También se agregan en el panel de tareas.

![Panel de tareas con los documentos a los que se hace referencia Brief.pdf y Central Agency.pdf resaltados en la fila Document(s).](assets/s_ncs_user_task_notification_documents.png)

### Programación de ejecución {#execution-schedule}

El periodo de validez de una tarea se indica en los campos **[!UICONTROL Start]** y **[!UICONTROL End]**. La carga programada indica la carga de trabajo que se lleva a cabo durante el periodo. Se expresa en días o en horas.

>[!NOTE]
>
>El ciclo de vida de una tarea se presenta en [Life cycle](#life-cycle).

El campo **[!UICONTROL Workload performed]** también se expresa en días y horas, lo que permite actualizar de forma manual el progreso de la tarea con respecto a la carga de trabajo programada.

![Ficha General de tarea con una flecha que señala al campo Progreso (como %) establecido en 35.](assets/s_ncs_user_task_percentage_done_enter.png)

El **[!UICONTROL Progress status]** de la tarea, expresado como porcentaje, se actualiza automáticamente en función de las tareas realizadas por los operadores implicados. Se puede introducir de forma manual.

Esta información se puede ver en el panel de control de tareas.

![Panel de tareas con una flecha que señala al valor de Progreso del 35 por ciento.](assets/s_ncs_user_task_percentage_done_from_dashboard.png)

También se puede ver en la pestaña de campaña.

![Lista de tareas de campaña con una flecha que señala a la barra de progreso del 35 por ciento de una tarea.](assets/s_ncs_user_task_percentage_done_from_op.png)

Si se ha alcanzado la fecha de finalización de la programación de tareas, pero la tarea no se ha completado, el estado de la tarea pasa a ser **[!UICONTROL Late]**. También se muestra un mensaje de advertencia a los operadores.

Para obtener más información sobre esto, consulte [Progreso del estado de una tarea](#progress-status-of-a-task).

### Gastos e ingresos {#expenses-and-revenues}

Puede definir los gastos relacionados y prever los ingresos de cada tarea. Ambos se calculan y después se consolidan para la campaña a la que acompaña la tarea.

Para especificar esta información, haga clic en el icono **[!UICONTROL Expenses and revenue]** de la barra de tareas.

Se abrió la ventana ![Gastos e ingresos desde la barra de herramientas, mostrando cargos, nivel de compromiso, costos y Agregar un objetivo.](assets/s_ncs_user_task_edit_costs.png)

De manera predeterminada, el presupuesto cargado es el presupuesto de la campaña a la que acompaña la tarea. Se muestra en los detalles de la tarea.

>[!NOTE]
>
>Para obtener más información sobre gastos y presupuestos, consulte [Proveedores, saldos y presupuestos](../campaigns/providers-stocks-and-budgets.md).

En esta ventana, también puede definir los objetivos que desea alcanzar. Los objetivos se expresan en términos de ingresos previstos para la tarea.

### Proveedores de servicios {#service-providers}

Un proveedor de servicios externos puede participar en la administración de una tarea.

Para ello, edite las propiedades de la tarea y seleccione el proveedor de servicios que desee. Las categorías de costes asociadas al proveedor de servicios se enumeran automáticamente en la sección central de la ventana.

Seleccione las categorías de costes relacionadas con la ejecución de la tarea. Para ello, seleccione el tipo de costes y, si fuera necesario, añada una cantidad de recargo.

![Ventana de propiedades de la tarea con el campo Proveedor de servicios y las categorías de costo enumeradas con una cantidad de recargo.](assets/s_ncs_user_task_edit_simple_costs_tab.png)

>[!NOTE]
>
>El método para administrar presupuestos y costes se muestra en [Control de costes](controlling-costs.md).

Al seleccionar un proveedor de servicios, este se muestra en el panel de control de tareas:

![Panel de tareas con una flecha que señala a la fila Proveedor de servicios que muestra el servicio seleccionado.](assets/s_ncs_user_task_supplier_view.png)

### Tareas atrasadas {#late-tasks}

Una tarea está atrasada si ha alcanzado su fecha de finalización sin cambiar su estado a **[!UICONTROL Finished]**. De forma predeterminada, no se avisa a ningún operador cuando una tarea está atrasada. Puede configurar la entrega de un correo electrónico de notificación: se puede notificar a todos los operadores aunque no estén implicados en la tarea.

Vaya al cuadro **[!UICONTROL Resources]** y añada el operador al campo **[!UICONTROL Assignation]**. Para notificar a varias personas, seleccione un grupo de operadores.

Ventana ![Recursos con el campo Usuario asignado resaltado en Notificación en caso de que se exceda la fecha de finalización de la tarea.](assets/mrm_task_alert_if_late.png)

### Notificaciones iniciales {#initial-notifications}

Cuando crea o modifica una tarea con una fecha de inicio futura, Adobe Campaign ofrece la opción de enviar un mensaje de correo electrónico a la persona a cargo de la tarea para que sepa cuándo se inicia esta.

![Preguntar si desea enviar una notificación inicial para la tarea programada, con los botones Sí y No.](assets/mrm_task_first_notif.png)

Sin embargo, si queda mucho tiempo para la tarea que está creando, es preferible programar la notificación para que se envíe antes del inicio de la tarea. Por ejemplo, si la tarea se inicia dentro de un mes, puede notificar a la persona a cargo una semana antes de comenzar.

Para programar una notificación, vaya al cuadro **[!UICONTROL Resources]** y utilice el campo **[!UICONTROL Initial notification]**.

Ventana ![Recursos con el campo Notificación inicial resaltado en la sección de fecha de inicio de la tarea.](assets/mrm_task_alert_before.png)

* Para las tareas dentro de las campañas, seleccione una fecha y una hora específicas.
* Para las tareas dentro de las plantillas de campaña, el tiempo de notificación se expresa como el tiempo restante antes de que se inicie la tarea (por ejemplo, si introduce 2d en el campo **[!UICONTROL Initial notification]**, el correo electrónico se envía 2 días antes de la fecha de inicio de la tarea).

Si ha programado una notificación, al guardar la tarea, Adobe Campaign le ofrece igualmente la opción de enviar una notificación inmediata. Puede optar por enviarla, lo que no elimina la notificación programada.

### Tarea vinculada a un programa {#task-linked-to-a-program}

Puede crear tareas directamente en un programa para administrar las acciones que pertenecen a su organización general y no a una campaña específica (por ejemplo, una reunión para analizar el tema de las próximas campañas dentro del programa). La tarea aparece en la programación.

Para crear una tarea vinculada directamente a un programa:

1. Abra la programación: en la página principal, vaya a **[!UICONTROL Campaigns > Browse > Other choices > Programs]**. La programación general del programa se abre en la sección derecha de la ventana.
1. En la programación, haga clic en el programa deseado: junto a él aparece una ventana.
1. En esta ventana, haga clic en **[!UICONTROL Open]**. Esto abre la programación del programa.
1. Haga clic en el botón **[!UICONTROL Add]** situado encima de la programación a la derecha, luego haga clic en **[!UICONTROL Add a task]**.

![Programación del programa con el menú Agregar abierto y la opción Agregar una tarea seleccionada.](assets/mrm_task_create_from_prg.png)

### Disponibilidad de operadores {#operator-availability}

En el panel de control de tareas, un icono junto al nombre del operador indica que ya está trabajando en otra tarea o evento durante el período que abarca la tarea. La tarea en la que participa el operador o de la que está a cargo aparece en el campo **[!UICONTROL Assigned to]** o en el cuadro **[!UICONTROL Resources]** de la tarea.

![Panel de tareas con una flecha que señala al operador en la fila Asignado a.](assets/mrm_task_alert_operator_busy.png)

### Tarea en un flujo de trabajo {#task-in-a-workflow}

El uso de un elemento **[!UICONTROL Task]** en un flujo de trabajo de campaña permite definir dos situaciones en función de si la tarea se aprueba o no.

![Flujo de trabajo en el que una actividad de tarea lleva a la entrega de correo directo si se ha completado o a Esperar y volver si no se ha completado.](assets/mrm_task_in_workflow.png)

En los flujos de trabajo de campaña, la actividad **[!UICONTROL Task]** se encuentra en la pestaña **[!UICONTROL Flow control]**.

## Tipos de tarea {#types-of-task}

Al crear tareas a través de una campaña, puede crear tareas específicas. El tipo de tarea se define en la plantilla seleccionada.

![Lista de plantillas de tarea con plantillas de control, agrupación, creación de recursos de marketing, notificación y tareas estándar.](assets/s_ncs_user_task_select_template.png)

Se pueden programar las siguientes tareas:

* [Tareas de control](#control-tasks),
* [Tarea de agrupamiento](#grouping-task),
* [Tarea de agrupamiento](#grouping-task),
* [Tarea de notificación](#notification-task).

>[!NOTE]
>
>Las tareas **[!UICONTROL Control task]** y **[!UICONTROL Grouping]** se pueden crear **solo** a través del panel de control de campañas.\
>Se muestran en el mapa de tareas del operador al que se asignan. Consulte [Tareas de acceso](#accessing-tasks).

### Tareas de control {#control-tasks}

Una **[!UICONTROL Control task]** está vinculada a una aprobación de entrega: aprobación de destinatario, contenido, extracción de archivo, presupuesto o prueba.

![Controle el formulario de tareas con la lista de tipos de aprobación que muestra el destino, el contenido, el presupuesto, el archivo de extracción y la aprobación de la prueba.](assets/s_ncs_user_task_new_control.png)

Una vez creada, la tarea se agrega al panel de control de campañas.

![Panel de campañas con una flecha que señala a la nueva tarea de control en la lista de tareas, con Abrir, Aprobar y Rechazar.](assets/s_ncs_user_task_edit_from_board.png)

A continuación, puede editarla y especificar sus parámetros.

### Tarea de creación de recursos de marketing {#marketing-resource-creation-task}

Se puede utilizar una tarea de creación de recursos de marketing para administrar la creación y publicación de un recurso de marketing. Si administra un recurso a través de una tarea y no a través del propio recurso, puede:

* Controlar el proceso de creación de recursos mediante una campaña.
* Ver el proceso de creación de recursos en una programación.
* Gestionar el proceso de creación de recursos (recordatorios, notificaciones).
* Calcular y controlar los costes vinculados a la creación de recursos.
* Aprobar y publicar el recurso mediante la tarea (si la opción correspondiente está habilitada).

#### Interacción entre la tarea y su recurso vinculado {#interaction-between-the-task-and-its-linked-resource}

La tarea de creación de recursos de marketing interactúa con el recurso vinculado. Esto significa que:

* La programación de la creación de recursos y los costes vinculados se gestionan a través de la tarea.
* Los operadores pueden trabajar en el recurso con normalidad (descarga o carga, bloqueo y desbloqueo): esto no afecta a la tarea.
* La aprobación y la publicación de recursos se pueden realizar mediante la tarea: si la opción **[!UICONTROL Publish the marketing resource]** está habilitada, el recurso se aprueba y se publica automáticamente una vez finalizada la tarea. Si la opción no está habilitada, la tarea y el recurso no interactúan: la modificación de una no afecta al otro, y viceversa.

  Puede utilizar una serie de tareas vinculadas para definir un ciclo de aprobación completo. Compruebe la opción **[!UICONTROL Publish the marketing resource]** solo para la última tarea: todas las tareas deben haber terminado para que se publique el recurso. Además, al crear una tarea secundaria de recursos de marketing, el recurso se selecciona automáticamente en la tarea secundaria.

  * **Mediante el recurso**: si envía el recurso para su aprobación o lo aprueba, estas acciones no afectan a la tarea.
  * **Via the task**: si la opción **[!UICONTROL Publish the marketing resource]** está activada, el recurso se aprueba y se publica automáticamente una vez se haya finalizado la tarea (consulte más arriba). Si la opción no está activada, la tarea y el recurso no interactúan: la modificación de una no afecta al otro, y viceversa.

#### Configuración de una tarea de creación de recursos de marketing {#configuring-a-marketing-resource-creation-task}

La persona que revisa la tarea no es necesariamente la misma persona que controla el contenido definido en el recurso. Sin embargo, si la opción **[!UICONTROL Publish the marketing resource]** está activada (consulte a continuación), el revisor de la tarea tiene autorización para aprobar el contenido del recurso, ya que la tarea aprueba automáticamente el recurso (o, si no se ha definido ningún revisor, el administrador de tareas).

![Tarea de creación de recursos de mercadotecnia con el campo Recurso de mercadotecnia y Publicación del recurso de mercadotecnia seleccionado.](assets/mrm_task_asset_creation.png)

En el campo **[!UICONTROL Marketing resource]**, defina el recurso que desea administrar mediante esta tarea. Se puede:

* Seleccione un recurso existente: la lista desplegable ofrece todos los recursos con el estado **[!UICONTROL Being edited]**.
* Creación de un recurso: haga clic en el icono **[!UICONTROL Select the link]** y, a continuación, haga clic en el icono **[!UICONTROL Create]**.

La opción **[!UICONTROL Publish the marketing resource]** permite automatizar la publicación de recursos: una vez que la tarea pasa a estar **[!UICONTROL Finished]**, el estado del recurso cambia automáticamente a **[!UICONTROL Published]**, aunque no se haya enviado para aprobación ni se haya aprobado, incluso si el revisor que completa la tarea no es el definido en el recurso.

El botón **[!UICONTROL Publish the resource]** pasa a estar disponible y el revisor de publicación de recursos recibe un mensaje de correo electrónico de notificación para informarles de que está listo para publicarse. En la pestaña **[!UICONTROL Edit > Tracking]**, el revisor de tareas puede ver y publicar la tarea. Si se ha definido un flujo de trabajo de posprocesamiento de recursos, este se ejecuta en este momento.

![Pestaña Auditoría de recursos de marketing que muestra el diario de aprobaciones y publicaciones con entradas de Aprobación y Publicación.](assets/mrm_resource_audit_tab.png)

### Tarea de grupo {#grouping-task}

La tarea de tipo **[!UICONTROL Grouping task]** le permite agrupar varias tareas y sincronizar la gestión de su progreso y su aprobación.

Las tareas de agrupamiento no tienen costes ni recursos vinculados.

Todas las tareas agrupadas a una tarea de agrupación se pueden ver en su propio panel de control. Esto le permite filtrar la lista de tareas para mostrar solo las que le interesen.

Las tareas de agrupamiento incluyen un enlace que permite crear fácilmente una tarea agrupada.

Para crear una tarea agrupada basada en una tarea de agrupación, vaya al panel de control de campañas y haga clic en el nombre de la tarea de agrupación para mostrar su descripción y luego haga clic en **[!UICONTROL Add a task]**.

![Panel de campañas con la tarea de agrupación expandida y una flecha que señala al vínculo Agregar una tarea.](assets/mrm_task_grouped_create.png)

Sin embargo, si ya ha creado una tarea que desea vincular con una tarea de agrupación, puede hacerlo mediante el campo **[!UICONTROL Linked to]** del cuadro **[!UICONTROL Properties]**.

![Ventana de propiedades de la tarea con el campo Vinculado a establecido en otra tarea en Definir vínculos entre tareas.](assets/s_ncs_user_task_group_with.png)

### Tarea de notificación {#notification-task}

Las tareas de notificación permiten programar envíos de correo electrónico (a un operador, un grupo de operadores, un proveedor de servicios, etc.). Esto permite programar recordatorios, por ejemplo para notificar a alguien que una campaña finaliza pronto o para enviar documentos antes de que una campaña comience, de manera que los operadores puedan prepararse. Esto significa que puede realizar un seguimiento de las comunicaciones dentro de la campaña o el programa y prestar especial atención a las acciones realizadas.

#### Ciclo de vida {#life-cycle}

Las tareas de notificación no requieren aprobación. Esto significa que su ciclo de vida es más sencillo que el de una tarea estándar:

![Ciclo de vida de la tarea de notificación: programada hasta la fecha de inicio cuando se envía el correo electrónico, en curso y luego finalizada en la fecha de finalización.](assets/mrm_task_notif_lifecycle.png)

Una tarea de notificación puede tener los siguientes estados:

* **[!UICONTROL Scheduled]** hasta que se envíe el correo electrónico
* **[!UICONTROL In progress]** una vez enviado el mensaje de correo electrónico y hasta que se alcance la fecha de finalización
* **[!UICONTROL Finished]** una vez que se alcanza la fecha de finalización.

#### Configuración {#configuration}

![Formulario de tarea de notificación con plantilla, etiqueta, fechas de inicio y finalización asignadas y la descripción de la tarea.](assets/mrm_task_notif_dashboard.png)

Durante la creación, se deben introducir los siguientes elementos en la tarea:

* **[!UICONTROL Assigned to]**: el operador o el grupo de operadores que recibirá el correo electrónico. Si asigna la tarea una vez enviado el correo electrónico, este no se envía al operador nuevo (para esto, debe volver a ejecutar la tarea y cambiar su fecha de inicio).
* **Fecha de inicio de la tarea**: fecha en la que se envía el mensaje de correo electrónico de notificación. Esta fecha debe ser futura en el momento de la registrar la tarea.
* **Task end date**: fecha en la que el estado de la tarea cambia a **[!UICONTROL Finished]**. De forma predeterminada, la fecha de finalización es idéntica a la fecha de inicio. Sin embargo, la asignación de una duración a la tarea permite simbolizar la cantidad de tiempo que el operador debe invertir en la programación, si fuera necesario.
* **[!UICONTROL Description]**: el texto introducido aquí aparecerá en el cuerpo del mensaje de correo electrónico de notificación.

  ![Resumen de la tarea de notificación que muestra el estado programado, el tipo de notificación, el usuario asignado, la campaña y el texto de descripción.](assets/mrm_task_notif_dashboard_msg.png)

Puede agregar un archivo adjunto a la tarea y al correo electrónico de notificación. Para ello, haga clic en el icono **[!UICONTROL Documents]** de la barra de herramientas en la esquina superior derecha.

## Ciclo de vida {#life-cycle-1}

### Vínculos entre tareas {#links-between-tasks}

El botón **[!UICONTROL Properties]** de cada tarea permite definir los enlaces entre las tareas de una campaña. Puede dividir tareas en subtareas utilizando una tarea de agrupación (consulte [Tareas vinculadas](#linked-tasks)) o definir dependencias entre las tareas (véase [Tareas de agrupamiento](#grouping-tasks)).

#### Tareas vinculadas {#linked-tasks}

Utilice el campo **[!UICONTROL Linked task]** para asociar tareas con una tarea de agrupación. Consulte [Tipos de tareas](#types-of-task).

En el ejemplo siguiente, la aprobación de destinatarios se divide en cuatro subtareas.

![Lista de tareas de campaña con la tarea Actualizar estilos, una tarea de validación de destino y cuatro subtareas vinculadas.](assets/s_ncs_user_task_linked_tasks.png)

Cada subtarea es una tarea estándar vinculada a la tarea principal.

![Formulario de tarea con una flecha que señala al campo Depende de establecido en la tarea principal de validación de destino.](assets/s_ncs_user_task_depends_on.png)

#### Tareas de grupo {#grouping-tasks}

Utilice el campo **[!UICONTROL Grouped to]** para hacer que la ejecución de una tarea dependa de la ejecución de otra tarea.

![Ventana de propiedades de la tarea con el campo Vinculado a establecido en otra tarea en Definir vínculos entre tareas.](assets/s_ncs_user_task_group_with.png)

La dependencia entre tareas se representa mediante flechas en el panel de control de campañas.

![Lista de tareas de campaña con flechas que muestran dos tareas secundarias que dependen de la tarea de validación de destino.](assets/s_ncs_user_task_dependencies_from_board.png)

En el caso de las tareas agrupadas, Adobe Campaign asigna automáticamente la fecha de finalización de la tarea principal a la tarea secundaria como fecha de inicio. Por ejemplo, si una tarea **Crear invitación** finaliza el 15 de octubre a las 15:30, la tarea secundaria **Enviar correo electrónico de invitación** comenzará el 15 de octubre a las 15:30.

Además, si pospone el final de una tarea principal, algunas de sus tareas secundarias podrían verse afectadas: estas son las tareas secundarias cuyo estado es **[!UICONTROL Scheduled]** y cuya fecha de inicio es anterior a la nueva fecha de finalización de la tarea principal. La duración de la tarea sigue siendo la misma. Si la fecha de inicio de una tarea secundaria es posterior a la nueva fecha de finalización de la tarea principal, la tarea secundaria no se ve afectada.

**Ejemplo**

Una tarea principal programada para finalizar el 9 de octubre a las 5 p. m. tiene dos tareas secundarias, la tarea A y la tarea B. La tarea A está programada para empezar el 10 de octubre a las 2 p. m. y la tarea B está programada para el 12 de octubre a las 8 a. m.

Posponemos la tarea principal: ahora termina el 11 de octubre a la 1 p. m. Solo se pospone la tarea A, que comienza el 11 de octubre a la 1 p. m.

![Se pospuso la vista anterior y posterior de una tarea principal, lo que mueve el inicio de la tarea secundaria A pero no de la tarea secundaria B.](assets/mrm_task_parent_postpones_child.png)

### Estado de ejecución de una tarea {#execution-status-of-a-task}

Los estados de tareas pueden verse en el mapa de tareas. El estado de ejecución de una tarea se actualiza automáticamente según las acciones del operador.

Una tarea puede ser: **[!UICONTROL Scheduled]**, **[!UICONTROL In progress]**, **[!UICONTROL Finished]**, **[!UICONTROL Canceled]**, **[!UICONTROL Pending approval]** o **[!UICONTROL Rejected]**.

* Cuando se crea una tarea, aparece como **[!UICONTROL Scheduled]** si la fecha de inicio es futura. Mantiene este estado hasta que se llega a su fecha de inicio.
* Una vez iniciada, la tarea está **[!UICONTROL In progress]**. Cuando la persona a cargo de la tarea cierra dicha tarea, esta cambia a **[!UICONTROL Finished]**.
* Si se ha definido un revisor, la tarea pasa a estar **[!UICONTROL Pending approval]** una vez que la persona a cargo se encargue de cerrarla y hasta que el revisor la apruebe. Si el revisor la rechaza, la tarea pasa a estar **[!UICONTROL Rejected]**.
* La persona responsable puede cancelar una tarea a través del panel de control o mediante el **[!UICONTROL Task map]** haciendo clic en el botón **[!UICONTROL Cancel]**.
* Para programar una tarea, escriba una fecha de inicio futura. A continuación, puede enviar una primera notificación a los operadores de Adobe Campaign implicados en realización de la tarea. Consulte [Ciclo de vida completo de la tarea](#complete-task-life-cycle).

>[!NOTE]
>
>* El estado de la tarea se actualiza automáticamente.
>* Incluso si el periodo de validez ha terminado, las tareas que no se hayan cerrado aparecen en la lista de tareas en curso. Una advertencia notifica a los operadores de que la tarea está atrasada.
>

### Estado de progreso de una tarea {#progress-status-of-a-task}

Además del estado de ejecución, una tarea puede asociarse con un estado de progreso: **[!UICONTROL Late]**, **[!UICONTROL To approve]**, **[!UICONTROL To do today]** o **[!UICONTROL To do this week]**. Esta información se introduce automáticamente según la programación de tareas.

Puede filtrar la lista de tareas por estado de progreso o del proceso.

Para obtener más información, consulte [Acceder a tareas](#accessing-tasks).

### Ciclo de vida completo de la tarea {#complete-task-life-cycle}

A continuación, se muestran las fases del ciclo de vida completo de una tarea para el que la persona a cargo ha definido participantes y revisores.

1. La persona a cargo crea la tarea e introduce los distintos campos. Para más información, consulte [Crear una tarea nueva](#creating-a-new-task).

   Al crear y editar una tarea **programada en el futuro** (siempre que no se alcance la fecha de inicio de la tarea), es posible enviar una notificación a los participantes y a los administradores para que sepan que se ha programado una nueva tarea.

   ![Preguntar si desea enviar una notificación inicial para la tarea programada, con una flecha que señala al número &#x200B;](assets/s_ncs_user_task_planed_send_message.png)

   Para enviar esta primera notificación, haga clic en **[!UICONTROL Yes]**. Esta notificación le informa sobre la siguiente tarea e incluye detalles sobre el contenido y el número de días restantes hasta su fecha límite.

   Cuando se crea una tarea y se reserva para el futuro, su estado es **[!UICONTROL Scheduled]**.

1. En la fecha de inicio de la tarea, la persona responsable y los participantes reciben una notificación que les informa de que la tarea se ha iniciado. Su estado cambia a **[!UICONTROL In progress]**.
1. Después de completar la sección asignada a ellos, los participantes pueden aprobar la tarea, ya sea:

   * mediante el correo electrónico de notificación.
   * a través de la consola del cliente o de la interfaz web, en el panel de tareas.

     ![Resumen de la tarea con los botones Realizar la tarea y Rechazar para que un participante apruebe la tarea.](assets/s_ncs_user_task_start_rea.png)

1. Cada vez que un participante aprueba un trabajo, se actualiza el estado de progreso de la tarea.

   ![Acción en el cuadro de diálogo de la tarea con un comentario y botón Realizar tarea, seguido de progreso actualizado a 34 por ciento.](assets/s_ncs_user_task_percentage_done_op.png)

1. El revisor recibe un correo electrónico de notificación que le informa de que el operador ha finalizado la sección asignada.

   Puede seguir el progreso en el panel de control de tareas.

   ![Panel de tareas que muestra un progreso del 34 por ciento y una flecha que señala a la aprobación ya dada por un participante.](assets/s_ncs_user_task_follow_from_dashboard.png)

1. Una vez que la persona a cargo de la tarea decide que esta se ha completado, puede cerrarla con el enlace incluido en el mensaje de correo electrónico de notificación enviado cuando se inició la tarea, la consola del cliente o la interfaz.

   ![Botón Finalizar resumen de tarea que lleva al cuadro de diálogo Acción en la tarea con un comentario y al botón Finalizar la tarea.](assets/s_ncs_user_task_console_ressource_validation.png)

   >[!NOTE]
   >
   >La persona a cargo de una tarea puede cerrarla en cualquier momento, incluso si faltan aprobaciones. El estado de progreso cambia a 100 % de forma automática.

1. El estado de la tarea cambia a **[!UICONTROL To approve]** y se envía una notificación al revisor.

   Este aprueba la tarea por medio del correo electrónico de notificación, la consola del cliente o la interfaz web.

   Puede actuar a través del panel de control de campañas:

   ![Panel de campañas con la tarea pendiente de aprobación seleccionada y una flecha que señala al botón Aprobar.](assets/s_ncs_user_task_console_validation.png)

   También puede utilizar el botón de aprobación de tareas:

   ![Resumen de la tarea con estado Pendiente, progreso del 100 por ciento y el botón Aprobar la tarea.](assets/s_ncs_user_task__validation.png)

   >[!NOTE]
   >
   >El estado de la tarea solo cambiará a **[!UICONTROL To approve]** si ha habilitado la opción **[!UICONTROL Enable task validation]** en la ventana **[!UICONTROL Resources]** de la tarea.\
   >Si el revisor rechaza la tarea, su estado cambia a **[!UICONTROL Rejected]** y el ciclo de vida de la tarea se reinicia automáticamente.

1. El estado de la tarea cambia a **[!UICONTROL Finished]**. Se envía una notificación a todos los implicados.

   >[!NOTE]
   >
   >Una vez finalizada la tarea, la persona a cargo puede reiniciar el ciclo de vida. Para ello, abra la tarea y haga clic en el enlace **[!UICONTROL Reset task to execute it again...]** en la parte inferior del panel de control.
