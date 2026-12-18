---
product: campaign
title: Definición de las propiedades de los formularios web
description: Definición de las propiedades de los formularios web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 37aaaa03-0656-4a9b-bcae-74de33e3737b
TQID: 'https://experienceleague.adobe.com/noM8sS3EYxAkGQdb3nLaXLIIXZ-jIKvD56BCz-pNhj0'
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
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1743'
ht-degree: 76%
---
# Definición de las propiedades de los formularios web{#defining-web-forms-properties}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar el almacenamiento de datos de formulario, una página de error, el procesamiento, el control de acceso y los parámetros de URL para que pueda configurar y personalizar completamente los formularios web para satisfacer sus necesidades.

>[!ENDSHADEBOX]

Puede configurar y personalizar completamente los formularios web para satisfacer sus necesidades. Los parámetros deben introducirse en la ventana de propiedades.

Se puede acceder a la ventana de propiedades mediante el botón **[!UICONTROL Properties]** de la barra de herramientas del formulario web. Esta ventana permite acceder a diversas configuraciones específicas del formulario web. Algunos ajustes pueden proceder de la configuración de la plantilla.

![Editor de aplicaciones web con el botón Propiedades, que abre la ventana de propiedades del formulario, resaltado en la barra de herramientas](assets/s_ncs_admin_survey_properties_general.png)

## Propiedades generales del formulario {#overall-form-properties}

En la pestaña **[!UICONTROL General]** de la ventana de propiedades, se puede modificar la **etiqueta** del formulario. Se recomienda no cambiar el **nombre interno**.

![Pestaña General de la ventana Propiedades del formulario con Etiqueta, Nombre interno, Naturaleza, Estado, Fecha de inicio y finalización, Control de acceso](assets/s_ncs_admin_survey_properties_general_tab.png)

La plantilla de formulario se elige durante la creación del formulario. No se puede cambiar más tarde. Para obtener más información sobre la creación y administración de plantillas de formulario, consulte [Uso de una plantilla de formulario web](using-a-web-form-template.md).

## Almacenamiento de datos de formulario {#form-data-storage}

Los campos de los formularios web se almacenan en la tabla de destinatarios de forma predeterminada. Puede cambiar la tabla utilizada seleccionando una nueva tabla del campo **[!UICONTROL Document type]**. El icono **[!UICONTROL Zoom]** le permite ver el contenido de la tabla seleccionada.

De forma predeterminada, las respuestas se almacenan en la tabla **Respuesta a un formulario de destinatario**.

## Configuración de una página de error {#setting-up-an-error-page}

Puede configurar una página de error: esta página se muestra en caso de errores durante la ejecución del formulario.

La página de error se define en la pestaña correspondiente de la ventana de propiedades del formulario.

Muestra la siguiente información de forma predeterminada:

