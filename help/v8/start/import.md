---
title: Uso de los asistentes de importación y exportación
description: Obtenga información sobre cómo configurar y ejecutar importaciones y exportaciones de datos en Campaign con los asistentes de importación y exportación
feature: Profiles, Data Management
role: User
level: Beginner
exl-id: b0f8c057-dd4e-4284-b5a4-157986a1d95a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lOHi9m2uufIl3Qk5z-vJUVMkBJE3hHOmGjiebKKiZqo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 28e5e6528c79c340300168813d069e84477abf20
workflow-type: tm+mt
source-wordcount: '4558'
ht-degree: 77%
---
# Uso de los asistentes de importación y exportación {#ootb-profiles}

Esta página es parte de [Importar y exportar datos](../platform/import-and-export-data.md).

Campaign le ayuda a añadir contactos a la base de datos. Puede cargar un archivo, programar y automatizar varias actualizaciones de contacto, recopilar datos en la web o introducir información de perfil directamente en la tabla de destinatarios.

Las importaciones de perfil se configuran en plantillas dedicadas ejecutadas a través de flujos de trabajo mediante la actividad **Importación**. Se pueden repetir automáticamente según un programa, por ejemplo, para automatizar el intercambio de datos entre varios sistemas de información. Más información en [Configurar una importación recurrente](../../automation/workflow/recurring-import-workflow.md).

![Flujo de trabajo de actualización de perfiles: se actualizaron los contactos y se leyó la exclusión de fuentes de lista, después se anuló la duplicación y después se actualizaron los datos.](assets/import-wf.png)

## Ejecución de una importación

Adobe Campaign permite importar datos a la base de datos desde uno o varios archivos de texto, CSV, TAB o formato XML. Estos archivos están asociados a una tabla (principal o vinculada) y cada campo del archivo de origen se asocia a un campo de la base de datos.

>[!NOTE]
>
>Puede importar datos sin asignarlos con los datos de la base de datos mediante la función **[!UICONTROL Import a list]**. Posteriormente, los datos se pueden utilizar exclusivamente en flujos de trabajo mediante el objeto **[!UICONTROL Read list]**. Para obtener más información, consulte [Leer lista](../../automation/workflow/read-list.md).


## Uso del asistente de importación

El asistente de importación permite configurar la importación, definir sus opciones (como la transformación de datos) e iniciar la ejecución. Es una serie de pantallas cuyo contenido depende del tipo de importación (simple o múltiple) y de los derechos del operador.

El asistente de importación se muestra después de crear un nuevo trabajo de importación. Para ver ejemplos prácticos, vea [Importar ejemplos](../platform/import-operations-samples.md).

![Lista de trabajos con el menú Crear que muestra New import y New export, y el cuadro de diálogo File to import del asistente de importación.](assets/new-import.png)

En el archivo de origen, cada línea coincide con un registro. Los datos de los registros están separados por delimitadores (espacio, tabulación, carácter, etc.). Esto significa que los datos se recuperan en forma de columnas y cada columna está asociada a un campo de la base de datos.

### Paso 1: Selección de la plantilla de importación {#step-1---choosing-the-import-template}

Al iniciar el asistente de importación, primero debe seleccionar una plantilla. Por ejemplo, para configurar la importación de destinatarios que recibieron un boletín, siga los pasos a continuación:

1. Seleccione la carpeta **[!UICONTROL Profiles and Targets > Job > Generic imports and exports]**.
1. Haga clic en **Nuevo** y, a continuación, en **Importar** para crear la plantilla de importación.

   ![Pantalla de selección de plantilla: nueva plantilla de importación de texto, etiqueta, descripción, tipo de importación simple y carpeta de destino.](assets/s_ncs_user_import_wizard01_1.png)

1. Haga clic en la flecha a la derecha del campo **[!UICONTROL Import template]** para seleccionar la plantilla o haga clic en **[!UICONTROL Select link]** para explorar el árbol.

   La plantilla original es **[!UICONTROL New text import]**. Esta plantilla no debe modificarse, pero puede duplicarse para configurar una nueva plantilla según sus necesidades. De forma predeterminada, las plantillas de importación se guardan en el nodo **[!UICONTROL Profiles and targets > Templates > Job templates]**.

1. Introduzca un nombre para esta importación en el campo **[!UICONTROL Label]**. Puede añadir una descripción.
1. Seleccione el tipo de importación en el campo apropiado. Existen dos tipos de importación posibles: **[!UICONTROL Simple import]** para importar solo un archivo y **[!UICONTROL Multiple import]** para importar varios archivos en una sola ejecución.

   Para una importación múltiple, seleccione **[!UICONTROL Multiple import]** en la lista desplegable de **[!UICONTROL Import type]** en la primera pantalla del asistente de importación.

   ![Pantalla de selección de plantilla con la lista desplegable Tipo de importación Importación simple e Importación múltiple.](assets/s_ncs_user_import_wizard01_2.png)

