---
title: Catálogo de ofertas de interacción de campaña
description: Obtenga información sobre cómo crear un catálogo de ofertas
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 24%
---
# Creación de un catálogo de ofertas

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear categorías de ofertas con fechas de idoneidad y agregue una categoría de reserva para que el destinatario reciba al menos una oferta de esta categoría si no hay una oferta de mayor peso disponible.

>[!ENDSHADEBOX]

Como **gestor de ofertas**, usted es el responsable de crear el catálogo de ofertas.

Un catálogo de ofertas está asociado a un único entorno preexistente. Las ofertas de este catálogo solo se pueden asociar a los espacios especificados en este mismo entorno.

Antes de crear las ofertas, primero debe especificar un [entorno](interaction-env.md) que contenga todas las características (idoneidad, restricciones en el objetivo, reglas de presentación) de un conjunto de ofertas, ordenadas en categorías, así como la lista de sus espacios.

## Creación de categorías de oferta{#creating-offer-categories}

Las ofertas se organizan en categorías/subcategorías. Las categorías se crean en el entorno **[!UICONTROL Design]** y se implementan automáticamente en el entorno **[!UICONTROL Live]** (es decir, están disponibles) cuando se aprueban las ofertas que contienen. El entorno **[!UICONTROL Design]** contiene una categoría predeterminada para recibir todas las ofertas. Se puede crear subcategorías para añadir jerarquía a las ofertas del catálogo.

Para cada categoría, puede definir **fechas de idoneidad**, que es el período durante el cual las ofertas contenidas en la categoría se pueden presentar a su objetivo. También puede ajustar el peso de una categoría para priorizar la presentación de la oferta.

Para crear una categoría nueva, siga los pasos a continuación:

1. Examine la carpeta **[!UICONTROL Offer catalog]**.

   ![Árbol del explorador con la carpeta Catálogo de ofertas seleccionada en Ofertas - diseño y entorno - Destinatario](assets/offer_cat_create_001.png)

1. Haga clic derecho en el ratón y, en la lista desplegable, seleccione **[!UICONTROL Create a new "Offer category" folder]**.

   ![Menú contextual en el catálogo de ofertas con la opción Crear una nueva carpeta de categorías de ofertas resaltada](assets/offer_cat_create_002.png)

1. Cambie el nombre de la categoría. Se puede editar la etiqueta más adelante mediante la pestaña **[!UICONTROL General]**.

   ![Nueva carpeta de categoría denominada Neobank - Banca personal en el árbol del catálogo de ofertas, lista para cambiar el nombre](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >Repita estos pasos para crear tantas categorías como sea necesario.

   A continuación, según sea necesario, se puede:

   * asignar las fechas de idoneidad en la pestaña **[!UICONTROL Eligibility]**.

     ![Pestaña Elegibilidad con campos Fecha de inicio y Fecha de finalización, un calendario abierto y el vínculo Editar consulta para los filtros de destino](assets/offer_cat_create_004.png)

   * **[!UICONTROL Edit query]** para aplicar filtros al destino de la oferta.

   * Un resumen de las reglas de idoneidad. Para visualizarlos, haga clic en el vínculo **[!UICONTROL Schedule and eligibility rules of the offer]**.

## Agregar una categoría de reserva

Para asegurarse de que todos los destinatarios reciban una propuesta de oferta, es posible añadir de forma sistemática una o varias categorías de ofertas en las recomendaciones.

Estas ofertas de reserva deben tener una ponderación baja (pero no nula), de modo que solo se tengan en cuenta si ninguna oferta de ponderación superior es elegible.

Además, no debe haber ninguna regla de presentación aplicada a estas ofertas para asegurarse de que se incluyen siempre en las recomendaciones. Esto significa que, durante una propuesta, si no hay una oferta de mayor peso disponible, el destinatario recibe como mínimo una oferta de esta categoría.

Para incluir una categoría de reserva en las recomendaciones, siga los pasos a continuación:

1. Vaya al catálogo de ofertas.
1. Haga clic en la ficha **[!UICONTROL Eligibility]** y seleccione la opción **[!UICONTROL Always include this category in the recommendations]**.
1. Haga clic **[!UICONTROL Save]**.

   ![Pestaña Elegibilidad de categoría con Incluir siempre esta categoría en las recomendaciones seleccionadas](assets/offer_cat_default_001.png)
