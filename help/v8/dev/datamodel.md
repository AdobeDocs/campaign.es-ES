---
title: Introducción al modelo de datos de Campaign
description: Empiece con el modelo de datos de Campaign y combine los datos de sus fuentes para favorecer sus comunicaciones y los resultados de marketing.
feature: Data Model
role: Developer
level: Beginner
exl-id: 200b60f1-04ae-4c3e-892f-3dd2bd22b896
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/pUzg-KbbYOXppAjG0nQe9T16Co61ipNXywTjNaV76bU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '754'
ht-degree: 5%
---
# Introducción al modelo de datos de Campaign {#gs-ac-datamodel}

Adobe Campaign viene con un modelo de datos predefinido. En esta sección se proporcionan algunos detalles sobre las tablas integradas del modelo de datos de Adobe Campaign y su interacción. Adobe Campaign se basa en una base de datos en la nube que contiene tablas vinculadas entre sí.

La estructura básica del modelo de datos de Adobe Campaign se puede describir de la siguiente manera:

* **Tabla de destinatarios**: el modelo de datos se basa en una tabla principal que es, de forma predeterminada, la tabla de destinatarios (**nmsRecipient**). Esta tabla almacena todos los perfiles de marketing. Obtenga más información acerca de la tabla de destinatarios en [Tabla de perfiles integrada](#ootb-profiles).

* **Tabla de envío**: Esta tabla almacena un registro por acción de envío. Normalmente es la tabla de envío (**NmsDelivery**). Un registro de esta tabla representa una acción de envío o una plantilla de envío. Contiene todos los parámetros necesarios para realizar envíos como destinatario, contenido, etc. Cada registro se actualiza varias veces para reflejar el progreso de la entrega.

* **Tablas de registros**: estas tablas almacenan todos los registros asociados con la ejecución de las campañas.

  * Los &quot;logs&quot; de entrega son todos los mensajes enviados a los destinatarios o dispositivos a través de todos los canales. La tabla principal de registros de envío (**NmsBroadLogRcp**) contiene los registros de envío de todos los destinatarios.
  * La tabla **nmsBroadlog** es la tabla más grande del sistema. Almacena un registro por mensaje enviado y estos registros se insertan, actualizan para rastrear el estado de envío y se eliminan cuando se purga el historial.
  * La tabla principal de registros de seguimiento (**NmsTrackingLogRcp**) almacena los registros de seguimiento de todos los destinatarios. Los registros de seguimiento hacen referencia a reacciones de los destinatarios, como aperturas de correos electrónicos y clics. Cada reacción corresponde a un registro de seguimiento.

  Los registros de envío y los registros de seguimiento se eliminan después de un período determinado, que se especifica en Adobe Campaign y se puede modificar. Por lo tanto, es muy recomendable exportar los registros de forma regular.

* **Tablas técnicas**: recopile los datos técnicos utilizados para el proceso aplicativo, incluidos los operadores y derechos de usuario (**xtkGroup**), sesiones de usuario (**xtkSessionInfo**), carpetas en el árbol del explorador (**XtkFolder**), flujos de trabajo (**xtkWorkflow**) y más.

>[!NOTE]
>
>Para obtener acceso a la descripción de cada tabla, vaya a **Administración > Configuración > Esquemas de datos**, seleccione un recurso de la lista y haga clic en la ficha **Documentación**.

Al comenzar con Adobe Campaign, debe evaluar el modelo de datos predeterminado para comprobar qué tabla es la más adecuada para almacenar los datos de marketing.

Puede usar la tabla de destinatarios predeterminada con los campos predeterminados, como se describe en [Tabla de perfiles integrada](#ootb-profiles). Si es necesario, se puede ampliar con dos mecanismos:

* [Extender una tabla existente](extend-schema.md) con campos nuevos. Por ejemplo, puede agregar un nuevo campo &quot;Fidelidad&quot; a la tabla Destinatario.
* [Cree una nueva tabla](create-schema.md), por ejemplo una tabla &quot;Purchase&quot; que enumere todas las compras realizadas por cada perfil de la base de datos, y vincúlela a la tabla Recipient.

Descubra las prácticas recomendadas al trabajar con el modelo de datos de Campaign en [Prácticas recomendadas del modelo de datos](datamodel-best-practices.md).

## Tabla de perfil integrada {#ootb-profiles}

La tabla de destinatarios integrada (nmsrecipient) en Adobe Campaign proporciona un buen punto de partida para crear el modelo de datos. Tiene una serie de campos predefinidos y vínculos de tabla que se pueden ampliar fácilmente. Esto resulta particularmente útil cuando se segmenta principalmente a destinatarios, ya que se ajusta a un modelo de datos sencillo centrado en el destinatario.

Las ventajas de utilizar la tabla de destinatarios estándar son las siguientes:

* Trabajo listo para usar con funcionalidades clave como suscripciones, listas semilla y mucho más
* Proporción de una base de datos de marketing con un modelo de datos centrado en el destinatario
* Implementación más rápida
* Mantenimiento sencillo por parte del soporte y los socios

Es posible ampliar la tabla de destinatarios, pero no reducir el número de campos o vínculos de la tabla.

Aprenda a ampliar un esquema existente en [Ampliar esquemas de Campaign](extend-schema.md).

Descubra ejemplos de extensiones de tabla de destinatarios integradas en [documentación de Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/editing-schemas/examples-of-schemas-edition.html?lang=es#extending-a-table){target="_blank"}

También puede utilizar una tabla de destinatarios diferente para adaptarse mejor a sus necesidades empresariales o funcionales. Este método tiene limitaciones y se describe en [Cambiar la tabla de destinatarios predeterminada](custom-recipient.md).

## Tablas de Campaign y base de datos en la nube

Para comprender mejor la administración de tablas en Campaign v8, tenga en cuenta que, en el contexto de una implementación [Enterprise (FDAC) Deployment](../architecture/enterprise-deployment.md), las tablas se replican entre Campaign y su base de datos de Snowflake Cloud.

Obtenga más información acerca de la estrategia y los mecanismos de replicación en [Replicación de datos](../architecture/replication.md).

**Temas relacionados**

Descubra cómo importar perfiles en [Introducción a los perfiles](../start/import.md)
Obtenga más información acerca de las audiencias de Campaign en [Trabajar con audiencias en Campaign](../start/audiences.md)
