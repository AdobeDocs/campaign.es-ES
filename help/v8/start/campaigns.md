---
title: Introducción a las campañas
description: Introducción a las campañas
feature: Cross Channel Orchestration
role: User
level: Beginner
exl-id: b5a6c845-13a7-4746-b856-a08a3cf80b66
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/6Yc3zbm-RSMwE6T9kLrko6TcW54uUnLM5ItNYq-iohA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '933'
ht-degree: 67%
---
# Introducción a las campañas {#gs-ac-campaigns}

Adobe Campaign ofrece un conjunto de soluciones que le ayudan a personalizar y entregar campañas en todos sus canales en línea y sin conexión. Puede crear, configurar, ejecutar y analizar campañas de marketing. Todas las campañas de marketing se pueden administrar desde un centro de control unificado. Descubra cómo examinar y crear campañas de marketing en esta sección.

Las campañas incluyen acciones (envíos) y procesos (importación o extracción de archivos), así como recursos (documentos de marketing, descripciones de envíos). Todos ellos se utilizan en las campañas de marketing. Las campañas son parte de un programa y los programas se incluyen en un plan de campaña.

## Orquestación de campañas en canales múltiples{#cross-channel-orchestration}

Adobe Campaign le permite diseñar y organizar campañas dirigidas y personalizadas en varios canales: correo electrónico, correo directo, SMS, notificaciones push, LINE y canales personalizados. Una sola interfaz proporciona todas las funcionalidades necesarias para programar, organizar, configurar, personalizar, automatizar, ejecutar y medir todas las campañas y comunicaciones.

![La pestaña Campañas de la página de inicio enumera las campañas de marketing con el estado, las fechas y el botón Crear](assets/campaign-tab.png)

### Conceptos básicos{#ac-core-concepts}

Antes de comenzar a implementar campañas de marketing, debe estar familiarizado con los siguientes conceptos:

* **Campaña de marketing**: una campaña unifica todos los elementos relacionados con una campaña de marketing: envíos, reglas de segmentación, costos, archivos de exportación, documentos relacionados, etc. Cada campaña se adjunta a un programa.

* **Programa**: un programa le permite definir acciones de marketing para un período de calendario: lanzamiento, escrutinio, lealtad, etc. Cada programa contiene campañas vinculadas a un calendario, que proporciona una vista general.

* **Plan**: el plan de marketing puede contener varios programas. Está vinculado a un periodo, tiene un presupuesto asignado y también puede estar vinculado a documentos y objetivos.

* **Flujo de trabajo de la campaña**: un flujo de trabajo de campaña contiene actividades para crear la lógica de campaña. Utilice flujos de trabajo de la campaña para definir públicos y crear envíos para todos los canales disponibles.

* **Campañas recurrentes**: las campañas recurrentes se crean a partir de una plantilla específica que define la plantilla de flujo de trabajo que se va a ejecutar y la programación de ejecución.

* **Campaña periódica**: una campaña periódica es una campaña creada automáticamente según la programación de ejecución de su plantilla.

## Espacio de trabajo de campañas de marketing{#ac-workspace}

Adobe Campaign permite crear, configurar, ejecutar y analizar todas las campañas de marketing desde un centro de control unificado.

![Calendario de campañas que muestra campañas y envíos en una cronología, con una ventana emergente de detalles del programa de fidelización](assets/calendar.png)

Descubra cómo acceder e implementar campañas de marketing en [esta sección](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/set-up-campaigns.html?lang=es){target="_blank"}.

## Pasos clave para comenzar{#gs-ac-start}

Los pasos clave para crear una campaña de marketing multicanal son estos:

