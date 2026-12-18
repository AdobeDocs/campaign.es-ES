---
title: Administración de claves en Campaign
description: Introducción a la administración de claves
feature: Configuration, FFDA
role: Developer
level: Intermediate
exl-id: ef06cb6b-1b25-4dbe-8fd0-f880ec9d645b
TQID: 'https://experienceleague.adobe.com/DfuZXr3sXnip35yNPRvZBDZ1BVb6dJFWYA2j90vc7RE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '720'
ht-degree: 2%
---
# Administración de claves y unicidad {#key-management}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar el flujo de trabajo de alertas de unicidad, lea la tabla de unicidad de auditoría y aplique la entrega, actualice los datos y las protecciones de consulta para reducir el riesgo de insertar claves duplicadas en una implementación empresarial (FDAC).

>[!ENDSHADEBOX]

En el contexto de una implementación [empresarial (FDAC)](enterprise-deployment.md), la clave principal es un identificador único universal (UUID), que es una cadena de caracteres. Para crear este UUID, el elemento principal del esquema debe contener los atributos **autouuid** y **autopk** establecidos en **true**.

La versión 8 de Adobe Campaign usa [!DNL Snowflake] como base de datos principal. La arquitectura distribuida de la base de datos [!DNL Snowflake] no proporciona ningún mecanismo para garantizar la unicidad de una clave dentro de una tabla: los usuarios finales son responsables de la coherencia de claves dentro de la base de datos de Adobe Campaign.

Evitar duplicados en las claves, y especialmente en las claves principales, es obligatorio para conservar la coherencia de la base de datos relacional. Los duplicados en las claves principales producen problemas con las actividades del flujo de trabajo de administración de datos como **Consulta**, **Reconciliación**, **Actualización de datos** y más. Esto es crítico para definir criterios de reconciliación adecuados al actualizar [!DNL Snowflake] tablas.


>[!CAUTION]
>
>Las claves duplicadas no están restringidas a UUID. Puede ocurrir con los ID, incluidas las claves personalizadas creadas en tablas personalizadas.


## Servicio de unicidad{#unicity-service}

El servicio de unicidad es un componente de Cloud Database Manager que ayuda a los usuarios a preservar y controlar la integridad de las restricciones clave únicas dentro de las tablas de Cloud Database. Esto le permite reducir el riesgo de insertar claves duplicadas.

Como la base de datos de Cloud no impone restricciones de unicidad, el servicio de unicidad reduce el riesgo de insertar duplicados al administrar los datos con Adobe Campaign.

### Flujo de trabajo de unicidad{#unicity-wf}

El servicio de unicidad incluye un flujo de trabajo integrado **[!UICONTROL Unicity alerting]** dedicado para supervisar las restricciones de unicidad y avisar cuando se detecten duplicados.

Este flujo de trabajo técnico está disponible en el nodo **[!UICONTROL Administration > Production > Technical workflows > Full FFDA Unicity]** del explorador de Campaign. **No se debe modificar**.

Este flujo de trabajo comprueba todos los esquemas personalizados e integrados para detectar filas duplicadas.

![Flujo de trabajo de alertas de unicidad (ffdaUnicity): comprobaciones de esquema, prueba de filas duplicadas detectadas, actividades de alerta, finalización y limpieza](assets/unicity-alerting-wf.png)

Si el flujo de trabajo **[!UICONTROL Unicity alerting]** (ffdaUnicity) detecta claves duplicadas, estas se agregan a una tabla **Audit Unicity** específica, que incluye el nombre del esquema, el tipo de clave, el número de filas afectadas y la fecha. Puede acceder a las claves duplicadas desde el nodo **[!UICONTROL Administration > Audit > Key Unicity]**.

![Lista de unicidad de clave con Id. de esquema, definición de clave, tipo de clave, valor duplicado, recuento duplicado, fecha de creación](assets/unicity-table.png)

Como administrador de bases de datos, puede utilizar una actividad SQL para eliminar los duplicados o ponerse en contacto con el servicio de atención al cliente de Adobe para obtener más información.

### Alerta{#unicity-wf-alerting}

Se envía una notificación específica al grupo de operadores **[!UICONTROL Workflow Supervisors]** cuando se detectan claves duplicadas. El contenido y la audiencia de esta alerta se pueden cambiar en la actividad **Alerta** del flujo de trabajo **[!UICONTROL Unicity alerting]**.

![Actividad de alerta en alertas de unicidad, asignada al grupo de supervisores de flujo de trabajo con el mensaje de claves duplicadas](assets/wf-alert-activity.png)


## Protecciones adicionales {#duplicates-guardrails}

Campaign incluye un conjunto de nuevas protecciones para evitar la inserción de claves duplicadas en la base de datos [!DNL Snowflake].

>[!NOTE]
>
>Estas protecciones están disponibles a partir de la versión 8.3 de Campaign. Para comprobar su versión, consulte [Matriz de compatibilidad de Campaign v8](../start/compatibility-matrix.md)

### Preparación del envío {#remove-duplicates-delivery-preparation}

Adobe Campaign elimina automáticamente cualquier UUID duplicado de una audiencia durante la preparación de la entrega. Este mecanismo evita que se produzcan errores al preparar una entrega. Como usuario final, puede comprobar esta información en los registros de envío: algunos destinatarios pueden excluirse del destinatario principal debido a claves duplicadas. En ese caso, se muestra la siguiente advertencia: `Exclusion of duplicates (based on the primary key or targeted records)`.

![Registro de envíos con la línea Exclusión de duplicados (basada en la clave principal de los registros de destino) resaltada por una flecha](assets/exclusion-duplicates-log.png)

### Actualización de datos en un flujo de trabajo {#duplicates-update-data}

En el contexto de una implementación [Enterprise (FDAC) deployment](enterprise-deployment.md), no se puede seleccionar una clave interna (UUID) como campo para actualizar los datos en un flujo de trabajo.

![Actualice la actividad de datos con el selector de campos para el destinatario (nms:recipient), donde no se puede seleccionar ningún campo de clave interna](assets/update-data-no-internal-key.png)

### Consulta de un esquema con duplicados {#query-with-duplicates}

Cuando un flujo de trabajo comienza a ejecutar una consulta en un esquema, Adobe Campaign comprueba si algún registro duplicado aparece en la [tabla de unicidad de auditoría](#unicity-wf). Si es así, el flujo de trabajo registra una advertencia, ya que la operación posterior en los datos duplicados podría afectar al resultado del flujo de trabajo.

![Registro de flujo de trabajo con la advertencia Restricción de unicidad violada. Se encontraron datos duplicados en el esquema nms:recipient](assets/query-with-duplicates.png)

Esta comprobación se realiza en las siguientes actividades de flujo de trabajo:

* Consulta
* Consulta incremental
* Lista de lectura


>[!NOTE]
>
>Si está realizando la transición desde otra versión de Campaign, es imperativo eliminar duplicados, solucionar problemas y sanear los datos para evitar afectar a la transición.
