---
product: campaign
title: Procesamiento de formularios
description: Procesamiento de formularios
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 723a6c47-5323-4914-a014-58be493852cc
TQID: 'https://experienceleague.adobe.com/zLf1lFV9vVIHcEbfO5UrFo92epuVlfMUWrl64SqNfCQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1331'
ht-degree: 74%
---
# Procesamiento de formularios{#form-rendering}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a seleccionar una plantilla de procesamiento, personalizar el diseño, los encabezados y los pies de página, definir la configuración de control e importar elementos de un formulario existente para crear una biblioteca de bloques reutilizables.

>[!ENDSHADEBOX]

## Selección de la plantilla de renderización del formulario {#selecting-the-form-rendering-template}

La configuración del formulario permite seleccionar la plantilla utilizada para generar las páginas. Para acceder a ellas, haga clic en el botón **[!UICONTROL Properties]** de la barra de herramientas de detalles del formulario y seleccione la pestaña **[!UICONTROL Rendering]**. Existe una cantidad de plantillas (hojas de estilo) disponibles de forma predeterminada.

![Pestaña Procesamiento de propiedades de formulario con la lista Plantilla abierta, que muestra el formulario estándar y el tema 1 al tema 7.](assets/s_ncs_admin_survey_rendering_select.png)

La sección inferior del editor permite ver una renderización de la plantilla seleccionada.

La funcionalidad de zoom permite editar la plantilla seleccionada.

![Cuadro de diálogo Tema 5 de la plantilla de generación de formularios con el vínculo Diseño de página y la configuración de CSS.](assets/s_ncs_admin_survey_render_edit.png)

Puede modificar o desactivar estas plantillas. Para ello, haga clic en el vínculo **[!UICONTROL Page layout...]** y personalice la información.

![Cuadro de diálogo de diseño de página, ficha Propiedades, con la imagen del logotipo, la anchura y la altura, y la ruta de acceso de la imagen de vista previa.](assets/s_ncs_admin_survey_render_edit_param.png)

Se puede:

* Cambiar la imagen utilizada como logotipo y adaptar su tamaño,
* Especificar también la ruta para acceder a la imagen de previsualización cuando los usuarios seleccionen esta plantilla de renderización.

La pestaña **[!UICONTROL Headers/Footers]** permite cambiar la información que se muestra en los encabezados y pies de página de cada página de formulario que use esta plantilla.

![Cuadro de diálogo Diseño de página, ficha Encabezados/pies de página, con las líneas Encabezados de página y Pie de página y los campos Posición.](assets/s_ncs_admin_survey_render_edit_header.png)

Cada línea de las secciones **[!UICONTROL Page headers]** y **[!UICONTROL Page footers]** corresponde a una línea de la página HTML. Haga clic en **[!UICONTROL Add]** para crear una línea nueva.

Seleccione una línea existente y haga clic en el botón **[!UICONTROL Detail]** para personalizarlo.

![Cuadro de diálogo de detalles de encabezados de página con diseño de página, fichas Bordes y fuente y contenido de las zonas izquierda y derecha.](assets/s_ncs_admin_survey_render_edit_header_detail.png)

Puede cambiar el contenido de la línea, añadir bordes y cambiar los atributos de fuente a través de las pestañas correspondientes. Haga clic en **[!UICONTROL OK]** para confirmar estos cambios.

Los campos **[!UICONTROL Position]** permiten definir la posición de los elementos en el encabezado y pie de página de la página.

![Pestaña Encabezados/pies de página con las listas Posición para encabezados y pies de página, que ofrecen Oculto, Fuera de la página, En la página.](assets/s_ncs_admin_survey_render_edit_header_position.png)

