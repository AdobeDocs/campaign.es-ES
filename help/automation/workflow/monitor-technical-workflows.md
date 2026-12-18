---
product: campaign
title: Monitorización de flujos de trabajo técnicos
description: Monitorización de flujos de trabajo técnicos
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 8524d916-8af7-4641-b047-9c348f1017fd
TQID: 'https://experienceleague.adobe.com/xGSqzmm1kxKvSViuqdN0a-AwIuDxnNjWBHwH1bwAXtU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '546'
ht-degree: 77%
---
# Monitorización de flujos de trabajo técnicos {#monitoring-technical-workflows}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar el tablero de supervisión de instancias, comprobar flujos de trabajo técnicos, configurar la supervisión de flujos de trabajo y planificar y automatizar la supervisión para que pueda mejorar la eficacia y reducir la sobrecarga de recursos.

>[!ENDSHADEBOX]

Es necesario supervisar los flujos de trabajo técnicos, y deben tomarse medidas cuando se producen errores.

## Panel de control de monitorización de instancias {#instance-monitoring-dashboard}

Se puede acceder al tablero de monitorización de instancias a través de la pestaña **[!UICONTROL Monitoring]**.

![Panel de monitorización de instancias con la lista de procesos, flujos de trabajo y envíos fallidos y vínculos de indicadores del sistema](assets/monitoring_technical_workflows1.png)

En los indicadores del sistema y los archivos principales, compruebe que no hay indicadores resaltados en rojo. Si así fuera:

* Compruebe que los procesos necesarios estén siempre en ejecución,
* Compruebe que ninguno de los procesos es demasiado antiguo,
* Compruebe que los archivos de registro de los diferentes procesos no contengan errores preocupantes y recurrentes.

## Flujos de trabajo técnicos {#technical-workflows}

Los flujos de trabajo técnicos están disponibles en **[!UICONTROL Technical workflows]**&#x200B;**[!UICONTROL Administration]**, **[!UICONTROL Production]**, .

Dependiendo del flujo de trabajo técnico, siga los pasos detallados a continuación para asegurarse de que todo funciona correctamente.

Para comprender mejor qué debe hacer cada flujo de trabajo técnico, consulte esta [sección](technical-workflows.md).

En el caso de **[!UICONTROL Database Cleanup workflow ('cleanup')]**:

Compruebe el historial para comprobar que el tiempo transcurrido es relativamente constante en el tiempo y no interfiere con otros flujos de trabajo.

En el caso de **[!UICONTROL Tracking workflow ('tracking')]**:

Compruebe que el flujo de trabajo de seguimiento se ejecute como está planificado (cada hora de forma predeterminada) y que el historial no destaque errores recurrentes. Para obtener más información, consulte [esta sección](delivery.md).

En el caso de **[!UICONTROL Deliverability update ('deliverabilityUpdate')]**:

1. Compruebe que el flujo de trabajo **[!UICONTROL Deliverability update]** se ejecuta y finaliza correctamente todos los días.
1. Compruebe en el historial que las reglas se actualizan regularmente.

En el caso de **[!UICONTROL Campaign process ('operationMgt', 'deliveryMgt', ...)]**:

1. Observe todos los flujos de trabajo ubicados en la carpeta **[!UICONTROL Campaign process]**. Para obtener más información, consulte [esta página](technical-workflows.md).
1. Compruebe que los flujos de trabajo se ejecutan como está planificado y que el historial no destaca errores recurrentes.

## Monitorización del flujo de trabajo {#workflow-supervision}

El grupo **[!UICONTROL Workflow supervisors]** debe contener operadores a los que hay que mantener informados sobre los fallos y que pueden actuar a tiempo.

![Pestaña General de propiedades de flujo de trabajo con supervisores de flujo de trabajo seleccionados en el campo Supervisor(s)](assets/monitoring_technical_workflows3.png)

Se debe generar una alerta y enviarla al grupo correcto en caso de problemas.

Asegúrese de que cada operador tiene una dirección de correo electrónico válida.

Cualquier flujo de trabajo que se ejecute para mantener la plataforma en funcionamiento, como las importaciones diarias de datos, debe declararse como &quot;Producción&quot; (casilla de verificación) y aparecer en negrita.

## Lista de mantenimiento del flujo de trabajo {#workflow-maintenance-list}

Todos los flujos de trabajo técnicos personalizados deben documentarse en una hoja de cálculo que contenga:

* Nombre y ubicación del flujo de trabajo.
* Objetivo.
* Programación y dependencias.
* Operador responsable de la monitorización.
* Instrucciones sobre qué hacer en caso de error.

![Hoja de cálculo de mantenimiento que enumera cada frecuencia, inicio, duración, carpeta, nombre, crítica y dependencias de flujo de trabajo](assets/monitoring_technical_workflows4.png)

## Planificación y automatización de la monitorización {#planning-and-automation-of-monitoring}

La planificación de la monitorización del flujo de trabajo mejora su eficacia. Es necesario llevar a cabo algunas tareas diariamente, mientras que otras pueden realizarse semanalmente o mensualmente.

La configuración de flujos de trabajo en carpetas con nombre por periodicidad y ordenadas por planificación de ejecución mejora la eficacia de la monitorización.

La automatización de la monitorización reduce los costes de los recursos y garantiza que las tareas se planifiquen con la frecuencia adecuada.

Puede crear un flujo de trabajo de monitorización para enviar un mensaje de correo electrónico cada vez que se produce un error o una tabla esencial se vuelve demasiado grande.

Puede crear una vista para que se puedan monitorizar todos los flujos de trabajo de un área funcional o de todo un sistema.

También puede utilizar la funcionalidad de trabajo o informes de Adobe Campaign para crear documentación bajo demanda que siempre esté actualizada.