1. Especifique los campos que desea importar haciendo clic en **[!UICONTROL Add]**.

   ![Importar lista de pasos de una importación múltiple con dos archivos de origen y el botón Agregar para agregar otro archivo.](assets/s_ncs_user_import_wizard01_3.png)

   Cada vez que se añade un archivo, se muestra la pantalla del asistente **[!UICONTROL File to import]**. Consulte la sección [Paso 2: Selección de archivos de origen](#step-2---source-file-selection) y siga los pasos del asistente para definir las opciones de importación como para una importación simple.

   >[!NOTE]
   >
   >Las importaciones múltiples solo deben abordar necesidades específicas y no se recomienda usarlas.

#### Paso 2: Selección de archivos de origen {#step-2---source-file-selection}

El archivo de origen puede estar en formato de texto (txt, csv, pestaña, ancho fijo) o xml.

La **[!UICONTROL Upload file on the server]** está seleccionada de forma predeterminada. Haga clic en la carpeta situada a la derecha del campo **[!UICONTROL Local file]** para buscar en el disco local y seleccione el archivo que desea importar. Puede desmarcar esta opción para introducir la ruta de acceso y el nombre del archivo que desea importar si se encuentra en el servidor.

![Archivo para importar con un campo de archivo local vacío y la opción Upload file on the server seleccionada.](assets/s_ncs_user_import_wizard02_1.png)

Cuando haya especificado el archivo, puede ver sus datos en la sección inferior de la ventana haciendo clic en **[!UICONTROL Auto-detect format]**. Esta previsualización muestra las 200 primeras líneas del archivo de origen.

![Archivo para importar con un archivo de origen seleccionado y sus primeras líneas previsualizadas después de hacer clic en el formato de detección automática.](assets/s_ncs_user_import_wizard02_2.png)

Utilice las opciones que se ofrecen en la parte superior de esta vista para configurar la importación. Los parámetros definidos a través de estas opciones se transfieren a la previsualización. Estas son las opciones disponibles:

* **[!UICONTROL Click here to change the file format...]** permite comprobar el formato del archivo y ajustar la configuración.
* **[!UICONTROL Update on server...]** permite transferir el archivo local al servidor. Esta opción solo está disponible si ha seleccionado **[!UICONTROL Upload file on the server]**.
* **[!UICONTROL Download]** está disponible solo si el archivo se ha cargado en el servidor.
* **[!UICONTROL Auto-detect format]** se utiliza para reiniciar el formato del origen de datos. Esta opción permite volver a aplicar los formatos originales a los datos con formato a través de la opción **[!UICONTROL Click here to change the file format...]**.
* El enlace **[!UICONTROL Advanced parameters]** permite filtrar los datos de origen y acceder a las opciones avanzadas. Desde esta pantalla, puede elegir importar solo parte del archivo. También puede definir un filtro, por ejemplo, para importar únicamente los usuarios de tipo “Candidato” o “Cliente”, según el valor de la línea correspondiente. Estas opciones solo deben utilizarlas usuarios expertos en JavaScript.

### Cambio del formato del archivo {#changing-the-file-format}

La opción **[!UICONTROL Click here to change the file format...]** permite dar formato a los datos del archivo de origen y, en concreto, especificar el separador de columnas y el tipo de datos de cada campo. Esta configuración se realiza a través de la siguiente ventana:

![Cuadro de diálogo de formato de archivo: tipo de archivo, codificación, separadores de columna, etiqueta por columna y tipo de datos, y vista previa.](assets/s_ncs_user_import_wizard02_3.png)

Este paso permite describir cómo se deben leer los valores de los campos del archivo. Por ejemplo, en el caso de una fecha, los datos Fecha o Fecha y Hora pueden asociarse a un formato (dd/mm/aaaa, dd/mm/aa, etc.). Si los datos de entrada no coinciden con el formato esperado, se producen rechazos durante la importación.

Puede ver el resultado de la configuración en la zona de previsualización en la parte inferior de la ventana.

Haga clic en **[!UICONTROL OK]** para guardar el formato y, a continuación, haga clic en **[!UICONTROL Next]** para ir al paso siguiente.

### Paso 3: Asignación de campos {#step-3---field-mapping}

Después, debe seleccionar el esquema de destino y asignar los datos de cada columna a los campos de la base de datos.

![Pantalla de asignación de campos con el esquema de destino de destinatario y las columnas de origen asignadas a los campos de destino.](assets/s_ncs_user_import_wizard03_1.png)

* El campo **[!UICONTROL Destination schema]** permite seleccionar el esquema en el que se deben importar los datos. Esta información es obligatoria. Haga clic en el icono **[!UICONTROL Select link]** para seleccionar uno de los esquemas existentes. Haga clic en **[!UICONTROL Edit link]** para mostrar el contenido de la tabla seleccionada.
* La tabla central muestra todos los campos definidos en el archivo de origen. Seleccione los campos que desea importar para asociar a ellos un archivo de destino. Estos campos se pueden asignar manualmente o automáticamente.

  Para asignar un campo manualmente, haga clic en la casilla de verificación para seleccionar el campo de origen y haga clic en la segunda columna para activar la celda correspondiente al campo seleccionado. A continuación, haga clic en el icono **[!UICONTROL Edit expression]** para mostrar todos los campos de la tabla actual. Seleccione el campo de destino y haga clic en **[!UICONTROL OK]** para validar la asignación.

  Para asociar automáticamente los campos de origen y los campos de destino, haga clic en el icono **[!UICONTROL Guess the destination fields]** a la derecha de la lista de campos. Los campos propuestos pueden modificarse si es necesario.

  >[!IMPORTANT]
  >
  >El resultado de esta operación siempre debe validarse antes de continuar con el paso siguiente.

* Puede aplicar una transformación a los campos importados. Para ello, haga clic en la celda de la columna **[!UICONTROL Transformation]** relacionada con el campo y seleccione la transformación que desee aplicar.

  ![Pantalla de asignación de campos con la lista desplegable Transformación: Ninguno, minúsculas, mayúsculas y primera letra en mayúsculas.](assets/s_ncs_user_import_wizard03_2.png)

  >[!IMPORTANT]
  >
  >La transformación se aplica al momento de la importación. Sin embargo, si se han definido restricciones en el campo de destino (en el ejemplo anterior, en el campo @nombre), estas restricciones tienen prioridad.

* Puede añadir campos calculados mediante el icono adecuado, situado a la derecha de la tabla central. Los campos calculados permiten realizar transformaciones complejas, agregar columnas virtuales o combinar los datos de varias columnas. Consulte las siguientes secciones para obtener más detalles sobre las distintas posibilidades.

#### Campos calculados {#calculated-fields}

Los campos calculados son columnas nuevas añadidas al archivo de origen y se calculan desde otras columnas. Los campos calculados se pueden asociar a los campos de la base de datos de Adobe Campaign. Sin embargo, las operaciones de reconciliación no son posibles en los campos calculados.

Existen cuatro tipos de campos calculados:

* **[!UICONTROL Fixed string]**: el valor del campo calculado es el mismo para todas las líneas del archivo de origen. Permite establecer el valor de un campo de los registros insertados o actualizados. Por ejemplo, puede establecer un marcador en “sí” para todos los registros importados.
* **[!UICONTROL String with JavaScript tags]**: el valor del campo calculado es una cadena de caracteres que contiene comandos de JavaScript.
* **[!UICONTROL JavaScript expression]**: el valor del campo calculado es el resultado de la evaluación de una función de JavaScript. El valor devuelto puede ser un número, una fecha, etc.
* **[!UICONTROL Enumeration]**: el valor del campo se atribuye de acuerdo con un valor contenido en el archivo de origen. El editor permite especificar la columna de origen e introducir la lista de valores de enumeración, como en el siguiente ejemplo:

  ![Importe la definición del campo calculado del tipo Enumerations asignando los valores de origen 0 y 1 a no registrados.](assets/s_ncs_user_import_wizard03_3.png)

  La pestaña **[!UICONTROL Preview]** permite ver el resultado de la configuración definida. En este caso, se ha añadido la columna **[!UICONTROL Subscription]**. El valor se calcula desde el campo **Estado**.

  ![Pestaña Vista previa de la definición del campo calculado que muestra la nueva columna Servicio calculada a partir de los datos de origen.](assets/s_ncs_user_import_wizard03_4.png)

### Paso 4: Reconciliación {#step-4---reconciliation}

El paso de reconciliación del asistente de importación le permite definir cómo se reconcilian los datos del archivo con los datos existentes en la base de datos. También permite establecer las reglas de prioridad entre los datos del archivo y los datos de la base de datos. La ventana de configuración tiene este aspecto:

![Pantalla de reconciliación con el árbol de campos, donde Nombre se establece como parte de la clave de reconciliación 1.](assets/s_ncs_user_import_wizard04_1.png)

La sección central de la pantalla contiene un árbol con los campos y las tablas de la base de datos de Adobe Campaign a la que se importan los datos.

Hay opciones especiales disponibles para cada nodo (tabla o campo). Al hacer clic en el nodo correspondiente en la lista, a continuación aparecen sus parámetros y una breve descripción. El comportamiento definido para cada elemento se muestra en la columna **[!UICONTROL Behavior]** correspondiente.

![Pantalla de reconciliación con la configuración Operación y la lista desplegable Administración de duplicaciones: Actualizar, Rechazar entidad, Omitir.](assets/s_ncs_user_import_wizard04_2.png)

#### Tipos de operación {#types-of-operation}

Debe definir el tipo de operación para cada tabla relacionada con la importación. Las siguientes operaciones están disponibles para el elemento principal de la base de datos:

* **[!UICONTROL Update or insertion]**: actualiza el registro si existe en la base de datos, y lo crea en caso contrario.
* **[!UICONTROL Insertion]**: inserta registros en la base de datos.
* **[!UICONTROL Update]**: actualiza solo los registros existentes (e ignora otros registros).
* **[!UICONTROL Reconciliation only]**: busca el registro en la base de datos, pero no realiza ninguna actualización. Por ejemplo, permite asociar la carpeta de destinatarios para su importación según una columna del archivo sin actualizar los datos de las carpetas.
* **[!UICONTROL Deletion]**: permite eliminar registros en la base de datos.

Las siguientes opciones están disponibles para cada campo de la tabla relacionada con la importación:

* **[!UICONTROL Update (empty) if source value is empty]**: en caso de una actualización, el valor del campo elimina el valor de la base de datos si el campo está vacío en el archivo de origen. De lo contrario, el campo de la base de datos se mantiene.
* **[!UICONTROL Update only if destination is empty]**: el valor del archivo de origen no sobrescribe el valor del campo de base de datos a menos que el campo de base de datos esté vacío. En ese caso, toma el valor del archivo de origen.
* **[!UICONTROL Update the field only when the record is inserted]**: durante una operación de actualización o inserción, solo se importan los registros de archivo de origen que son nuevos.

>[!NOTE]
>
>La definición de una clave de reconciliación siempre es **obligatoria**, excepto en el caso de la inserción sin anulación de duplicación.

#### Claves de reconciliación {#reconciliation-keys}

Se debe completar por lo menos una clave de reconciliación para administrar la deduplicación.

Una clave de reconciliación es un conjunto de campos utilizados para identificar un registro. Por ejemplo, para importar destinatarios, la clave de la reconciliación puede ser el número de cuenta, el campo “correo electrónico” o los campos “apellidos, nombre, compañía”, etc.

En este caso, el motor de importación compara los valores del archivo con los de la base de datos para todos los campos de la clave. Así averigua si una línea del archivo coincide con un destinatario existente en la base de datos. Cuando los campos son específicos de un registro, se puede realizar una comparación aproximada entre los datos de origen y destino, garantizando la integridad de los datos tras la importación. Se puede rellenar una segunda clave de reconciliación para la misma tabla; se utiliza para las líneas cuya primera clave está vacía.

Evite elegir un campo que pueda modificarse durante la importación; si esto ocurre, el motor podría crear registros adicionales.

![Pantalla de reconciliación con el campo de correo electrónico seleccionado y establecido como parte de la clave de reconciliación 2.](assets/s_ncs_user_import_wizard04_3.png)

>[!NOTE]
>
>Para una importación de destinatario, el identificador de la carpeta seleccionada se añade implícitamente a la clave.
>
>Por lo tanto, la reconciliación solo se realiza en esta carpeta (a no ser que no se haya seleccionado ninguna carpeta).

#### Deduplicación {#deduplication}

>[!NOTE]
>
>Un “doble” es un elemento que existe dos o más veces en el archivo que desea importar.
>
>Un “duplicado” es un elemento que existe tanto en el archivo que desea importar como en la base de datos.

El campo **[!UICONTROL Management of doubles]** permite configurar la anulación de duplicación de datos. La deduplicación se aplica a los registros que aparecen varias veces **en el archivo de origen** (o archivos de origen en el caso de una importación de varios archivos), es decir, líneas en las que los campos de la clave de reconciliación son idénticos.

* La administración de duplicados en el modo **[!UICONTROL Update]** (modo predeterminado) no ejecuta la anulación de duplicación. Por tanto, el último registro tiene prioridad (porque actualiza los datos de los registros anteriores). En este modo no se realiza un recuento de duplicados.
* La administración de duplicados en el modo **[!UICONTROL Ignore]** o **[!UICONTROL Reject entity]** excluye los duplicados de la importación. En este caso, no se importa ningún registro.
* En el modo **[!UICONTROL Reject entity]**, el elemento no se importa y se genera un error en los registros de importación.
* En el modo **[!UICONTROL Ignore]**, el elemento no se importa, pero no se conserva un registro del error. Este modo permite optimizar el rendimiento.

>[!IMPORTANT]
>
>La deduplicación se realiza únicamente en la memoria. Por lo tanto, el tamaño de una importación con deduplicación es limitado. El límite depende de varios parámetros (capacidad del servidor de aplicaciones, actividad, cantidad de campos en la clave, etc.). El tamaño máximo de deduplicación es del orden de 1 000 000 de líneas.

La deduplicación afecta a un registro que está presente tanto en el archivo de origen como en la base de datos. Afecta solo a operaciones con actualización (es decir, **[!UICONTROL Update and insertion]** o **[!UICONTROL Update]**). La opción **[!UICONTROL Duplicate management]** permite actualizar o ignorar el registro si se encuentra en el archivo de origen y en la base de datos. La opción **[!UICONTROL Update or insert based on origin]** pertenece al módulo opcional y no se puede utilizar en un contexto estándar.

Las opciones **[!UICONTROL Reject]** e **[!UICONTROL Ignore]** funcionan como se ha mostrado anteriormente.

### En caso de errores {#behavior-in-the-event-of-an-error}

La mayoría de las operaciones de transferencia de datos generan varios tipos de errores (formato de línea incoherente, dirección de correo electrónico no válida, etc.). Todos los errores y todas las advertencias generadas por el motor de importación se almacenan y vinculan a la instancia de importación.

![Pestaña General del trabajo de importación con contadores para errores, advertencias, rechazos, dobles y duplicados resaltados.](assets/s_ncs_user_import_general_tab.png)

Los detalles de estos rechazos se pueden comprobar a través de la pestaña **[!UICONTROL Rejects]**.

![La pestaña Rechazos de un trabajo de importación muestra los registros rechazados por Connector y el mensaje de rechazo del registro seleccionado.](assets/s_ncs_user_import_rejets_tab.png)

Hay dos tipos de rechazos (el tipo se muestra en la columna **[!UICONTROL Connector]**):

* Los rechazos del conector de texto se refieren a errores que ocurren mientras se procesa la línea del archivo (campo calculado, análisis de datos, etc.). En este caso, en caso de error se rechaza siempre la línea entera.
* Los rechazos del conector de la base de datos se refieren a errores que ocurren durante la reconciliación de datos o la escritura en la base de datos. En el caso de una importación a varias tablas, el rechazo solo puede afectar a una parte del registro. Por ejemplo, para una importación de destinatarios y eventos asociados, un error puede impedir la actualización de un evento sin rechazar el destinatario.

En la página de reconciliación de datos, puede definir el tipo de gestión de error deseado de forma individual para cada campo y para cada tabla.

* **[!UICONTROL Ignore and log a warning]**: todos los campos se importan en la base de datos, salvo el que generó un error.
* **[!UICONTROL Reject parent element]**: se rechaza toda la línea del registro, no solo el campo que provocó un error.
* **[!UICONTROL Reject all elements]**: la importación se detiene y todos los elementos del registro se rechazan.

  ![Reconciliación En caso de error, lista desplegable: Ignorar y registrar una advertencia, Rechazar elemento principal, Rechazar todos los elementos.](assets/s_ncs_user_import_wizard04_4.png)

El árbol de la pantalla de rechazo de una instancia de importación indica qué campos se rechazaron y dónde se produjeron los errores.

Puede generar un archivo que contenga estos registros mediante el icono **[!UICONTROL Export rejects]**:

![Lista genérica de importaciones y exportaciones con una importación que finalizó con errores seleccionados y el icono Exportar rechazados.](assets/s_ncs_user_import_errors_export.png)

### Paso 5: Paso adicional al importar destinatarios {#step-5---additional-step-when-importing-recipients}

El siguiente paso del asistente de importación le permite seleccionar o crear la carpeta en la que se importan los datos. También puede asignar automáticamente destinatarios importados con una lista (nueva o existente) y suscribir destinatarios a un servicio.

![Pantalla de importación de destinatarios con vínculos de edición para la carpeta, la lista y el servicio, además del campo Origen.](assets/s_ncs_user_import_wizard05_1.png)

>[!NOTE]
>
>Este paso solo aparece cuando se importan destinatarios y cuando se utiliza la tabla de destinatarios predeterminada de Adobe Campaign (**nms:recipient**).

* Haga clic en los enlaces **[!UICONTROL Edit]** para seleccionar la carpeta, la lista o el servicio al que desee asociar o suscribir a los destinatarios.

  1. Importación en una carpeta.

     El vínculo **[!UICONTROL Edit...]** de la sección **[!UICONTROL Import into a folder]** permite seleccionar o crear la carpeta en la que se importan los destinatarios. De forma predeterminada, si no se define ninguna partición, los datos se importan a la carpeta predeterminada del operador.

     >[!NOTE]
     >
     >La carpeta predeterminada de un operador es la primera carpeta para la que el operador tiene acceso de escritura. Más información en [Administrar carpetas y vistas](../audiences/folders-and-views.md).

     Para seleccionar la carpeta de importación, haga clic en la flecha a la derecha del campo **[!UICONTROL Folder]** y seleccione la carpeta correspondiente. También puede utilizar el icono **[!UICONTROL Select link]** para mostrar el árbol en una nueva ventana o crear una carpeta nueva.

     ![Importar a un cuadro de diálogo de carpeta con la opción Agregar a una carpeta existente y un campo Carpeta.](assets/s_ncs_user_import_wizard05_2.png)

     Para crear una carpeta nueva, seleccione el nodo del que desea añadir una carpeta y haga clic con el botón derecho del ratón. Seleccione **[!UICONTROL Create a new 'Recipients' folder]**.

     ![Árbol de carpetas con el menú contextual que muestra Crear una nueva carpeta de destinatarios.](assets/s_ncs_user_import_wizard05_3.png)

     La carpeta se crea debajo del nodo actual. Introduzca el nombre de la nueva carpeta, pulse Enter para confirmar y haga clic en **[!UICONTROL OK]**.

     ![Árbol de carpetas con una nueva carpeta Newsletter agregada debajo del nodo seleccionado, listo para confirmar con Aceptar.](assets/s_ncs_user_import_wizard05_4.png)

  1. Asociación con una lista.

     El enlace **[!UICONTROL Edit...]** la sección **[!UICONTROL Add recipients to a list]** permite seleccionar o crear una lista a la que se importan los destinatarios.

     ![Agregar destinatarios a un cuadro de diálogo de lista con la opción Agregar a una lista existente y una lista desplegable.](assets/s_ncs_user_import_wizard05_5.png)

     Puede crear una lista nueva para estos destinatarios haciendo clic en **[!UICONTROL Select link]** y luego en **[!UICONTROL Create]**.

     ![Cuadro de diálogo de selección de lista con el icono Crear utilizado para agregar una nueva lista de destinatarios.](assets/s_ncs_user_import_wizard05_6.png)

     Puede decidir añadir los destinatarios a los que ya están presentes en una lista o volver a crear la lista con los nuevos destinatarios. En este caso, si la lista ya contiene destinatarios, estos se eliminan y reemplazan por los destinatarios importados.

  1. Suscripción a un servicio

     Para suscribir a todos los destinatarios importados a un servicio informativo, haga clic en el vínculo **[!UICONTROL Edit...]** de la sección **[!UICONTROL Subscribe recipients to a service]**. A continuación, seleccione o cree el servicio informativo al que se deben suscribir los destinatarios. Puede seleccionar la opción **[!UICONTROL Send a confirmation message]** de confirmación: El contenido de este mensaje se define en la plantilla de entrega asociada al servicio de suscripción.

     ![Suscribir destinatarios a un cuadro de diálogo de servicio con un servicio existente seleccionado y Enviar un mensaje de confirmación activado.](assets/s_ncs_user_import_wizard05_7.png)

     Puede crear un nuevo servicio para estos destinatarios haciendo clic en **[!UICONTROL Select link]** y, luego, en el icono **[!UICONTROL Create]**. La administración de los servicios informativos se presenta en [Administrar suscripciones y cancelaciones de suscripción en Campaign](../start/subscriptions.md).

* Utilice el campo **[!UICONTROL Origin]** para añadir información sobre el origen de los destinatarios a sus perfiles. Esta información es especialmente útil en el marco de una importación múltiple.

Haga clic en **[!UICONTROL Next]** para validar este paso y mostrar el siguiente paso.

### Paso 6: Inicio de la importación {#step-6---launching-the-import}

El último paso del asistente le permite iniciar la importación de datos. Para ello, haga clic en el botón **[!UICONTROL Start]**.

![Pantalla de ejecución de importación de datos con el botón Inicio, registros de ejecución, recuento procesado y una barra de progreso del 100 %.](assets/s_ncs_user_import_wizard06_1.png)

A continuación, puede supervisar la ejecución del trabajo de importación (consulte [Supervisión de la ejecución de trabajos](../platform/monitoring-jobs-execution.md) y [Supervisión de la ejecución del flujo de trabajo](../../automation/workflow/monitor-workflow-execution.md)).

## Exportación de datos

Los trabajos de exportación permiten acceder a la base de datos y extraer datos de ella: contactos, clientes, listas, segmentos, etc.

Por ejemplo, puede resultar útil utilizar datos de seguimiento de campañas (historial de seguimiento, etc.) en una hoja de cálculo. Los datos de salida pueden estar en formato TXT, CSV, TAB o XML.

El asistente de exportación permite configurar una exportación, definir sus opciones e iniciar la ejecución. Es una serie de pantallas cuyo contenido depende del tipo de exportación (simple o múltiple) y de los derechos del operador.

El asistente de exportación se muestra después de crear un nuevo trabajo de exportación.

### Paso 1: Selección de la plantilla de exportación {#step-1---choosing-the-export-template}

Al iniciar el asistente de exportación, primero debe seleccionar una plantilla. Por ejemplo, para configurar la exportación de destinatarios que se hayan registrado recientemente, siga los pasos a continuación:

1. Seleccione la carpeta **[!UICONTROL Profiles and Targets > Job > Generic imports and exports]**.
1. Haga clic en **Nuevo** y, a continuación, en **Exportar** para crear la plantilla de exportación.

   ![Pantalla de selección de plantillas de exportación con nueva plantilla, etiqueta, descripción, tipo de exportación simple y carpeta.](assets/s_ncs_user_export_wizard01.png)

1. Haga clic en la flecha a la derecha del campo **[!UICONTROL Export template]** para seleccionar la plantilla o haga clic en **[!UICONTROL Select link]** para explorar el árbol.

   La plantilla original es **[!UICONTROL New text export]**. Esta plantilla no debe modificarse, pero puede duplicarla para configurar una nueva plantilla. De forma predeterminada, las plantillas de exportación se guardan en el nodo **[!UICONTROL Resources > Templates > Job templates]**.

1. Introduzca un nombre para la exportación en el campo **[!UICONTROL Label]**. Puede añadir una descripción.
1. Seleccione el tipo de exportación. Existen dos tipos posibles de exportación: **[!UICONTROL Simple export]** para exportar solo un archivo y **[!UICONTROL Multiple export]** para exportar varios archivos en una sola ejecución, desde uno o varios tipos de documento de origen.

### Paso 2: Tipo de archivo de exportación {#step-2---type-of-file-to-export}

Seleccione el tipo de documento que desea exportar, por ejemplo, el esquema de los datos que desea exportar.

De forma predeterminada, cuando se inicia la exportación desde el nodo **[!UICONTROL Jobs]**, los datos proceden de la tabla de destinatarios. Cuando se inicia la exportación desde una lista de datos (desde el menú **[!UICONTROL right click > Export]**), la tabla a la que pertenecen los datos se rellena automáticamente en el campo **[!UICONTROL Document type]**.

![Archivo para exportar a la pantalla con tipo de documento de destinatario, opción de descarga, ruta de acceso del archivo local y nombre.](assets/s_ncs_user_export_wizard02.png)

* La opción **[!UICONTROL Download the file generated on the server after the export]** está seleccionada de forma predeterminada. En el campo **[!UICONTROL Local file]**, indique el nombre y la ruta del archivo que va a crear o busque el disco local haciendo clic en la carpeta a la derecha del campo. Puede desmarcar esta opción para introducir la ruta de acceso y el nombre del archivo de salida del servidor.

  >[!NOTE]
  >
  >Los trabajos de importación y exportación automáticos siempre se realizan en el servidor.
  >
  >Para exportar solo algunos datos, haga clic en **[!UICONTROL Advanced parameters]** e introduzca en el campo correspondiente el número de líneas que desea exportar.

* Puede crear una exportación diferencial para exportar solo los registros que se han modificado desde la última ejecución. Para ello, haga clic en el vínculo **[!UICONTROL Advanced parameters]**, luego en la pestaña **[!UICONTROL Differential export]** y seleccione **[!UICONTROL Activate differential export]**.

  ![Parámetros avanzados, ficha Exportación diferencial: active la exportación diferencial activada y un campo Fecha de modificación.](assets/s_ncs_user_export_wizard02_b.png)

  Debe especificar la fecha de la última modificación. Puede recuperarla de un campo o calcularla.

### Paso 3: Definición del formato de salida {#step-3---defining-the-output-format}

Seleccione un formato de salida para el archivo de exportación. Se pueden utilizar los siguientes formatos: texto, texto de ancho fijo, csv y xml.

![Pantalla de formato de destino con formato de salida de texto, separador de columnas, delimitador de cadenas, codificación y formatos.](assets/s_ncs_user_export_wizard03.png)

* En el caso de los archivos de formato **[!UICONTROL Text]**, seleccione los delimitadores para separar las columnas (tabulaciones, comas, punto y coma o personalizado) y las cadenas (comillas simples o dobles, o ninguna).
* Para **[!UICONTROL text]** y **[!UICONTROL CSV]**, puede seleccionar la opción **[!UICONTROL Use first lines as column titles]**.
* Indique el formato de fecha y el formato de número. Para hacer esto, haga clic en el botón **[!UICONTROL Edit]** en el campo correspondiente y use el editor.
* En los campos que contienen valores enumerados, puede seleccionar **[!UICONTROL Export labels instead of internal values of enumerations]**. Por ejemplo, el tratamiento se puede almacenar en el formato **1=Sr.**, **2=Srta.**, **3=Sra.**. Si esta opción está seleccionada, se exportarán **Sr.**, **Srta.** y **Sra.**.

### Paso 4: Selección de datos {#step-4---data-selection}

Seleccione los campos que desea exportar. Para ello, haga lo siguiente:

1. Haga doble clic en los campos deseados en la lista **[!UICONTROL Available fields]** para añadirlos a la sección **[!UICONTROL Output columns]**.
1. Utilice las flechas de la derecha de la lista para definir el orden de los campos en el archivo de salida.

   ![Datos para extraer la pantalla con la lista Campos disponibles y las columnas de salida seleccionadas.](assets/s_ncs_user_export_wizard04.png)

1. Haga clic en el botón **[!UICONTROL Add]** para llamar a las funciones.

### Paso 5: Orden de las columnas {#step-5---sorting-columns}

Seleccione el orden de las columnas.

![Clasificando las columnas de salida de la pantalla con las opciones de ordenación Ordenar y Descender.](assets/s_ncs_user_export_wizard05.png)

### Paso 6: Condiciones de filtro {#step-6---filter-conditions-}

Puede añadir condiciones de filtro para evitar la exportación de todos los datos. La configuración de este filtro es la misma que el direccionamiento de destinatarios en el asistente de envíos.

![Lista de filtros de restricción de filtrado de datos, con el cuadro de diálogo Suscriptores de un elemento de destino de servicio informativo abierto.](assets/s_ncs_user_export_wizard05_b.png)

### Paso 7: Formato de datos {#step-7---data-formatting}

Puede modificar el orden y las etiquetas de los campos del archivo de salida y aplicar transformaciones a los datos de origen.

* Para cambiar el orden de las columnas que desea exportar, seleccione la columna y utilice las flechas azules a la derecha de la tabla.
* Para cambiar la etiqueta de un campo, haga clic en la celda de la columna **[!UICONTROL Label]** que corresponda con el campo que desea modificar e introduzca la etiqueta nueva. Pulse Enter en el teclado para confirmar.
* Para aplicar una transformación al contenido de un campo, selecciónelo en la columna **[!UICONTROL Transformation]**. Puede seleccionar:

  * Cambiar a minúsculas
  * Cambiar a mayúsculas
  * Primera letra en mayúsculas

  ![Pantalla de formato de datos con la lista desplegable Transformación para la columna Compañía: Ninguno, inferior, superior, primera letra.](assets/s_ncs_user_export_wizard06.png)

* Haga clic en **[!UICONTROL Add a calculated field]** si desea crear un nuevo campo calculado (por ejemplo, una columna que contenga apellidos y nombre). Para obtener más información, consulte la sección Importar datos.

Si desea exportar una recopilación de elementos (por ejemplo, suscripciones de destinatarios, listas a las que pertenecen, etc.), debe especificar el número de elementos de la recopilación que desea exportar.

![Cuadros de diálogo de personalización de la colección para limitar las líneas que se recuperarán y filtrarán los elementos de la colección Subscriptions.](assets/s_ncs_user_export_wizard06_c.png)

### Paso 8: Previsualización de datos {#step-8---data-preview}

Haga clic en **[!UICONTROL Start the preview of the data]** para obtener una previsualización del resultado de la exportación.

![Pantalla de vista previa de datos con Inicio de la vista previa de los datos, Líneas para mostrar el campo y vista previa de las columnas de resultados.](assets/s_ncs_user_export_wizard07.png)

>[!NOTE]
>
>En cuanto a todas las listas disponibles en la consola, de forma predeterminada, solo se muestran las 200 primeras líneas en la ventana **[!UICONTROL Data preview]**. Para cambiar esto, ingrese un número en el cuadro **[!UICONTROL Lines to display]** y haga clic en **[!UICONTROL Start the preview of the data]**. [Más información](../config/ui-settings.md#customize-lists)

Haga clic en las pestañas de la parte inferior del asistente para cambiar de la vista previa de los resultados en columnas a los resultados en XML. También puede ver las consultas SQL generadas.

### Paso 9: Inicio de la exportación {#step-9---launching-the-export}

Haga clic en **[!UICONTROL Start]** para iniciar la exportación de datos.

![Pantalla de ejecución de exportación de datos con el botón Inicio, registros de ejecución y una barra de progreso del 100 %.](assets/s_ncs_user_export_wizard08.png)

Puede supervisar la ejecución del trabajo de exportación (consulte [Supervisión de la ejecución de trabajos](../platform/monitoring-jobs-execution.md)).


## Recopilación de perfiles mediante aplicaciones web

Utilice Campaign para crear formularios web y recopilar y administrar la información de perfil de forma fácil y eficaz. Puede compartir estos formularios en su sitio web, lo que facilita que sus contactos proporcionen su información. Su información se envía a Campaign para crear su perfil o actualizar su información si ya está presente en la base de datos.

![Flujo de trabajo de la aplicación web con Inicio, Precarga, Página, Almacenamiento y Fin, y el editor de páginas con un formulario de registro por correo electrónico.](assets/web-form-page.png)

Aprenda a crear formularios web en [Introducción a los formularios web](../dev/web/about-web-forms.md).

**Temas relacionados**

* [Prácticas recomendadas de importación y exportación](../platform/import-export-best-practices.md)
* [Comprimir y cifrar archivos](../platform/compress-encrypt-files.md)
* [Crear públicos](audiences.md)
* [Deduplicación de perfiles](../../automation/workflow/deduplication-merge.md)
* [Enriquecimiento de los datos de perfil](../../automation/workflow/enrich-data.md)
* Explicación del [modelo de datos](../dev/datamodel.md) de Campaign