1. **Planificar y diseñar programas y campañas de marketing**

   Defina la jerarquía y la programación, establezca el presupuesto, añada recursos, y seleccione operadores.

   Aprenda a crear un plan de marketing y a configurar campañas en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-create.html?lang=es){target="_blank"}.

   Todas las campañas de marketing se basan en una plantilla que almacena las configuraciones y capacidades principales. Se proporciona una plantilla integrada para crear una campaña sin ninguna configuración específica definida. Puede crear y configurar las plantillas de campañas y luego crear campañas a partir de estas plantillas.

   Aprenda a trabajar con plantillas de campaña en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-templates.html?lang=es){target="_blank"}.

   Descubra las campañas recurrentes y cómo configurarlas en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/recurring-periodic-campaigns.html?lang=es){target="_blank"}.

1. **Definir públicos**

   Puede crear el público en un flujo de trabajo o seleccionar un grupo existente, como una lista de destinatarios, suscriptores de un boletín informativo, destinatarios de una entrega anterior o cualquier condición de filtrado.

   ![Flujo de trabajo de la campaña: consulta y lee la fuente de la lista en una entrega de ofertas de verano, después una entrega de espera y una entrega móvil](assets/campaign-wf.png)

   Aprenda a definir el público de sus mensajes en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-target.html?lang=es){target="_blank"}.

1. **Creación de entregas**

   Seleccione los canales, defina el contenido del mensaje e inicie las entregas.

   ![Panel de campañas con estado, programación, documentos, acciones y la lista de envíos con sus estados](assets/campaign-dashboard.png)

   Aprenda a crear e iniciar entregas de campañas de marketing en [Crear entregas](../../automation/campaigns/marketing-campaign-deliveries.md#create-deliveries) e [Iniciar una entrega](../../automation/campaigns/marketing-campaign-deliveries.md#start-a-delivery).

   Puede asociar varios documentos a una campaña: informe, foto, página web, diagrama, etc. Obtenga más información acerca de los documentos asociados en [Recursos de campañas de marketing, documentos y descripciones del envío](../../automation/campaigns/marketing-campaign-assets.md).

1. **Configuración del proceso de aprobación**

   Adobe Campaign permite configurar los procesos de aprobación de las etapas principales de la campaña de marketing en modo de colaboración. Para cada campaña, puede aprobar el objetivo de entrega, los contenidos y los costes. Los operadores de Adobe Campaign responsables de la aprobación pueden recibir notificaciones por correo electrónico y aceptar o rechazar la aprobación a través de la consola o de una conexión web.

   Obtenga información sobre cómo configurar y administrar aprobaciones en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-approval.html?lang=es#campaign-orchestration){target="_blank"}.


## Complemento de marketing distribuido{#distributed-marketing-add-on}

Adobe Campaign ofrece un complemento **Marketing distribuido** para implementar campañas cooperativas entre entidades centrales (sede central, departamentos de marketing, etc.) y entidades locales (tiendas, agencias regionales, etc.). Esta cooperación se basa en un espacio de trabajo compartido denominado **[!UICONTROL List of campaign packages]**, donde las entidades locales pueden encontrar plantillas de campañas diseñadas por entidades centrales.

>[!NOTE]
>
>Esta funcionalidad está disponible a partir de la versión 8.3 de Campaign. Para comprobar su versión, consulte [Matriz de compatibilidad de Campaign v8](compatibility-matrix.md)

Aprenda a configurar y utilizar las funcionalidades de marketing distribuido de Campaign en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/distributed-marketing/about-distributed-marketing.html?lang=es){target="_blank"}.

## Complemento de gestión de respuestas{#response-manager-add-on}

Adobe Campaign ofrece un complemento de **gestión de respuestas** que le permite medir el éxito y la rentabilidad de las campañas de marketing u ofrecer propuestas para todos los canales de comunicación: correo electrónico, móvil, correo directo, etc.

>[!NOTE]
>
>Esta funcionalidad está disponible a partir de la versión 8.3 de Campaign. Para comprobar su versión, consulte [Matriz de compatibilidad de Campaign v8](compatibility-matrix.md)

[&#128279;](../assets/do-not-localize/book.png) Aprenda a configurar y utilizar el Gestor de respuestas de Campaign en la [documentación de Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/response-manager/about-response-manager.html?lang=es){target="_blank"}.
