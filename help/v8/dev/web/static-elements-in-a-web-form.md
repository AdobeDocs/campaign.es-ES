---
product: campaign
title: Elementos estáticos de un formulario web
description: Elementos estáticos de un formulario web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 364d90af-4b18-4104-8b6a-be80cfde3b0b
TQID: 'https://experienceleague.adobe.com/X32IQAVVq68tRjHIXaHN99S-EbL3vqP0j7gTL0fvmNA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1403'
ht-degree: 74%
---
# Elementos estáticos de un formulario web{#static-elements-in-a-web-form}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a insertar contenido, vínculos e imágenes de HTML, personalizar contenido de HTML y utilizar variables de texto para que pueda definir el texto de los formularios web solo una vez y administrar las traducciones mediante la herramienta de traducción integrada.

>[!ENDSHADEBOX]

Puede incluir elementos con los que el usuario no interactúa en las páginas del formulario; son elementos estáticos como imágenes, contenido HTML, barras horizontales o un vínculo de hipertexto. Estos elementos se crean mediante el primer botón de la barra de herramientas, seleccionando **[!UICONTROL Static elements]**.

![Menú de barra de herramientas de la página para elementos estáticos: Valor, Vínculo, HTML, Imagen, Barra horizontal, Etiqueta de seguimiento y Script](assets/s_ncs_admin_survey_add_static_element.png)

Están disponibles los siguientes tipos de campo:

