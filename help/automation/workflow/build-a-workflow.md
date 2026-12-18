---
product: campaign
title: Creación de un flujo de trabajo
description: Descubra cómo generar un flujo de trabajo
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a6003fdb-1035-4b80-8831-73f30a0b4fb2
TQID: https://experienceleague.adobe.com/EzHUErLy7-OcfF0lxH4UHXm1N1HYGt6kP9Io1LIyJi4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1041'
ht-degree: 63%
---
# Creación de un flujo de trabajo {#build-a-workflow}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un flujo de trabajo, agregar y vincular actividades, configurar actividades con comentarios y duplicar flujos de trabajo para evitar los conflictos y errores a los que podría provocar copiar y pegar actividades entre flujos de trabajo.

>[!ENDSHADEBOX]

## Cree un nuevo flujo de trabajo {#create-a-new-workflow}

El flujo de trabajo de creación depende del tipo de flujos de trabajo. Se puede:

* Cree [flujos de trabajo de destino](#targeting-workflows) desde el nodo **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]** del explorador o desde la pestaña **[!UICONTROL Profiles and Targets]** de la página principal, a través de la subpestaña **[!UICONTROL Targeting workflows]**.

  ![Lista de flujos de trabajo de destino en la ficha Perfiles y destinos con el botón Crear resaltado](assets/create-targeting-wf.png)

* Crear [flujos de trabajo de campaña](#campaign-workflows) desde la ficha **[!UICONTROL Targeting and workflows]** de una campaña

* Cree [flujos de trabajo técnicos](#technical-workflows) desde el nodo **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** del explorador. La práctica recomendada es crear una carpeta de flujo de trabajo específica para guardar los flujos de trabajo técnicos.

Haga clic en el botón **[!UICONTROL New]** situado sobre la lista de flujos de trabajo.

![Lista de flujos de trabajo de destino con el botón Nuevo resaltado encima de la lista](assets/create_a_wf_icon.png)

Introduzca una etiqueta y haga clic en **[!UICONTROL Save]**.

## Adición y vinculación de actividades {#add-and-link-activities}

A continuación debe definir las distintas actividades y vincularlas todas en el diagrama. En esta fase de la configuración, podemos ver la etiqueta del diagrama y el estado del flujo de trabajo (edición en curso). La sección inferior de la ventana se utiliza para editar solo el diagrama. Contiene una barra de herramientas, una paleta de actividades (a la izquierda) y el diagrama (a la derecha).

![Editor de flujo de trabajo con etiqueta, estado en proceso de edición, barra de herramientas, paleta de actividades y área de diagrama vacía](assets/new-workflow-2.png)

>[!NOTE]
>
>Si no se muestra la paleta, haga clic en el primer botón de la barra de herramientas del flujo de trabajo para mostrarla.

Las actividades se agrupan por categorías en las diferentes pestañas de la paleta. Las pestañas y actividades disponibles pueden variar según el tipo de flujo de trabajo (técnico, de objetivos o flujo de trabajo de la campaña).

* La primera pestaña contiene actividades de establecimiento de objetivos y de manipulación de datos. Estas actividades se detallan en [Actividades de establecimiento de objetivos](targeting-activities.md).
* La segunda pestaña contiene las actividades de planificación, que se utilizan principalmente para coordinar otras actividades. Estas actividades se detallan en [Actividades de control de flujos](flow-control-activities.md).
* La tercera pestaña contiene herramientas y acciones que se pueden utilizar en el flujo de trabajo. Estas actividades se detallan en [Actividades de acción](action-activities.md).
* La cuarta pestaña contiene actividades que dependen de un evento determinado, como la recepción de un correo electrónico o la llegada de un archivo en un servidor. Estas actividades se detallan en [Actividades de eventos](event-activities.md).

Creación del diagrama

1. Añada una actividad seleccionándola en la paleta y moviéndola al diagrama mediante una operación de arrastrar y soltar.

   En el diagrama, añada una actividad **Start** y luego una actividad **Delivery**.

   ![Diagrama con una actividad de inicio y una actividad de entrega soltadas](assets/new-workflow-3.png)

1. Para vincular las actividades, arrastre la transición de la actividad **Start** y suéltela sobre la actividad **Delivery**.

   ![Actividad de inicio vinculada por una transición a la actividad de entrega](assets/new-workflow-4.png)

   Puede enlazar automáticamente una actividad a la anterior colocando la nueva actividad al final de la transición.

1. Añada las actividades que necesita y vincúlelas como se muestra en el diagrama siguiente.

   ![Diagrama de flujo de trabajo que vincula las transiciones Inicio, Entrega, Aprobación, Control de entrega y Fin con Sí y No](assets/new-workflow-5.png)

>[!CAUTION]
>
>Puede copiar y pegar actividades en un mismo flujo de trabajo. Sin embargo, no se recomienda copiar y pegar actividades en diferentes flujos de trabajo. Algunas configuraciones asociadas a actividades como Deliveries y Scheduler podrían provocar conflictos y errores al ejecutar el flujo de trabajo de destino. En su lugar, le recomendamos que **duplique** los flujos de trabajo. Para obtener más información, consulte [Duplicación de flujos de trabajo](#duplicate-workflows).

Puede cambiar la visualización y el diseño del gráfico mediante los siguientes elementos:

* **Uso de la barra de herramientas**

  La barra de herramientas de edición del diagrama le permite acceder a las funciones de diseño y ejecución del flujo de trabajo.

  ![Barra de herramientas de edición de diagrama resaltada encima de un flujo de trabajo con consultas, unión, deduplicación, división y envíos](assets/wf-toolbar.png)

  Esto le permite adaptar el diseño de la herramienta de edición: visualización de la paleta y descripción general, tamaño y alineación de los objetos gráficos.

  ![Grupos de barras de herramientas: visualización y diseño, seguimiento y ejecución, además del botón Propiedades](assets/s_user_segmentation_toolbar.png)

  Los iconos relacionados con el progreso y la visualización de registros se describen en estas secciones:

  * [Mostrar progreso](monitor-workflow-execution.md#displaying-progress)
  * [Mostrar registros](monitor-workflow-execution.md#displaying-logs)

* **Alineación de objetos**

  Para alinear los iconos, selecciónelos y haga clic en el icono **[!UICONTROL Align vertically]** o **[!UICONTROL Align horizontally]**.

  Utilice la tecla **Ctrl** para seleccionar varias actividades separadas o para anular la selección de una o varias actividades. Haga clic en el fondo del diagrama para anular la selección de todo.

* **Gestión de imágenes**

  Puede personalizar la imagen de fondo del diagrama, así como las relacionadas con las distintas actividades. Consulte [Cambio de imágenes de actividad](change-activity-images.md).

## Configuración de actividades {#configure-activities}

Haga doble clic en una actividad para configurarla o haga clic con el botón derecho y seleccione **[!UICONTROL Open...]**

>[!NOTE]
>
>Las actividades de flujo de trabajo de Campaign se detallan en [Acerca de las actividades de flujo de trabajo](activities.md).

La primera pestaña contiene la configuración básica. La pestaña **[!UICONTROL Advanced]** contiene los parámetros adicionales, que se utilizan principalmente para definir el comportamiento cuando se encuentra un error para especificar la duración de la ejecución de una actividad y para introducir una secuencia de comandos de inicialización.

Para comprender mejor las actividades y mejorar la legibilidad del flujo de trabajo, se pueden introducir comentarios en las actividades.

![Ficha de actividad de consulta avanzada con un comentario introducido en el campo Comentario](assets/example1-comment.png)

Estos comentarios se muestran automáticamente cuando los operadores se desplazan por la actividad.

![Texto de comentario mostrado en una información del objeto cuando el puntero se encuentra sobre la actividad Dividir en el diagrama](assets/example2-comment.png)


## Plantillas de flujo de trabajo {#workflow-templates}

Las plantillas de flujo de trabajo contienen la configuración general de las propiedades y posiblemente diversas actividades concatenadas dentro de un diagrama. Esta configuración se puede reutilizar para crear nuevos flujos de trabajo que contengan un determinado número de elementos preconfigurados

Puede crear nuevas plantillas de flujo de trabajo basadas en plantillas existentes o cambiar un flujo de trabajo en una plantilla directamente.

Las plantillas de flujo de trabajo se almacenan en el nodo **[!UICONTROL Resources > Templates > Workflow templates]** del Explorador.

Además de las propiedades habituales del flujo de trabajo, las propiedades de la plantilla permiten especificar el archivo de ejecución para los flujos de trabajo creados en función de esta plantilla.

![Pestaña General de propiedades del flujo de trabajo con el selector de carpeta de ejecución abierto en la carpeta Flujos de trabajo](assets/wf-template-properties.png)

## Duplicación de flujos de trabajo {#duplicate-workflows}

Se pueden duplicar diferentes tipos de flujos de trabajo. Una vez duplicados, las modificaciones del flujo de trabajo no se transfieren a la copia del flujo de trabajo.

Adobe recomienda duplicar un flujo de trabajo en lugar de realizar una copia o pegado de las actividades. Cuando se copia una actividad, se conserva toda su configuración. Para las actividades de canal, el objeto de envío asociado a la actividad también se copia, lo que puede dar lugar a problemas importantes.

1. Haga clic con el botón derecho en un flujo de trabajo.
1. Haga clic en **Duplicate**.

   ![Lista de flujos de trabajo con el menú contextual abierto y la opción Duplicar resaltada](assets/duplicate-workflows.png)

1. En la ventana de flujo de trabajo, cambie la etiqueta de flujo de trabajo.
1. Haga clic en **Save**.

