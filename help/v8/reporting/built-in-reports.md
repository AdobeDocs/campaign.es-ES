---
title: Informes integrados de Adobe Campaign
description: Informes integrados
feature: Reporting
role: User
level: Beginner
exl-id: b63e6905-3bd4-4de4-9e7e-7638e5fc1192
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RhCg7xBGV7zT23x2WGHFHDPhk3mYF9YB8GPqWLI5Hcs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1357'
ht-degree: 69%
---
# Informes integrados de Adobe Campaign {#ootb-reports}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a abrir informes integrados desde la página de inicio de Campaign y la pestaña Informes, y comprenda la actualización de los datos y las tasas de entrega de los correos electrónicos, de modo que pueda acceder rápidamente a los datos de entrega.

>[!ENDSHADEBOX]

Esta página proporciona la lista de informes integrados de Adobe Campaign, su contenido y su contexto. Adobe Campaign proporciona una serie de informes integrados, accesibles mediante la consola del cliente o un explorador de Internet.

Están disponibles los siguientes tipos de informe:

* Informes sobre toda la plataforma. [Más información](global-reports.md).
* Informes de envío. [Más información](delivery-reports.md).

Puede acceder a los informes integrados desde la página de inicio de Campaign, el panel de informes dedicado o la lista de envío. La forma en que se muestra el informe en la interfaz de usuario depende de su contexto.

Hay disponible una lista de informes clave en la página principal que le permite acceder rápidamente a los datos de envío. La lista se puede modificar para adaptarla a las necesidades. También puede aprender a añadir sus propios informes a la pestaña **[!UICONTROL Reports]**.

Para obtener más información sobre estas configuraciones personalizadas, consulte [Configurar el acceso al informe](configuring-access-to-the-report.md). Otras posibles acciones en un informe que se está editando se detallan en [Acciones en informes](actions-on-reports.md).


## Acceso a informes integrados {#access-ootb-reports}

Para acceder a los informes integrados de Campaign:

1. Seleccione la pestaña **[!UICONTROL Reports]** de la interfaz de Adobe Campaign.

   ![La pestaña Informes resaltada en la página de inicio de Campaign muestra la lista de informes globales de informes integrados.](assets/reporting-access-from-home.png)

1. Utilice los campos de búsqueda para filtrar los informes mostrados.

1. Luego haga clic en el informe que desee mostrar.

   ![Lista de informes globales filtrada con el campo de búsqueda según el presupuesto, que muestra los informes coincidentes que se van a abrir.](assets/edit-a-report.png)

1. Haga clic en el vínculo **[!UICONTROL Back]** en la parte superior de la pantalla para volver a la lista de informes.

   ![Informe de análisis de costos con el botón Atrás resaltado en la parte superior derecha para volver a la lista de informes.](assets/back-button.png)

Se puede acceder a los informes que son específicos de una campaña o una entrega a través de sus respectivos paneles de control.

![Panel de envío con el vínculo Informes resaltado, que enumera los informes de envío.](assets/reporting-on-delivery.png)

El principio es el mismo para listas, servicios, ofertas, etc., como se muestra a continuación:

![Panel de lista con el vínculo Informes resaltado para tener acceso a los informes de lista.](assets/reporting-on-offer.png)


## Actualización de datos y tasas de envío de correo electrónico {#data-freshness}

Los informes de envío se basan en los registros de envío y en los contadores, que no se actualizan al mismo tiempo:

