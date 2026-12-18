---
product: campaign
title: Seguimiento de las visitas en una aplicación web
description: Seguimiento de las visitas en una aplicación web
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 70%
---
# Seguimiento de las visitas en una aplicación web{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a rastrear visitas con etiquetas de seguimiento, identificar el origen del tráfico e insertar etiquetas en páginas diseñadas con el Editor de contenido digital para que pueda definir varias rutas de navegación y evaluar su éxito.

>[!ENDSHADEBOX]

Esta versión de Adobe Campaign permite realizar un seguimiento y medir las visitas en las páginas de las aplicaciones web mediante la inserción de etiquetas de seguimiento. Esta funcionalidad se puede utilizar para todos los tipos de aplicaciones web (formularios, páginas web, etc.).

De este modo, se pueden definir varias rutas de navegación y evaluar su eficacia. Los datos obtenidos están disponibles en los informes de cada aplicación.

Las principales mejoras incluidas en esta versión son las siguientes:

* Posibilidad de insertar varias etiquetas de seguimiento en una misma página para facilitar la definición de las rutas de navegación (por ejemplo: compras, suscripciones, devoluciones, etc.).
* Visualización de rutas de navegación y las etiquetas de seguimiento de las diferentes páginas en el panel de control de la aplicación web.

  ![Panel de aplicaciones web con la sección de etiquetas de seguimiento que enumera las rutas de conversión y la fase de etiqueta de seguimiento en cada página](assets/trackers_1.png)

* Generación de un informe de seguimiento completo.

  ![Informe de análisis de etiquetas de seguimiento con visitas totales, visitantes únicos, tasa de conversión, tasa de salida hacia otro sitio y gráfico de visitas](assets/trackers_5.png)

  Los indicadores principales son los siguientes:

  * **Tasa de conversión**: número de personas que han realizado todos los pasos de una ruta de navegación.
  * **Tasa de rechazo**: número de personas que solo han realizado el primer paso.
  * **Embudo de conversión**: tasa de pérdida entre cada paso.

  Además, un gráfico de tipo **sectorial** muestra la población según su fuente.

## Identificación de la fuente de tráfico {#identifying-the-traffic-source}

Se pueden utilizar dos modos diferentes para identificar de dónde proviene el visitante al acceder a una aplicación Web:

1. Al realizar una entrega específica para conceder acceso a las páginas de la aplicación web: en este caso, la fuente de tráfico es la entrega.
1. Al asociar la aplicación web a una fuente de tráfico específica: en este caso, debe ser una entrega del tipo fuente de tráfico externa. Se puede seleccionar desde las propiedades de la aplicación web o desde la asignación de destino.

   ![Cuadro de diálogo de parámetros avanzados de las propiedades de la aplicación web, con el campo Traffic source establecido en una entrega web](assets/trackers_6.png)

Para identificar el origen del tráfico en una aplicación web, Adobe Campaign espera sucesivamente la siguiente información:

1. el identificador de la entrega de origen, si existe (cookie nlId),
1. el identificador de la entrega externo definido en las propiedades de la aplicación web, si existe,
1. el identificador de la entrega externo definido en la asignación de destino, si existe.

>[!NOTE]
>
>El seguimiento anónimo solo está disponible si la opción se ha activado en el asistente de implementación al instalar Campaign.

## Aplicaciones web diseñadas con el editor de contenido digital (DCE) {#web-applications-designed-with-digital-content-editor--dce-}

Cuando se crea una aplicación web con el editor de contenido HTML **Editor de contenido digital (DCE)**, las etiquetas de seguimiento se insertan desde la pestaña **[!UICONTROL Properties]** del editor. Para obtener más información sobre el editor de contenido (DCE), consulte [Introducción al editor de HTML de Campaign](about-campaign-html-editor.md).

![Pestaña Propiedades de la página DCE donde se asigna una etiqueta de seguimiento a un objetivo, como Suscripción, Conversión o Actualización](assets/trackers_2.png)

Al utilizar la interfaz web, se deben insertar las etiquetas de seguimiento desde las propiedades de la página.

![Propiedades del cuadro de diálogo de página, ficha Etiquetas de seguimiento, que enumera cada etiqueta con su acción de fase y destino](assets/trackers_3.png)

El icono **[!UICONTROL Display blocks]** permite ver el número de etiquetas de seguimiento establecidas para la página.

![Icono de bloques de visualización en el editor web, con información sobre herramientas que indica 2 etiquetas de seguimiento en la página](assets/trackers_4.png)
