---
product: campaign
title: Filtro de destinatarios duplicados
description: Obtenga información sobre cómo filtrar destinatarios duplicados
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: cfa1f45c-e1ac-4055-996c-6e8d041889bb
TQID: 'https://experienceleague.adobe.com/jwnm0saAGOFD4FjCniKHBm6xDd8H2QggSy3UvrMAb-E'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '245'
ht-degree: 60%
---
# Filtro de destinatarios duplicados {#filtering-duplicated-recipients}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo consultar el registro de envíos de destinatarios con el operador existe y combinar una condición por envío con AND para poder recuperar los destinatarios que aparecen dos veces o más en un envío.

>[!ENDSHADEBOX]

En este ejemplo, deseamos filtrar los destinatarios que aparecen dos veces o más en una entrega para recuperar perfiles duplicados.

Para crear este ejemplo, aplique los pasos siguientes:

1. Arrastre y suelte una actividad **[!UICONTROL Query]** en un flujo de trabajo y ábrala.
1. Haga clic en **[!UICONTROL Edit query]** y configure las dimensiones de objetivo y filtrado en **[!UICONTROL Recipients]**.

   ![Paso de dimensión de segmentación y filtrado de la actividad de consulta con los destinatarios seleccionados, condiciones de filtrado resaltadas.](assets/query_recipients_1.png)

1. Defina la siguiente condición de filtro para segmentar al destinatario que existe en el registro de envíos. Elija **Registro de destinatarios de envío (broadlog)** en la columna **Expresión**, elija **existe como** en la columna **Operador**.

   ![El paso del filtro con la condición Registros de envío del destinatario (broadLog) y el operador existe como.](assets/query_recipients_2.png)

1. Defina la siguiente condición de filtro para dirigir su envío. En la columna Expresión, elija **[!UICONTROL Internal name]** y luego, en la columna Operador, **[!UICONTROL equal to]** .
1. En la columna de valor, agregue el nombre interno de la entrega segmentado.

   ![Condición de filtro en el nombre interno de la entrega, igual al valor Summer_delivery_sales, en existe como.](assets/query_recipients_3.png)

1. Con un operador **[!UICONTROL AND]**, repita las mismas operaciones para segmentar otros envíos.

   ![Existen dos como condiciones unidas por Y, dirigidas a Summer_delivery_sales y Summer_delivery_new_collection.](assets/query_recipients_4.png)

La transición saliente contiene los destinatarios duplicados dirigidos en las entregas.
