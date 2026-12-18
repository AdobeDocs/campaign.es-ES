---
product: campaign
title: Saltos (puntos iniciales y finales)
description: Saltos (puntos iniciales y finales)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: b96ebf8c-9846-44c3-bd9b-9d617e389b1c
TQID: 'https://experienceleague.adobe.com/-EMtfOTZ2xklfuPoQ9ORXe8YVOFTxYF197vrw3zT4D4'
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
source-wordcount: '187'
ht-degree: 63%
---
# Saltos (puntos iniciales y finales){#jump-start-point-and-end-point}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a emparejar saltos de punto inicial y final e identificarlos por número para que pueda mejorar la legibilidad de un diagrama complejo, especialmente uno con transiciones de cruce.

>[!ENDSHADEBOX]

Los objetos del tipo gráficos **[!UICONTROL Jump]** se utilizan para mejorar la legibilidad de un diagrama complejo, especialmente uno con transiciones de cruce.

Los saltos son transiciones sin flechas.

Pasan de una actividad a otra, como en el ejemplo siguiente:

![El flujo de trabajo donde los saltos de punto de inicio reemplazan las transiciones largas a dos saltos de punto final que alimentan una unión y una deduplicación.](assets/s_user_segmentation_jump_sample.png)

Para cada transición de tipo “punto inicial”, se debe colocar una transición de tipo “punto final”.

Puede insertar varios saltos de punto iniciales y finales en el mismo flujo de trabajo. Se identifican con un número que se debe introducir en los parámetros:

![Actividad de salto (punto de inicio) con el campo Etiqueta y el campo Número de salto establecido en 1.](assets/s_user_segmentation_jump_in.png)

Para mejorar la legibilidad del diagrama, puede cambiar la imagen asociada a los saltos para mostrar el número relacionado. Consulte [Cambio de imágenes de actividad](change-activity-images.md).
