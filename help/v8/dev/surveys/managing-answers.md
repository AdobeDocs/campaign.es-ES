---
product: campaign
title: Administración de respuestas
description: Aprenda a administrar las respuestas a las encuestas
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 0b5dc602-e16f-4bf1-bd8f-352e0bc78996
TQID: 'https://experienceleague.adobe.com/-xjK3nxUc4Lz-mWyVoUbbIJ8HQvyLRInYk-w8zYLYE4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1205'
ht-degree: 71%
---
# Administración de respuestas{#managing-answers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a almacenar respuestas recopiladas en campos archivados, archivar respuestas sin procesar y asignar puntuaciones para que pueda guardar una copia sin procesar de las respuestas recopiladas y utilizar puntuaciones en pruebas o scripts.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Las encuestas no están disponibles para [implementaciones de FDAC de Campaign](../../architecture/enterprise-deployment.md).



## Almacenar respuestas recopiladas {#storing-collected-answers}

Además de los modos de almacenamiento estándar comunes a todos los formularios web en Adobe Campaign (campo de base de datos y variable local), las encuestas permiten la extensión dinámica del modelo de datos utilizando campos archivados.

>[!CAUTION]
>
>Esta opción está disponible solo para las aplicaciones web de tipo **Encuesta.** No se ofrece para otros tipos de formularios Web.

### Almacenamiento en un campo archivado {#storing-in-an-archived-field}

Es fácil ampliar la plantilla de datos mediante la adición de nuevos espacios de almacenamiento para guardar las respuestas que se proporcionan en las encuestas. Para ello, seleccione la opción **[!UICONTROL Store answers to a question]** al crear el campo de entrada. Haga clic en el vínculo **[!UICONTROL New field...]** y proporcione sus propiedades:

![Cuadro de diálogo de almacenamiento con respuestas de almacenamiento a una pregunta seleccionada y el cuadro de diálogo Crear nuevo campo archivado para un campo de contrato.](assets/s_ncs_admin_survey_new_space.png)

Introduzca la etiqueta y el nombre del campo y seleccione el tipo de campo: Texto, Booleano, Número entero o decimal, Fecha, etc.

El tipo de campo seleccionado implica un control de los datos cuando los usuarios introducen respuestas. Para los campos de **texto**, puede añadir una restricción (mayúsculas y minúsculas, formato) o un vínculo a una enumeración existente para forzar la selección.

Para añadir una restricción, selecciónela en la lista desplegable. Hay dos tipos de restricciones:

1. De caracteres

   La información introducida se puede almacenar en el campo en los siguientes formatos: todas mayúsculas, todas minúsculas o todas con inicial mayúscula. Esta restricción no requiere que el usuario introduzca los datos del formato seleccionado, pero el contenido introducido en el campo se convierte después de guardarlo.

1. Formato de datos

Si este campo se utiliza en una lista, los valores de la enumeración pueden recuperarse automáticamente en la tabla de valores con el vínculo **[!UICONTROL Initialize the list of values from the database]** situado sobre la lista de valores.

Por ejemplo, puede crear una lista desplegable para que el usuario seleccione su lengua materna. El campo archivado correspondiente se puede asociar a la enumeración **idioma** que contiene una lista de idiomas:

![Crear nuevo cuadro de diálogo de campo archivado con la enumeración de idioma seleccionada y el icono Editar vínculo resaltado.](assets/s_ncs_admin_survey_database_values_2b.png)

El icono **[!UICONTROL Edit link]** situado a la derecha del campo permite editar el contenido de esta enumeración:

![Editor de idioma de enumeración (idioma) que enumera los valores inglés, francés y alemán.](assets/s_ncs_admin_survey_database_values_2c.png)

En la pestaña **[!UICONTROL General]** del campo, el vínculo **[!UICONTROL Initialize the list of values from the database]** permite introducir automáticamente la lista de etiquetas ofrecidas.

![Ficha General del campo desplegable, Inicialice la lista de valores del vínculo de base de datos que rellena las etiquetas de idioma.](assets/s_ncs_admin_survey_database_values_2.png)

**Ejemplo**: almacene los contratos de un destinatario en un campo

Para almacenar distintos tipos de contratos en un campo, cree un campo de entrada **[!UICONTROL Text]** y seleccione la opción **[!UICONTROL Store answers to a question]**.

Haga clic en el vínculo **[!UICONTROL New field...]** para introducir las propiedades del campo. Seleccione la opción **[!UICONTROL Multiple values]** para habilitar el almacenamiento de varios valores.

![Crear nuevo cuadro de diálogo de campo archivado para los contratos con la opción Varios valores seleccionada.](assets/s_ncs_admin_survey_storage_multi_ex1.png)

Cree campos de entrada para los demás contratos y almacene los datos en el mismo campo archivado.

![Cuadro de diálogo de almacenamiento y selector de campo que vincula un campo de entrada al campo archivado de Contracts.](assets/s_ncs_admin_survey_storage_multi_ex2.png)

Cuando los usuarios aprueban la encuesta, sus respuestas se almacenan en el campo **[!UICONTROL Contracts]**.

En nuestro ejemplo, para las siguientes respuestas:

![Página de encuesta de contratos con cuatro campos de contrato rellenados con los valores M, L, T y V.](assets/s_ncs_admin_survey_storage_multi_ex3.png)

El perfil del encuestado contiene los cuatro contratos especificados.

Se pueden ver en la pestaña **[!UICONTROL Answers]** de la encuesta mostrando las columnas relevantes.

![La pestaña Respuestas enumera las respuestas con las columnas Contrat_1 a Contrat_4 que muestran los valores de las respuestas con varios valores.](assets/s_ncs_admin_survey_storage_multi_ex4.png)

