---
product: campaign
title: Generación de documentos PDF personalizados
description: Obtenga información sobre cómo generar documentos PDF personalizados
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 86%
---
# Generación de documentos PDF personalizados{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a generar documentos de PDF variables para archivos adjuntos de correo electrónico, crear tablas dinámicas e insertar imágenes externas para que pueda personalizar documentos con las mismas funcionalidades de JavaScript que para la personalización de correo electrónico.

>[!ENDSHADEBOX]

## Acerca de los documentos PDF variables {#about-variable-pdf-documents}

Adobe Campaign permite generar documentos PDF variables para archivos adjuntos de correo electrónico a partir de documentos de LibreOffice o Microsoft Word.

Se admiten las siguientes extensiones: “.docx”, “.doc” y “.odt”.

Para personalizar los documentos, se encuentran disponibles las mismas funcionalidades de JavaScript que para la personalización del correo electrónico.

Debe activar la opción **[!UICONTROL "The content of the file is personalized and converted to PDF during the delivery of each message"]**. Esta opción está accesible al adjuntar el archivo al correo electrónico de entrega. Para obtener más información sobre cómo adjuntar un archivo calculado, consulte la [documentación de Campaign v8](attaching-files.md).

Para generar tablas dinámicas o incluir imágenes a través de una URL, se debe seguir un proceso específico.

## Generación de tablas dinámicas {#generating-dynamic-tables}

El procedimiento para generar tablas dinámicas es el siguiente:

* Cree una tabla con tres líneas y tantas columnas como sea necesario y, a continuación, configure su diseño (bordes, etc.).
* Sitúe el cursor en la tabla y haga clic en el menú **[!UICONTROL Table > Table properties]**. Vaya a la pestaña **[!UICONTROL Table]** e introduzca un nombre que comience por **NlJsTable**.
* En la primera celda de la primera línea, defina un bucle (“for”, por ejemplo) que permita la iteración en los valores que desea mostrar en la tabla.
* En cada celda de la segunda línea de la tabla, inserte secuencias de comandos que devuelvan los valores que desea mostrar.
* Cierre el bucle en la tercera y en la última línea de la tabla.

## Inserción de imágenes externas {#inserting-external-images}

>[!IMPORTANT]
>
>La versión 8.9.3 incluye una actualización de la lista de permitidos de URL externa. Asegúrese de que los dominios utilizados para las imágenes externas en los archivos adjuntos se añadan a la lista de permitidos aprobada de la instancia para que los recursos se sigan cargando sin interrupción. Como administrador de Campaign, utilice el Panel de control para añadir y administrar las URL incluidas en la lista de permitidos. Consulte [Adición de permisos de URL](https://experienceleague.adobe.com/es/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} para conocer los pasos.

La inserción de imágenes externas resulta útil si, por ejemplo, se desea personalizar un documento con una imagen cuya URL se introduce en un campo del destinatario.

Para ello, se debe configurar un bloque personalizado y, a continuación, incluir una llamada al bloque personalizado en el archivo adjunto.

**Ejemplo: inserción de un logotipo personalizado según el país del destinatario**

**Paso 1: Creación del archivo adjunto:**

* Inserte la llamada al bloque de personalización: **&lt;%@ include view=&quot;blockname&quot; %>**.
* Inserte el contenido (personalizado o no) en el cuerpo del archivo.

**Paso 2: Creación del bloque personalizado:**

* Vaya al menú **[!UICONTROL Resources > Campaign management > Personalization blocks]** de la consola de Adobe Campaign.
* Cree un nuevo bloque personalizado llamado “My Logo” con “My_Logo” como nombre interno.
* Haga clic en el vínculo **[!UICONTROL Advanced parameters...]** y luego marque la opción **[!UICONTROL "The content of the block is included in an attachment"]**. Esto permite copiar la definición del bloque personalizado directamente en el contenido del archivo de OpenOffice.

  ![Bloque personalizado My Logo con su tipo de contenido y la definición XML de OpenOffice en el editor](assets/s_ncs_pdf_bloc_option.png)

  Se deben diferenciar dos tipos de declaraciones dentro del bloque personalizado:

  * El código de Adobe Campaign de los campos personalizados, en los que las comillas angulares de “apertura” y “cierre” se deben reemplazar por caracteres de escape (`&lt;` y `&gt;` respectivamente).
  * Todo el código XML de OpenOffice se copia en el documento de OpenOffice.

En el ejemplo, el bloque personalizado tiene este aspecto:

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

Según el país del destinatario, la personalización se puede ver en el documento vinculado a la entrega:
