---
title: Informes globales de Adobe Campaign
description: Obtenga información sobre cómo acceder y utilizar informes globales
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
role: User, Developer
exl-id: 6e3409d8-86bd-44ba-a40d-10287f53a960
TQID: 'https://experienceleague.adobe.com/4BSV9uMb9AfI4Su-UcDOwcvT7LN0HDNsW4s9PC8Bx90'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2020'
ht-degree: 55%
---
# Informes globales {#global-reports}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a abrir los informes globales desde la pestaña Informes, leer informes como Rendimiento de entrega y Actividades de usuario y usar Seguimiento de suscripciones para poder supervisar la actividad de entrega y las suscripciones.

>[!ENDSHADEBOX]

Estos informes hacen referencia a la actividad de los datos de toda la base de datos. Para ver el tablero de informes, vaya a la pestaña **[!UICONTROL Reports]**.

![Pestaña Informes de la página de inicio de Adobe Campaign, que muestra el tablero Informes globales con mosaicos de informes](assets/reports-tab.png)

Para mostrar los informes, haga clic en el nombre de cada uno. Los siguientes informes están disponibles de forma predeterminada:

![Lista de informes globales que muestra los informes predeterminados, como las actividades de usuario, el rendimiento de entrega y los navegadores](assets/report-global-list.png)

>[!NOTE]
>
>Esta sección muestra solamente los informes vinculados a las entregas.

