---
title: Comparta públicos con soluciones de Adobe Experience Cloud
description: Descubra cómo compartir públicos con soluciones de Adobe Experience Cloud
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 55%
---
# Compartir audiencias con [!DNL Adobe CX Enterprise] soluciones{#shared-audiences}


>[!CAUTION]
>
>Para compartir audiencias con las soluciones de Adobe CX Enterprise, debe implementar Adobe Identity Management System (IMS). [Más información sobre cómo conectar con un Adobe ID](connect.md).

Con Adobe Campaign, puede compartir audiencias y segmentos con los servicios de Adobe CX Enterprise. Hay dos opciones disponibles:

* **Opción 1: orígenes y destinos de Adobe Experience Platform.** Enviar datos de segmentos de Adobe Experience Platform a Adobe Campaign. Para implementar esta integración, debe conectar su Real-Time Customer Data Platform (RTCDP) a Campaign. [Obtenga más información en esta sección](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=es#catalog){target="_blank"}
* **Opción 2: servicio principal Personas de Adobe o Adobe Audience Manager.** Integrar **Adobe Campaign** con **servicio principal Personas** o Adobe Audience Manager. Esto le permite:

  * Importe públicos y segmentos compartidos desde distintas soluciones de [!DNL CX Enterprise] a Adobe Campaign. Los públicos se pueden importar mediante listas en Adobe Campaign.
  * Exporte listas en la forma de públicos compartidos de [!DNL CX Enterprise]. Estos públicos pueden utilizarse con las diferentes soluciones de [!DNL CX Enterprise] que utiliza. Los públicos se pueden exportar después de la segmentación en un flujo de trabajo con la actividad específica **[!UICONTROL Update shared audience]**.

Esta integración es compatible con dos tipos de ID de Adobe Experience Cloud:

* **ID de visitante**: este tipo de identificador reconcilia los visitantes de Adobe Experience Cloud con los destinatarios de Adobe Campaign.
* **ID declarada**: este tipo de identificador reconcilia todo tipo de datos con los elementos de la base de datos de Adobe Campaign. Se representa en Adobe Campaign como una clave de reconciliación predefinida.

  >[!NOTE]
  >
  > Ahora, la fuente de datos de ID declarado también se puede utilizar con la integración del servicio principal Personas.
  >
  >Si utiliza la integración del servicio principal Personas y desea añadir la integración de Audience Manager, necesitará la ayuda de un consultor de Adobe Audience Manager para evitar perder todas las sincronizaciones de ID recopiladas al realizar la transición al uso de esta fuente de datos de ID declarado en un contexto de Adobe Audience Manager.

Consulte:

[Documentación de Adobe Audience Manager](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=es){target="_blank"}

[Guía de componentes de la interfaz central de Adobe Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=es){target="_blank"}

