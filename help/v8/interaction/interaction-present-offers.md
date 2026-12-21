---
product: campaign
title: Presentación de una oferta (interacción entrante)
description: Obtenga información sobre cómo presentar la mejor oferta mediante el módulo de interacción de Campaign
feature: Interaction, Offers
role: User, Admin
exl-id: d0137fa7-3d04-4205-b49c-46973e45a5b8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/aC-hN1JwwFkuGc6ZNV0M3uHpM7LcXTHpyC9wCbxKziQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '209'
ht-degree: 15%
---
# Presentar la mejor oferta{#interaction-present-offers}

Las ofertas se pueden presentar en varios espacios de ofertas usando [un canal entrante o saliente](interaction-architecture.md#interaction-types). En este capítulo se detallan algunas funciones específicas de los canales entrantes.

![Flujo entrante: explora un sitio, identifica al visitante por cookie o inicio de sesión, el motor de oferta elige la mejor oferta del catálogo](assets/inbound-interactions.png)

Para que el motor de oferta pueda seleccionar una oferta, debe aprobarse y estar disponible en un entorno en directo.

Para obtener más información, consulte [Aprobación del contenido de la oferta](approving-and-activating-an-offer.md#approving-offer-content).

En el contexto de un contacto entrante, el sitio web puede identificar o no al usuario que está explorando la página. El motor de oferta presenta diferentes ofertas para perfiles identificados y para perfiles anónimos.

Antes de poder presentar ofertas en un canal entrante, se debe configurar la llamada del motor de oferta en la que se desee presentar las ofertas. En la mayoría de los casos de una interacción entrante, esta es la página web.

>[!NOTE]
>
>Para las interacciones entrantes, se debe configurar específicamente el motor de oferta para presentar y actualizar una o varias ofertas.
>
>Asimismo, se debe habilitar el modo unitario en los espacios de oferta. Para obtener más información, consulte [Espacios de ofertas de interacción de campaña](interaction-offer-spaces.md).
