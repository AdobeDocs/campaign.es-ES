---
product: campaign
title: Personalizar sus cubos
description: Conozca las prácticas recomendadas al implementar cubos en Adobe Campaign
feature: Reporting
role: Developer
level: Beginner
exl-id: 300aedd0-6b5d-4264-bd63-e26a41ab64db
TQID: 'https://experienceleague.adobe.com/-qDOwpBmI9ao2jCcHw4ex8Ft-qyIGnPggcQJuDdUAkQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1820'
ht-degree: 65%
---
# Personalizar sus cubos{#cube-custom}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agrupar valores con agrupamiento de datos, usar agregados y definir y personalizar medidas en los cubos para que pueda simplificar la visualización de datos y manipular grandes volúmenes de datos.

>[!ENDSHADEBOX]

## Agrupamiento de datos {#data-binning}

Utilice el agrupamiento de datos para simplificar la visualización de los datos agrupando valores según ciertos criterios. Según la información disponible, puede definir grupos de edad, agrupar dominios de correo electrónico, restringir a una enumeración de valores, restringir explícitamente los datos que desea mostrar y agrupar todos los demás datos en una línea o columna dedicada, etc.

En general, hay tres tipos de agrupamiento disponibles:

1. Uso de intervalos de valores definidos manualmente. Por ejemplo: edad, carro de compras promedio, número de envíos abiertos, etc. Para obtener más información, consulte [Definición de cada grupo](#defining-each-bin).
1. De forma dinámica, dependiendo de los valores de una [enumeración](../config/enumerations.md): solo se muestran los valores contenidos en la enumeración; los demás valores se agrupan en &#39;Otros&#39;. Para obtener más información, consulte [Administración dinámica de grupos](#dynamically-managing-bins).
1. Uso de intervalos de valores; todos los demás se agrupan. Por ejemplo, de 18 a 25 años de edad, de 26 a 59 años de edad y el resto. Para obtener más información, consulte [Creación de intervalos de calores](#creating-value-ranges).

Para habilitar el agrupamiento, marque la casilla adecuada al crear la dimensión.

![Cuadro de diálogo de creación de Dimension con la opción Habilitar agrupamiento seleccionada en Configurar agrupamiento.](assets/cube-class.png)

Puede crear bandejas manualmente o vincularlas a una [enumeración](../config/enumerations.md) existente.

Adobe Campaign también ofrece un asistente para el agrupamiento automático: los valores se pueden desglosar en “n” grupos o agrupar según los valores más frecuentes de la base de datos.

### Definición de cada grupo {#define-each-bin}

Para crear cada grupo individualmente, seleccione la opción **[!UICONTROL Define each bin]** y utilice la tabla para crear los distintos grupos.

![Configuración de agrupamiento de Dimension con la opción Define each bin seleccionada y una tabla Bins vacía.](assets/cube-binning.png)

Haga clic en el botón **[!UICONTROL Add]** para crear un nuevo grupo y enumere los valores que desea agrupar en dicho grupo.

![Cuadro de diálogo Nuevo grupo con una lista de valores, francés e italiano, y el botón Agregar para enumerar más valores.](assets/cube-add-new-bin.png)

En el siguiente ejemplo, los idiomas se agrupan en tres categorías: inglés/alemán/holandés, francés/italiano/español y otros.

![Dimensión de idioma con dos grupos: francés, italiano, español e inglés, alemán, holandés; otros valores etiquetados como Otros.](assets/cube-add-new-bin-2.png)

Puede utilizar una máscara SQL para combinar varios valores en un filtro. Para ello, en la columna **[!UICONTROL Yes]**, marque **[!UICONTROL Use an SQL mask]** e introduzca el filtro SQL que desea aplicar en la columna **[!UICONTROL Value or expression]**.

<!--In the example below, all email domains that start with **yahoo** (yahoo.fr, yahoo.com, yahoo.be, etc.), or with **ymail** (ymail.com, ymail.eu, etc.) will be grouped under the label **YAHOO!**, as well as addresses with the **rocketmail.com** domain.-->

### Administración dinámica de grupos {#dynamically-manage-bins}

Los valores se pueden administrar dinámicamente mediante enumeraciones. Esto significa que solo se muestran los valores contenidos en la enumeración. Cuando cambian los valores de la enumeración, el contenido del cubo se adapta automáticamente.

Para crear este tipo de agrupamiento de valores, siga los pasos siguientes:

1. Cree una nueva dimensión y habilite un agrupamiento.
1. Seleccione la opción **[!UICONTROL Dynamically link the values to an enumeration]** y seleccione la enumeración correspondiente.

   ![Vincule dinámicamente los valores a una opción de enumeración seleccionada, con la lista de enumeraciones disponibles abierta.](assets/cube-link-to-enum.png)

   Siempre que se actualizan los valores de la enumeración, los grupos coincidentes se adaptan automáticamente.

   Obtenga más información sobre las enumeraciones en [Administrar enumeraciones](../config/enumerations.md).

### Creación de rangos de valores {#create-value-ranges}

Puede agrupar los valores en rangos basados en un intervalo deseado.

Para definir intervalos manualmente, haga clic en el botón **[!UICONTROL Add]** y seleccione **[!UICONTROL Define a range]**:

A continuación, especifique los límites inferior y superior y haga clic en **[!UICONTROL Ok]** para confirmar.

### Generación de grupos automáticamente {#generate-bins-automatically}

También es posible generar grupos automáticamente. Para ello, haga clic en el vínculo **[!UICONTROL Generate bins...]**.

Puede:

* **[!UICONTROL Recover the most frequently used values]**

  Si genera 4 grupos, se muestran los 4 valores utilizados con más frecuencia, mientras que los demás se cuentan y se agrupan en la categoría &quot;Otros&quot;.

* **[!UICONTROL Generate bins in the form of slots]**

  Para el mismo ejemplo, Adobe Campaign crea automáticamente 4 ranuras de valor del mismo tamaño para mostrar los valores en la base de datos.

En este caso, el filtro seleccionado en el esquema de hechos se omite.

### Enumeraciones {#enumerations}

Para mejorar la relevancia y legibilidad de un informe, Adobe Campaign permite crear enumeraciones específicas para reagrupar valores diferentes en el mismo grupo. Se hace referencia en los cubos a estas enumeraciones, reservadas para las agrupaciones, y después se muestran en los informes.

Adobe Campaign también ofrece una enumeración de dominios que permite mostrar una lista de los dominios de correo electrónico de todos los contactos de la base de datos, reagrupados por ISP, como se muestra en el siguiente ejemplo:

![Informe de dominio de correo electrónico y origen del cliente con dominios de correo electrónico agrupados por ISP (AOL, Gratis, Gmail, Microsoft, Yahoo, Otros).](assets/nmx_report_sample.png)

Se crea mediante la siguiente plantilla:

La enumeración ![Domains se ha establecido en Reserved at binning, con sus valores (AOL, Free, Gmail, Microsoft, Yahoo) y alias de dominio.](assets/nmx_enum_domain.png)

Para crear un informe con esta enumeración, cree un cubo con la dimensión **[!UICONTROL Email domain]**. Elija la opción **[!UICONTROL Enable binning]** luego **[!UICONTROL Dynamically link the values to an enumeration]**. A continuación, seleccione la enumeración **Dominios** como se muestra arriba. Todos los valores que no tengan un alias especificado se reagrupan con la etiqueta **Otros**.

Luego, cree un informe basado en este cubo para mostrar los valores.

Solo se debe modificar la enumeración para actualizar el informe relacionado. Por ejemplo, cree el valor **Adobe** y añada el alias **adobe.com**, y el informe se actualiza automáticamente con el valor de Adobe al nivel de la enumeración.

![Agregando el alias neolane.com a la enumeración Domains, que agrega una línea Neolane al informe.](assets/nmx_add_alias.png)

La enumeración **[!UICONTROL Domains]** se utiliza para generar informes integrados que muestran la lista de dominios. Para adaptar el contenido de estos informes, se puede editar esta lista.

Puede crear otras enumeraciones reservadas para agrupamiento y utilizarlas en otros cubos: todos los valores de alias se reagrupan en las bandejas especificadas en la primera pestaña de enumeración.

Obtenga más información acerca de las enumeraciones en [Configuración de la interfaz de Campaign](../../v8/config/ui-settings.md).

## Agregados en cubos {#calculate-and-use-aggregates}

Los volúmenes de datos más grandes se pueden calcular en acumulados.

Los acumulados son útiles para manipular grandes volúmenes de datos. Se actualizan automáticamente según la configuración definida en la casilla de flujo de trabajo dedicado para integrar los datos recopilados más recientemente en los indicadores

Los acumulados se definen en la pestaña correspondiente de cada cubo.

![Pestaña Agregados de un cubo en el Explorador, que enumera los agregados del cubo con el botón Agregar.](assets/cube-agregate.png)

>[!NOTE]
>
>El flujo de trabajo para actualizar los cálculos acumulados se puede configurar en el propio acumulado, o el acumulado se puede actualizar a través de un flujo de trabajo externo vinculado al cubo correspondiente.

Para crear un nuevo acumulado, siga los siguientes pasos:

1. Haga clic en la pestaña **[!UICONTROL Aggregates]** del cubo y, a continuación, haga clic en el botón **[!UICONTROL Add]**.
1. Introduzca una etiqueta del acumulado y añada las dimensiones que desea calcular.
1. Seleccione una dimensión y un nivel. Repita este proceso para cada dimensión y cada nivel.
1. Haga clic en la pestaña **[!UICONTROL Workflow]** para crear el flujo de trabajo de acumulación.

   * La actividad **[!UICONTROL Scheduler]** permite definir la frecuencia de las actualizaciones del cálculo. El planificador se detalla en [Configuración de la actividad del planificador](../../automation/workflow/scheduler.md#configuring-scheduler-activity).
   * La actividad **[!UICONTROL Aggregate update]** permite seleccionar el modo de actualización que desea aplicar: completo o parcial.

     De forma predeterminada, se lleva a cabo una actualización completa durante cada cálculo. Para habilitar una actualización parcial, seleccione la opción correspondiente y defina las condiciones de actualización.

## Definición de medidas {#define-measures}

Los tipos de medidas se definen en la pestaña **[!UICONTROL Measures]** del cubo. Puede calcular sumas, promedios, desviaciones, etc.

Puede crear tantas medidas como sea necesario: después, seleccione la medida que desee mostrar u ocultar en la tabla. Para obtener más información, consulte [esta sección](#displaying-measures).

Para definir una nueva medida, siga los siguientes pasos:

1. Haga clic en el botón **[!UICONTROL Add]** situado encima de la lista de medidas y seleccione el tipo de medida y la fórmula que desea calcular.

   ![Cuadro de diálogo de creación de medidas con la lista de operadores abierta: Recuento, Suma, Mínimo, Máximo, Promedio y otros.](assets/cube-create-a-measure.png)

1. Si es necesario, y dependiendo el operador, elija la expresión correspondiente a la operación.

   El botón **[!UICONTROL Advanced selection]** permite crear fórmulas de cálculo complejas. Para obtener más información, consulte [Consulta](../../automation/workflow/query.md).

1. El vínculo **[!UICONTROL Filter the measure data...]** permite restringir el campo de cálculo y aplicarlo solo a datos específicos de la base de datos.

   ![Condiciones de filtro de una medida, con la lista de operadores abierta en la expresión BasketMusic.](assets/cube-create-measure-2.png)

1. Introduzca la etiqueta de la medida y añada una descripción; luego, haga clic en **[!UICONTROL Finish]** para crearla.

## Personalizar medidas {#display-measures}

Se puede configurar la visualización de las medidas en la tabla según sus necesidades:

* la secuencia de visualización de las medidas. [Más información](#display-sequence)
* la información que se desea mostrar u ocultar en el informe. [Más información](#configuring-the-display)
* qué medidas mostrar: porcentaje, total, número de decimales, etc. [Más información](#changing-the-type-of-measure-displayed)

### Secuencia de visualización {#display-sequence}

Las medidas calculadas en el cubo se configuran mediante el botón **[!UICONTROL Measures]**.

Mueva las líneas para cambiar la secuencia de visualización. En el ejemplo siguiente, los datos franceses se mueven al final de la lista: esto significa que se muestran en la última columna.

![Ventana de configuración de medidas donde, al arrastrar la medida francesa al final, se mueve su columna al final del informe.](assets/cube-in-report-settings.png)

### Configuración de la visualización {#configuring-the-display}

La configuración de las medidas, líneas y columnas se puede realizar individualmente para cada medida o en general. Un icono específico permite acceder a la ventana de selección del modo de visualización.

* Haga clic en el icono **[!UICONTROL Edit the configuration of the pivot table]** para acceder a la ventana de configuración.

  Puede elegir si desea mostrar o no las etiquetas de las medidas, así como configurar su diseño (líneas o columnas).

![Cuadro de diálogo de configuración de tabla dinámica con las opciones de Lista de orientación (en filas, en columnas), Etiquetas, Alineación y Pie de ilustración.](assets/cube-pivot-table-config-details.png)

Las opciones de color permiten resaltar valores importantes para facilitar la lectura.

![Configuración de tabla dinámica con la sección Colorear: Activar, Medida utilizada, Límite inferior, Límite superior y Escala de color.](assets/cube-pivot-table-color.png)

### Modificación del tipo de medida mostrada {#changing-the-type-of-measure-displayed}

En cada medida, se puede definir la unidad y el formato que se va a aplicar.

![Configurar la ventana de medidas con Etiqueta, Formato, Número de decimales, Ubicación de unidad y Unidad para una medida.](assets/cube-pivot-table-config-units.png)

## Uso compartido del informe {#share-a-report}

Una vez configurado el informe, puede guardarlo y compartirlo con otros operadores.

Para ello, haga clic en el icono **[!UICONTROL Show the report properties]** y habilite la opción **[!UICONTROL Share this report]**.

![Cuadro de diálogo Propiedades del informe con la opción Compartir el informe establecida en Sí, más los campos Categoría y Relevancia.](assets/cube_share_option.png)

Especifique la categoría a la que pertenece el informe, así como su relevancia. <!--For more on this, refer in [this page](../../reporting/using/configuring-access-to-the-report.md#report-display-context) to the **Display sequence** and **Defining the filtering options** sections.-->

Para confirmar estos cambios, debe guardar el informe.

## Creación de filtros {#create-filters}

Es posible crear filtros para ver una sección de los datos.

Para ello, haga lo siguiente:

1. Haga clic en el icono **[!UICONTROL Add a filter]**.

   ![Barra de herramientas de informes con el icono Agregar filtro resaltado encima de la tabla dinámica Clientes por compañía.](assets/cube_add_filter.png)

1. Seleccione la dimensión del filtro correspondiente.

1. Seleccione el tipo de filtro y su nivel de precisión.

   ![Agregue un cuadro de diálogo de filtro con casillas de verificación para seleccionar los intervalos de valores que desea conservar, como los intervalos de edad.](assets/cube_ceate_filter.png)

1. Una vez creado, el filtro se muestra encima del informe.

   Haga clic en el filtro para editarlo. Haga clic en la cruz para eliminarlo.

   Puede combinar tantos filtros como sea necesario: todos se muestran en esta área.

   ![Área de filtro encima del informe que muestra tres filtros combinados: Ciudad, Empresa y Edad.](assets/cube_multiple_filters.png)

Cada vez que se modifica un filtro (añadido, eliminado, modificado), se debe volver a calcular el informe.

Los filtros también se pueden crear en función de una selección. Para ello, seleccione las celdas de origen, las líneas y las columnas y, a continuación, haga clic en el icono **[!UICONTROL Add a filter]**.

Para seleccionar una línea, columna o celda, haga clic en ella. Para anular la selección, haga clic de nuevo.

![mi informe CLIENTES con la línea LONDRES seleccionada y el filtro en el icono de selección resaltado.](assets/cube_create_filter_from_selection.png)

El filtro se aplica automáticamente y se añade a la zona de filtro encima del informe.

![Informe filtrado en Londres, con el filtro Ciudad = Londres mostrado en el área de filtro encima del informe.](assets/cube_create_filter_display.png)
