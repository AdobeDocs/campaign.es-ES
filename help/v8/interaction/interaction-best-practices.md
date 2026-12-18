---
product: campaign
title: Prácticas recomendadas de interacción de Adobe Campaign
description: Método de prácticas recomendadas para administrar el módulo de interacción en Adobe Campaign
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: 28f3a5bc-67f5-413e-b2ba-35c341f9ec5f
TQID: 'https://experienceleague.adobe.com/OUP5tiLtOXdnbtE-Q-Y673b2sinBqHj3071zUMc23bc'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1302'
ht-degree: 52%
---
# Prácticas recomendadas de interacción {#interaction-best-practices}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a seguir las prácticas recomendadas para las reglas de elegibilidad y la tabla de propuestas, y a configurar los espacios de ofertas en un mensaje de correo electrónico para evitar problemas y aumentar el rendimiento.

>[!ENDSHADEBOX]

## Recomendaciones generales {#general-recommendations}

La administración de ofertas en Adobe Campaign requiere una administración cuidadosa para funcionar de forma eficaz. Para evitar problemas, debe encontrar un equilibrio entre el número de contactos y el número de categorías de ofertas y ofertas.

Esta sección presenta las prácticas recomendadas para administrar el módulo **Interaction** en Adobe Campaign, incluidas las reglas de elegibilidad, los filtros predefinidos, las actividades de flujo de trabajo y las opciones de base de datos.

* Al **implementar y configurar interacciones**, debe tener en cuenta las siguientes recomendaciones:

  * Para el motor por lotes (generalmente utilizado en comunicaciones salientes como el correo electrónico), el rendimiento es la preocupación principal, ya que se pueden gestionar varios contactos al mismo tiempo. El típico obstáculo es el rendimiento de la base de datos.
  * La restricción principal del motor unitario (que generalmente se utiliza en comunicaciones entrantes como un banner en un sitio web) es la latencia, ya que alguien está esperando una respuesta. El típico obstáculo es el rendimiento de la CPU.
  * El diseño del catálogo de ofertas tiene un gran impacto en el rendimiento de Adobe Campaign.
  * Al trabajar con muchas ofertas, la práctica recomendada es dividirlas en varios catálogos de ofertas.

* A continuación se enumeran algunas prácticas recomendadas al trabajar con **reglas de elegibilidad**:

  * Simplificar las reglas. La complejidad de las reglas afecta al rendimiento a medida que amplía la búsqueda. Una regla compleja es cualquier regla que tenga más de cinco condiciones.
  * Para aumentar el rendimiento, las reglas se pueden dividir en diferentes filtros predefinidos que se comparten en varias ofertas.
  * Coloque las reglas de la categoría de oferta más restrictivas en la posición más alta posible del árbol. En este caso, ponga en primer lugar el filtro para la mayoría de contactos, reduciendo el número de objetivo y evitará que se procesen más reglas.
  * Coloque las reglas más pesadas en términos de tiempo o procesamiento en la parte inferior del árbol. De este modo, estas reglas sólo se ejecutarán para el público destinatario restante.
  * Comience en una categoría específica para evitar el escaneo del árbol completo.
  * Para ahorrar tiempo de procesamiento, precalcule se añade en lugar de crear reglas complejas con uniones. Para ello, intente almacenar los datos del cliente en una tabla de referencia que se pueda buscar en reglas de elegibilidad.
  * Utilice un número mínimo de ponderaciones para limitar el número de consultas.
  * Se recomienda tener un número limitado de ofertas por espacio de oferta. Esto garantiza una recuperación más rápida de las ofertas en un espacio determinado.
  * Utilice índices, especialmente en las columnas de búsqueda utilizadas frecuentemente.

* A continuación se enumeran algunas prácticas recomendadas con respecto a la **tabla de propuestas**:

  * Utilice un número mínimo de reglas para realizar el procesamiento lo más rápidamente posible.
  * Limite el número de registros de la tabla de propuestas: mantenga únicamente los registros necesarios para realizar el seguimiento de su actualización de estado y lo que necesita las reglas, luego archívelo en otro sistema.
  * Realice un mantenimiento intensivo de la base de datos en la tabla de propuestas, como la reconstrucción de índices o la recreación de la tabla.
  * Limite el número de proposiciones solicitadas por destino. No configure más de lo que realmente va a utilizar.
  * Evite las uniones lo máximo posible en los criterios de regla.

## Sugerencias al administrar ofertas {#tips-managing-offers}

Esta sección contiene consejos más detallados sobre la administración de ofertas y el uso del módulo Interacción en Adobe Campaign.

### Varios espacios de oferta en un correo electrónico {#multiple-offer-spaces}

Cuando se incluyen ofertas en las entregas, las ofertas generalmente se seleccionan de forma ascendente en el flujo de trabajo de Campaign a través de una actividad de flujo de trabajo **Enrichment** (u otra actividad similar).

Al seleccionar ofertas en una actividad **Enrichment**, puede elegir qué espacio de oferta utilizar. Sin embargo, independientemente del espacio de oferta seleccionado, el menú de personalización de la entrega depende del espacio de oferta configurado en la entrega.

En el ejemplo siguiente, el espacio de oferta seleccionado en la entrega es **[!UICONTROL Email (Environment - Recipient)]**:

![Sección de selección de ofertas de una entrega con el campo Espacio de ofertas establecido en Correo electrónico (Entorno - Destinatario).](assets/Interaction-best-practices-offer-space-selected.png)