![Página del explorador que muestra el mensaje de error predeterminado: se produjo un error. Si el problema persiste, póngase en contacto con el administrador &#x200B;](assets/s_ncs_admin_survey_default_error_page.png)

El contenido de las cadenas mostradas se define en la pestaña **[!UICONTROL Error page]** de la ventana de propiedades. La pestaña **[!UICONTROL HTML]** muestra la renderización y la pestaña **[!UICONTROL Texts]** permite modificar las cadenas de texto y añadir texto si es necesario:

![Pestaña Página de error de Propiedades, con la pestaña Texts que enumera las cadenas line1 y line2 del mensaje de error](assets/s_ncs_admin_survey_error_page.png)

## Localización del formulario {#form-localization}

La pestaña **[!UICONTROL Localization]** permite seleccionar los idiomas de diseño y visualización del formulario web.

Consulte [Traducción de un formulario web](translating-a-web-form.md).

## Exploración y renderización de formularios {#form-browsing-and-rendering}

La pestaña **[!UICONTROL Rendering]** permite definir el tipo de exploración entre las páginas del formulario web y la plantilla de renderización utilizada.

Se puede escoger navegar mediante vínculos o botones.

![Opciones de navegación: un botón Siguiente y un vínculo Siguiente, las dos formas de desplazarse entre las páginas del formulario](assets/s_ncs_admin_survey_wz_02_navig_type.png)

Los botones son los elementos de navegación de forma predeterminada. Permiten realizar las siguientes acciones:

* Apruebe la página actual y muestre la página siguiente haciendo clic en **[!UICONTROL Next]**. Este botón se muestra en todas las páginas excepto en la última.
* Muestre la página anterior haciendo clic en **[!UICONTROL Previous]**. Este botón se muestra en todas las páginas excepto en la primera.
* Guarde las respuestas del formulario haciendo clic en el botón **[!UICONTROL Approve]**. Este botón solo se muestra en la última página.

Estos elementos se muestran en la parte inferior de cada página. Sus posiciones se pueden cambiar. Para ello, debe modificar la hoja de estilos.

>[!NOTE]
>
>Es posible ocultar el botón **[!UICONTROL Previous]** en algunas páginas. Para ello, vaya a la página correspondiente y marque la opción **[!UICONTROL Disallow returning to the previous page]**. Se puede acceder a esta opción cuando se seleccione la raíz del directorio de páginas.

El campo **[!UICONTROL Template]** de la pestaña **[!UICONTROL Rendering]** permite seleccionar un tema de los que se encuentran disponibles.

Los temas se guardan en el nodo **[!UICONTROL Administration>Configuration>Form rendering]** del árbol. Consulte [Selección de la plantilla de renderización del formulario](form-rendering.md#selecting-the-form-rendering-template).

En la parte inferior de la ventana de propiedades se muestra una renderización de muestra. El icono **[!UICONTROL Edit link]** permite ver la configuración del tema seleccionado:

![Pestaña Procesamiento de propiedades con botones de uso o vínculos de uso, posición de etiqueta y vista previa de plantilla con el icono Editar vínculo](assets/s_ncs_admin_survey_properties_render.png)

## Logotipo en el formulario {#logo-in-the-form}

Puede cambiar el logotipo utilizado en el formulario por su propio logotipo.

En la ficha **[!UICONTROL Rendering]** dentro de **[!UICONTROL Properties]** de su aplicación web, haga clic en el icono de cristal de su plantilla:

![Pestaña Procesamiento de propiedades con el icono de lupa junto al campo Plantilla resaltado para abrir la plantilla](assets/logo_glass.png)

En la nueva ventana, haga clic en el vínculo **[!UICONTROL Page layout]**:

![Ventana de plantilla de generación de formularios con el vínculo Diseño de página resaltado](assets/logo_pagelayout.png)

Aquí puede cambiar la ruta de la imagen del logotipo:

![Ventana de diseño de página con el campo Imagen bajo Logotipo resaltado que sostiene la ruta de la imagen del logotipo](assets/logo_path.png)

Las imágenes disponibles se encuentran en **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL Images]**. Puede añadir su propio logotipo aquí.

Estas imágenes se colocan en el directorio back-end de la instancia *datakit\nms\fra\img\activities* o *datakit\nms\eng\img\activities* (eng o fra, según el idioma de la instancia).

Para tener una nueva imagen disponible en este directorio (y en Imágenes), póngase en contacto con el soporte técnico de Adobe para que realice cambios en los directorios back-end.

En las instancias On-Premise, puede añadir imágenes al conjunto de datos usted mismo.

La imagen cargada no tiene que ser visible desde el cliente de Campaign. La ruta correcta es suficiente para utilizarla como nuevo logotipo.

## Textos en el formulario {#texts-in-the-form}

La pestaña **[!UICONTROL Page]** permite definir el contenido del encabezado y del pie de página del formulario. Consulte [Definición de encabezados y pies de página](form-rendering.md#defining-headers-and-footers).

También permite administrar las traducciones. Consulte [Traducción de un formulario web](translating-a-web-form.md).

## Accesibilidad del formulario {#accessibility-of-the-form}

Los usuarios pueden acceder a un formulario web si está **[!UICONTROL Online]** y si la fecha actual se encuentra dentro de su periodo de validez. El estado del formulario se modifica durante la fase de publicación (consulte [Publicación de un formulario](publishing-a-web-form.md#publishing-a-form)). El estado se muestra en la sección **Project** de la pestaña **[!UICONTROL General]** de la ventana de propiedades.

El periodo de validez se ejecuta desde la fecha **[!UICONTROL Start]** hasta **[!UICONTROL End date]**. Si no se especifica ninguna fecha en estos campos, el formulario tiene validez permanente.

![Pestaña General de Propiedades con el calendario Fecha de finalización abierto para seleccionar la fecha en que el formulario deja de ser válido](assets/s_ncs_admin_survey_properties_date.png)

>[!NOTE]
>
>Si el formulario está cerrado y, por lo tanto, su periodo de validez no se ha alcanzado o ha caducado, o si lo ha cerrado el operador de Adobe Campaign, aparece un mensaje cuando el usuario intenta acceder a él. Puede personalizar este mensaje haciendo clic en **[!UICONTROL Personalize the message displayed if the form is closed...]**.

## Control de acceso a formularios {#form-access-control}

De forma predeterminada, el acceso a los formularios web se realiza en modo anónimo: todos los operadores que acceden al formulario tienen derechos de operador de WebApp.

Puede habilitar el control de acceso para la visualización del formulario, por ejemplo, al enviar un formulario en un sitio de intranet para autenticar a los usuarios. Para ello, muestre la ventana **[!UICONTROL Properties]** del formulario correspondiente y haga clic en la opción **[!UICONTROL Enable access control]** como se muestra a continuación:

![Pestaña General de Propiedades con la opción Habilitar control de acceso seleccionada en Control de acceso](assets/s_ncs_admin_survey_access_ctrl.png)

Cuando se accede a la página, aparece el siguiente formulario de autenticación:

![Formulario de autenticación con campos de inicio de sesión y contraseña y un botón de inicio de sesión que se muestra cuando el control de acceso está habilitado](assets/s_ncs_admin_survey_access_login.png)

El inicio de sesión y la contraseña son los que utilizan los operadores de Adobe Campaign. Para obtener más información, consulte [esta sección](https://experienceleague.adobe.com/es/docs/campaign-classic/using/getting-started/permissions/access-management){target="_blank"}.

La opción **[!UICONTROL Use a specific account]** permite limitar el permiso de lectura o escritura del operador que accede al formulario. Utilice el cuadro desplegable para seleccionar un operador o un grupo de operadores que estén a cargo de la concesión de estos permisos.

![Use una opción de cuenta específica seleccionada, con la lista desplegable Operador que enumera los operadores para elegir](assets/s_ncs_admin_survey_access_op_select.png)

## Parámetros de URL del formulario {#form-url-parameters}

Se pueden agregar parámetros adicionales en la dirección URL de un formulario para personalizar su contenido e inicializar un contexto (idioma, ID de destinatario cifrado, empresa, fórmula calculada almacenada en una variable, etc.). Esto permite dar acceso a un formulario a través de distintas direcciones URL y personalizar el contenido de la página según el valor de los parámetros mostrados en la dirección URL.

De forma predeterminada, Adobe Campaign ofrece parámetros para previsualizar el formulario y comprobar errores. Se pueden crear nuevas configuraciones vinculadas al formulario que pueden utilizar los valores de un campo en la base de datos o de una variable local.

## Parámetros estándar {#standard-parameters}

Los siguientes parámetros están disponibles de forma predeterminada:

* **id** para indicar el identificador cifrado.
* **Divide** para cambiar el idioma de visualización.
* **origin** para especificar el origen del encuestado.
* **_uuid** permite la visualización de formularios antes de la publicación y el seguimiento de errores. Este parámetro es para uso interno (creación y depuración): cuando se accede al formulario web a través de esta dirección URL, los registros creados no se tienen en cuenta en el seguimiento (informes). Se fuerza el valor **[!UICONTROL Adobe Campaign]** en el origen.

  Se utiliza con los parámetros **_preview** o **_debug**:

  **_preview** para mostrar la última versión guardada. Este parámetro solo debe utilizarse en la fase de prueba.

  **_debug** para mostrar el rastro de la entrada de datos o calculados en las páginas del formulario. Se utiliza para obtener más información sobre los errores, incluso una vez que se ha publicado el formulario.

  >[!CAUTION]
  >
  >Cuando el formulario se muestra a través de una dirección URL con el parámetro **_uuid**, se fuerza el valor **[!UICONTROL origin]** Adobe Campaign **en el parámetro**.

## Adición de parámetros {#adding-parameters}

En la ventana Properties del formulario, se pueden añadir parámetros a través de la pestaña **[!UICONTROL Parameters...]**. Pueden hacerse obligatorios, como se muestra a continuación:

![La ficha Parámetros enumera la compañía, el sexo y el estado, con la opción Parámetro requerido activada para el estado](assets/s_ncs_admin_survey_properties_param.png)

Debe especificar una ubicación de almacenamiento desde la que se recupera el valor del parámetro. Para ello, seleccione una de las opciones de almacenamiento y haga clic en la pestaña **[!UICONTROL Storage]** para seleccionar el campo o la variable que desee. Las opciones de almacenamiento se detallan en los [campos de almacenamiento de respuestas](web-forms-answers.md#response-storage-fields).

Después se puede añadir el estado del encuestado (0, 1 o cualquier otro valor) a la URL para acceder al formulario. Esta información se puede reutilizar en las páginas del formulario o en una casilla de prueba. Las páginas mostradas se pueden condicionar según el valor del contexto, como se muestra a continuación:

1. Página de inicio para los clientes (**estado=1**):

   ![Página principal del cliente del formulario, abierta con el parámetro de URL status=1 y un campo de ID](assets/s_ncs_admin_survey_test_client.png)

1. Página de inicio para los clientes potenciales (**estado=0**):

   ![Página de inicio del cliente potencial del formulario, abierta con el parámetro de URL status=0 y los campos name, email y captcha](assets/s_ncs_admin_survey_test_prospect.png)

1. Página de inicio de otros perfiles (por ejemplo: **status=12**):

   ![Página de inicio de contacto del formulario, abierto con el parámetro de URL status=12 y los campos de nombre, correo electrónico y mensaje](assets/s_ncs_admin_survey_test_other.png)

Para configurar este formulario, cree un cuadro de prueba y colóquelo al principio del diagrama, como se muestra a continuación:

![Diagrama de formulario en el que un cuadro de prueba de Cliente/Cliente potencial/Contacto se bifurca a las páginas de inicio de Cliente potencial, Cliente y Contacto](assets/s_ncs_admin_survey_test.png)

El cuadro de prueba permite configurar las condiciones de secuenciación de página:

![Cuadro de diálogo de cuadro de prueba con ramas definidas por estado, donde la variable de estado está seleccionada en los Campos de contexto](assets/s_ncs_admin_survey_test_box.png)
