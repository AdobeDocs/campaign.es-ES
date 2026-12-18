---
title: Uso de datos de flujo de trabajo
description: Descubra cómo utilizar los datos de flujo de trabajo
feature: Workflows, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 5014c2ed-2a74-4122-b7b9-d3703db7ab12
TQID: 'https://experienceleague.adobe.com/MeXrY93e-BFOK0OdPAXrnv8baT15WZWwYhXMdFjf1vw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '919'
ht-degree: 56%
---
# Uso de datos de flujo de trabajo{#how-to-use-workflow-data}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo mostrar y analizar la tabla de trabajo temporal del flujo de trabajo, utilizar campos targetData en una entrega y actualizar listas y la base de datos para poder personalizar mensajes con datos de flujo de trabajo.

>[!ENDSHADEBOX]

Puede utilizar las actividades de flujo de trabajo para realizar varias tareas. A continuación, encontrará ejemplos de uso para actualizar la base de datos creando listas, administrando suscripciones, enviando mensajes a través de un flujo de trabajo o enriqueciendo las entregas y sus audiencias.

Hay disponible un conjunto de casos de uso de flujo de trabajo en [Casos de uso de flujo de trabajo](workflow-use-cases.md).

## Ciclo de vida de datos {#data-life-cycle}

### Tabla de trabajo temporal del flujo de trabajo {#work-table}

En los flujos de trabajo, los datos que pasan de una actividad a otra se almacenan en una tabla de trabajo temporal.

Estos datos se pueden mostrar y analizar haciendo clic con el botón derecho en la transición correspondiente.

![Flujo de trabajo con un menú que se abre al hacer clic con el botón secundario en una transición que muestra las opciones Mostrar destino y Analizar destino.](assets/wf-right-click-analyze.png)

Para ello, seleccione el menú correspondiente:

