---
title: Creación de un cubo en Adobe Campaign
description: Aprenda a crear cubos
feature: Reporting
role: Developer
level: Beginner
exl-id: 03a6816b-e51a-4eaf-ab76-02d24f97ba46
TQID: 'https://experienceleague.adobe.com/XLxFJOA5J9hP-CxI3JmYBHyvCBZyerwJYBrX1IkvrMY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1037'
ht-degree: 23%
---
# Crear un cubo{#create-a-cube}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo seleccionar la tabla de trabajo, definir dimensiones y generar indicadores para un cubo para que pueda exportar datos directamente en un informe o insertar una tabla dinámica basada en un cubo.

>[!ENDSHADEBOX]

## Espacio de trabajo de cubos {#cube-workspace}

Para acceder a los cubos, vaya a **[!UICONTROL Administration > Configuration > Cubes]** desde el explorador de Campaign.

![Nodo de cubos en Administration > Configuration en el explorador, con la lista de cubos y los detalles del cubo seleccionado](assets/cube-node.png)

Con los cubos puede:

* Exporte los datos directamente en un informe, diseñado en la ficha **[!UICONTROL Reports]** de la plataforma Adobe Campaign.

  Para ello, cree un nuevo informe y seleccione el cubo que desee utilizar.

  ![Creando un nuevo informe a partir de las plantillas de cubo disponibles, con Destinatarios seleccionados y una etiqueta introducida antes de Crear](assets/create-new-cube.png)

  Los cubos aparecen como plantillas basadas en los informes creados. Una vez que haya elegido una plantilla, haga clic en **[!UICONTROL Create]** para configurar y ver el nuevo informe.

  Puede adaptar las medidas, cambiar el modo de visualización o configurar la tabla y, a continuación, mostrar el informe usando el botón principal.

  ![Nuevo informe basado en un cubo, con campos Measures, Age y Country/Region y el botón para mostrar la tabla dinámica](assets/display-cube-table.png)

* Hacer referencia a un cubo en la casilla **[!UICONTROL Query]** de un informe para utilizar sus indicadores, como se muestra a continuación:

  ![Actividad de consulta de un informe con la opción Usar un cubo seleccionada y un cubo seleccionado en el campo Cubo](assets/cube-report-query.png)

