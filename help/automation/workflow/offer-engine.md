---
product: campaign
title: Motor de oferta
description: Motor de oferta
feature: Workflows, Interaction
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: d77858e1-3cd5-4372-b1bc-ea4b518c958d
TQID: 'https://experienceleague.adobe.com/1ZdqlgFBd-cmAQ-B--443wvLhmUXZ9YD4l-A9enANhY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 64%
---
# Motor de oferta{#offer-engine}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir una llamada al motor de oferta con el espacio de oferta, la fecha de contacto y el número de ofertas que se guardarán para que pueda enriquecer los datos de población entrantes con una oferta calculada por el motor antes de una entrega.

>[!ENDSHADEBOX]

La actividad **[!UICONTROL Offer engine]** permite definir una llamada al motor de oferta antes de una entrega.

Esta actividad funciona con el mismo principio que la actividad de enriquecimiento con acceso al motor, enriquece los datos de población entrantes con una oferta calculada por el motor antes de una entrega.

![Diagrama de flujo de trabajo con la actividad Offer engine colocada entre una consulta y una entrega de correo directo.](assets/int_offerengine_activity2.png)

Después de configurar la consulta (consulte esta [sección](query.md)):

1. Añada y abra una actividad **[!UICONTROL Offer engine]**.
1. Complete los diferentes campos disponibles para especificar el uso de los parámetros del motor de oferta (ofrecer espacio, categoría o tema, fecha de contacto, número de ofertas que desea mantener). Según estos parámetros, el motor calculará automáticamente las ofertas a agregar.

   >[!CAUTION]
   >
   >Si utiliza esta actividad, solo se almacenará la oferta que se haya utilizado en la entrega.

   ![Actividad del motor de oferta con espacio de oferta, categoría de oferta, temas, número de propuestas a calcular y fecha de contacto.](assets/int_offerengine_activity1.png)

1. A continuación, configure una actividad de entrega que corresponda al canal elegido. Consulte [Envíos multicanal](cross-channel-deliveries.md).