* **[!UICONTROL Display the target...]**

  Este menú muestra los datos disponibles sobre la población objetivo.

  ![Ventana Ver población, pestaña Datos, que enumera los registros del destino con sus campos.](assets/wf-right-click-display.png)

  Puede obtener acceso a la estructura de la tabla de trabajo en la ficha **[!UICONTROL Schema]**.

  ![Ver ventana de población, ficha Esquema, que muestra la estructura de la tabla de trabajo temp:enrich y sus campos.](assets/wf-right-click-schema.png)

  Para obtener más información, consulte [Esquema de tablas de trabajo y flujo de trabajo](monitor-workflow-execution.md#worktables-and-workflow-schema).

* **[!UICONTROL Analyze target...]**

  Utilice este menú para acceder al asistente de análisis descriptivo que permite generar estadísticas e informes sobre los datos de transición.

  Aprenda a utilizar el asistente de análisis descriptivo en [esta sección](../../v8/reporting/about-descriptive-analysis.md).

Los datos del público objetivo se depuran mientras se ejecuta el flujo de trabajo. Solo se puede acceder a la última tabla de trabajo. Puede configurar el flujo de trabajo para que todas las tablas de trabajo permanezcan accesibles: marque la opción **[!UICONTROL Keep the result of interim populations between two executions]** en las propiedades del flujo de trabajo.

![Propiedades del flujo de trabajo con la opción Keep the result of interim populations between two executions activada.](assets/wf-purge-data-option.png)

>[!CAUTION]
>
>Esta opción **nunca** se debe marcar en un flujo de trabajo de **producción**. Esta opción se utiliza para analizar los resultados y está diseñada únicamente para fines de prueba y, por lo tanto, solo debe usarse en entornos de ensayo o desarrollo.


### Aprovechamiento de los datos de destino {#target-data}

Los datos almacenados en la tabla de trabajo temporal del flujo de trabajo están disponibles para tareas de personalización. Los datos se pueden usar en [campos personalizados](../../v8/send/personalization-fields.md).

Esto permite utilizar datos recopilados mediante una lista en una entrega, por ejemplo. Para ello, utilice la siguiente sintaxis:

```
%= targetData.FIELD %
```

Los elementos personalizados de tipo **[!UICONTROL Target extension]** (targetData) no están disponibles para flujos de trabajo de objetivos. El objetivo de la entrega debe generarse en el flujo de trabajo y especificarse en la transición entrante de la entrega.

En el ejemplo siguiente, se recopila una lista de información sobre los clientes para utilizarla en un correo electrónico personalizado. Siga estos pasos:

1. Cree un flujo de trabajo para recopilar información, reconciliarla con los datos que ya se encuentran en la base de datos y, a continuación, iniciar una entrega.

   ![Flujo de trabajo con actividades de carga de datos (archivo), enriquecimiento y envío conectadas en secuencia.](assets/wf-targetdata-sample-1.png)

1. En nuestro ejemplo, el contenido del archivo es el siguiente:

   ```
   Music,First name,Last name,Account,CD/DVD,Card
   Pop,David,BLAIR,4323,CD,0
   Rock,Daniel,ARCARI,3222,DVD,1
   Disco,Uma,ALTON,0488,DVD,0
   Jazz,Paul,BOLES,6475,CD,1
   Jazz,David,BOUKHARI,0841,DVD,1
   [...]
   ```

   Para cargar el archivo, configure la actividad **[!UICONTROL Data loading (file)]** como se muestra a continuación:

   ![Actividad de carga de datos (archivo) con un archivo CSV de ejemplo, una vista previa de sus columnas y Cargar un archivo desde el equipo local.](assets/wf-targetdata-sample-2.png)

1. Configure la actividad **[!UICONTROL Enrichment]** para reconciliar los datos recopilados con la base de datos de Adobe Campaign. En este caso, la clave de la reconciliación es el número de cuenta:

   ![Actividad de enriquecimiento, ficha Reconciliación, con la expresión de origen Cuenta coincidente con la @account de destino.](assets/wf-targetdata-sample-3.png)

1. A continuación, configure el **[!UICONTROL Delivery]**: se crea en función de una plantilla y la transición entrante especifica los destinatarios.

   ![Actividad de envío creada a partir de una plantilla, con destinatarios especificados por los eventos de entrada y la acción de preparación.](assets/wf-targetdata-sample-4.png)

   >[!CAUTION]
   >
   >Solo se pueden utilizar datos contenidos en la transición para personalizar la entrega. Los campos personalizados de tipo **targetData** solo están disponibles para la población entrante de la actividad **[!UICONTROL Delivery]**.

1. En la plantilla de entrega, utilice los campos recopilados en el flujo de trabajo.

   Para ello, inserte los campos personalizados de tipo **[!UICONTROL Target extension]**.

   ![Menú personalizado del editor de envíos con la extensión de Target abierta, que enumera campos como Música, Cuenta y Tarjeta.](assets/wf-targetdata-sample-5.png)

   Aquí, queremos insertar el género musical favorito del cliente y el tipo de medio (CD o DVD) como se indica en el archivo recopilado por el flujo de trabajo.

   Además, vamos a añadir un cupón para los titulares de la tarjeta de lealtad. Por ejemplo, para los destinatarios para los que el valor “Tarjeta” sea igual a 1.

   ![Contenido de entrega con un script que agrega un 10% de descuento cuando targetData.Card es igual a 1 y personalización targetData.Music.](assets/wf-targetdata-sample-6.png)

   El tipo de datos **[!UICONTROL Target extension]** (targetData) se inserta en las entregas utilizando las mismas características que en todos los campos personalizados. También pueden utilizarse en el asunto, en las etiquetas de los vínculos o en los propios vínculos.


## Actualizar la base de datos {#update-the-database}

Todos los datos recopilados pueden utilizarse para actualizar la base de datos o en las entregas. Por ejemplo, puede ampliar las posibilidades de personalización del contenido del mensaje (incluir el número de los contratos en el mensaje, especificar el valor medio del carro de compras durante el último año, etc.) o detallar la segmentación de la población objetivo (enviar un mensaje a los cotitulares del contrato, dirigirse a los mil mejores suscriptores de los servicios en línea, etc.). Estos datos también se pueden exportar o archivar en una lista.

### Actualizar listas  {#list-updates}

Los datos de la base de datos de Adobe Campaign y de las listas existentes pueden actualizarse mediante dos actividades específicas:

* La actividad **[!UICONTROL List update]** permite almacenar tablas de trabajo en una lista de datos.

  Puede seleccionar una lista existente o crearla. En este caso, se calculan el nombre y, posiblemente, la carpeta de registros.

  ![Actividad de actualización de lista con una lista especificada explícitamente, guardada en la base de datos de dimensiones de segmentación con su propia tabla.](assets/s_user_create_list.png)

  Consulte [Actualización de listas](list-update.md).

* La actividad **[!UICONTROL Update data]** realiza una actualización en masa de los campos de la base de datos.

  Para obtener más información, consulte [Actualización de datos](update-data.md).

### Administración de las suscripciones {#subscription-management}

Para obtener información sobre las suscripciones y las bajas de un servicio informativo para los destinatarios a través de un flujo de trabajo, consulte [Servicios de suscripción](subscription-services.md).
