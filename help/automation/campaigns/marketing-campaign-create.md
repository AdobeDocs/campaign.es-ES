---
product: campaign
title: Creación de campañas de marketing
description: Obtenga información sobre cómo crear y ejecutar campañas de marketing
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 43%
---
# Creación de programas y campañas{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear la jerarquía de planes y programas, a crear una campaña y a usar el panel de campañas para que pueda administrar y organizar acciones de marketing.

>[!ENDSHADEBOX]

Los componentes de orquestación de campaña se encuentran en la pestaña **[!UICONTROL Campaigns]**: aquí puede ver una descripción general de los programas y campañas de marketing, y sus elementos asociados.

Un programa de marketing consta de campañas, que están formadas por envíos, recursos, etc. Toda la información sobre las entregas, los presupuestos, los revisores y los documentos vinculados se agrupa en la campaña.

![Página de inicio de campañas con la lista de campañas de marketing, el botón Crear y el menú de calendario de campañas](assets/campaigns-create-from-home.png)

![Icono de reproducción del vídeo sobre programas y campañas](assets/do-not-localize/how-to-video.png) [Descubre programas y campañas en vídeo](#video)

## Trabajar con programas y planes{#work-with-plan-and-program}

### Creación de la jerarquía de planes y programas {#create-plan-and-program}

Cada campaña pertenece a un programa que, a su vez, pertenece a un plan. Todos los planes, programas y campañas están disponibles a través del menú **[!UICONTROL Campaign calendar]** en la pestaña **Campañas**.

Antes de empezar a crear campañas y envíos, configure la jerarquía de carpetas para planes y programas de marketing.

1. Haga clic en el icono **Explorer** en la página principal.
1. Haga clic con el botón derecho en la carpeta en la que desee crear su plan.
1. Seleccione **Add new folder > Campaign Management > Plan**.

   ![Agregar nuevo menú de carpeta en el Explorador, con Campaign Management > Plan seleccionado](assets/create-new-plan-folder.png)

1. Cambie el nombre del plan.
1. Haga clic con el botón derecho en el plan recién creado y seleccione **Properties...**
1. En la pestaña **General**, modifique el **Internal name** para evitar duplicados durante las exportaciones de paquetes.

   ![Cuadro de diálogo Propiedades de carpeta, ficha General, con los campos Etiqueta y Nombre interno y el botón Guardar](assets/plan-properties.png)

1. Haga clic en **Save**.
1. Haga clic con el botón derecho del ratón en el plan recién creado y seleccione **Create a new “Program” folder**.

   ![Haga clic con el botón derecho en el menú de la carpeta de plan con la opción Crear una nueva carpeta &#39;Programa&#39; seleccionada](assets/program-folder.png)

1. Repita los pasos anteriores para cambiar el nombre de la nueva carpeta del programa y su nombre interno.


### Configuración de un programa {#edit-a-program}

Al editar un programa, utilice las pestañas que se describen a continuación para explorarlo y configurarlo.

* La ficha **Programar** muestra el calendario de programas de un mes, una semana o un día, en función de la ficha en la que haga clic en el encabezado del calendario. Puede crear una campaña, un programa o una tarea desde esta página. [Más información](#campaign-calendar)

* La pestaña **Editar** permite personalizar el programa: nombre, fechas de inicio y finalización, presupuesto, documentos vinculados, etc.

  ![Ficha Editar programa con Etiqueta, Nombre interno, Fechas del horario, Presupuesto relacionado y Objetivos](assets/new-program-edit-tab.png)

## Trabajo con campañas{#work-with-campaigns}

### Creación de una campaña {#create-a-campaign}

Puede crear una campaña a través de la lista de campañas. Para mostrar esta vista, seleccione el menú **[!UICONTROL Campaigns]** en el panel **[!UICONTROL Campaigns]** y haga clic en **[!UICONTROL Create]**.

El campo **[!UICONTROL Program]** permite seleccionar el programa al que se asocia la campaña. Esta información es obligatoria.

![Cuadro de diálogo de nueva campaña de marketing con los campos Plantilla, Etiqueta y Programa y el botón Aceptar](assets/new-campaign-settings.png)

Las campañas también se pueden crear mediante desde el calendario de campañas o programas. [Más información](#campaign-calendar)

En la ventana de creación de campaña, seleccione la plantilla de campaña y añada un nombre y una descripción de la campaña. También puede especificar las fechas de inicio y finalización de la campaña.

Haga clic en **[!UICONTROL OK]** para crear la campaña. Se añade a la programación y a la lista de campañas.

Luego puede editar la campaña que acaba de crear y definir sus parámetros. Para abrir y configurar esta campaña, puede:

1. Examine el calendario de campañas, seleccione la campaña que desee visualizar y luego haga clic en el vínculo **[!UICONTROL Open]**.
1. Examine la pestaña **[!UICONTROL Schedule]** del programa, seleccione la campaña y ábrala.
1. Examine la lista de campañas y haga clic en el nombre de la campaña que desea editar.

Todas estas acciones le llevan al panel de campañas.

![Panel de campañas con el menú de Aprobación en una entrega que ofrece Aprobar contenido y Aprobar direccionamiento](assets/campaigns-dashboard-approve.png)

Acceda a las siguientes secciones para aprender a configurar la campaña:

* [Agregar envíos](marketing-campaign-deliveries.md)
* [Administración de recursos y documentos](marketing-campaign-assets.md)
* [Creación de la audiencia objetivo](marketing-campaign-target.md)
* [Configuración del proceso de aprobación](marketing-campaign-approval.md)
* [Administración de saldos y presupuestos](providers-stocks-and-budgets.md)


### Editar configuración de campaña {#campaign-settings}

Las campañas se crean mediante plantillas de campaña. Puede configurar plantillas reutilizables para las que algunas opciones están seleccionadas y otras configuraciones ya están guardadas.

Para cada campaña, están disponibles las siguientes capacidades:

* Documentos y recursos de referencia: puede asociar documentos a la campaña (resumen, informe, imágenes, etc.). Se admiten todos los formatos de documento. [Más información](marketing-campaign-deliveries.md).
* Definir costes: para cada campaña, Adobe Campaign permite definir las entradas de coste y las estructuras de cálculo de costes que se pueden utilizar al crear la campaña de marketing. Por ejemplo: costos de impresión, uso de una agencia externa, alquiler de salas, etc. [Más información](providers-stocks-and-budgets.md#define-cost-categories).
* Definir objetivos: puede definir objetivos cuantificables para una campaña, por ejemplo: número de suscriptores, volumen comercial, etc. Esta información se utiliza posteriormente en los informes de campaña.
* Administrar direcciones semilla y grupos de control. [Más información](marketing-campaign-deliveries.md).
* Manage approvals: puede seleccionar los tratamientos que desea aprobar y, si es necesario, seleccionar los operadores o grupos de operadores revisores. [Más información](marketing-campaign-approval.md#review-and-approve-deliveries).

>[!NOTE]
>
>Para acceder y actualizar la configuración de la campaña, vaya al vínculo **[!UICONTROL Advanced campaign parameters...]** en la pestaña **[!UICONTROL Edit]**.

### Supervisión de una campaña {#monitor-a-campaign}

Para cada campaña, los trabajos, recursos y envíos están centralizados en un panel. Esta interfaz le permite administrar y organizar acciones de marketing.

Con Adobe Campaign, puede configurar procesos de colaboración para la creación y aprobación de los distintos pasos de las campañas: aprobación del presupuesto, objetivo, contenido, etc. Esta orquestación se detalla en [Configurar y administrar el proceso de aprobación](marketing-campaign-approval.md).

![Panel de envío del panel de campañas con el menú de aprobación, el contenido y el estado de segmentación](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>Los componentes disponibles en una campaña dependen de su plantilla. La configuración de la plantilla de campaña se presenta en [Crear y configurar plantillas de campaña](marketing-campaign-templates.md#campaign-templates).

Una vez completada la campaña, utilice el vínculo **[!UICONTROL Reports]** para acceder a los informes de campaña.

![La pestaña Informes del panel de campañas enumera informes de campañas como Gastos de campaña y Resumen de entregas](assets/campaigns-reports-dashboard.png)

## Calendario de Campaign {#campaign-calendar}

El calendario de campañas muestra todos los programas, planes, campañas y envíos.

Para editar un plan, programa, campaña o entrega, busque su nombre en el calendario y luego use el vínculo **[!UICONTROL Open]**. A continuación se muestra en una nueva pestaña, como se muestra a continuación:

![Calendario de campaña con una ventana emergente que muestra el vínculo Abrir, la programación y el estado](assets/campaign-calendar.png)

Puede filtrar la información que se muestra en el calendario de campañas. Para ello, haga clic en el vínculo **[!UICONTROL Filter]** y seleccione los criterios de filtrado.

![Vínculo del filtro de calendario de Campaign que amplía las opciones de filtro para campañas, envíos, tareas y programas](assets/campaign_planning_filter.png)

>[!NOTE]
>
>Cuando filtra una fecha, se muestran todas las campañas con una fecha de inicio posterior a la fecha especificada o con una fecha de finalización anterior a la fecha especificada. Las fechas se seleccionan utilizando los calendarios a la derecha de cada campo.

También puede utilizar el campo **[!UICONTROL Search]** para filtrar los elementos mostrados.

Los iconos vinculados a cada elemento permiten ver su estado: terminado, en curso, en edición, etc.

Para filtrar las campañas que desea mostrar, haga clic en el vínculo **[!UICONTROL Filter]** y seleccione el estado de las campañas que desee mostrar.

![El calendario de Campaign se filtra con los estados de lista desplegable de tareas tales como: En edición, Iniciado y Finalizado](assets/calendar-filter-options.png)

A medida que navega por el calendario, también puede crear un programa o una campaña.

![Ficha Programación del programa con la oferta de menú Agregar un programa y Agregar una campaña](assets/campaign-create-from-calendar.png)

Cuando crea una campaña a través de la pestaña **[!UICONTROL Schedule]** de un programa, la campaña se relaciona automáticamente con el programa correspondiente. El campo **[!UICONTROL Program]** está oculto en este caso.


## Uso de la interfaz web {#use-the-web-interface-}

Puede acceder a las pantallas de la consola del cliente de Adobe Campaign a través de un explorador de Internet para ver todas las campañas y envíos, así como informes e información sobre los perfiles de la base de datos. Este acceso no permite la creación de registros. Según los derechos de los operadores, puede ver o actuar en los datos de la base de datos. Por ejemplo: puede aprobar el contenido de las campañas y su segmentación, reiniciar o detener una entrega, etc.

1. Inicie sesión a través de https://`<your instance>:<port>/view/home`.
1. Utilice los menús para acceder a las descripciones generales.

   ![Lista de campañas de marketing en la interfaz web con el estado de campaña y el menú Acciones](assets/web-access-campaigns.png)

Además de desplazarse por las campañas y verlas, puede realizar estos tipos de tareas:

* Monitorización de la actividad en una instancia
* Participar en los procesos de validación, por ejemplo, aprobar o rechazar un contenido de entrega
* Realizar otras acciones rápidas como, por ejemplo, pausar un flujo de trabajo
* Acceder a todas las funciones de creación de informes
* Participar en debates en foros

Esta tabla resume las acciones que se pueden realizar en las campañas desde un explorador:

| Página  | Acción |
| --- | --- |
| Lista de campañas, envíos, ofertas, etc. | Eliminar un elemento de lista |
| Campaña | Cancelar una campaña |
| Entrega | Aprobar el contenido de entrega y el destino<br/>Enviar el contenido de la entrega<br/>Confirmar una entrega<br/>Pausar y detener un envío |
| Aplicación web | Crear una aplicación web<br/>Editar el contenido y las propiedades de la aplicación<br/>Guardar el contenido de la aplicación como una plantilla<br/>Publicar la aplicación |
| Oferta | Aprobar el contenido de la oferta y los requisitos<br/>Desactivación de una oferta en línea |
| Tarea | Finalizar una tarea<br/>Cancelar una tarea |
| Recursos de marketing | Aprobar un recurso<br/>Bloqueo y desbloqueo de un recurso |
| Paquete de campañas | Enviar un paquete para su aprobación<br/>Aprobar o rechazar un paquete<br/>Cancelar un paquete |
| Pedido de la campaña | Crear un pedido<br/>Aceptar o rechazar un pedido |
| Stock | Eliminar una línea de stock |
| Simulación de oferta | Inicio y parada de una simulación |
| Flujo de trabajo de direccionamiento | Iniciar, pausar y detener un flujo de trabajo |
| Informe | Guardar los datos actuales en el historial de informes |
| Foro | Agregar una conversación<br/>Responder a un mensaje en una conversación<br/>Siga la conversación y cancele la suscripción |

### Administración de aprobaciones

Las aprobaciones de un destinatario o de un contenido de envío se pueden llevar a cabo mediante el acceso a la web.

![Cuadro de diálogo Acción en la entrega en la interfaz web con las opciones Aceptar y Rechazar y un campo Comentario](assets/web-access-approval.png)

También puede utilizar el vínculo incluido en los mensajes de notificación. Para obtener más información, consulte [Revisar y aprobar envíos](marketing-campaign-approval.md#review-and-approve-deliveries).


## Tutorial en vídeo {#video}

Este vídeo muestra cómo crear planes, programas y campañas de marketing.

>[!VIDEO](https://video.tv.adobe.com/v/3449899?captions=spa&quality=12)
