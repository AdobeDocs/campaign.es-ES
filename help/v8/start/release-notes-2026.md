---
title: Notas de la versión de Campaign v8 (consola) 2026
description: Lista de funciones y mejoras incluidas en las versiones 8 de Campaign 2026
feature: Release Notes
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 5f5bb97143689534c5f15c4e02981ee48b7742bc
workflow-type: tm+mt
source-wordcount: '2456'
ht-degree: 10%
---
# Notas de la versión 2026 {#2026-rn}

Esta página lista las nuevas funcionalidades, mejoras y correcciones incluidas en las **versiones de Campaign v8 de 2026**. Para obtener la última versión, consulte [esta página](release-notes.md).

Para cualquier implementación nueva o actualización a un entorno existente, instale [la versión más reciente](release-notes.md).

## Versión 8.9.4 {#release-8-9-4}

_15 de octubre de 2026_

### Mejoras {#improvements-8-9-4}

* Los temas de la IU de la consola del cliente ahora se pueden almacenar y compartir entre los usuarios. (NEO-96823)

### Correcciones {#fixes-8-9-4}

* Se ha corregido un problema en el cual ciertos mensajes de comentarios devueltos podían provocar que las actualizaciones del estado de entrega se detuvieran, lo que dejaba los envíos afectados atascados en el estado &quot;Tenido en cuenta por el proveedor de servicios&quot;. (NEO-98183)
* Se ha corregido un problema en el cual las alertas de entrega para entregas atascadas en un estado pendiente de inicio largo podían déclencheur incorrectamente debido a un error de cálculo de umbral. (NEO-93434)
* Se ha corregido un problema en el cual el envío de envíos de contenido de texto podía provocar el bloqueo del proceso del servidor intermediario. (NEO-95122)
* Se ha corregido un problema en el cual la actividad de flujo de trabajo **Leer grupo** podía generar SQL no válido para los campos de expresión calculada. (NEO-95233)
* Se ha corregido un problema en el cual los ID de parte de envío generados para los envíos intermediarios de FDAC podían chocar. (NEO-95777)
* Se ha corregido un problema en el cual ciertos caracteres en las direcciones URL de navegación del explorador incrustadas podían provocar que la consola del cliente se bloqueara. (NEO-96267)
* Se ha corregido un problema por el cual los envíos SMS no se incluían en los informes en el sistema de informes dinámico. (NEO-96401)
* Se ha corregido un problema en el cual la preparación de la entrega podría fallar para los destinos de archivo externo de Snowflake o FDAC que no utilizan asignación de perfil. (NEO-96507)
* Se ha corregido un problema en el cual los flujos de trabajo que contenían varias consultas vinculadas a diferentes fuentes de FDA podían fallar. (NEO-97249)
* Se ha corregido un problema en el cual los flujos de trabajo de enriquecimiento en tiempo casi real podían fallar intermitentemente con errores SQL cuando los eventos de procesamiento se activaban cerca a tiempo. (NEO-97557)
* Se ha corregido un problema por el que un mecanismo de bloqueo interno podía entrar en un bucle de reintentos y provocar un alto uso de CPU en el servidor. (NEO-94845)
* Se corrigió un problema en el cual la preparación de la entrega podría fallar con un error SQL al utilizar direcciones semilla junto con una asignación de destino personalizada. (NEO-94966)
* Se ha corregido un problema en el cual los flujos de trabajo de FDA podían fallar con un error de desbordamiento de columna al cargar datos en Redshift. (NEO-96125)
* Se ha corregido un problema por el que la cuenta externa de Analytics podía devolver un error &quot;Gone&quot; (410). (NEO-99019)
* Se ha corregido un problema por el cual algunos envíos podían permanecer atascados en el estado de personalización pendiente, aunque los mensajes correspondientes se hubieran enviado correctamente. (NEO-94471)

## Versión 8.9.3 {#release-8-9-3}

_11 de agosto de 2026_

### Mejoras de seguridad {#security-8-9-3}

Esta versión incluye correcciones de seguridad que refuerzan la postura de seguridad general del entorno de Campaign. Como cliente alojado, Adobe aplica estas correcciones como parte de la actualización, sin que sea necesario realizar ninguna acción por su parte.

### Actualización de lista de permitidos de URL externas {#url-allow-list-update-8-9-3}

Esta versión incluye una actualización de la lista de permitidos de URL externas utilizada para el contenido de envío y los archivos adjuntos. Asegúrese de que todos los dominios a los que hace referencia actualmente se añadan a la lista de permitidos aprobada de la instancia.

