---
product: campaign
title: Deduplicación
description: Descubra más información sobre la actividad del flujo de trabajo Deduplicación
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f79a979d-bd1d-4a86-8844-563886692941
TQID: 'https://experienceleague.adobe.com/5MjpLOWpPziNQ7Kg7O2T-HfBNcq8re0Pui8QmyiJKjM'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1370'
ht-degree: 80%
---
# Deduplicación{#deduplication}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a unificar los flujos entrantes con una actividad Union, configurar el método de deduplicación para excluir duplicados y combinar campos en un único registro para evitar enviar una entrega al mismo destinatario varias veces.

>[!ENDSHADEBOX]

La deduplicación elimina los duplicados de los resultados de las actividades entrantes. La deduplicación se puede realizar en la dirección de correo electrónico, el número de teléfono u otro campo.

La actividad **[!UICONTROL Deduplication]** se utiliza para eliminar filas duplicadas de un conjunto de datos. Por ejemplo, los registros que se muestran a continuación pueden considerarse duplicados, ya que tienen la misma dirección de correo electrónico y el mismo teléfono móvil o fijo.

| Fecha de la última modificación | Nombre | Apellidos | Correo electrónico | Teléfono móvil | Teléfono |
|-----|------------|-----------|-------|--------------|------|
| 03/02/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |
| 19/5/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

La actividad **[!UICONTROL Deduplication]** puede mantener una fila entera como registro único después de identificar duplicados. Por ejemplo, en el caso de uso anterior, si la actividad está configurada para mantener solo el registro con el **[!UICONTROL Date]** más antiguo, el resultado sería:

| Fecha | Nombre | Apellidos | Correo electrónico | Teléfono móvil | Teléfono |
|-----|----------|------------|-------|--------------|------|
| 03/02/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

El registro principal seleccionado reenviará los datos sin combinar los datos de campo con otros datos relevantes en las filas duplicadas.

Complemento:

| Fecha | Nombre | Apellidos | Correo electrónico | Teléfono móvil | Teléfono |
|-----|------------|-----------|-------|--------------|------|
| 19/05/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

## Prácticas recomendadas {#best-practices}

Durante la deduplicación, los flujos entrantes se procesan por separado. Si por ejemplo el destinatario A se encuentra en el resultado de la consulta 1 y en el resultado de la consulta 2, no se deduplican.

Esta cuestión debe solucionarse de la siguiente manera:

* Cree una actividad **Union** para unificar cada flujo entrante.
* Cree una actividad **Deduplicación** después de la actividad **Union**.

![Dos consultas unidas por una unión, seguidas de una actividad de anulación de duplicación y una actualización de lista](assets/dedup-best-practice.png)

## Configuración {#configuration}

Para configurar una anulación de duplicación, introduzca su etiqueta, el método, los criterios de anulación de duplicación y las opciones relativas al resultado.

1. Haga clic en el enlace **[!UICONTROL Edit configuration...]** para definir el modo de anulación de duplicación.

   ![Ventana de actividad de deduplicación con el vínculo Editar configuración en Parámetros de deduplicación](assets/s_user_segmentation_dedup_param.png)

1. Seleccione el tipo de destinatario para esta actividad (de forma predeterminada, la anulación de duplicación está vinculada a destinatarios) y el criterio que utilizar (es decir, el campo cuyos valores idénticos le permiten identificar duplicados).

   >[!NOTE]
   >
   >Si utiliza datos externos como entrada, por ejemplo, de un archivo externo, asegúrese de seleccionar la opción **[!UICONTROL Temporary schema]**.
   >
   >En el siguiente paso, la opción **[!UICONTROL Other]** permite seleccionar los criterios que se van a utilizar:

   ![Paso de dimensión de segmentación con correo electrónico, SMS, teléfono, fax, dirección postal y otras opciones](assets/s_user_segmentation_dedup_param2.png)