>[!NOTE]
>
>Las plantillas de renderización se guardan en el nodo **[!UICONTROL Administration > Configuration > Form rendering]**.\
>Para obtener más información, consulte [Personalización de la renderización de formularios](#customizing-form-rendering)

## Personalización de la renderización de formularios {#customizing-form-rendering}

### Modificación del diseño de los elementos {#changing-the-layout-of-elements}

Se puede sobrecargar la hoja de estilo para cada elemento del formulario (campos de entrada, imágenes, botones de opción, etc.).

Para ello, utilice la pestaña **[!UICONTROL Advanced]**.

![Ficha avanzada de un elemento de formulario con configuración de visualización, como Número de celdas y Alineación vertical.](assets/s_ncs_admin_survey_advanced_tab.png)

Permite definir las siguientes propiedades:

* **[!UICONTROL Label position]**: consulte [Definición de la posición de etiquetas](defining-web-forms-layout.md#defining-the-position-of-labels),
* **[!UICONTROL Label format]**: Ajuste de palabra o sin ajuste de palabra,
* **[!UICONTROL Number of cells]** : consulte [Colocación de los campos en la página](defining-web-forms-layout.md#positioning-the-fields-on-the-page),
* **[!UICONTROL Horizontal alignment]** (izquierda, derecha, centrado) y **[!UICONTROL Vertical alignment]** (alto, bajo, centrado),
* **[!UICONTROL Width]** de la zona: esto puede expresarse como porcentaje o en ems, puntos o píxeles (valor predeterminado),
* **[!UICONTROL Length]** máxima: número máximo de caracteres permitidos (para controles de tipo texto, número y contraseña),
* **[!UICONTROL Lines]**: número de líneas de una zona del tipo **[!UICONTROL Multi-line text]**.
* **[!UICONTROL Style inline]**: permite sobrecargar la hoja de estilos CSS con ajustes adicionales. Estos se separan con caracteres **;** como se muestra en el ejemplo siguiente:

  ![Ficha avanzada con el valor en línea Estilo establecido en font-size:16pt; fondo: azul.](assets/s_ncs_admin_survey_advanced_tab_inline.png)

### Definición de encabezados y pies de página {#defining-headers-and-footers}

Los campos se agrupan en una estructura de directorio cuya raíz tiene el mismo nombre que la página. Selecciónela para modificar el nombre.

El título de la ventana se debe introducir en la pestaña **[!UICONTROL Page]** de la ventana de propiedad del formulario. También puede agregar un contenido definido al encabezado y al pie de la página (esta información se muestra en todas las páginas). Este contenido se introduce en las secciones coincidentes de la pestaña **[!UICONTROL Texts]**, como se muestra a continuación:

![Pestaña Página de propiedades de formulario con el título de la ventana, el encabezado de la página y el contenido del pie de página.](assets/s_ncs_admin_survey_titles_config.png)

### Adición de elementos al encabezado HTML {#adding-elements-to-html-header}

Puede introducir elementos adicionales para su inserción en el encabezado HTML de una página de formulario. Para ello, introduzca los elementos en la pestaña **[!UICONTROL Header]** de la página correspondiente.

Esto permite, por ejemplo, hacer referencia a un icono que se muestra en la barra de título de la página.

![Pestaña Encabezado de página con un elemento de vínculo para un icono de acceso directo agregado al encabezado de HTML.](assets/webform_header_page_tab.png)

## Definición de la configuración de control {#defining-control-settings}

Cuando el usuario rellena el formulario, se realiza una comprobación automática de ciertos campos según su formato o configuración. Esto permite hacer que ciertos campos sean obligatorios (consulte [Definición de campos obligatorios](#defining-mandatory-fields)) o comprobar el formato de los datos introducidos (consulte [Comprobación del formato de datos](#checking-data-format)). Las comprobaciones se realizan durante la aprobación de la página (haciendo clic en un vínculo o en un botón que habilita una transición de salida).

### Definición de campos obligatorios {#defining-mandatory-fields}

Para hacer que ciertos campos sean obligatorios, seleccione esta opción al crear el campo.

![Ficha General de campo con la opción Obligatorio activada para el campo Apellidos.](assets/s_ncs_admin_survey_required_field.png)

Si el usuario aprueba esta página sin haber introducido el campo, se muestra el siguiente mensaje:

![La página de formulario que muestra el mensaje de error predeterminado El campo &#39;Apellidos&#39; es obligatorio, con el campo vacío resaltado.](assets/s_ncs_admin_survey_required_default_msg.png)

Puede personalizar este mensaje haciendo clic en el vínculo **[!UICONTROL Personalize this message]**.

![Se abrió el cuadro de diálogo de personalización de mensajes desde Personalizar el mensaje con texto personalizado para un campo obligatorio vacío.](assets/s_ncs_admin_survey_required_custom_msg.png)

Si el usuario aprueba esta página sin haber introducido el campo, se muestra el siguiente mensaje:

![Página de formulario que muestra el mensaje CAMPO OBLIGATORIO personalizado sobre el campo vacío resaltado.](assets/s_ncs_admin_survey_required_custom_msg2.png)

### Comprobación del formato de datos {#checking-data-format}

Para las comprobaciones de formularios cuyos valores se almacenen en un campo existente de la base de datos, se aplican las reglas del campo de almacenamiento.

Para las comprobaciones de formularios cuyos valores se almacenan en una variable, las reglas de aprobación dependen del formato de la variable.

Por ejemplo, si crea una comprobación **[!UICONTROL Number]** para almacenar el número de clientes como se muestra a continuación:

![Campo de tipo numérico que almacena su valor en una variable cliente, con cuadros de diálogo Almacenar y Editar ramas que muestran el tipo entero.](assets/s_ncs_admin_survey_choose_format.png)

El usuario debe escribir un número entero en el campo del formulario.

## Definición de la visualización condicional de campos {#defining-fields-conditional-display}

Se puede configurar la visualización de campos en la página para que se muestren en función de los valores que el usuario elija. Esto se puede aplicarse a un campo o a un grupo de campos (cuando se agrupan en un contenedor).

Para cada elemento de la página, la sección **[!UICONTROL Visibility]** permite definir las condiciones de visualización.

![Pestaña Contenedor general con el vínculo Editar visibilidad que abre el cuadro de diálogo Condición de visibilidad.](assets/s_ncs_admin_survey_condition_edit.png)

Las condiciones pueden afectar al valor de los campos o de las variables de la base de datos.

En la ventana de selección de campos, se puede elegir entre los siguientes datos:

![Select muestra un cuadro de diálogo de campo en el árbol de contexto con Identificador, Idioma, Origen, Destinatarios y Variables.](assets/s_ncs_admin_survey_condition_select.png)

* El directorio principal contiene los parámetros del contexto del formulario. Los parámetros predeterminados son el identificador (que coincide con el identificador cifrado del destinatario), idioma y origen.

  Para obtener más información, consulte [esta página](defining-web-forms-properties.md#form-url-parameters).

* El subdirectorio **[!UICONTROL Recipients]** contiene los campos de entrada insertados en el formulario y almacenados en la base de datos.

  Para obtener más información, consulte [Almacenamiento de datos en la base de datos](web-forms-answers.md#storing-data-in-the-database).

* El subdirectorio **[!UICONTROL Variables]** contiene las variables disponibles para este formulario. Para obtener más información, consulte [Almacenamiento de datos en una variable local](web-forms-answers.md#storing-data-in-a-local-variable).

Para obtener más información sobre este tema, consulte el caso de uso disponible aquí: [Mostrar diferentes opciones en función de los valores seleccionados](use-cases-web-forms.md#displaying-different-options-depending-on-the-selected-values).

También puede condicionar la visualización de las páginas del formulario con el objeto **[!UICONTROL Test]**. Para obtener más información, consulte esta [página](defining-web-forms-page-sequencing.md#conditional-page-display).

## Importación de elementos desde un formulario existente {#importing-elements-from-an-existing-form}

Se pueden importar campos o contenedores de otros formularios web. Esto permite crear una biblioteca de bloques reutilizables que se insertan en formularios, como el bloque de direcciones, el área de suscripción del boletín informativo, etc.

Para importar un elemento en un formulario, siga los siguientes pasos:

1. Edite la página en la que desea insertar uno o más elementos y, a continuación, haga clic en **[!UICONTROL Import an existing block]** en la barra de herramientas.

   ![Barra de herramientas del editor de páginas con el botón Importar un bloque existente resaltado.](assets/s_ncs_admin_survey_import_block.png)

1. Seleccione el formulario web que contiene los campos que desea importar y seleccione los contenedores y campos que desea importar.

   ![Importar un cuadro de diálogo de bloques existente con una aplicación web de origen y comprobar los bloques que se van a importar.](assets/s_ncs_admin_survey_import_block_selection.png)

   >[!NOTE]
   >
   >El icono **[!UICONTROL Edit link]** a la derecha del nombre del formulario de origen permite ver el formulario web seleccionado.

1. Haga clic en **[!UICONTROL Ok]** para confirmar la inserción.

   ![Árbol de páginas después de la importación, que ahora contiene los campos Apellido, País, Nº de cuenta y Correo electrónico.](assets/s_ncs_admin_survey_import_block_rendering.png)
