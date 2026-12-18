---
title: Envío de una oferta con interacción de Campaign
description: Obtenga información sobre cómo enviar una oferta
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: d39b1768-4c39-4d64-b9b6-d9c9424a2b0d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/K-eSL7fzZ0mPQgyumhnWSDBPbvkEml80n0aGrJWazd8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1606'
ht-degree: 46%
---
# Enviar una oferta{#send}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a insertar ofertas en una entrega, seleccionar una categoría o temas para que pueda refinar la elección de ofertas del motor y presentar ofertas en flujos de trabajo con las actividades Enriquecimiento, Motor de ofertas y Ofertas por celda.

>[!ENDSHADEBOX]

Para que el motor de oferta pueda seleccionar una oferta, debe aprobarse y estar disponible en un entorno **Live**. [Más información](interaction-offer.md#approve-offers)

La presentación de ofertas mediante un canal de comunicación saliente se realiza mediante envíos directos por correo postal, correo electrónico o móviles. También puede utilizar el modo unitario con mensajes transaccionales (Centro de mensajes).

## Inserción de una oferta en una entrega {#offer-into-a-delivery}

Para insertar propuestas de oferta en una entrega, siga los pasos a continuación:

1. En la ventana de envío, haga clic en el icono **Ofertas**.

   ![Envío de correo electrónico con el botón Ofertas, abriendo el cuadro de diálogo Administración de ofertas con un campo vacío Espacio de ofertas](assets/offer_delivery_001.png)

1. Seleccione el espacio que coincida con el entorno de la oferta.

   ![Espacio de ofertas desplegable en el cuadro de diálogo Administración de ofertas que enumera los espacios de ofertas de correo electrónico disponibles](assets/offer_delivery_002.png)

1. Para perfeccionar la elección de las ofertas de motor, seleccione la categoría desde la que se presentan las ofertas, o bien uno o varios temas. Solo se recomienda utilizar uno de estos campos a la vez para evitar sobrecargar las restricciones.

   ![Cuadro de diálogo de administración de ofertas con la lista desplegable Categoría que enumera las categorías del catálogo de ofertas](assets/offer_delivery_003.png)

   ![Cuadro de diálogo de administración de ofertas con el campo Temas completado](assets/offer_delivery_004.png)

1. Especifique el número de ofertas que desea insertar en el cuerpo de la entrega.

   ![Cuadro de diálogo de administración de ofertas con el campo Número de propuestas por mensaje establecido en 2](assets/offer_delivery_005.png)

1. Seleccione la opción **[!UICONTROL Exclude non-eligible recipients]** si es necesario. [Más información](#parameters-for-calling-offer-engine)

   ![Cuadro de diálogo de administración de ofertas con la opción Excluir destinatarios no elegibles seleccionada](assets/offer_delivery_006.png)

1. Si es necesario, seleccione la opción **[!UICONTROL Do not display anything if no offers are selected]**. [Más información](#parameters-for-calling-offer-engine)

   ![Cuadro de diálogo de administración de ofertas con la opción No mostrar nada si no se seleccionan ofertas seleccionada](assets/offer_delivery_007.png)

1. Inserte las propiedades en el contenido de la entrega mediante los campos combinados. El número de propuestas disponibles depende del modo en que se configura la visualización del motor y su orden depende de la prioridad de las ofertas.

   ![Ruta de acceso al menú de contenido de entrega Proposiciones, Proposiciones 2, Función de procesamiento, Procesamiento de HTML](assets/offer_delivery_008.png)

1. Finalice el contenido, pruebe y realice la entrega.

   ![El contenido de envío de correo electrónico con dos propuestas incluye scripts y el botón Enviar está resaltado](assets/offer_delivery_010.png)


### Parámetros del motor de oferta {#parameters-for-calling-offer-engine}

* **[!UICONTROL Space]**: espacio del entorno de oferta que debe seleccionarse para activar el motor de oferta.
* **[!UICONTROL Category]**: carpeta específica en la que se ordenan las ofertas. Si no se especifica ninguna categoría, el motor de oferta tendrá en cuenta todas las ofertas contenidas en el entorno, a menos que se seleccione un tema.
* **[!UICONTROL Themes]**: palabras clave definidas en sentido ascendente en las categorías. Estos actúan como un filtro y permiten refinar la cantidad de ofertas que se presentarán seleccionándolas de un conjunto de categorías.
* **[!UICONTROL Number of propositions]**: número de ofertas que devuelve el motor que se puede insertar en el cuerpo de la entrega. Si no se insertan en el mensaje, las ofertas se generarán, pero no se presentarán.
* **[!UICONTROL Exclude non-eligible recipients]**: esta opción permite activar o desactivar la exclusión de destinatarios para los que no haya suficientes ofertas aptas. El número de propuestas puede ser inferior al número solicitado de propuestas. Si se selecciona este cuadro, los destinatarios que no tengan suficientes propuestas se excluirán de la entrega. Si no selecciona esta opción, estos destinatarios no se excluirán, pero no tendrán el número solicitado de propuestas.
* **[!UICONTROL Do not display anything if no offer is selected]**: esta opción le permite elegir cómo se procesará el mensaje en caso de que una de las propuestas no exista. Cuando se activa esta casilla, no se muestra la representación de la propuesta que falta y no aparecerá ningún contenido en el mensaje para esta propuesta. Si el cuadro no está activado, el mensaje en sí se cancela durante la entrega y los destinatarios ya no recibirán ningún mensaje.

## Envío de ofertas en flujos de trabajo{#offer-via-wf}

Varias actividades de flujo de trabajo permiten definir la forma en que se presentan las ofertas:

* Enriquecimiento
* Motor de oferta
* Ofertas por celda

### Enriquecimiento {#enrichment}

La actividad **Enrichment** permite agregar ofertas o vínculos a ofertas para destinatarios de envíos.[Más información](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/enrichment.html?lang=es){target="_blank"}.

Por ejemplo, puede ampliar los datos de una consulta al destinatario antes de una entrega.

![Flujo de trabajo con una actividad Consulta, Enriquecimiento y Envío por correo directo vinculado por transiciones de resultados](assets/int_enrichment_offer1.png)

Existen dos métodos para especificar propuestas de oferta.

* Especificación de una oferta o acceso al motor de oferta.
* Referencia al vínculo de una oferta.

#### Especificación de una oferta o acceso al motor de ofertas {#specifying-an-offer-or-a-call-to-the-offer-engine}

Después de configurar su actividad **Consulta**:

1. Agregue y abra una actividad **Enrichment**.
1. En la pestaña **[!UICONTROL Enrichment]**, seleccione **[!UICONTROL Add data]**.
1. Seleccione **[!UICONTROL An offer proposition]** en los tipos de datos que desea añadir.

   ![Asistente para datos adicionales con la opción Propuesta de oferta seleccionada](assets/int_enrichment_offer2.png)

1. Especifique un identificador y una etiqueta para la propuesta a añadir.
1. Especifique la selección de la oferta. Hay dos formas de hacerlo:

   * **[!UICONTROL Search for the best offer in a category]**: marque esta opción y especifique los parámetros de recurso del motor de oferta (espacio de oferta, categoría o tema(s), fecha de contacto, número de ofertas que desea mantener). Según estos parámetros, el motor calculará automáticamente las ofertas a agregar. Se recomienda completar el campo **[!UICONTROL Category]** o el campo **[!UICONTROL Theme]** en vez de ambos al mismo tiempo.

     ![Paso de propuesta de oferta establecido para buscar la mejor oferta de una categoría, con espacio, categoría y ofertas que mantener](assets/int_enrichment_offer3.png)

   * **[!UICONTROL A pre-defined offer]**: marque esta opción y especifique un espacio de oferta, una oferta específica y una fecha de contacto para configurar directamente la oferta que desee agregar, sin recurrir al motor de oferta.

     ![Paso de propuesta de oferta establecido en una oferta predefinida, con los campos Espacio y Oferta](assets/int_enrichment_offer4.png)

1. A continuación, configure una actividad de envío que corresponda al canal elegido. [Más información](#offer-into-a-delivery)

   >[!NOTE]
   >
   >El número de propuestas disponibles para la vista previa depende de la configuración realizada en la actividad de enriquecimiento y no de cualquier configuración realizada directamente en la entrega.

#### Referencia al vínculo de una oferta {#referencing-a-link-to-an-offer}

También puede hacer referencia a un vínculo de oferta en una actividad **Enrichment**.

Para realizar esto, siga los pasos a continuación:

1. En la pestaña **[!UICONTROL Enrichment]** de la actividad, seleccione **[!UICONTROL Add data]**.
1. En la ventana donde se elige el tipo de datos a añadir, seleccione **[!UICONTROL A link]**.
1. Seleccione el tipo de vínculo que desea establecer y su destino. En este caso, el destino es el esquema de oferta.

   ![Paso de definición de vínculo con un vínculo cuyo destino siempre está disponible y el esquema de ofertas de marketing como destino](assets/int_enrichment_link1.png)

1. Especifique el vínculo entre los datos de la lista entrante en la actividad de enriquecimiento (lista de destinatarios) y la lista de oferta. Por ejemplo, se puede vincular un código de oferta a un destinatario.

   ![Las condiciones de unión de la definición de vínculo que coinciden con el campo de origen cryptedId del campo de código de destino](assets/int_enrichment_link2.png)

1. A continuación, configure una actividad de envío que corresponda al canal elegido. [Más información](#offer-into-a-delivery)

   >[!NOTE]
   >
   >El número de propuestas disponibles para la vista previa depende de la configuración realizada en la entrega.

#### Puntuaciones y consideraciones de ofertas de tienda {#storing-offer-rankings-and-weights}

De manera predeterminada, cuando se usa una actividad **Enrichment** para entregar ofertas, sus calificaciones y sus consideraciones no se almacenan en la tabla de propuestas.

>[!NOTE]
>
>La actividad **[!UICONTROL Offer engine]** almacena esta información de forma predeterminada.

Sin embargo, se puede almacenar esta información de la siguiente manera:

1. Cree una llamada al motor de oferta en una actividad ampliada colocada después de una consulta y antes de una actividad de entrega. [Más información](#specifying-an-offer-or-a-call-to-the-offer-engine)
1. En la ventana principal de la actividad, seleccione **[!UICONTROL Edit additional data...]**

   ![Actividad de enriquecimiento con el vínculo Editar datos adicionales resaltado, que enumera los datos de la propuesta](assets/ita_enrichment_rankweight_1.png)

1. Añada las columnas **[!UICONTROL @rank]** para la clasificación y **[!UICONTROL @weight]** para las ponderaciones de la oferta.

   ![Cuadro de diálogo de columnas adicionales de Select con las columnas de salida Weight y Ranking agregadas en la propuesta](assets/ita_enrichment_rankweight_2.png)

1. Confirme su adición y guarde el flujo de trabajo.

La entrega almacena automáticamente la clasificación y las consideraciones de las ofertas. Esta información está visible en la pestaña de la entrega **[!UICONTROL Offers]**.

### Motor de oferta {#offer-engine}

La actividad **[!UICONTROL Offer engine]** también le permite especificar una llamada al motor de oferta antes de la entrega.

Para obtener más información sobre la actividad **Motor de ofertas**, consulte [esta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offer-engine.html?lang=es){target="_blank"}.

Esta actividad funciona con el mismo principio que la actividad **Enrichment** con acceso al motor, al enriquecer los datos de población entrantes con una oferta calculada por el motor antes de una entrega.

![Flujo de trabajo con una consulta, un motor de oferta y una actividad de envío de correo directo vinculada por transiciones de resultados](assets/int_offerengine_activity2.png)

Después de configurar su actividad **Consulta**:

1. Añada y abra una actividad **[!UICONTROL Offer engine]**.
1. Complete los distintos campos disponibles para especificar el uso de los parámetros del motor de oferta (espacio de oferta, categoría o tema, fecha de contacto, número de ofertas que desea mantener). Según estos parámetros, el motor calculará automáticamente las ofertas a agregar.

   >[!CAUTION]
   >
   >Si utiliza esta actividad, solo se almacenará la oferta que se haya utilizado en la entrega.

   ![Actividad del motor de oferta con el espacio de oferta, la categoría de oferta y el número de propuestas a calcular](assets/int_offerengine_activity1.png)

1. A continuación, configure una actividad de envío que corresponda al canal elegido. [Más información](#inserting-an-offer-proposition-into-a-delivery)

### Ofertas por celda {#offers-by-cell}

La actividad **[!UICONTROL Offers by cell]** permite distribuir la población entrante (desde una consulta por ejemplo) en varios segmentos y especificar una oferta para presentar a cada uno de estos segmentos.

Para obtener más información sobre la actividad **Oferta por celda**, consulte [esta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offers-by-cell.html?lang=es){target="_blank"}.

Para ello, utilice el proceso siguiente:

1. Una vez que haya especificado la población destinataria, añada la actividad **[!UICONTROL Offers by cell]** y ábrala.
1. En la pestaña **[!UICONTROL General]**, seleccione el espacio de oferta en el que desea presentar las ofertas.
1. En la pestaña **[!UICONTROL Cells]**, especifique los diferentes subconjuntos con el botón **[!UICONTROL Add]**:

   * Especifique la población del subconjunto utilizando las reglas de filtrado y limitación disponibles.
   * A continuación, seleccione la oferta que desea presentar al subconjunto. Las ofertas disponibles son las admitidas en el entorno de oferta seleccionado en el paso anterior.

     ![Actividad de subconjunto con un espacio de oferta de correo electrónico y la lista desplegable de ofertas que enumera las ofertas disponibles](assets/int_offer_per_cell1.png)

1. A continuación, configure una actividad de envío que corresponda al canal elegido.

<!--
## Delivering with delivery outlines {#delivering-with-delivery-outlines}

You can also present offers in a delivery using delivery outlines.

For more information on delivery outlines, refer to the Campaign - MRM guide.

1. Create a new campaign or access an existing campaign.
1. Access the delivery outlines via the campaign's **[!UICONTROL Edit]** > **[!UICONTROL Documents]** tab.
1. Add an outline then insert as many offers as you like into it by right-clicking on the outline and selecting **[!UICONTROL New]** > **[!UICONTROL Offer]**, then save the campaign.


1. Create a delivery whose delivery outlines you have access to (for example, a direct mail delivery).
1. When editing the delivery, click **[!UICONTROL Select a delivery outline]**.

   >[!NOTE]
   >
   >Depending on the type of delivery, this option can be found in the **[!UICONTROL Properties]** > **[!UICONTROL Advanced]** menu (for email deliveries for example).


1. Using the **[!UICONTROL Offers]** button, you can then configure the offer space as well as the number of offers to present in the delivery.


1. Add the propositions into the delivery body using the personalization fields (for more on this, refer to the [Inserting an offer proposition into a delivery](#inserting-an-offer-proposition-into-a-delivery) section), or in the case of a direct mail delivery, by editing the extraction file format.

   Propositions will be selected from the offers referenced in the delivery outline.

   >[!NOTE]
   >
   >Information regarding the offer rankings and weights is only saved in the proposition table if the offers are generated directly in the delivery.
-->
