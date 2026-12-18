---
product: campaign
title: Recursos, documentos y descripciones de la entrega de la campaña de marketing
description: Obtenga más información sobre los documentos de campañas de marketing y las descripciones del envío
feature: Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 352f6cd5-777d-413d-af79-6f53444b336f
TQID: 'https://experienceleague.adobe.com/snshYvtbT3wG1N5-A4VHjl1bylxlXObi-97yVwuKAXk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '917'
ht-degree: 53%
---
# Administración de recursos y documentos {#manage-assets-documents}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a asociar documentos con una campaña y a crear descripciones de envío para el correo postal para que pueda agrupar elementos como documentos y cupones promocionales y adjuntarlos a una entrega.

>[!ENDSHADEBOX]

Puede asociar varios documentos a una campaña: informes, fotos, páginas web, diagramas, etc. Estos documentos pueden tener cualquier formato.

En una campaña también puede hacer referencia a otros elementos, tales como cupones promocionales, ofertas especiales relacionadas con una filial o tienda específica, etc. Cuando estos elementos se incluyen en una descripción, pueden asociarse a un envío por correo directo. [Más información](#associating-and-structuring-resources-linked-via-a-delivery-outline).


>[!CAUTION]
>
>Esta capacidad está diseñada para documentos y recursos pequeños.

<!--
>[!NOTE]
>
>If you are using Campaign Marketing Resource Management module, you can also manage a library of marketing resources that are available for several users for collaborative work. [Learn more](../../mrm/using/managing-marketing-resources.md).
-->

## Adición de documentos {#add-documents}

Los documentos se pueden asociar en el nivel de campaña (documentos contextuales) o en el de programa (documentos generales).

Para una campaña, la ficha **[!UICONTROL Documents]** contiene:

* La lista de todos los documentos necesarios para el contenido (plantilla, imágenes, etc.) que los operadores de Adobe Campaign pueden descargar localmente con los derechos adecuados,
* Documentos que contienen información para el enrutador, si los hay.

Los documentos están vinculados al programa o a la campaña a través de la pestaña **[!UICONTROL Edit > Documents]**.

![Pestaña Editar campaña, subpestaña Documentos: lista de documentos adjuntos con los botones Agregar, Eliminar y Detalle.](assets/op_add_document.png)

También puede añadir un documento a una campaña desde el vínculo dedicado del panel.

![Panel de campañas con el vínculo Agregar documento y el cuadro de diálogo Documento de marketing para cargar un archivo.](assets/add_a_document_in_op.png)

Haga clic en el icono **[!UICONTROL Detail...]** para ver el contenido de un archivo y añadir información:

![Cuadro de diálogo de documentos abierto desde Detalle: etiqueta, versión, naturaleza, vínculo de archivo cargado y descripción.](assets/add_document_details.png)

En el panel de control, los documentos asociados a la campaña se agrupan en la sección **[!UICONTROL Document(s)]**, como en el siguiente ejemplo:

![Panel de campañas con la sección de documentos que resalta los documentos adjuntos a la campaña.](assets/edit_documents.png)

También pueden editarse y modificarse desde esta vista.

## Uso de descripciones del envío {#delivery-outlines}

Una descripción de la entrega es un conjunto estructurado de elementos (documentos, tiendas, cupones promocionales, etc.) creados por la compañía y para una campaña en particular. Se utiliza en el contexto de los envíos por correo directo.

Estos elementos se agrupan en descripciones de envío y cada descripción de envío concreta se asocia a un envío; se hace referencia en el archivo de extracción enviado al **proveedor de servicios** para que se asocie al envío. Por ejemplo, puede crear una descripción de la entrega que haga referencia a una unidad y a los folletos de marketing que utiliza.

Para una campaña, las descripciones de envío permiten estructurar los elementos externos que deben asociarse al envío según determinados criterios: unidad relacionada, oferta promocional concedida, invitación a un evento local, etc.

>[!CAUTION]
>
>Las descripciones de envío están restringidas a campañas de correo directo.

### Creación de una descripción del envío {#create-an-outline}

Para crear una descripción de la entrega, haga clic en la subpestaña **[!UICONTROL Delivery outlines]** en la pestaña **[!UICONTROL Edit > Documents]** de la campaña correspondiente.

![Ficha Campaign Edit, subpestaña Documents, Delivery outlines con el vínculo Add a delivery outline.](assets/add-a-delivery-outline.png)


>[!NOTE]
>
>Si no puede ver esta pestaña, significa que esta capacidad no está disponible para esta campaña o que la entrega de correo directo no está habilitada en su instancia. Consulte la [configuración de la plantilla de campaña](marketing-campaign-templates.md#campaign-templates) o su contrato de licencia.

Después, haga clic **[!UICONTROL Add a delivery outline]** y cree la jerarquía de descripciones para la campaña:

1. Haga clic con el botón derecho del ratón en la raíz del árbol y seleccione **[!UICONTROL New > Delivery outlines]**.
1. Haga clic con el botón derecho en la descripción que acaba de crear y seleccione **[!UICONTROL New > Item]** o **[!UICONTROL New > Personalization fields]**.

![Árbol de descripciones de envío con el menú contextual: Nuevo > Elemento, Campos de personalización u Oferta.](assets/del-outline-add-new-item.png)

Una descripción puede contener elementos, campos de personalización y ofertas:

* Los elementos pueden ser documentos físicos, por ejemplo, a los que se hace referencia y que se describen aquí y se adjuntan al envío.
* Los campos de personalización permiten crear elementos de personalización relacionados con las entregas en lugar de con los destinatarios. Por lo tanto, es posible crear valores que se utilizarán en los envíos para un objetivo específico (oferta de bienvenida, descuento, etc.). Se crean en Adobe Campaign y se importan a la descripción mediante el vínculo **[!UICONTROL Import personalization fields...]**.

  ![Select ha abierto el cuadro de diálogo de campos de personalización con Pack, Gold y Premium, desde Importar campos de personalización.](assets/del-outline-perso-field.png)

  También pueden crearse directamente en la descripción haciendo clic en el icono **[!UICONTROL Add]** a la derecha del área de la lista.

  ![Lista de campos personalizados en un esquema de envío con valores ingresados y el icono Agregar a la derecha de la lista.](assets/add-del-outline-button.png)


### Selección de una descripción {#select-an-outline}

Para cada envío, puede seleccionar la descripción que desea asociar desde la sección reservada para la descripción de la extracción, como en el siguiente ejemplo:

![Ficha Correo directo de una entrega con el cuadro de diálogo Esquema de entrega de Select a en el que se enumeran Unidad B, Unidad C y Unidad A.](assets/select-delivery-outline.png)

El esquema seleccionado se muestra en la sección inferior de la ventana. Se puede editar mediante el icono a la derecha del campo o modificar mediante la lista desplegable:

![Ficha Correo directo de una entrega con el campo Descripción de entrega resaltado y la unidad C.](assets/delivery-outline-selected.png)

La pestaña **[!UICONTROL Summary]** de la entrega también muestra esta información:

![Pestaña Resumen de entrega con una flecha que señala al valor de Esquema de entrega, Unidad C.](assets/delivery-outline-in-dashboard.png)

### Resultado de la extracción {#extraction-result}

En el archivo extraído y enviado al proveedor de servicio, el nombre de la descripción y, en su caso, sus características (coste, descripción, etc.) se añaden al contenido de acuerdo con la información de la plantilla de exportación asociada al proveedor de servicio.

En el siguiente ejemplo, la etiqueta, el coste estimado y la descripción asociada con la entrega se añaden al archivo de extracción.

![Datos para extraer el paso de la plantilla de exportación con la columna de salida Etiqueta (esquema de envío/envío) resaltada.](assets/campaign-export-template.png)

El modelo de exportación debe estar asociado al proveedor de servicios seleccionado para la entrega. Consulte [esta sección](providers-stocks-and-budgets.md#create-service-providers-and-their-cost-structures).