Si el espacio de oferta seleccionado en la entrega no tiene una función de renderización HTML configurada, no la va a ver en el menú de entrega y no va a estar disponible para su selección. Esto es independiente del espacio de oferta seleccionado en la actividad **Enrichment**.

En el ejemplo siguiente, la función de renderización HTML está disponible en la lista desplegable porque el espacio de oferta seleccionado en la entrega tiene una función de renderización:

![Menú de campo de Personalization con Propuestas, propuesta y la opción de procesamiento de HTML resaltadas.](assets/Interaction-best-practices-HTML-rendering.png)

Esta función inserta un código como: `<%@ include proposition="targetData.proposition" view="rendering/html" %>`.

Al seleccionar la propuesta, el valor del atributo de **[!UICONTROL view]** es el siguiente:
* “rendering/html”: renderización html. Utiliza la función de renderización HTML.
* “offer/view/html”: contenido html. No utiliza la función de renderización HTML. Solo incluye el campo HTML.

Cuando se incluyen varios espacios de oferta en una entrega por correo electrónico único y algunos de ellos tienen funciones de renderización y otros no, se debe recordar qué ofertas utilizan qué espacios de oferta y qué espacios de oferta tienen funciones de renderización.

Por lo tanto, para evitar cualquier problema, se recomienda que todos los espacios de oferta tengan una función de renderización HTML definida, aunque el espacio de oferta solo requiera contenido HTML.

### Establecer la clasificación en la tabla del registro de propuestas {#rank-proposition-log-table}

Los espacios de oferta tienen la capacidad de almacenar datos en la tabla de propuesta cuando se generan o aceptan propuestas:

![Pestaña Almacenamiento de un espacio de ofertas con las expresiones de estado En propuesta y En aceptación y ruta de almacenamiento.](assets/Interaction-best-practices-offer-space-storage.png)

Sin embargo, esto solo se aplica a las interacciones entrantes.

También es posible almacenar datos adicionales en la tabla de propuestas cuando se utilizan interacciones salientes y también cuando se utilizan ofertas salientes sin el módulo de interacción.

Cualquier campo de la tabla temporal del flujo de trabajo cuyo nombre coincida con el nombre de un campo de la tabla de propuestas se copia en el mismo campo de la tabla de propuestas.

Por ejemplo, al seleccionar una oferta manualmente (sin interacción) en una actividad de flujo de trabajo **Enrichment**, los campos estándar se definen de la siguiente manera:

![Columnas de salida de una actividad de enriquecimiento con los campos estándar para una oferta seleccionada manualmente.](assets/Interaction-best-practices-manual-offer-std-fields.png)

Se pueden agregar campos adicionales, como un campo `@rank`:

![Columnas de salida de una actividad de enriquecimiento con un campo de clasificación agregado para la propuesta.](assets/Interaction-best-practices-manual-offer-add-fields.png)

Dado que hay un campo en la tabla de propuestas denominado `@rank`, el valor de la tabla temporal del flujo de trabajo se copiará.

Para obtener más información sobre el almacenamiento de campos adicionales en la tabla de propuestas, consulte [Almacenar calificaciones y consideraciones de ofertas](interaction-send-offers.md#storing-offer-rankings-and-weights).

En el caso de las ofertas salientes con interacción, esto resulta útil cuando se seleccionan varias ofertas y se desea registrar en qué orden se van a mostrar en un mensaje de correo electrónico.

También puede almacenar metadatos adicionales directamente en la tabla de propuestas, como el nivel de gasto actual, para mantener registros históricos sobre el gasto en el momento en que se generaron las ofertas.

Al utilizar la interacción saliente, se puede agregar el campo `@rank`, como en el ejemplo anterior, pero su valor se establece automáticamente en función del orden devuelto por la interacción. Por ejemplo, si utiliza Interacción para seleccionar tres ofertas, el campo `@rank` tendrá los valores 1, 2 y 3 devueltos.

Al utilizar la interacción y seleccionar ofertas manualmente, el usuario puede combinar ambos métodos. Por ejemplo, el usuario puede establecer manualmente el campo `@rank` como 1 para la oferta seleccionada manualmente y utilizar una expresión como `"1 + @rank"` para las ofertas devueltas por interacción. Si damos por supuesto que la interacción selecciona tres ofertas, las ofertas devueltas por ambos métodos se van a clasificar de 1 a 4:

![Columnas de salida que combinan la interacción de oferta con una expresión de clasificación 1 + para establecer la clasificación manualmente.](assets/Interaction-best-practices-manual-offer-combined.png)

### Ampliar el esquema nms:offer {#extending-nms-offer-schema}

Al ampliar el esquema nms:offer, asegúrese de seguir la estructura predeterminada ya configurada:
* Defina cualquier campo nuevo para almacenamiento de contenido en `<element name="view">`.
* Cada nuevo campo debe definirse dos veces. Una vez como campo XML normal y una vez como campo XML CDATA con “_jst” anexado al nombre. Por ejemplo:

  ```xml
  <element label="Price" name="price" type="long" xml="true"/>
  <element advanced="true" label="Script price" name="price_jst" type="CDATA" xml="true"/>
  ```

* Todos los campos que contengan direcciones URL que se van a rastrear deben colocarse bajo `<element name="trackedUrls">` que se encuentra en `<element name="view" >`.
