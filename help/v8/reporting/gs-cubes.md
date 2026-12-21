---
title: Introducción a los informes de análisis de Adobe Campaign
description: Aprenda a crear cubos
feature: Reporting
role: Developer
level: Beginner
exl-id: f57f3074-981f-4bcf-9274-7908cd00a4a2
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/rWE0PPnY4uRgpGy9a-cucZFSGnRyaI9IwwjJFmvYY9s'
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
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '565'
ht-degree: 72%
---
# Introducción a los informes de análisis de Campaign {#gs-cube}

Adobe Campaign incluye una herramienta de exploración de datos intuitiva para crear informes dinámicos.

Utilice las funciones de análisis de marketing para analizar y medir datos, calcular estadísticas y simplificar y optimizar la creación y el cálculo de informes. Puede crear informes y generar poblaciones de público objetivo y almacenarlas en listas que se pueden utilizar en Adobe Campaign para tareas de segmentación o segmentación.

Puede ampliar las capacidades de análisis y exploración de base de datos al mismo tiempo que facilita a los usuarios finales la configuración de informes y tablas: estos últimos solo necesitan seleccionar un cubo existente (completamente configurado) al crear su informe o tabla para procesar cálculos, medidas y estadísticas.

Los cubos se utilizan para generar ciertos informes integrados, entre ellos [informes de envío](delivery-reports.md) (seguimiento de envío, clics, aperturas, etc.).

>[!NOTE]
>
>Según la topología de datos (FDA o FDAC), un cubo se puede almacenar en Snowflake, lo que puede mejorar el rendimiento de las consultas analíticas. Un solo cubo no puede combinar datos de la base de datos local y de Snowflake.


Una vez que se han creado y configurado, los cubos se utilizan en las casillas de consulta de los informes y en las aplicaciones web. Se pueden utilizar y manipular dentro de las tablas dinámicas.

Utilice el módulo Campaign Marketing Analytics para lo siguiente:

1. Creación de cubos e indicadores

   * acumular datos y almacenarlos en una tabla de trabajo para precalcular los indicadores según las necesidades del usuario,
   * reducir el volumen de datos implicados en los distintos cálculos utilizados para los informes y las consultas, lo que optimiza de manera significativa los tiempos de cálculo del indicador,
   * simplificar el acceso a los datos, permitiendo a los usuarios manipular los datos (independientemente de si se acumularon previamente o no) en función de las distintas dimensiones.

   Para obtener más información sobre esto, consulte [Creación de indicadores](cube-indicators.md).

1. Crear tablas dinámicas y explorar datos

   * explorar datos calculados y medidas configuradas,
   * seleccionar los datos que se van a mostrar y su modo de visualización,
   * personalizar las medidas y los indicadores utilizados,
   * ofrecer herramientas interactivas de análisis a los usuarios sin conocimientos técnicos.

   Para obtener más información sobre esto, consulte [Uso de cubos para explorar datos](cube-tables.md).

1. Crear una consulta con datos calculados y acumulados en un cubo.
1. Identificar poblaciones y hacerles referencia en listas.

## Terminología {#terminology}

A continuación se enumeran términos específicos al trabajar con cubos.

* **Cubo**: un cubo es una representación de información multidimensional; proporciona a los usuarios finales estructuras diseñadas para el análisis interactivo de los datos.

* **Tabla/esquema de hechos**: la tabla de hechos (o esquema de hechos) contiene los datos sin procesar o básicos en los que se basarán los análisis. Principalmente, se trata de tablas de gran volumen (posiblemente con tablas enlazadas) con cálculos que pueden ser largos. Por ejemplo, una tabla de datos puede ser: la tabla de broadlog, la tabla de compras, etc.

* **Dimensión**: las dimensiones permiten segmentar los datos en grupos: una vez creadas, las dimensiones actúan como ejes de análisis. En la mayoría de los casos se definen varios niveles para una dimensión determinada. Por ejemplo, para una dimensión temporal, los niveles son meses, días, horas, minutos, etc. Este conjunto de niveles representa la jerarquía de dimensiones y permite varios niveles de análisis de datos.

* **Agrupamiento**: en algunos campos, se puede definir un agrupamiento para reunir valores y facilitar la lectura de la información. El agrupamiento se aplica a los niveles. Se recomienda definir un agrupamiento cuando pueda haber muchos valores diferentes.

* **Medir**: las medidas más frecuentes son suma, promedio, máximo, mínimo, desviación estándar, etc. Las medidas se pueden calcular: por ejemplo, la tasa de aceptación de una oferta es la relación entre el número de veces que se presentó comparada con el número de veces que se aceptó.
