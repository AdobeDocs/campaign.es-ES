---
title: Trabajar con asignaciones de destino
description: Aprenda a utilizar y crear asignaciones de destino
feature: Audiences, Profiles
role: User, Developer
level: Beginner, Intermediate
exl-id: 5256fc15-1878-4064-9c75-7876a3826b83
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ArJJi775HkzlpPOu-SoKg8UTcYTperTC1ySmXrHHpJg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 29%
---
# Trabajar con asignaciones de destino{#gs-target-mappings}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a revisar las asignaciones de destino integradas y a crear una asignación de destino personalizada para que pueda dirigir las entregas a una tabla de destinatarios personalizada o a una dimensión de filtrado diferente.

>[!ENDSHADEBOX]

De manera predeterminada, las plantillas de envío de correo electrónico y SMS tienen como destino **[!UICONTROL Recipients]**. Por consiguiente, la asignación de destinatario utiliza los campos de la tabla **nms:recipient**.

Para las notificaciones push, la asignación de destino predeterminada es **Aplicaciones de suscriptor (nms:appSubscriptionRcp)**, que está vinculada a la tabla de destinatarios.

Puede utilizar otras asignaciones de destino para los envíos o crear una nueva asignación de destino.

## Asignaciones de destino integradas {#ootb-mappings}

Adobe Campaign viene con las siguientes asignaciones de destino integradas:

| Name | Usar para | Esquema |
|---|---|---|
| Recipients | Envío a destinatarios (tabla de destinatarios integrada) | nms:recipient |
| Visitantes | Envío a los visitantes cuyos perfiles se hayan recopilado mediante recomendación (marketing viral) por ejemplo. | nms:visitor |
| Suscripciones | Envío a destinatarios suscritos a un servicio de información como un boletín informativo | nms:subscription |
| Suscripciones de visitantes | Envío a los visitantes que están suscritos a un servicio de información | nms:visitorSub |
| Operadores | Envío a los operadores de Adobe Campaign | nms:operator |
| Archivo externo | Envío a través de un archivo que contiene toda la información necesaria para la entrega | No hay ningún esquema vinculado, no se ha introducido ningún destino |
| Aplicaciones del suscriptor | Envío a destinatarios suscritos a una aplicación | nms:appSubscriptionRcp |


## Creación de una asignación de destino {#new-mapping}

También puede crear una asignación de destino. Es posible que tenga que agregar una asignación de destino personalizada, por ejemplo, si:

* se utiliza una tabla de destinatarios personalizada,
* puede configurar una dimensión de filtrado diferente de la dimensión de segmentación integrada en la pantalla de asignación de destino.

Obtenga más información acerca de las tablas de destinatarios personalizadas en [Cambiar la tabla de destinatarios predeterminada](../dev/custom-recipient.md).

El asistente de creación de asignaciones de destino de Adobe Campaign le ayuda a crear todos los esquemas necesarios para utilizar la asignación de destino personalizada.

1. Vaya a **[!UICONTROL Administration]** `>` **[!UICONTROL Campaign Management]** `>` **[!UICONTROL Target mappings]** desde el explorador de Adobe Campaign.

1. Cree una nueva asignación de destino y seleccione el esquema personalizado como dimensión de segmentación.

   ![Paso de dimensión de segmentación de Select del nuevo asistente de asignación de destino, con Contratos de dimensión de segmentación y clientes de etiquetas.](assets/new-target-mapping.png)


1. Indique los campos donde se almacena la información de perfil: apellidos, nombre, correo electrónico, dirección, etc.

   ![Edite el paso de los formularios de direcciones, donde cada campo de dirección de entrega, como Correo electrónico, está vinculado a un campo de la nueva dimensión.](assets/wf_new_mapping_define_join.png)

1. Especifique los parámetros para el almacenamiento de información, incluido el sufijo de los esquemas de extensión para que se puedan identificar fácilmente.

   ![Paso de almacenamiento con área de nombres, sufijo de los esquemas de extensión y opciones de exclusiones para almacenar exclusiones y mensajes.](assets/wf_new_mapping_define_names.png)

   Puede elegir si desea almacenar las exclusiones (**excludelog**), con mensajes (**broadlog**) o en una tabla independiente.

   También puede elegir si desea administrar el seguimiento para esta asignación de envíos (**trackinglog**).

1. A continuación, seleccione las extensiones que se van a tener en cuenta. El tipo de extensión depende de la configuración de Campaign y de los complementos.

   Paso ![Extensiones con la opción Generate a storage schema for propositions seleccionada en Offer engine.](assets/wf_new_mapping_define_extensions.png)

   Haga clic en el botón **[!UICONTROL Save]** para iniciar la creación de la asignación de entrega: todas las tablas vinculadas se crean automáticamente en función de los parámetros seleccionados.