1. En el siguiente paso, la opción **[!UICONTROL Other]** le permite seleccionar el criterio o los criterios que se van a utilizar en caso de valores idénticos.

   ![Paso Identificación de duplicados con la ventana de expresión Select y el campo Fecha de nacimiento seleccionado](assets/s_user_segmentation_dedup_param3.png)

1. En la lista desplegable, seleccione el método de deduplicación que desea utilizar e introduzca el número de duplicados que desea conservar.

   ![Paso del método de deduplicación con valores dobles que se deben mantener y la lista de métodos que muestra cuatro métodos](assets/s_user_segmentation_dedup_param4.png)

   Los métodos disponibles son:

   * **[!UICONTROL Choose for me]**: selecciona de forma aleatoria el registro que se va a excluir de los duplicados.
   * **[!UICONTROL Following a list of values]**: permite definir una prioridad de valor para uno o varios campos. Para definir los valores, seleccione un campo o cree una expresión y, a continuación, añada los valores a la tabla adecuada. Para definir un nuevo campo, haga clic en el botón **[!UICONTROL Add]** situado sobre la lista de valores.

     ![Siguiendo un método de lista de valores con inglés y francés en la lista de prioridades y opciones Otros valores](assets/s_user_segmentation_dedup_param5.png)

   * **[!UICONTROL Non-empty value]**: esto permite mantener registros para los que el valor de la expresión seleccionada no está vacío como prioridad.

     ![Método de valor no vacío con el campo Expresión y el campo Número de cuenta seleccionados](assets/s_user_segmentation_dedup_param6.png)

   * **[!UICONTROL Using an expression]**: permite mantener los registros con el valor más bajo (o el más alto) de la expresión dada.

     ![Utilizando un método de expresión con Status como expresión y Keep the records with the major value selected](assets/s_user_segmentation_dedup_param7.png)

   >[!NOTE]
   >
   >La funcionalidad **[!UICONTROL Merge]**, a la que se puede acceder mediante el vínculo **[!UICONTROL Advanced parameters]**, permite configurar un conjunto de reglas para combinar un campo o grupo de campos en un único registro de datos resultante. Para obtener más información al respecto, consulte [Combinación de campos en un único registro](#merging-fields-into-single-record).

1. Haga clic en **[!UICONTROL Finish]** para aprobar el método de deduplicación seleccionado.

   La sección de en medio de la ventana resume la configuración definida.

   En la sección inferior de la ventana del editor de actividad, puede modificar la etiqueta para la transición de salida del objeto gráfico e introducir un código de segmento que se asociará al resultado de la actividad. Este código se puede utilizar posteriormente como criterio de establecimiento de objetivos.

   ![Actividad de deduplicación con etiqueta de resultado Target, código de segmento PRO y complemento Generate activada](assets/s_user_segmentation_dedup_param8.png)

1. Seleccione la opción **[!UICONTROL Generate complement]** si desea utilizar la población restante. El complemento está formado por todos los duplicados. A continuación, se agregará una transición adicional a la actividad de la siguiente manera:

   ![Tres consultas de perfil que alimentan la anulación de duplicación, con salidas Duplicate y Target enviadas a dos actividades List update](assets/s_user_segmentation_dedup_param9.png)

## Ejemplo: identificar los duplicados antes de una entrega {#example--identify-the-duplicates-before-a-delivery}

En el ejemplo siguiente, la deduplicación se refiere a la unión de tres consultas.

El objetivo del flujo de trabajo es definir el objetivo de una entrega mediante la exclusión de los duplicados para evitar enviarlo al mismo destinatario varias veces.

Los duplicados identificados también se incorporarán a una lista de duplicados que puede reutilizarse en caso necesario.

![Flujo de trabajo con una unión de tres consultas de perfil, anulación de duplicación, una entrega y una actualización de lista en la transición de complemento](assets/deduplication_example.png)

1. Agregue y vínculo las distintas actividades necesarias para que el flujo de trabajo funcione como se muestra arriba.

   La actividad de unión se utiliza aquí para “unificar” las tres consultas en una sola transición. Por lo tanto, la deduplicación no funcionará para cada consulta por separado pero para toda la consulta. Para obtener más información, consulte [Prácticas recomendadas](#best-practices).

1. Abra la actividad de anulación de duplicación y haga clic en el enlace **[!UICONTROL Edit configuration...]** para definir el modo de anulación de la duplicación.
1. En la nueva ventana, seleccione **[!UICONTROL Database schema]**.
1. Seleccione **Recipients** como dimensiones de destino y filtrado.
1. Seleccione el campo ID de los duplicados **[!UICONTROL Email]** para enviar la entrega solo una vez a cada dirección de correo electrónico y haga clic en **[!UICONTROL Next]**.

   Si desea establecer las ID duplicadas en un campo específico, seleccione **[!UICONTROL Other]** para acceder a la lista de campos disponibles.

1. Elija si desea conservar solo una entrada cuando se identifique la misma dirección de correo electrónico para varios destinatarios.
1. Seleccione el modo de deduplicación **[!UICONTROL Choose for me]** para que los registros guardados en caso de duplicados identificados se elijan aleatoriamente y, a continuación, haga clic en **[!UICONTROL Finish]**.

Al ejecutar el flujo de trabajo, todos los destinatarios identificados como duplicados se excluyen del resultado (y, por lo tanto, de la entrega) y se añaden a la lista de duplicados. Esta lista puede utilizarse de nuevo en lugar de tener que volver a identificar los duplicados.

## Combinación de campos en un único registro de datos {#merging-fields-into-single-record}

La funcionalidad **[!UICONTROL Merge]** permite configurar un conjunto de reglas para la anulación de duplicación con el fin de definir un campo o grupo de campos que se combinarán en un único registro de datos resultante.

Por ejemplo, con un conjunto de registros de duplicado, puede elegir mantener el número de teléfono más antiguo o el nombre más reciente.

Hay disponible un caso de uso que aprovecha esta característica en [Usar la funcionalidad Combinar de la actividad de anulación de duplicación](deduplication-merge.md).

Para ello, siga estos pasos:

1. En el paso de selección **[!UICONTROL Deduplication method]**, haga clic en el vínculo **[!UICONTROL Advanced Parameters]**.

   ![Paso del método de deduplicación con el vínculo Advanced parameters resaltado](assets/dedup1.png)

1. Seleccione la opción **[!UICONTROL Merge records]** para activar la funcionalidad.

   Si desea agrupar varios campos de datos en cada condición de combinación, active la opción **[!UICONTROL Use several record merging criteria]**.

   ![Parámetros avanzados con registros de combinación y Usar varias opciones de criterios de combinación de registros comprobadas](assets/dedup2.png)

1. Después de activar la funcionalidad, se agrega una pestaña **[!UICONTROL Merge]** a la actividad **[!UICONTROL Deduplication]**. Permite definir grupos de campos para combinar y sus reglas asociadas.

   Para obtener más información al respecto, consulte el caso de uso específico disponible en [Uso de la funcionalidad Combinar de la actividad de anulación de duplicación](deduplication-merge.md).

## Parámetros de entrada {#input-parameters}

* tableName
* esquema

Cada evento entrante debe especificar un objetivo definido por estos parámetros.

## Parámetros de salida {#output-parameters}

* tableName
* esquema
* recCount

Este conjunto de tres valores identifica el objetivo resultante de la deduplicación. **[!UICONTROL tableName]** es el nombre de la tabla que guarda los identificadores de destinatario, **[!UICONTROL schema]** es el esquema de la población (normalmente nms:recipient) y **[!UICONTROL recCount]** es el número de elementos de la tabla.

La transición asociada al complemento tiene los mismos parámetros.