* Inserte una tabla dinámica basada en un cubo en cualquier página de un informe. Para ello, haga referencia al cubo que desee utilizar en la pestaña **[!UICONTROL Data]** de la tabla dinámica de la página correspondiente.

  ![Ficha Datos de una tabla dinámica en una página de informe, con un cubo seleccionado en el campo Cubo y dimensiones Edad y Ciudad](assets/cube-in-a-report.png)

  Para obtener más información sobre esto, consulte [Exploración de los datos en un informe](cube-tables.md#explore-the-data-in-a-report).


>[!CAUTION]
>
>Se requieren permisos de administrador para crear cubos.
>

## Crear un cubo{#cube-create}

Antes de crear un informe de cubo, identifique las dimensiones y medidas relevantes y créelas en el cubo.

Para crear un cubo, siga los siguientes pasos:

1. Seleccione la tabla de trabajo. [Más información](#select-the-work-table).
1. Defina las dimensiones. [Más información](#define-dimensions).
1. Defina las medidas. [Más información](#build-indicators).
1. Cree acumulados (opcional). [Más información](customize-cubes.md#calculate-and-use-aggregates).

En el siguiente ejemplo, aprenda a crear rápidamente un cubo simple en un informe para exportar sus medidas.

### Seleccione la tabla de trabajo {#select-the-work-table}

Para crear un cubo, siga los pasos a continuación:

1. Haga clic en el botón **[!UICONTROL New]** situado sobre la lista de cubos.

   ![Cuadro de diálogo de nuevo cubo con las opciones de origen de hechos, el campo de esquema de hechos, una etiqueta y el botón Guardar](assets/create-a-cube.png)

1. Select el esquema que contiene los elementos que desea explorar (también conocido como &quot;esquema de hechos&quot;). En este ejemplo, seleccione la tabla predeterminada **Destinatario**.
1. Haga clic en **[!UICONTROL Save]** para crear el cubo: se agrega a la lista de cubos. Ahora puede utilizar las pestañas para configurarlo.

1. Haga clic en **[!UICONTROL Filter the source data...]** para aplicar los cálculos de este cubo a los datos de la base de datos.

   ![Pestaña Cubo general con el vínculo Filtrar los datos de origen abriendo el cuadro de diálogo Editar filtro con la condición Edad mayor que 18](assets/cube-filter-source.png)

### Defina las dimensiones {#define-dimensions}

Una vez creado el cubo, defina sus dimensiones. Las dimensiones son los ejes de análisis definidos para cada cubo en función de su esquema de hechos relacionado. Estas son las dimensiones exploradas en el análisis, como el tiempo (año, mes, fecha), una clasificación de productos o contratos (familia, referencia, etc.), un segmento de población (por ciudad, grupo de edad, estado, etc.).

Para crear dimensiones, siga los pasos a continuación:

1. Vaya a la pestaña **[!UICONTROL Dimension]** del cubo y haga clic en el botón **[!UICONTROL Add]** para crear una nueva dimensión.
1. En **[!UICONTROL Expression field]**, haga clic en el icono **[!UICONTROL Edit expression]** para seleccionar el campo que contiene los datos relevantes.

   ![Pestaña Dimensiones con el botón Agregar y el cuadro de diálogo nueva dimensión; el icono Editar expresión selecciona el campo](assets/cube-add-dimension.png)

1. En este ejemplo, se selecciona el destinatario **Age**. Para este campo, se puede definir el agrupamiento para reunir las edades y facilitar la lectura de la información. Se recomienda utilizar un agrupamiento cuando exista la probabilidad de que haya varios valores separados.

Para ello, marque la opción **[!UICONTROL Enable binning]**. [Más información](customize-cubes.md#data-binning).

1. Añada una dimensión de tipo **Fecha.** Aquí nos interesa mostrar las fechas de creación del perfil de destinatario. Para ello, haga clic en **[!UICONTROL Add]** y seleccione el campo **[!UICONTROL Creation date]** en la tabla de destinatarios.
Puede personalizar el modo de visualización de la fecha. Para ello, seleccione la jerarquía que se va a utilizar y los niveles que se van a generar:

![Cuadro de diálogo de dimensión de fecha de creación con los niveles para crear opciones: años, trimestres, meses, días y horas](assets/cube-date-dimension.png)

En nuestro ejemplo, solo queremos mostrar años, meses y días. Tenga en cuenta que no puede trabajar con semanas y semestres/meses al mismo tiempo: estos niveles no son compatibles.

1. Cree otra dimensión para analizar los datos relacionados con la ciudad del destinatario. Para ello, añada una nueva dimensión y seleccione la ciudad en el nodo **[!UICONTROL Location]** del esquema de destinatarios.

Puede habilitar el agrupamiento para facilitar la lectura de la información y vincular los valores a una [enumeración](../config/enumerations.md).

Select muestra la enumeración en la lista desplegable. Observe que esta enumeración debe definirse como **[!UICONTROL Reserved for binning]**.

![Dimensión de ciudad con Enable binning, vincula dinámicamente los valores a una enumeración y etiqueta de los otros valores](assets/cube-dimension-with-enum.png)

Solo se muestran los valores de la enumeración. Los demás se agrupan con la etiqueta definida en el campo **[!UICONTROL Label of the other values]**.

Para obtener más información, consulte [Administrar grupos dinámicamente](customize-cubes.md#dynamically-manage-bins).

### Genere los indicadores {#build-indicators}

Una vez definidas las dimensiones, especifique un modo de cálculo para los valores que se van a mostrar en las celdas.

Para ello, cree los indicadores en la pestaña **[!UICONTROL Measures]**. Cree tantas medidas como columnas que desee mostrar en los informes basados en este cubo.

Para crear indicadores, siga los pasos a continuación:

1. Vaya a la ficha **[!UICONTROL Measures]** y haga clic en el botón **[!UICONTROL Add]**.
1. Seleccione el tipo de medida y la fórmula que desea aplicar. En este ejemplo, se cuenta el número de mujeres entre los destinatarios. La medición se basa en el esquema de hechos y utiliza el operador **[!UICONTROL Count]**.

   ![Cuadro de diálogo de nueva medida con la medida definida mediante el esquema de hechos, el operador Count y el vínculo Filter the measure data](assets/cube-new-measure.png)

   Use el vínculo **[!UICONTROL Filter the measure data...]** para seleccionar solo mujeres. [Más información](customize-cubes.md#define-measures).

   ![Editar diálogo de filtro con la condición Género igual a y el valor Femenino seleccionado en la lista Valor](assets/cube-filter-measure-data.png)

1. Introduzca la etiqueta de la medida y guárdela.

   ![Las mujeres completadas miden con el operador Count, el género de filtro es igual a Femenino y el campo Label antes de guardar](assets/cube-save-measure.png)

1. Guarde el cubo.


Ahora puede crear un informe basado en este cubo. [Más información](cube-tables.md).