También puede filtrar los destinatarios en función de las respuestas para mostrar solo los usuarios que le interesen. Para ello, cree un flujo de trabajo de objetivos y haga clic en la casilla **[!UICONTROL Survey responses]**.

![Flujo de trabajo de segmentación con la actividad Survey responses arrastrada desde la paleta Targeting al diagrama.](assets/s_ncs_admin_survey_read_responses_wf.png)

Cree la consulta en función de los perfiles que desee recuperar. En el ejemplo siguiente, la consulta permite seleccionar perfiles con al menos dos contratos, incluido un contrato de tipo A.

![Actividad Survey responses y su filtro Query dialog en Contract_1 igual a E y Contract_2 igual a R.](assets/s_ncs_admin_survey_read_responses_edit.png)

Para cada formulario, las respuestas proporcionadas pueden utilizarse en campos o etiquetas. Utilice la siguiente sintaxis para el contenido almacenado en un campo archivado:

```html
<%= ctx.webAppLogRcpData.name of the archived field %
```

>[!NOTE]
>
>Para otros tipos de campos, la sintaxis se detalla en [esta sección](https://experienceleague.adobe.com/es/docs/campaign/campaign-v8/data/query/query-editor){target="_blank"} (documentación de Campaign v8).

### Configuración de almacenamiento {#storage-settings}

Puede archivar las respuestas a las encuestas en formato XML. Esto le permite guardar una copia sin procesar de las respuestas recopiladas, lo que puede resultar útil en caso de una estandarización excesiva de los datos en una lista desglosada. [Más información](publish-track-and-use-collected-data.md#standardizing-data)

>[!CAUTION]
>
>El archivado de las respuestas sin procesar aumenta considerablemente el espacio de almacenamiento necesario. Utilice esta opción con cuidado.

Para ello, haga lo siguiente:

* En la pestaña **[!UICONTROL Properties]**, edite las propiedades de la encuesta con el botón **[!UICONTROL Edit]**.
* Haga clic en el vínculo **[!UICONTROL Advanced parameters]** y marque la opción **[!UICONTROL Save a copy of raw answers]**.

![Cuadro de diálogo Parámetros avanzados de la aplicación web con la opción Guardar una copia de respuestas sin procesar seleccionada.](assets/s_ncs_admin_survey_xml_archive_option.png)

Puede habilitarlo de manera predeterminada para todas las encuestas (esta opción se aplica cuando se publica la encuesta). Para ello, cree la opción **[!UICONTROL NmsWebApp_XmlBackup]** y asígnele un valor **[!UICONTROL 1]**, como se muestra a continuación:

![Nodo de opciones en Administration, Platform con la opción NmsWebApp_XmlBackup creada con el valor 1.](assets/s_ncs_admin_survey_xml_global_option.png)

## Gestión de la puntuación {#score-management}

Puede asignar una puntuación a las opciones ofrecidas en las páginas del formulario. Solo pueden vincularse con preguntas cerradas: casilla de verificación, valor de una lista desplegable, suscripción, etc.

![Pestaña General del campo del cuadro combinado que enumera los valores de la tarjeta de fidelidad Estándar para VIP con una columna Puntuación de 2.00 a 10.00.](assets/s_ncs_admin_survey_score_create.png)

Las puntuaciones se acumulan y se guardan en el servidor cuando se confirma la página, es decir, cuando el usuario hace clic en el botón **[!UICONTROL Next]** o **[!UICONTROL Finish]**.

>[!NOTE]
>
>Puede utilizar valores positivos o negativos, enteros o no enteros.

Las puntuaciones se pueden utilizar en pruebas o secuencias de comandos.

>[!CAUTION]
>
>Las puntuaciones no se pueden utilizar en las condiciones de visibilidad de los campos que se encuentran en la misma página. Sin embargo, se pueden utilizar en páginas posteriores.

* Para utilizar puntuaciones en pruebas, utilice el campo **[!UICONTROL Score]** de la fórmula de cálculo de prueba, como se muestra a continuación:

  ![Actividad de prueba con una condición en una puntuación mayor que 6, seleccionando el campo Puntuación del documento Contexto.](assets/s_ncs_admin_survey_score_in_a_test.png)

* Puede utilizar la puntuación en una secuencia de comandos.

**Ejemplo**: calcule una puntuación y utilícela como una condición para la visualización de la página siguiente:

* En una encuesta, la siguiente página permite asignar distintas puntuaciones a los usuarios según el valor seleccionado en la lista desplegable:

  ![Campo desplegable de niveles de clase, preescolar a universitario, con puntuaciones de 2.00 a 7.00.](assets/s_ncs_admin_survey_score_exa.png)

* Puede combinar esta puntuación con un segundo valor, en función de la opción seleccionada:

  ![Campo de opción múltiple... el padre obtuvo una puntuación de 7,00 y el alumno obtuvo una puntuación de 2,00.](assets/s_ncs_admin_survey_score_exb.png)

* Cuando el usuario hace clic en el botón **[!UICONTROL Next]**, se añaden dos valores.

  ![Página de bienvenida con la secundaria seleccionada en la lista Nivel y la opción Principal seleccionada en Estado.](assets/s_ncs_admin_survey_score_exe.png)

* Se pueden aplicar condiciones para que la página se muestre según la puntuación. Se configura de la siguiente manera:

  ![Actividad de prueba con una condición Editar rama: puntuación superior a 7,00.](assets/s_ncs_admin_survey_score_exd.png)

  ![La actividad de prueba se dirige al nivel 1 cuando la puntuación es inferior a 7, al nivel 2 cuando es igual a 7 y al nivel 3 por encima de 7.](assets/s_ncs_admin_survey_score_exg.png)
