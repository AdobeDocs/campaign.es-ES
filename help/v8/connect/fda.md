---
title: Uso de bases de datos de Campaign y externas (FDA)
description: Obtenga información sobre cómo trabajar con bases de datos de Campaign y externas
feature: Federated Data Access
role: Admin
level: Beginner
exl-id: 0259b3bd-9dc2-44f9-a426-c4af46b00a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lM7a0NhOPSZsHW4X60S3-TTlnnuTMb1Ip30uRpBctEQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: ee3dfd63-9a21-4961-9f24-ea3385284a21
    internal-label: Federated Data Access
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '767'
ht-degree: 35%
---
# Acceso de datos federado (FDA){#gs-fda}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a conectar Campaign a bases de datos externas con el conector de FDA, aplicar las prácticas recomendadas y las limitaciones, y utilizar datos externos en flujos de trabajo sin afectar a los datos de la base de datos de Campaign Cloud.

>[!ENDSHADEBOX]

Utilice el conector FDA (Acceso de datos federado) para conectar Campaign a una o más **bases de datos externas** y procesar la información almacenada en ellas sin afectar a los datos de la base de datos en la nube de Campaign. A continuación, puede acceder a datos externos sin cambiar la estructura de los datos de Adobe Campaign.

>[!NOTE]
>
>* Las bases de datos compatibles para el acceso de datos federado se enumeran en la [matriz de compatibilidad](../start/compatibility-matrix.md).
>
>* En el contexto de una implementación [Enterprise (FDAC) deployment](../../v8/architecture/enterprise-deployment.md), hay una cuenta externa específica disponible para administrar la comunicación entre la base de datos local de Campaign y la base de datos en la nube de Snowflake. Adobe ha configurado esta cuenta externa para usted y **no debe** modificarse.
>
>* Como usuario de Managed Cloud Services, [póngase en contacto con Adobe](../start/campaign-faq-comprehensive.md#support) para conectar sus bases de datos externas con Campaign.


## Prácticas recomendadas y limitaciones

La opción FDA está sujeta a las limitaciones del sistema de base de datos de terceros que utiliza.

Además, tenga en cuenta las siguientes limitaciones y prácticas recomendadas:

* La opción FDA se realiza para manipular los datos en bases de datos externas en modo de lote en los flujos de trabajo. Para evitar problemas de rendimiento, no se recomienda utilizar el módulo FDA en el contexto de operaciones unitarias, como: personalización, interacción, mensajería en tiempo real, etc.

* Evite en la medida de lo posible las operaciones que requieran utilizar tanto Adobe Campaign como la base de datos externa. Para ello, puede hacer lo siguiente:

  * Exporte la base de datos de Adobe Campaign a la base de datos externa y ejecute las operaciones solo desde la base de datos externa antes de volver a importar los resultados en Adobe Campaign.

  * Recopile los datos de la base de datos externa de Adobe Campaign y ejecute las operaciones localmente.

  Si desea personalizar las entregas utilizando datos de la base de datos externa, recopile los datos para utilizarlos en un flujo de trabajo para que estén disponibles en una tabla temporal. A continuación, utilice los datos de la tabla temporal para personalizar su envío. Para ello, preprocese la personalización de mensajes en un flujo de trabajo dedicado utilizando la opción **[!UICONTROL Prepare the personalization data with a workflow]**, disponible en la pestaña **[!UICONTROL Analysis]** de las propiedades de entrega. Durante el análisis de envío, esta opción crea y ejecuta automáticamente un flujo de trabajo que almacena todos los datos vinculados con el objetivo en una tabla temporal, incluidos los datos de tablas vinculadas en una base de datos externa.

  >[!CAUTION]
  >
  >Esta opción mejora significativamente el rendimiento al ejecutar el paso de personalización.


## Uso de datos externos en un flujo de trabajo

Campaign incluye varias actividades de flujo de trabajo que puede utilizar para interactuar con los datos de sus bases de datos externas:

* **Filtrar por datos externos**: use la actividad **[!UICONTROL Query]** para agregar datos externos y utilícelos en las configuraciones de filtro definidas.

* **Crear subconjuntos** - Utilice la actividad **[!UICONTROL Split]** para crear subconjuntos. Puede utilizar datos externos para definir los criterios de filtrado que deben utilizarse.

* **Cargar base de datos externa** - Usar los datos externos en la actividad **[!UICONTROL Data loading (RDBMS)]**.

* **Agregar información y vínculos** - Utilice la actividad **[!UICONTROL Enrichment]** para agregar datos adicionales a la tabla de trabajo del flujo de trabajo y vínculos a una tabla externa. En este contexto, puede utilizar datos de una base de datos externa.

También puede definir directamente una conexión con una base de datos externa desde todas las actividades de flujo de trabajo enumeradas anteriormente, para un uso temporal. En este caso, se trata de una base de datos externa local, que se utilizará únicamente dentro del flujo de trabajo actual.

>[!CAUTION]
>
>Este tipo de configuración solo debe utilizarse temporalmente para recopilar datos. La configuración de cuenta externa debe ser la preferida para cualquier otro uso.

Por ejemplo, en la actividad **[!UICONTROL Query]**, puede definir una conexión temporal con una base de datos externa de la siguiente manera:

1. Abra la actividad y haga clic en **[!UICONTROL Add data...]**
1. Select las opciones de **[!UICONTROL External data]**
1. Select la opción **[!UICONTROL Locally defining the data source]**
1. Seleccionar el motor de base de datos de objetivo en la lista desplegable. Introducir el nombre del servidor y especificar los parámetros de autenticación. Especificar también el nombre de la base de datos externa.
1. Seleccionar la tabla en la que se almacenan los datos. Puede introducir el nombre de la tabla directamente en el campo correspondiente o hacer clic en el icono de edición para acceder a la lista de las tablas de la base de datos.
1. Hacer clic en el botón **[!UICONTROL Add]** para definir uno o varios campos de reconciliación entre los datos de la base de datos externa y los datos de la base de datos de Adobe Campaign. Los iconos **[!UICONTROL Edit expression]** del **[!UICONTROL Remote field]** y el **[!UICONTROL Local field]** le proporcionan acceso a la lista de campos de cada una de las tablas.
1. Si es necesario, especifique una condición de filtrado y el modo de clasificación de datos.
1. Seleccione los datos adicionales que se recopilarán en la base de datos externa. Para ello, haga doble clic en los campos que desee agregar para mostrarlos en **[!UICONTROL Output columns]**.
1. Hacer clic en **[!UICONTROL Finish]** para confirmar esta configuración.