* Valor basado en las respuestas proporcionadas anteriormente (en el contexto del formulario) o en la base de datos.
* Enlace de hipertexto, HTML, barra horizontal. Consulte [Inserción de contenido HTML](#inserting-html-content).
* Imagen guardada en la biblioteca de recursos o en un servidor accesible a los usuarios. Consulte [Inserción de imágenes](#inserting-images).
* Secuencia de comandos ejecutada del lado del cliente o del servidor. Debe estar escrita en JavaScript y ser compatible con la mayoría de los navegadores para garantizar la ejecución correcta del lado del cliente.

  >[!NOTE]
  >
  >En el lado del servidor, la secuencia de comandos puede utilizar las funciones definidas en [Campaign JSAPI documentation](https://experienceleague.adobe.com/es/tools/campaign-api).

## Inserción de contenido HTML {#inserting-html-content}

Se puede incluir contenido HTML en una página de formulario: vínculos de hipertexto, imágenes, párrafos con formato, vídeos, etc.

El editor HTML permite introducir el contenido que se inserta en la página del formulario. Para abrir el editor, haga clic en **[!UICONTROL Static elements]** > **[!UICONTROL HTML]** .

Puede introducir y dar formato al contenido directamente o mostrar la ventana del código fuente para pegar algún contenido externo. Para cambiar al modo “Código fuente”, haga clic en el primer icono de la barra de herramientas:

![Editor de HTML de una página con el botón Mostrar código fuente resaltado y la fuente de HTML mostrada](assets/s_ncs_admin_survey_html_editor.png)

Para insertar un campo de base de datos, utilice el botón de personalización.

![Menú personalizado del editor de HTML que ofrece campos de destinatarios como Nombre, Apellidos y Clave principal](assets/webapp_perso_button_in_html.png)

>[!NOTE]
>
>Las cadenas introducidas en el editor HTML solo se traducen si se definen en la subpestaña **[!UICONTROL Texts]**. De lo contrario, no se recopilan. Para obtener más información, consulte [Traducción de un formulario web](translating-a-web-form.md).

### Inserción de un vínculo {#inserting-a-link}

Rellene los campos en la ventana de edición como se muestra en el siguiente ejemplo:

Para añadir un vínculo de hipertexto, vaya a **[!UICONTROL Static elements]** > **[!UICONTROL Link]**.

![Propiedades del vínculo: etiqueta, acción establecida en dirección URL, dirección URL de mailto, ventana, información sobre herramientas y configuración de visualización](assets/s_ncs_admin_survey_add_link.png)

* **[!UICONTROL Label]** es el contenido del vínculo de hipertexto tal como muestra en la página del formulario.
* **[!UICONTROL URL]** es la dirección deseada, por ejemplo: [https://www.adobe.com/es](https://www.adobe.com/es) para un sitio web o [info@adobe.com](mailto:info@adobe.com) para enviar un mensaje.
* El campo **[!UICONTROL Window]** permite seleccionar el modo de visualización para el vínculo en el caso de un sitio. Puede decidir abrir el vínculo en una nueva ventana, en la ventana actual o en otra ventana.
* Puede añadir una descripción emergente sobre herramientas, como se muestra a continuación:

  ![Procesado Enviar un vínculo de mensaje con la información sobre herramientas Haz clic aquí para enviarnos un correo electrónico](assets/s_ncs_admin_survey_send_an_email.png)

* Puede elegir mostrar el vínculo como botón o como imagen. Para ello, seleccione el tipo de visualización en el campo **[!UICONTROL Type]**.

### Tipos de vínculos {#types-of-links}

De forma predeterminada, los vínculos están asociados a una acción de tipo URL, por lo que se puede introducir una dirección de destino de vínculo en el campo URL.

![Vincular propiedades con una dirección URL mailto, el campo Ventana establecido en Crear una nueva ventana y una información sobre herramientas](assets/s_ncs_admin_survey_link_url.png)

Puede definir otras acciones para el vínculo, de modo que el usuario pueda hacer clic en él para realizar las siguientes acciones:

* Actualizar la página

  Para ello, seleccione la opción **[!UICONTROL Refresh page]** en el cuadro desplegable del campo **[!UICONTROL Action]**.

  ![Lista desplegable Acción de vínculo con Ninguno, URL, Ver, Actualizar página, Página siguiente y Habilitar una transición, con la página de actualización elegida](assets/s_ncs_admin_survey_link_refresh.png)

* Mostrar la página siguiente/anterior

  Para ello, seleccione la opción **[!UICONTROL Next page]** o **[!UICONTROL Previous page]** en el cuadro desplegable del campo **[!UICONTROL Action]**.

  ![Menú desplegable Acción del vínculo con Página siguiente seleccionada para un vínculo denominado Página siguiente](assets/s_ncs_admin_survey_link_next.png)

  Puede ocultar los botones **[!UICONTROL Next]** o **[!UICONTROL Back]** si desea reemplazarlos por un vínculo. Consulte [esta página](defining-web-forms-page-sequencing.md).

  El vínculo reemplaza el botón **[!UICONTROL Next]** utilizado de forma predeterminada.

  ![Página de formulario con campos Nombre, Apellido y Contraseña y un vínculo Siguiente que muestra información sobre herramientas de validación](assets/s_ncs_admin_survey_link_next_ex.png)

* Mostrar otra página

  La opción **[!UICONTROL Enable a transition]** permite mostrar una página específica asociada con la transición saliente seleccionada en el campo **[!UICONTROL Transition]**.

  ![Vínculo con la acción configurada como Habilitar una transición y la lista de transición que ofrece Siguiente y Enviado a un amigo](assets/s_ncs_admin_survey_link_viral.png)

  De forma predeterminada, una página solo tiene una transición de salida. Para crear nuevas transiciones, seleccione la página y, en la sección **[!UICONTROL Add]**, haga clic en **[!UICONTROL Output transitions]** como se muestra a continuación:

  ![Propiedades de la página de bienvenida con las transiciones salientes habilitadas, que enumeran el siguiente y el Viral (enviado a un amigo) y el botón Agregar](assets/s_ncs_admin_survey_add_transition.png)

  En el diagrama, esta adición tiene el siguiente aspecto:

  ![Flujo de formulario web donde los contratos conducen a su cuenta o a través de Enviado a un amigo al patrocinador, Almacenamiento y Finalización](assets/s_ncs_admin_survey_add_transition_graph.png)

  >[!NOTE]
  >
  >Para obtener más información sobre la secuenciación de páginas en un formulario web, consulte [Definición de secuenciación de páginas de formularios web](defining-web-forms-page-sequencing.md).

### Personalización del contenido HTML {#personalizing-html-content}

Puede personalizar el contenido HTML de una página de formulario con datos registrados en una página anterior. Por ejemplo, puede crear un formulario web de seguro para el coche cuya primera página le permita proporcionar información de contacto y la marca del coche.

![Formulario de página 1 de 2 que solicita título, nombre, correo electrónico, identificador y marca de automóvil, con un botón Siguiente](assets/s_ncs_admin_survey_tag_ctx_1.png)

Utilice los campos de personalización para volver a introducir el nombre de usuario y la marca seleccionada en la página siguiente. La sintaxis que se utiliza depende del modo de almacenamiento de la información. Para obtener más información, consulte [Uso de información recopilada](web-forms-answers.md#using-collected-information).

>[!NOTE]
>
>Por motivos de seguridad, el valor ingresado en la fórmula **`<%=`** se reemplaza por caracteres de escape.

En nuestro ejemplo, el nombre y los apellidos del destinatario se almacenan en un campo de la base de datos, mientras que la marca de su coche se almacena en una variable. La sintaxis del mensaje personalizado en la página 2 es la siguiente:

![HTML de mensaje personalizado con nombre de destinatario, apellidos y una variable de marca de automóvil insertada mediante la sintaxis de etiqueta](assets/webapp_perso_vars_include.png)

```xml
<P>Welcome <%= ctx.recipient.@firstName %> <%= ctx.recipient.@lastName %>,</P>
<P>To start your customized study, please select your car <%=ctx.vars.marque%> and its year of purchase.</P>
```

Esto produce el resultado siguiente:

![Forma página 2 de 2 saludando al destinatario por nombre y marca, con Select tu modelo y el Año de tus listas de autos](assets/s_ncs_admin_survey_tag_ctx_2.png)

### Uso de las variables de texto {#using-text-variables}

La pestaña **[!UICONTROL Text]** permite crear campos variables que pueden utilizarse en el HTML entre los caracteres &lt;%= y %> con la siguiente sintaxis: **$(IDENTIFIER)**.

Utilice este método para localizar fácilmente sus cadenas. Consulte [Traducción de un formulario web](translating-a-web-form.md).

Por ejemplo, puede crear un campo de **Contacto** que le permita mostrar la cadena “Fecha del último contacto:” al contenido HTML. Para realizar esto, siga los pasos a continuación:

1. Haga clic en la pestaña **[!UICONTROL Text]** del texto HTML..
1. Haga clic en el icono **[!UICONTROL Add]**.
1. En la columna **[!UICONTROL Identifier]**, introduzca el nombre de la variable.
1. En la columna **[!UICONTROL Text]**, introduzca el valor predeterminado.

   ![La pestaña Textos del elemento HTML enumera los identificadores País y Formato de fecha con sus valores de texto](assets/s_ncs_admin_survey_html_text.png)

1. En el contenido HTML, inserte esta variable de texto mediante la sintaxis **&lt;%= $(Contact) %>**.

   ![Editor de contenido de HTML con el identificador de texto de contacto insertado junto al campo de fecha de la última modificación](assets/s_ncs_admin_survey_html_content.png)

   >[!CAUTION]
   >
   >Si ingresa estos caracteres en el editor HTML, los campos **&lt;** y **>** se sustituyen con los caracteres de escape. En este caso, debe corregir el código fuente haciendo clic en el icono **[!UICONTROL Display source code]** del editor de texto HTML.

1. Abra la etiqueta **[!UICONTROL Preview]** del formulario para ver el valor introducido en el HTML:

   ![Página de formulario 2 de 2 que muestra la fecha del último contacto con el identificador de texto traducido](assets/s_ncs_admin_survey_html_content_preview.png)

Este modo operativo permite definir el texto de los formularios web solo una vez y administrar las traducciones mediante la herramienta de traducción integrada. Para obtener más información, consulte [Traducción de un formulario web](translating-a-web-form.md).

## Inserción de imágenes {#inserting-images}

Para que las imágenes se incluyan en los formularios, deben guardarse en un servidor que sea accesible de forma externa.

Seleccione el menú **[!UICONTROL Static elements]** > **[!UICONTROL Image]** .

Seleccione el origen de la imagen que desea insertar: puede proceder de la biblioteca de recursos públicos o estar almacenada en un servidor externo accesible externamente.

![Propiedades de elemento de imagen para un logotipo, con la lista de origen de imagen que ofrece biblioteca y externo](assets/s_ncs_admin_survey_add_img.png)

Si es una imagen de la biblioteca, selecciónela en el cuadro combinado del campo; si se encuentra en un archivo externo, introduzca la ruta de acceso. La etiqueta se muestra pasando el cursor sobre la imagen (coincide con un campo ALT en HTML) o cuando no se muestra la imagen.

La imagen se puede ver en la sección central del editor.