Como administrador de Campaign, utilice el Panel de control para añadir a la lista de permitidos las URL externas que se utilizan actualmente en sus envíos y siga el mismo proceso para cualquier URL externa nueva en el futuro. Complete esta actividad antes del 5 de septiembre de 2026 para evitar cualquier impacto en los envíos afectados. Consulte [Adición de permisos de URL](https://experienceleague.adobe.com/es/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} para conocer los pasos.

### Conector de Adobe Analytics actualizado a la API de Analytics 2.0 {#analytics-2-0-8-9-3}

Las API de Adobe Analytics 1.4 [están llegando al final de su vida útil](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol){target="_blank"}, por lo que el [conector de Web Analytics](../connect/ac-aa.md) se ha actualizado a la API de Analytics 2.0 como parte de esta versión. Como cliente alojado, Adobe se encarga de esta migración por usted, no se requiere ninguna configuración.

+++ Obtenga más información acerca de la actualización a Analytics 2.0

El [conector de Web Analytics](../connect/ac-aa.md) envía los indicadores de campaña y los datos de clasificación a Adobe Analytics, admite el flujo de remarketing y se usa para configurar nuevos grupos de informes. La actualización no vuelve a importar los flujos de trabajo técnicos integrados que alimentan el conector (**[!UICONTROL webAnalyticsSendMetrics]** y **[!UICONTROL webAnalyticsGetWebEvents]**) y actualiza los archivos JavaScript integrados de Analytics, por lo que si personalizó cualquiera de estos flujos de trabajo o creó flujos de trabajo personalizados que hacen referencia a esos archivos, vuelva a aplicar y adapte esa personalización después de la actualización, ya que de lo contrario se sobrescribirá o romperá. Como práctica recomendada, evite modificar los flujos de trabajo integrados directamente: genere la personalización en un flujo de trabajo personalizado independiente en su lugar, de modo que las futuras actualizaciones no lo sobrescriban. Una vez completada la actualización, valide los casos de uso de Adobe Analytics en los que se basa (exportación de métricas, exportación de clasificaciones y remarketing si corresponde) para confirmar que los datos siguen fluyendo según lo esperado.

+++

## Versión 8.9.2 {#release-8-9-2}

>[!CAUTION]
>
> La actualización de la consola de cliente es obligatoria. Obtenga información sobre cómo actualizar la consola de cliente en esta [página](../start/connect.md#upgrade-ac-console).

_3 de mayo de 2026_

### Mejoras de seguridad {#security-8-9-2}

* Para mantener una seguridad, estabilidad y conformidad óptimas, todas las instancias se han actualizado a Debian 13 y PostgreSQL 17.

### Correcciones {#fixes-8-9-2}

>[!NOTE]
>
> Las correcciones enumeradas a continuación se han implementado progresivamente en versiones sucesivas de 8.9.2. Vaya al **[!UICONTROL Help > About...]** [menú](upgrades.md#version) para comprobar que dispone de la última versión de 8.9.2 (11d1c68). Póngase en contacto con su representante de Adobe para obtener más información.

* Se ha corregido un problema por el cual las fechas de los eventos en eventos transaccionales se configuraban incorrectamente debido a un problema de conversión de tipo de datos, lo que provocaba fechas incorrectas en el sistema de informes dinámico. (NEO-93923)
* Se ha corregido un problema por el cual las notificaciones push silenciosas de Android y iOS fallaban durante la preparación de la entrega cuando los campos de título y cuerpo estaban vacíos. (NEO-93739)
* Se ha corregido un problema que impedía que el campo de idioma se capturara para tokens de registro de aplicaciones de Android debido a claves de reconciliación incorrectas. (NEO-93100)
* Se ha corregido un problema en el cual la preparación de la entrega fallaba al aplicar reglas de tipología personalizadas con reglas de presión. (NEO-94457)
* Se ha corregido un problema en el cual la consola del cliente podía experimentar errores de procesamiento de solicitudes HTTP. (NEO-94071)
* La supervisión de FDA ahora está deshabilitada de forma predeterminada para evitar errores de inserción del registro de conexión. (NEO-94841)
* Se ha corregido un problema en el cual las llamadas de interacción de SOAP utilizadas para el canje de ofertas podían fallar con un error de resolución de área de nombres. (NEO-94787)
* Se corrigió un problema en el cual los campos de cadena con longitud 1 podrían causar errores de SQL en las tablas temporales de flujo de trabajo en PostgreSQL 17. (NEO-94487)
* Se corrigió un problema en el cual la opción **Mostrar página espejo** en la consola del cliente y la interfaz de usuario web podría devolver un error de &quot;Página espejo incorrecta&quot;. (NEO-93303)
* Se ha corregido un problema en el cual el flujo de trabajo técnico predeterminado **Tracking** podía fallar después de la instalación de un paquete multivariable en implementaciones de FDAC. (NEO-94972)
* Se ha corregido un problema en el cual la preparación de la entrega podría no agregar ningún destinatario al objetivo cuando la plantilla de entrega utilizaba una fórmula de peso que hacía referencia a la entrega actual. (NEO-94892)
* Se ha corregido un problema en el cual los enriquecimientos de flujo de trabajo mediante uniones en dos vínculos 1-N consecutivos podían fallar con errores SQL después de una actualización. (NEO-94893)
* Se ha corregido un problema en la canalización de correo electrónico que podría provocar un consumo excesivo de memoria a lo largo del tiempo. (NEO-95088)
* Se ha corregido un problema en el cual la regla de tipología de correo electrónico en conflicto podía excluir incorrectamente los destinatarios no duplicados de un destino de entrega cuando se utilizaban direcciones semilla o de prueba. (NEO-95026)
* Se ha corregido un problema en el cual el flujo de trabajo técnico predeterminado de **Notificación de oferta** podía fallar después de una actualización. (NEO-95064)
* Se ha mejorado el proceso de instalación del paquete multivariable para evitar el seguimiento de los errores del flujo de trabajo durante las actualizaciones de la compilación. (NEO-95018)
* Se ha corregido un problema que podía provocar que el servidor se bloqueara repetidamente, lo que provocaba interrupciones en la instancia. (NEO-95304)
* Se ha corregido un problema en el cual los vínculos de seguimiento y de página espejo no podían cargar los envíos. (NEO-95239)
* Se ha corregido un problema que podría provocar un bucle de redireccionamiento al iniciar sesión en aplicaciones web de Campaign protegidas con el inicio de sesión único de IMS. (NEO-95188)
* Se ha corregido un problema en el cual la fecha de creación de la entrega faltaba en los archivos de extracción de la entrega después de guardar la entrega. (NEO-95010)
* Se corrigió un problema en el cual los flujos de trabajo secundarios generados en gran volumen podían permanecer atascados en el estado **En proceso de edición**, lo que reducía la capacidad del flujo de trabajo transaccional. (NEO-95131)
* Se ha corregido un problema en el cual la actividad **Leer lista** podía sobrescribir plantillas de lista predefinidas con estructuras de lista generadas por el flujo de trabajo, lo que provocaba errores en los flujos de trabajo descendentes. (NEO-95103)
* Se ha corregido un problema en el cual la administración de comentarios de notificaciones push podía provocar que el servidor se bloqueara al procesar envíos de gran volumen. (NEO-95150)
* Se corrigió un problema en el cual al abrir la pestaña **Data** en el esquema `xtk:workflow` en el explorador de esquemas se podía almacenar en déclencheur un mensaje de error. (NEO-94923)
* Se ha corregido un problema en el cual la actividad **Enrichment** ya no podía recuperar atributos de salida de actividades **Subworkflow** de flujo ascendente, lo que provocaba que fallaran los flujos de trabajo. (NEO-95151)
* Se ha corregido un problema de ingesta de datos de seguimiento que podía impedir las actualizaciones de estado de entrega y bloquear el procesamiento descendente de mensajes. (NEO-94666)
* Se ha corregido un problema en el cual ciertas acciones de la consola del cliente relacionadas con las propuestas de ofertas podían almacenar en déclencheur consultas de larga ejecución en bases de datos de Snowflake, lo que provocaba bloqueos y lentitud. (NEO-92936)
* Se ha corregido un problema que impedía configurar las opciones personalizadas para almacenar claves cifradas en cuentas externas de Snowflake. (NEO-93302)

## Versión 8.9.1 {#release-8-9-1}

_27 de enero de 2026_

>[!CAUTION]
>
> La actualización de la consola de cliente es obligatoria. Obtenga información sobre cómo actualizar la consola de cliente en esta [página](../start/connect.md#upgrade-ac-console).

### Mejoras de seguridad {#security-8-9-1}

* Las cuentas externas de Snowflake ahora admiten la autenticación OAuth2, lo que proporciona métodos de autenticación modernos y seguros para conexiones de acceso a datos federadas. (NEO-87013) [Cuenta externa de Snowflake](../config/external-accounts.md#snowflake-external-accounts)
* Las cuentas externas de Databricks ahora admiten la autenticación OAuth2 a través de la entidad de seguridad de servicio (flujo de credenciales de cliente no interactivo), lo que proporciona métodos de autenticación seguros para conexiones de acceso a datos federadas. La autenticación interactiva OAuth2 estará disponible en una versión futura. (NEO-87422) [Cuenta externa de Databricks](../config/external-accounts.md#databricks-external-accounts)
* Se corrigieron las vulnerabilidades de acceso a archivos de flujo de trabajo restringiendo las operaciones a directorios autorizados, evitando el acceso no autorizado y la posible ejecución de código remoto. (NEO-88460)
* Se han agregado controles de inclusión en la lista de permitidos de URL de FTP a las actividades de flujo de trabajo de código JavaScript, restringiendo las conexiones FTP salientes solo a direcciones autorizadas. (NEO-89083)
* Se ha corregido un problema de seguridad que podría provocar la denegación de servicio de la aplicación. (NEO-89984)

### Nuevas funciones {#new-8-9-1}

El **nuevo conector de envío de SMS** ya está disponible para todos los clientes (GA). Consulte la [documentación detallada](../send/sms/sms.md).

Esta versión incorpora un conjunto de funcionalidades disponibles con la interfaz de usuario web de Campaign:

* [Funciones de envío multilingües (GA)](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/multilingual.html?lang=es){target="_blank"}
* [Enriquecimiento de perfil en mensajes transaccionales (GA)](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/transactional-messages/profile-enrichment.html?lang=es){target="_blank"}
* [Adobe Experience Manager live y copias de idioma](https://experienceleague.adobe.com/docs/campaign-web/v8/integrations/aem-multilingual.html?lang=es){target="_blank"}
* [Experimentos de contenido: pruebas A/B](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/email/ab-testing.html?lang=es){target="_blank"}
* [Actividad de envío continuo](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/continuous-delivery.html?lang=es){target="_blank"}
* [Administración de aprobación de campañas](https://experienceleague.adobe.com/docs/campaign-web/v8/campaigns/campaign-approvals.html?lang=es){target="_blank"}

Consulte las [notas de la versión](https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=es){target="_blank"} de la IU web de Campaign

### Otros cambios {#changes-8-9-1}

* Se ha mejorado la administración de la memoria contenedora mediante la implementación de restricciones automáticas del flujo de trabajo durante condiciones de alta memoria, con capacidades inteligentes de reinicio del flujo de trabajo y protecciones de memoria para procesos no críticos. (NEO-89041)
* Se ha agregado compatibilidad con las funciones asimétricas de cifrado y descifrado en los flujos de trabajo de Campaign. (NEO-80257)
* Rendimiento mejorado del agente de replicación y resistencia de la memoria para cargas de datos grandes en implementaciones de FDAC. (NEO-88430)
* Las actividades de flujo de trabajo **[!UICONTROL SQL code]** y **[!UICONTROL SQL Data Management]** se han mejorado para proteger mejor las bases de datos PostgreSQL y mantener los flujos de trabajo funcionando sin problemas cuando se ejecuta SQL personalizado desde Campaign. Consulte [Administración de datos SQL](../../automation/workflow/sql-data-management.md#important-notes) y [Código SQL](../../automation/workflow/sql-code-and-javascript-code.md#important-notes) para obtener más información y prácticas recomendadas. (NEO-86540)

### Correcciones {#fixes-8-9-1}

* Se corrigió un problema en el cual la estructura de la base de datos no se podía actualizar después de cambios en sysFilter. (NEO-93306)
* Se ha corregido un problema por el cual faltaban datos de informes dinámicos después de la migración. (NEO-92962)
* Se ha corregido un problema en el cual el estado de entrega no se actualizaba correctamente. (NEO-92908)
* Se ha corregido un problema relacionado con la restricción Catálogo de uso de FDA de Databricks. (NEO-92900)
* Se ha corregido un problema que podría provocar errores de diseño de HTML en el escritorio de Outlook Windows. (NEO-92611)
* Se ha corregido un problema de integridad de datos en el que las claves principales de entrega se duplicaban en la instancia media después de una actualización. (NEO-92424)
* Se ha corregido un problema que impedía deshabilitar los vínculos en el cuadro de diálogo Seguimiento e imágenes de una entrega. (NEO-92381)
* Se ha corregido un problema en el cual la función nms.subscription.RecipientSubscribe() no funcionaba para la suscripción masiva. (NEO-92308)
* Se ha corregido un problema en el cual se producían errores de envío debido a partes de envío faltantes después de una actualización. (NEO-92278)
* Se ha corregido un problema en el flujo de trabajo de seguimiento por el que los errores de estado duplicados y los errores de sintaxis SQL evitaban que se actualizaran los indicadores de seguimiento. (NEO-92239)
* Se corrigió un problema en el cual las etiquetas de campo de enumeración faltaban o se mostraban incorrectamente en las listas creadas mediante el flujo de trabajo al utilizar campos dbEnum. (NEO-91158)
* Se ha corregido un problema por el cual el cuadro de diálogo RT publicar/cancelar publicación no se cerraba ni se bloqueaba. (NEO-91038)
* Se ha corregido un problema que se producía con los destinatarios con el estado &quot;Tenido en cuenta por el proveedor de servicios&quot;. (NEO-90927)
* Se ha corregido un problema por el que faltaba el origen de la suscripción (o cancelarla) para los vínculos de exclusión. (NEO-90714)
* Se corrigió un problema en el cual al agregar cupones se producía un error en la preparación de envíos. (NEO-90547)
* Se ha corregido un problema por el cual Insertar recuento de rechazos no se reflejaba con precisión en la pestaña Auditoría. (NEO-90318)
* Se ha corregido un problema por el cual el PDF descargado del informe de clic interactivo estaba dañado. (NEO-89954)
* Se ha resuelto un error de SSL que se producía después de una actualización y que provocaba un EOF inesperado al leer errores. (NEO-89108)
* Se corrigió un problema en el cual no se podían consultar los datos en un esquema de datos después de una actualización. (NEO-88663)
* Se ha corregido un error que se producía al concatenar un campo &quot;char&quot; en PostgreSQL 15. (NEO-88028)
* Se ha corregido un problema en el cual el orden de las variables de plantilla de envíos cambiaba al guardar o duplicar la plantilla. (NEO-87845)
* Se ha corregido un problema por el cual la interfaz web se bloqueaba al crear un nuevo esquema de biblioteca de datos. (NEO-87816)
* Se ha corregido un problema en el cual los códigos de segmento para conjuntos de complementos no funcionaban correctamente en la actividad de anulación de duplicación. (NEO-87711)
* Se ha añadido una opción de paquete de instalación que no requiere la dependencia X11. (NEO-87471)
* Se ha corregido un problema en el cual los códigos de segmento no se podían usar en informes dinámicos. (NEO-87276)
* Se ha corregido un problema en el cual los flujos de trabajo se quedaban atascados en la actividad Actualizar datos. (NEO-87252)
* Se ha corregido un problema por el cual BigQuery usaba una zona horaria incorrecta. (NEO-86622)
* Se ha corregido un error de JavaScript que se producía al evaluar el script &quot;mcSynch_mcExec1/jsReplicateUrl&quot;. (NEO-86553)
* Se ha corregido un problema por el cual aparecían eventos duplicados en la tabla eventHisto debido a un método de cálculo de identificador incorrecto. (NEO-86544)
* Se ha corregido un problema en el cual la pestaña Avanzado no se mostraba para iOS Push upon copy. (NEO-86231)
* Se corrigió un problema en el cual el flujo de trabajo replicar tablas de referencia no podía replicar el esquema nms:delivery. (NEO-85884)
* Se ha corregido un problema en el cual los errores de dominio nulo correspondientes a las direcciones MXIP aparecían en los registros de errores al realizar entregas. (NEO-85238)
* Se ha corregido un problema por el cual las plantillas de envío técnicas no se actualizaban después de realizar cambios en las opciones. (NEO-84149)
* Se ha corregido un error en el flujo de trabajo de facturación predeterminado. (NEO-83624)
* Se ha corregido un problema con la exclusión de duplicados basados únicamente en la clave principal de los registros de destino. (NEO-82910)
* Se han corregido discrepancias en los informes de la IU web de Campaign en los que las estadísticas de seguimiento mostraban valores diferentes en comparación con la consola del cliente. (NEO-82339)
* Se ha corregido un problema en el cual la última fecha de modificación cambiaba incluso si el registro no debería actualizarse en la actividad de actualización de datos. (NEO-82002)
* Se ha corregido un problema en el cual la adición de nuevos atributos en una lista provocaba que fallaran los flujos de trabajo que leían la lista. (NEO-80258)
* Se ha corregido un problema por el cual el informe Indicadores de seguimiento mostraba valores incorrectos para aperturas distintas. (NEO-79466)
