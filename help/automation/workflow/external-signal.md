---
product: campaign
title: Señal externa
description: Descubra más información sobre la actividad del flujo de trabajo Señal externa
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 45cb95ec-77bf-4bab-895f-b94f6ce660fd
TQID: 'https://experienceleague.adobe.com/w1Sip-iisntO8WLiUhYCqr-9DeiGY1F2eiU2CUSDF7c'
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 71%
---
# Señal externa{#external-signal}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar la actividad Señal externa, activar su transición con una llamada PostEvent y definir eventos de caducidad cuando no se reciba ninguna señal para que pueda ejecutar en déclencheur un conjunto de tareas en un flujo de trabajo.

>[!ENDSHADEBOX]

La actividad **External signal** permite activar la ejecución de un conjunto de tareas en un flujo de trabajo a una programación.

Cuando se activa una tarea de “Señal externa”, se pone en pausa indefinidamente o hasta el final del periodo especificado. La transición se activa mediante la llamada de SOAP **PostEvent(sessionToken, workflowId, actividad, transición, parámetros, completado).** El parámetro **[!UICONTROL complete]** permite que la tarea finalice, por lo que no reaccionará a las llamadas posteriores.

Consulte la documentación en línea sobre las llamadas SOAP para obtener más información sobre la función PostEvent.

Puede configurar esta actividad para definir eventos si no se recibe ninguna señal. Para ello, edite la actividad y haga clic en la pestaña **[!UICONTROL Expiration]**. Haga clic en el botón **[!UICONTROL Insert]** para crear y configurar un evento.

![Pestaña Expiración de señal externa que enumera tres caducidades, con la ventana de detalles de caducidad abierta](assets/edit_signal.png)

La configuración de la caducidad se detalla en [Caducidad](define-approvals.md).

El campo **Delay** permite especificar un retraso de la caducidad en las unidades que elija. Consulte [Espera](wait.md).

Cada línea representa un tipo de caducidad y coincide con una transición.

![Actividad de señal externa con transiciones salientes de Caducidad, Caducidad 2, Caducidad 3 y Nuevo](assets/external_sign_diag.png)