* Los registros de envío se copian cada hora de la instancia intermediaria a la instancia de marketing y los contadores se actualizan cada 10 minutos. Por lo tanto, los datos mostrados en un informe se pueden retrasar ligeramente, según su origen.
* Cuando el [Servicio de comentarios de correo electrónico (EFS)](../send/send.md#email-feedback-service) administra los comentarios de correo electrónico, la tarifa **[!UICONTROL Success]** de un envío de correo electrónico comienza en 0% y se puede ocultar al principio. Aumenta a medida que el proveedor de servicios de correo electrónico informa del estado de los mensajes. Un rebote duro no cambia la tasa inmediatamente (el registro es **failed**), un rebote temporal tampoco lo cambia y un reintento correcto lo aumenta (el registro es **enviado**).

## Informes sobre entregas {#reports-on-deliveries}

Los informes integrados proporcionados por Adobe Campaign se pueden encontrar en la siguiente tabla.

Para obtener más información sobre el contenido de estos informes, consulte [Informes de envío integrados de Adobe Campaign](delivery-reports.md).

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
   <td> <strong>Esquema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Actividades del usuario (recipientActivity)<br /> </td> 
   <td> Desglose de aperturas, clics y transacciones por periodo.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Rendimiento de entrega (throughput)<br /> </td> 
   <td> Gráficos de rendimiento de entrega, en mensajes por hora y Mbits/s.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Errores y rechazos (errors)<br /> </td> 
   <td> Rechazos y correos que no se pueden entregar por motivo y por dominio.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Indicadores de seguimiento (deliveryFeedback)<br /> </td> 
   <td> Resumen de indicadores clave para el seguimiento del comportamiento de los destinatarios.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Indicadores de seguimiento (mobileAppDeliveryFeedback)<br /> </td> 
   <td> Indicadores de seguimiento de una entrega a una aplicación móvil.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Navegadores (browserStatistics)<br /> </td> 
   <td> Estadísticas en los navegadores utilizados por los destinatarios que hicieron clic en los mensajes.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Difusión en redes sociales (deliveryForward)<br /> </td> 
   <td> Actividad de difusión en redes y estadísticas de apertura de correos.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Clics activos (hoturls)<br /> </td> 
   <td> Muestra el mensaje y las tasas de clic superpuestas.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Informe de hipótesis (deliveryHypothesis)<br /> </td> 
   <td> Muestra el resumen de medidas sobre la hipótesis de entrega.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Estadísticas de entrega (statisticsPerDelivery)<br /> </td> 
   <td> Estadísticas (mensajes procesados, mensajes enviados, rechazos graves, rechazos leves, clics, bajas de suscripción) por dominio del correo electrónico.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Estadísticas de actividad de difusión (forwardActivities)<br /> </td> 
   <td> Análisis de actividades de difusión, aperturas y suscripciones por periodo.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Estadísticas de seguimiento (trackingStatistics)<br /> </td> 
   <td> Informe de tasas de apertura, clics y transacciones.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de envíos (deliverySending)<br /> </td> 
   <td> Resumen de indicadores de entrega: destino, exclusión y mensajes enviados.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de entrega (deliveryStatistics)<br /> </td> 
   <td> Tabla de resumen de los envíos seleccionados: Objetivos, exclusiones y mensajes enviados.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Sistemas operativos (osStatistics)<br /> </td> 
   <td> Estadísticas sobre los sistemas operativos utilizados por los destinatarios que hicieron clic en un mensaje.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Tasa de reacción (deliveryFeedbackSocial)<br /> </td> 
   <td> Tasa de reacción a los envíos y desglose de reacciones.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> URL y clics de rendimiento (topUrlDelivery)<br /> </td> 
   <td> Las URL más reactivas y las secuencias de clics asociadas.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Informes sobre campañas {#reports-on-campaigns}

Los informes sobre campañas hacen referencia a los datos de la tabla **nms:operation**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Actividades del usuario (operationRecipientActivity)<br /> </td> 
   <td> Desglose de aperturas, clics y transacciones por un periodo, depende de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Rendimiento de entrega (operationThroughput)<br /> </td> 
   <td> Gráficos de rendimiento de entrega, en correos por hora y Mbits/s, dependen de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Gastos de campaña (budgetOperationExpenses)<br /> </td> 
   <td> Muestra en detalle los elementos de la línea de campaña, depende de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Errores y rechazos (operationErrors)<br /> </td> 
   <td> Rechazos y correos que no se pueden entregar por motivo y dominio, dependen de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploración de las líneas de coste (budgetExplorerOperation)<br /> </td> 
   <td> Análisis descriptivo de las líneas de coste, depende de MRM.<br /> </td> 
  </tr> 
  <tr> 
   <td> Indicadores de seguimiento (operationFeedback)<br /> </td> 
   <td> Información general sobre los indicadores clave de seguimiento: Las aperturas, los clics y las transacciones dependen de la campaña.<br /> </td> 
  </tr> 
  <tr> 
   <td> Difusión en las redes sociales (operationForward)<br /> </td> 
   <td> Actividad de difusión y estadísticas de apertura de correo electrónico, dependen de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Informe de hipótesis (operationHypothesis)<br /> </td> 
   <td> Muestra el resumen de las mediciones de hipótesis para los envíos de campaña, depende de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Estadísticas de actividad de difusión (forwardActivityOpt)<br /> </td> 
   <td> Análisis de actividades de difusión en redes, aperturas y suscripciones por periodo, depende de Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de entrega (operationStatistics)<br /> </td> 
   <td> Gráfico de resumen de los envíos de la campaña: Objetivos, exclusiones y mensajes enviados.<br /> </td> 
  </tr> 
  <tr> 
   <td> Rendimiento de URL y clics (operationTopUrlDelivery)<br /> </td> 
   <td> La mayoría de las URL más reactivas y las secuencias de clics asociadas dependen de Campaign.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Informes sobre servicios {#reports-on-services}

Los informes sobre servicios se refieren a los datos de la tabla **nms:service**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Adquisiciones de seguidores (socialAcquisitionsByWebapp)<br /> </td> 
   <td> ¿Qué aplicaciones web permiten las posibles adquisiciones? Depende del complemento de marketing social.<br /> </td> 
  </tr> 
  <tr> 
   <td> Desglose de suscripciones (mobileAppDistribution)<br /> </td> 
   <td> Desglose de las suscripciones activas por aplicación móvil, depende del complemento del canal de aplicaciones móviles.<br /> </td> 
  </tr> 
  <tr> 
   <td> Seguimiento de suscripciones (subscriptionsProgress)<br /> </td> 
   <td> Evolución de las suscripciones a los servicios de información<br /> </td> 
  </tr> 
  <tr> 
   <td> Tasa de reacción (socialReactionRate)<br /> </td> 
   <td> ¿Cuáles son las tasas de reacción de los últimos envíos? Depende del complemento de marketing social.<br /> </td> 
  </tr> 
  <tr> 
   <td> Tasa de reacción (mobileAppReactivityRate)<br /> </td> 
   <td> Tasa de reacción de los envíos más recientes, depende del complemento del canal de aplicaciones móviles.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Informes de presupuesto {#budget-reports}

Los informes integrados proporcionados por Adobe Campaign se pueden encontrar en la siguiente tabla.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
   <td> <strong>Esquema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Costes vinculados a los programas (budgetProgramCost)<br /> </td> 
   <td> Desglose de los costes de los programas.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Evolución del presupuesto (budgetEvolution)<br /> </td> 
   <td> Evolución de los costes del presupuesto por nivel de compromiso.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Evolución acumulada del presupuesto (budgetCumulativeEvolution)<br /> </td> 
   <td> Evolución de los costes presupuestarios acumulados desglosados por nivel de compromiso. </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploración de las líneas de coste (budgetExplorerBudget)<br /> </td> 
   <td> Análisis descriptivo de las líneas de coste.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploración de las líneas de coste (budgetExplorer)<br /> </td> 
   <td> Análisis descriptivo de las líneas de coste.<br /> </td> 
   <td> nms:costLine<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploración de las líneas de coste (budgetExplorerPlan)<br /> </td> 
   <td> Análisis descriptivo de las líneas de coste.<br /> </td> 
   <td> nms:plan<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploración de las líneas de coste (budgetExplorerProgram)<br /> </td> 
   <td> Análisis descriptivo de las líneas de coste.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de los presupuestos (budget)<br /> </td> 
   <td> Resumen de los costes, las categorías de gastos y los presupuestos principales.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Informes sobre simulaciones {#reports-on-simulations}

Los informes sobre simulaciones se refieren a los datos de la tabla **nms:simulation**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Detalle de las exclusiones de simulación (dlvSimuLossesDetail)<br /> </td> 
   <td> Tabla detallada de todas las causas de la exclusión.<br /> </td> 
  </tr> 
  <tr> 
   <td> Desglose de ofertas por rango (offerSimulationRanking)<br /> </td> 
   <td> Desglose de las ofertas de la simulación, por rango.<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de la simulación (dlvSimuLossesSummary)<br /> </td> 
   <td> Resumen de los volúmenes y las exclusiones de simulación.<br /> </td> 
  </tr> 
  <tr> 
   <td> Estadísticas de coincidencia (dlvSimuOverlapping)<br /> </td> 
   <td> Volúmenes de coincidencia de destino de entrega.<br /> </td> 
  </tr> 
  <tr> 
   <td> Resumen de exclusiones debidas a la simulación (dlvSimuLossesSimu)<br /> </td> 
   <td> Tabla de exclusiones debidas a la simulación.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Informes de aplicaciones Web {#reports-on-web-applications}

Los informes de aplicaciones web hacen referencia a los datos de la tabla **nms:WebApp**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Documentación (surveyDictionary)<br /> </td> 
   <td> La descripción de la estructura del estudio depende del complemento Administrador de encuestas.<br /> </td> 
  </tr> 
  <tr> 
   <td> Principal (surveyProperties)<br /> </td> 
   <td> Propiedades de encuesta<br /> </td> 
  </tr> 
  <tr> 
   <td> Desglose de respuestas (surveyDistribution)<br /> </td> 
   <td> Desglose de las respuestas a las preguntas.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Otros informes de ootb {#other-ootb-reports}

También se incluyen los siguientes informes integrados. Para obtener más información, consulte el documento sobre la funcionalidad a la que se refieren.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etiqueta y nombre interno</strong><br /> </td> 
   <td> <strong>Descripción</strong><br /> </td> 
   <td> <strong>Esquema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Análisis de ofertas (offerAnalysis)<br /> </td> 
   <td> Análisis de ofertas por fecha y canal, depende del complemento de Interacción.<br /> </td> 
   <td> nms:offer<br /> </td> 
  </tr> 
  <tr> 
   <td> Eficiencia del remarketing (remarketingEffect)<br /> </td> 
   <td> Medición de la eficiencia de remarketing<br /> </td> 
   <td> nms:webEvent<br /> </td> 
  </tr> 
  <tr> 
   <td> Historial de posibles adquisiciones en redes sociales (socialVisitorStatistics)<br /> </td> 
   <td> El historial de las adquisiciones de clientes potenciales en Facebook y X (anteriormente conocido como Twitter) depende del complemento Social marketing.<br /> </td> 
   <td> nms:visitor<br /> </td> 
  </tr> 
  <tr> 
   <td> Seguimiento de propuestas recientes (recentPropositions)<br /> </td> 
   <td> Seguimiento de propuestas en tiempo real<br /> </td> 
   <td> nms:propositionRcp<br /> </td> 
  </tr> 
 </tbody> 
</table>
