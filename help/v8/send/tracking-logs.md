---
title: Acceder a registros de seguimiento
description: Obtenga información sobre cómo acceder e interpretar los registros de seguimiento
feature: Monitoring
role: User
level: Beginner
exl-id: df494786-5950-4646-aa9c-4dde45845057
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/yiuHvMtsmTULvX9X0ZjlMexNMsXpyGhkosOyMc-VoTs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 16%
---
# Acceder a registros de seguimiento {#accessing-the-tracking-logs}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a ver el seguimiento en perfiles de destinatarios y envíos, y compruebe el flujo de trabajo técnico de seguimiento para que pueda analizar el comportamiento de los destinatarios e identificar patrones de participación.

>[!ENDSHADEBOX]

Cuando se realiza el envío y el seguimiento está activado, el flujo de trabajo técnico **[!UICONTROL Tracking]** recopila los datos de seguimiento. Se ejecuta cada hora de forma predeterminada.

## Visualización del seguimiento en perfiles de destinatario {#recipient-tracking}

Esta información aparece en la pestaña **[!UICONTROL Tracking]** del perfil de los destinatarios objetivo del envío, como en el siguiente ejemplo:

![La pestaña Tracking de un perfil de destinatario enumera los clics seguidos y las aperturas con fecha, etiqueta, tipo y entrega](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

Esta pestaña muestra todas las direcciones URL rastreadas y seleccionadas por el destinatario, incluidas:

* La URL donde se hizo clic
* La fecha y la hora del clic
* El envío en el que se encontró la dirección URL
* Cualquier otra información de seguimiento relevante

Puede filtrar y ordenar esta información para analizar el comportamiento de los destinatarios e identificar patrones de participación.

## Ver seguimiento en envíos {#delivery-tracking}

También se puede acceder a la información de seguimiento a través de la pestaña **[!UICONTROL Tracking]** de la entrega.

![Ficha Tracking de un registro de seguimiento de lista de envío con fecha, etiqueta, tipo y destinatario](assets/s_ncs_user_select_tracking_tab_from_del.png)

Desde esta pestaña, puede ver:

* **[!UICONTROL Tracking statistics]**: proporciona información general sobre aperturas, clics y otros eventos de seguimiento
* **[!UICONTROL URLs and click streams]**: muestra en qué vínculos se hizo clic y cuántas veces
* **[!UICONTROL Hot clicks]**: muestra una representación visual de dónde hicieron clic los destinatarios en el mensaje
* **[!UICONTROL Tracking logs]**: proporciona registros de seguimiento detallados e individuales

## Seguimiento de resolución de problemas {#troubleshooting}

>[!NOTE]
>
>Si no ve la pestaña **[!UICONTROL Tracking]** de un envío, significa que el seguimiento no está activado. Consulte [Configurar vínculos rastreados](tracked-links.md) para obtener información sobre cómo configurar el seguimiento.

### Compruebe el flujo de trabajo técnico Tracking {#check-tracking-workflow}

El flujo de trabajo técnico de seguimiento debe estar en ejecución para recopilar datos de seguimiento. Puede encontrar el flujo de trabajo técnico de seguimiento en la carpeta **[!UICONTROL Administration > Production > Technical workflows]**.

Para verificar el flujo de trabajo:

1. Abrir el flujo de trabajo **[!UICONTROL Tracking]**
1. Comprobar la última fecha de ejecución
1. Compruebe que no haya errores en los registros del flujo de trabajo

Si el flujo de trabajo no se está ejecutando o tiene errores, póngase en contacto con el administrador del sistema.

## Verificar la recopilación de datos de seguimiento

Después de enviar una entrega con el seguimiento habilitado:

1. Espere a que se ejecute el flujo de trabajo de seguimiento (de forma predeterminada, cada hora)
1. Abra la entrega y vaya a la pestaña **[!UICONTROL Tracking]**
1. Compruebe que aparecen los datos de seguimiento
1. Si no aparece ningún dato, compruebe que:
   * El seguimiento se ha activado en la configuración de envío
   * Se está ejecutando el flujo de trabajo técnico de seguimiento
   * Los destinatarios abrieron el correo electrónico e hicieron clic en los vínculos

## Temas relacionados {#related-topics}

* [Obtenga información sobre cómo configurar los vínculos rastreados](tracked-links.md)
* [Obtenga información sobre cómo probar el seguimiento](testing-tracking.md)
* [Comprensión de los informes de seguimiento](../reporting/delivery-reports.md#tracking-indicators)