* **[!UICONTROL Delivery throughput]**: consulte [Rendimiento de entrega](#delivery-throughput).
* **[!UICONTROL Browsers]**: consulte [Exploradores](#browsers).
* **[!UICONTROL Sharing to social networks]**: consulte [Compartir en redes sociales](#sharing-to-social-networks).
* **[!UICONTROL Statistics on sharing activities]**: consulte [Estadísticas sobre actividades de uso compartido](#statistics-on-sharing-activities).
* **[!UICONTROL Operating systems]**: consulte [Sistemas operativos](#operating-systems).
* **[!UICONTROL URLs and click streams]**: consulte [URL y flujos de clics](delivery-reports.md#urls-and-click-streams).
* **[!UICONTROL Tracking indicators]**: consulte [Indicadores de seguimiento](delivery-reports.md#tracking-indicators).
* **[!UICONTROL Non-deliverables and bounces]**: consulte [No entregables y devoluciones](#non-deliverables-and-bounces).
* **[!UICONTROL User activities]**: consulte [Actividades de usuario](#user-activities).
* **[!UICONTROL Subscription tracking]**: consulte [Seguimiento de suscripciones](#subscription-tracking).
* **[!UICONTROL Delivery summary]**: consulte [Resumen de envío](delivery-reports.md#delivery-summary).
* **[!UICONTROL Delivery statistics]**: consulte [Estadísticas de envío](#delivery-statistics).
* **[!UICONTROL Breakdown of opens]**: consulte [Desglose de aperturas](#breakdown-of-opens).

## Rendimiento de la entrega {#delivery-throughput}

Este informe contiene información sobre el rendimiento de entrega de toda la plataforma durante un periodo determinado. Para medir la velocidad a la que se envían los mensajes, los criterios son la cantidad de mensajes enviados por hora y el tamaño de los mensajes (en bits por segundo). En el siguiente ejemplo, el primer gráfico muestra las entregas correctas en azul y la cantidad de entregas incorrectas en naranja.

![Informe de rendimiento del envío con el intervalo de tiempo Parámetros, el vínculo Actualizar y gráficos de éxitos y errores por hora](assets/report-toolbar.png)

Puede configurar los valores que se muestran cambiando la escala temporal: vista de 1 hora, de 3 horas, de 24 horas, etc. Haga clic en **[!UICONTROL Refresh]** para confirmar su selección.

>[!NOTE]
>
>También puede monitorizar el número de entregas enviadas por hora usando el [Panel de control de Campaign](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/sftp-storage-management.html?lang=es){target="_blank"}.
>
>Todos los usuarios administradores pueden acceder al Panel de control. Los pasos para otorgar acceso de administrador a un usuario se detallan en [esta página](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=es#discover-control-panel){target="_blank"}.
>

## Actividades del usuario {#user-activities}

Este informe muestra el desglose de aperturas, clics y transacciones por media hora, hora o día, en forma de gráfico.

Estas son las opciones disponibles:

* **[!UICONTROL Opens]**: número total de mensajes abiertos. No se tienen en cuenta los correos electrónicos en formato de texto. [Más información](metrics-calculation.md#tracking-opens-).
* **[!UICONTROL Clicks]**: Número total de clics en los vínculos de los envíos. No se tienen en cuenta los clics en los vínculos de baja de suscripción ni en las páginas espejo.
<!--
* **[!UICONTROL Transactions]**: Total number of transactions after a message is received. In order for a transaction to be taken into account, a transaction type webtracking tag must be inserted into the matching web page. Webtracking configuration is presented in [this section](../../configuration/using/about-web-tracking.md).
-->

## Rechazos y correos que no se pueden entregar {#non-deliverables-and-bounces}

Este informe muestra el desglose de correos que no se pueden entregar, así como un desglose de rechazos por dominio de Internet.

**[!UICONTROL Number of messages processed]** representa el número total de mensajes procesados por el servidor de entrega. Este valor es inferior al número de mensajes que se desea enviar cuando se han detenido o pausado algunas entregas (antes de que el servidor los procese).

**[!UICONTROL Breakdown of errors by type]**

>[!NOTE]
>
>Los errores que se muestran en este informe activan el proceso de cuarentena. Para obtener más información sobre la administración de la cuarentena, consulte [Administración de cuarentena](../send/quarantines.md).

La primera sección de este informe muestra el desglose de correos que no se pueden entregar en forma de tabla de valores y de gráfico.

Para cada tipo de error, se cuenta con:

* el número de mensajes de error de este tipo,
* el porcentaje de mensajes con errores de este tipo comparado con el número total de mensajes con errores,
* el porcentaje de mensajes de error de este tipo comparado con el número total de mensajes procesados.

Se utilizan los siguientes indicadores:

* **[!UICONTROL User unknown]**: tipo de error generado durante la entrega para indicar que la dirección de correo electrónico no es válida.
* **[!UICONTROL Invalid domain]**: Tipo de error generado al realizar un envío para indicar que el dominio de la dirección de correo electrónico es incorrecto o no existe.
* **[!UICONTROL Inbox full]**: Tipo de error generado después de cinco intentos de entrega para indicar que la bandeja de entrada de los destinatarios contiene demasiados mensajes.
* **[!UICONTROL Account disabled]**: tipo de error generado al realizar una entrega para indicar que la dirección ya no existe.
* **[!UICONTROL Rejected]**: Tipo de error generado cuando el IAP (Proveedor de acceso a Internet) rechaza una dirección, por ejemplo, al aplicar una regla de seguridad (software contra correo no deseado).
* **[!UICONTROL Unreachable]**: Tipo de error que se produce en la cadena de distribución de mensajes: incidente en la retransmisión SMTP, dominio temporalmente inaccesible, etc.
* **[!UICONTROL Not connected]**: tipo de error que indica que el teléfono móvil de los destinatarios está apagado o desconectado de la red en el momento de la entrega.

  >[!NOTE]
  >
  >Este indicador se relaciona únicamente con las entregas de [canales móviles](../send/send.md).

  Se pueden abrir todas las líneas de la tabla de valores haciendo clic en el símbolo `[+]`. Para cada tipo de error, se puede mostrar el desglose de mensajes de error por dominio.

**[!UICONTROL Breakdown of errors per domain]**

La segunda sección de este informe muestra el desglose de errores por dominio de Internet en forma de tabla de valores y de un gráfico.

Para cada nombre de dominio, se muestra:

* el número de mensajes con errores para este dominio,
* el porcentaje de mensajes con errores para este dominio comparado con el número total de mensajes procesados para este dominio,
* el porcentaje de mensajes de error para este dominio comparado con el número total de mensajes de error.

Se pueden abrir todas las líneas de la tabla de valores haciendo clic en el símbolo [+]. Para cada tipo de dominio, se puede mostrar el desglose de mensajes de error por tipo de error.

![Desglose de errores por tabla de dominio, con filas de dominio expandibles que muestran recuentos de errores por tipo de error](assets/errors-report-details.png)

>[!NOTE]
>
>Los nombres de dominio mostrados en este informe se definen al nivel de cubo. Para cambiar estos valores, edite el cubo **[!UICONTROL Delivery logs (broadlogrcp)]**. Para obtener más información, consulte [Introducción a los informes de Adobe Campaign Analytics](gs-cubes.md). La categoría **[!UICONTROL Others]** incluye nombres de dominio que no pertenecen a una clase específica.

## Navegadores {#browsers}

Este informe muestra el desglose de los navegadores de Internet que utilizan los destinatarios de la entrega durante el periodo correspondiente.

>[!NOTE]
>
>Los valores que se muestran en este informe son estimaciones: solo se tienen en cuenta los destinatarios que han hecho clic en una entrega.

**Estadísticas globales**

Las estadísticas globales de uso del navegador se presentan en forma de una tabla de valores y de un gráfico.

![Los exploradores de Internet muestran una tabla de visitantes, páginas vistas, tasa de uso por explorador y un gráfico circular](assets/browser-report.png)

Se utilizan los siguientes indicadores:

* **[!UICONTROL Visitors]**: número total de destinatarios objetivo (por navegador de Internet) y que han hecho clic en una entrega al menos una vez.
* **[!UICONTROL Pages viewed]**: Número total de clics en los vínculos de una entrega (por navegador de Internet) para todas las entregas.
* **[!UICONTROL Usage rate]**: Esta tasa representa el desglose de visitantes (por navegador de Internet) en relación con la cantidad total de visitantes.

**Estadísticas por navegador**

En la tabla de valores de estadísticas globales, se puede hacer clic en el nombre de cada navegador para ver sus estadísticas de uso.

![Estadísticas para un navegador, con la curva Historial, el gráfico Desglose por versiones y la tasa global y la tasa relativa](assets/browser-report-info.png)

Las estadísticas se presentan en forma de una curva, un gráfico y una tabla de valores.

La curva **[!UICONTROL History]** representa la tasa de asistencia de este explorador por día. La tasa es la relación entre la cantidad de visitantes por día (en este navegador) comparada con el número de visitantes medidos en el día con la tasa de asistencia más alta.

El gráfico **[!UICONTROL Breakdown per version]** representa el desglose de visitantes por versión comparado con la cantidad total de visitantes (en este explorador).

La tabla de valores utiliza los indicadores siguientes:

* **[!UICONTROL Global rate]**: esta tasa representa el desglose de visitantes por versión comparado con la cantidad total de visitantes (en todos los navegadores).
* **[!UICONTROL Relative rate]**: esta tasa representa el desglose de visitantes por versión comparado con la cantidad total de visitantes (en este navegador).


<!--
### Sharing to social networks {#sharing-to-social-networks}

Viral marketing lets delivery recipients share information with their contact network: they can add a link to their profile (Facebook, Twitter, etc.) or send a message to a friend. Each share and each access to shared information is tracked within the delivery. For more information on viral marketing, refer to [this section](../../delivery/using/viral-and-social-marketing.md).

This report shows the breakdown of shared and opened messages per social network (Facebook, Twitter, etc.) and/or per email.

![](assets/s_ncs_user_social_report.png)

**[!UICONTROL Email delivery statistics]**

In the email delivery statistics, two values are displayed:

* **[!UICONTROL Number of messages to be delivered]**: Total number of messages processed during delivery analysis.
* **[!UICONTROL Number of successful deliveries]**: Number of messages processed successfully.

**[!UICONTROL Sharing activities and mail open statistics]**

The central table shows the statistics on email shares and opens.

In the **[!UICONTROL Shares]** column, we have the following indicators:

* **[!UICONTROL No. of sharing activities]**: Total number of messages shared on each social network. This value equals the total number of clicks on the icon of the matching **[!UICONTROL Links for sharing to social networks]** personalization block.
* **[!UICONTROL Breakdown]**: This rate represents the breakdown of shares per social network, in relation to the total number of shares.
* **[!UICONTROL Sharing rate]**: This rate represents the breakdown of shares per social network, in relation to the number of messages to be delivered.

In the **[!UICONTROL Opens]** column, we have the following indicators:

* **[!UICONTROL No. of opens]**: Total number of messages opened by people whom the message was forwarded to (via the **[!UICONTROL Links for sharing to social networks]** personalization block). This value equals the number of times the mirror page was displayed. Opens by delivery recipients are not taken into account.
* **[!UICONTROL Breakdown]**: This rate represents the breakdown of opens per social network, in relation to the total number of opens.
* **[!UICONTROL Rate of opens]**: This rate represents the breakdown of opens per social network, in relation to the total number of shares.

**[!UICONTROL Breakdown of sharing activities and opens]**

This section includes two charts which represent the breakdown of sharing activities and opens per social network.


## Statistics on sharing activities {#statistics-on-sharing-activities}

This report shows the evolution of shares to social media in time.

For more information on viral marketing, refer to [this section](../../delivery/using/viral-and-social-marketing.md).

Statistics are presented in the form of a table of values and a chart.

The following indicators are used:

* **[!UICONTROL New contacts]**: Number of new subscriptions following the reception of a message shared via email. This value matches the number of people who received a message shared via email, clicked the **[!UICONTROL Subscription link]** and filled in the subscription form.
* **[!UICONTROL Opens]**: Total number of messages opened by people whom the message was transferred to (via the **[!UICONTROL Link for sharing to social networks]** personalization block). This value equals the number of times the mirror page was displayed. Opens by delivery recipients are not taken into account.
* **[!UICONTROL Sharing activities]**: Total number of messages shared via social networks. This value matches the total number of clicks on the icon of the **[!UICONTROL Links for sharing to social networks]** personalization block.
-->

## Sistemas operativos {#operating-systems}

Este informe muestra el desglose de los sistemas operativos utilizados los destinatarios de la entrega durante el periodo correspondiente.

>[!NOTE]
>
>Los valores que se muestran en este informe son estimaciones: solo se tienen en cuenta los destinatarios que han hecho clic en una entrega.

**Estadísticas globales**

Las estadísticas de uso global de los sistemas operativos se presentan en forma de una tabla de valores y de un gráfico.

![Informe de sistemas operativos con una tabla de visitantes, páginas vistas, tasa de uso por sistema y gráfico circular](assets/os-report.png)

Se utilizan los siguientes indicadores:

* **[!UICONTROL Visitors]**: Promedio diario del número total de destinatarios objetivo (por sistema operativo) que hicieron clic en una entrega al menos una vez.
* **[!UICONTROL Pages viewed]**: Promedio diario del número total de clics en los vínculos de entrega (por sistema operativo) para todas las entregas.
* **[!UICONTROL Rate of use]**: esta tasa representa el desglose de visitantes (por sistema operativo) en relación con la cantidad total de visitantes.

**Estadísticas por sistema operativo**

En la tabla de valores de estadísticas globales, haga clic en el nombre de cada sistema operativo para ver las estadísticas por sistema operativo.

![Página de estadísticas de Windows con la curva Historial, Gráfico de desglose por versiones y Tasa global y Tasa relativa por versión](assets/os-report-details.png)

Las estadísticas se presentan en forma de una curva, un gráfico y una tabla de valores.

La curva **[!UICONTROL History]** representa la tasa de uso de este sistema operativo por día. Esta tasa es la relación entre el número de visitantes por día (en este sistema operativo) en relación con el número de visitantes medidos en el día con la mayor asistencia.

El gráfico **[!UICONTROL Breakdown by version]** representa el desglose de visitantes por versión en relación con la cantidad total de visitantes en este sistema operativo.

La tabla de valores utiliza los indicadores siguientes:

* **[!UICONTROL Global rate]**: esta tasa representa el desglose de visitantes (por versión) en relación con la cantidad total de visitantes a través de los sistemas operativos.
* **[!UICONTROL Relative rate]**: esta tasa representa el desglose de visitantes (por versión) en relación con la cantidad total de visitantes para este sistema operativo.

## Seguimiento de suscripciones {#subscription-tracking}

Este informe permite monitorizar las suscripciones a los servicios de información. Muestra las suscripciones y bajas de suscripción.

![Informe de seguimiento de suscripciones con la evolución general de la tabla de suscripciones y las curvas de evolución de las suscripciones](assets/service-report.png)

Se puede visualizar para una suscripción haciendo clic en el nodo **[!UICONTROL Profiles and targets > Services and subscriptions]** de la página principal o de Explorer. Seleccione la suscripción deseada y, a continuación, haga clic en la pestaña **[!UICONTROL Reports]**. El informe **[!UICONTROL Subscriptions tracking]** está disponible de forma predeterminada. Permite ver las tendencias de suscripción y de bajas de suscripción y la tasa de lealtad durante un periodo. Se puede configurar la representación de estos datos a través de la lista desplegable. Haga clic en **[!UICONTROL Refresh]** para validar la configuración seleccionada.

Para obtener más información, consulte [Administrar suscripciones y bajas en Campaign](../start/subscriptions.md).

**[!UICONTROL Number subscribed to date]** representa el número total de personas suscritas actualmente.

**[!UICONTROL Overall evolution of subscriptions]**

La tabla de valores utiliza los indicadores siguientes:

* **[!UICONTROL Subscribers]**: Número total de suscriptores durante el periodo correspondiente.
* **[!UICONTROL Subscriptions]**: número de suscripciones durante el período correspondiente.
* **[!UICONTROL Unsubscriptions]**: número de bajas de suscripción durante el periodo correspondiente.
* **[!UICONTROL Evolution]**: número de bajas de suscripción menos número de suscripciones. La tasa se calcula en función del número total de suscriptores.
* **[!UICONTROL Loyalty]**: Tasa de fidelidad de los suscriptores durante el periodo correspondiente.

**[!UICONTROL Subscription evolution curves]**

Este gráfico muestra la evolución de las suscripciones y las bajas de suscripción durante el periodo correspondiente.

## Estadísticas de envío {#delivery-statistics}

Este informe muestra el desglose por dominio de Internet, de todos los mensajes procesados y enviados, de los rechazos graves o leves, aperturas, clics y bajas de suscripción.

![Informe de estadísticas de envío que muestra correos electrónicos procesados, enviados, rechazos, aperturas, clics y bajas de suscripción por dominio de correo electrónico](assets/broadcast-report.png)

Se utilizan los siguientes indicadores:

* **[!UICONTROL Emails processed]**: número total de mensajes procesados por el servidor de entrega.
* **[!UICONTROL Delivered]**: porcentaje del número de mensajes procesados correctamente comparado con el número total de mensajes procesados.
* **[!UICONTROL Hard bounces]**: porcentaje del número de rechazos &quot;graves&quot; comparado con el número total de mensajes procesados.
* **[!UICONTROL Soft bounces]**: porcentaje del número de rechazos &quot;leves&quot; comparado con el número total de mensajes procesados.

  >[!NOTE]
  >
  >Para obtener más información sobre las devoluciones suaves y duras, consulte [Administración de cuarentena en Campaign](../send/quarantines.md).

* **[!UICONTROL Opens]**: porcentaje del número de destinatarios objetivo que abrieron un mensaje al menos una vez comparado con el número de mensajes procesados correctamente.
* **[!UICONTROL Clicks]**: porcentaje del número de personas que hizo clic en una entrega al menos una vez comparado con el número de mensajes procesados correctamente.
* **[!UICONTROL Unsubscription]**: porcentaje del número de clics en un vínculo de baja de suscripción comparado con el número de mensajes procesados correctamente.

## Desglose de aperturas {#breakdown-of-opens}

Este informe muestra el desglose de aperturas por sistema operativo, dispositivo y navegador durante el periodo correspondiente. Para cada categoría se utilizan dos gráficos. El primero muestra estadísticas relacionadas con las aperturas en un ordenador y en dispositivos móviles. El segundo muestra estadísticas relacionadas únicamente con las aperturas en dispositivos móviles.

El número de aperturas corresponde al número total de mensajes abiertos. No se cuentan los correos electrónicos de formato de texto. Para obtener más información sobre el seguimiento de aperturas, consulte [Seguimiento de aperturas](metrics-calculation.md#tracking-opens-).

![Informe de desglose de aperturas con gráficos circulares de sistemas operativos, dispositivos y exploradores para todas las aperturas y solo aperturas móviles](assets/user-agent-report.png)

>[!NOTE]
>
>Los nombres explorador y sistema operativo forman parte de la información que envía el agente de usuario del explorador en el que se ha abierto el mensaje. Adobe Campaign deduce el tipo de dispositivo mediante la información del dispositivo.
