---
product: campaign
title: Creación de una página de destino
description: Creación de una página de destino
feature: Landing Pages
version: Campaign v8, Campaign Classic v7
exl-id: 71c737c2-b0d6-4ae8-a5df-28a08dff82d7
TQID: 'https://experienceleague.adobe.com/-IwRJsJKykm7pbLwdlXjLa1YP3TuJX2zvbrJGd2zLto'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1082'
ht-degree: 66%
---
# Creación de una página de destino{#creating-a-landing-page}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una aplicación web de página de aterrizaje en la consola de Adobe Campaign, cargar plantillas de HTML, vincular campos de formulario a campos de base de datos y publicar el contenido para poder guardar la información proporcionada.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Para los casos de uso más comunes, cree sus páginas de destino en la interfaz de usuario de Campaign Web, donde podrá diseñarlas y publicarlas fácilmente. Las páginas de aterrizaje creadas en la consola del cliente, tal como se describe en esta sección, ofrecen más configuraciones y cubren casos de uso más avanzados.
>
>[Obtenga más información acerca de las páginas de destino en la interfaz de usuario web de Campaign](https://experienceleague.adobe.com/en/docs/campaign-web/v8/landing-pages/get-started-lp){target="_blank"}



## Acerca de la creación de páginas de destino {#about-landing-pages-creation}

Este ejemplo de uso muestra el uso del editor digital para crear una página de destino desde la consola de Adobe Campaign.

Antes de empezar a configurar la página de destino en Adobe Campaign, asegúrese de tener **una o más plantillas** para representar las páginas HTML.

El objetivo principal de este ejemplo de uso es hacer que los campos de formulario de la página de destino se correspondan con los campos internos de Adobe Campaign mediante las funciones del DCE.

## Creación de la página de destino {#creating-the-landing-page}

Para crear una nueva aplicación web de tipo página de destino, siga estos pasos:

1. Vaya a la ficha **[!UICONTROL Campaigns]**, haga clic en el vínculo **[!UICONTROL Web application]** y, a continuación, haga clic en el botón **[!UICONTROL Create]**.
1. Seleccione la plantilla **[!UICONTROL New landing page]**, introduzca una etiqueta y luego haga clic en **[!UICONTROL Save]**.

   ![Cuadro de diálogo Nueva aplicación web con la plantilla Nueva página de aterrizaje, una etiqueta y la carpeta Aplicaciones web](assets/dce_uc1_newlandingpage.png)

1. Haga clic en la pestaña **[!UICONTROL Edit]**.
1. Elimine la actividad **End**.
1. Añada una actividad **[!UICONTROL Page]** después de la actividad **[!UICONTROL Storage]**.
1. Edite la actividad **Page 2** y, a continuación, en la pestaña **[!UICONTROL Activate outbound transitions]**, desactive la opción **[!UICONTROL Properties]**.

   ![Pestaña Propiedades de la actividad de página denominada Página 2 con Habilitar transiciones salientes borrada](assets/dce_uc1_transition.png)

1. Guarde los cambios.

A continuación, se obtiene la siguiente secuencia:

![Flujo de aplicación web: precargando, página, almacenamiento y actividades de página 2 conectadas en secuencia](assets/dce_uc1_edition_activity.png)

>[!NOTE]
>
>Para obtener más información sobre la creación de una aplicación web, consulte [Crear una nueva aplicación web](creating-a-new-web-application.md).

## Paso 1: Selección y carga de plantillas {#step-1---selecting-and-loading-templates}

En esta sección, se muestra cómo **importar contenido HTML** para cada página de la aplicación web.

Una plantilla debe contener:

* un archivo **HTML** (obligatorio).
* uno o varios archivos **CSS** (opcionales).
* una o varias **imágenes** (opcionales).

Para cargar la plantilla en la primera página, realice los pasos siguientes:

1. Abra la primera actividad **[!UICONTROL Page]** de la aplicación web.
1. Seleccione **[!UICONTROL From a file]** para buscar la plantilla de contenido.

   ![Elija un cuadro de diálogo de contenido que enumere las plantillas: desde un archivo, Contacto, Pulsación detallada, Pulsación y adquisición](assets/dce_uc1_selectmodel.png)

1. Seleccione el archivo HTML que desea utilizar.
1. Haga clic en **Abrir** para iniciar la importación.

   Durante la carga se muestra la lista de archivos compartidos. El sistema de importación comprueba que todos los archivos relacionados con el HTML seleccionado estén presentes (CSS, imágenes, etc.).

   Haga clic en el botón **[!UICONTROL Close]** cuando haya finalizado la importación.

   ![Registro de recursos de publicación de archivos de script, imagen y CSS cargados, que termina con un mensaje de éxito del 100 %](assets/dce_uc1_import.png)

   >[!CAUTION]
   >
   >Debe esperar hasta que reciba el siguiente mensaje antes de cerrar: **[!UICONTROL The external resources have been successfully published]**.

1. Haga clic en la pestaña **[!UICONTROL Properties]**.
1. Escriba una **etiqueta** para cada página (por ejemplo: Página 1= Recopilar, Página 2=Gracias).

   ![Pestaña Propiedades de la actividad de página con la etiqueta Recopilación y Habilitar transiciones salientes seleccionadas](assets/dce_uc1_pagelabel.png)

Realice estos pasos para cada página insertada en la aplicación web.

>[!CAUTION]
>
>**DCE ejecuta el código JavaScript para la página HTML cargada.** Errores de JavaScript en la plantilla HTML que pueden aparecer en la interfaz de Adobe Campaign. Estos errores no están relacionados con el editor. Para comprobar que no haya errores en los archivos importados, se recomienda probarlos en un explorador antes de importar los archivos al DCE.

## Paso 2: Configuración del contenido {#step-2---configuring-the-content}

En esta sección, se muestra cómo ajustar el contenido importado y relacionar los campos de la base de datos al formulario de la página web. La aplicación web creada anteriormente es:

![Flujo de aplicación web con actividades de precarga, recopilación, almacenamiento y agradecimiento conectadas en secuencia](assets/dce_uc1_lp_enchainement.png)

### Modificación del contenido {#modifying-content}

Comencemos por cambiar los colores de la página. Para ello:

1. Abra la página **[!UICONTROL Collection]**.
1. Haga clic en el fondo.
1. Haga clic en **Color de fondo**, en el lado derecho.
1. Seleccione un nuevo color de fondo.
1. Haga clic en **Aceptar** para confirmar el cambio.

   ![Editor de páginas con un cuadro de diálogo de selección de color que cambia el color de fondo del botón de vínculo de hipertexto seleccionado](assets/dce_uc1_changecolor.png)

1. Aplique estos mismos procesos para cambiar el color del botón.

   ![Página del formulario de registro resultante con campos Nombre, Correo electrónico, Teléfono y Dirección y un botón ENVIAR TI de color](assets/dce_uc1_finalcolor.png)

### Vinculación de campos de formulario {#linking-form-fields}

Enlacemos los campos de la página a los de la base de datos para poder guardar la información proporcionada.

1. Seleccione un campo del formulario.
1. Edite la sección **[!UICONTROL Field]** en el lado derecho del editor.
1. Seleccione el campo de base de datos que desea vincular con el campo seleccionado.

   ![Campo del cuadro de diálogo Destinatario con el nombre seleccionado para asignar la zona de entrada a un campo de base de datos](assets/dce_uc1_mapping.png)

1. Repita este proceso para cada campo de la página.

Puede hacer que un campo sea obligatorio: por ejemplo, haga clic en el campo **[!UICONTROL Email]** y habilite la opción **Mandatory**.

![El editor de páginas especificó la configuración de zona con la opción Obligatorio establecida en Sí en la sección de datos del formulario](assets/dce_uc1_fieldmandatory.png)

### Creación de un vínculo a la página siguiente {#creating-a-link-to-the-next-page}

Este paso es obligatorio porque permite a la aplicación web determinar la secuencia de los siguientes pasos: Guardar los datos recopilados en la base de datos y mostrar la página siguiente (página de **agradecimiento**).

1. Seleccione el botón **[!UICONTROL Send it!]** de la página **[!UICONTROL Collection]**.
1. Haga clic en el menú desplegable **[!UICONTROL Action]**.
1. Seleccione la acción **[!UICONTROL Next page]**.

   ![Configuración de vínculo de hipertexto con la lista desplegable Acción abierta y Página siguiente seleccionada](assets/dce_uc1_actionbouton.png)

### Inserción de un campo de personalización. {#inserting-a-personalization-field}

Este paso le permite personalizar la página de agradecimiento. Para ello:

1. Abra la página **[!UICONTROL Thank you]**.
1. Coloque el cursor en un área de texto donde desee insertar el nombre del destinatario.
1. En el menú **[!UICONTROL Personalization field]** de la barra de herramientas, seleccione **[!UICONTROL Insert]**.
1. Seleccione el nombre.

   ![Menú Insertar con el campo Personalization seleccionado y el campo Nombre elegido en el cuadro de diálogo Insertar un elemento](assets/dce_uc1_persochamp.png)

El campo de personalización aparece con fondo amarillo en el editor.

![Encabezado de la página de agradecimiento con el campo de personalización Nombre resaltado en amarillo](assets/dce_uc1_edit_champperso.png)

## Paso 3: Publicación de contenidos {#step-3---publishing-content}

El contenido se publica desde el panel de control de aplicaciones web. Haga clic en el botón **[!UICONTROL Publish]** para ejecutarlo.

![Panel de aplicación web con el botón Publicar y un mensaje que indica que la aplicación debe publicarse](assets/dce_uc1_pub_dashboard.png)

Durante la publicación se muestra un “log”. El sistema de publicación analiza todo el contenido encontrado en la aplicación web.

![Registro de publicación de aplicación web que termina con Proceso completado (con advertencias) y un botón Cerrar](assets/dce_uc1_pub_dashboard_journal.png)

>[!NOTE]
>
>En el “log” de publicación, las advertencias y los errores se ordenan por actividad.

El formulario ya está disponible: la dirección URL está disponible en el panel de control de aplicaciones y se puede enviar a los destinatarios.
