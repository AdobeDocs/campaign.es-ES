---
product: campaign
title: Acerca de la administración de contenido
description: Introducción al módulo Administrador de contenido de Campaign
feature: Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 87434cc2-1636-4558-ab60-255b7f873c0c
TQID: 'https://experienceleague.adobe.com/o8iygj4G7Hph45AwYChP9CEeXP0lmrp7n7GSbOrVC2w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '295'
ht-degree: 81%
---
# Acerca de la administración de contenido{#about-content-management}

>[!BEGINSHADEBOX]

**En esta página:** Descubra lo que ofrece el módulo de administración de contenido, incluida la edición estructurada de mensajes y la generación de documentos en varios formatos, así como sus restricciones, para que pueda crear, validar y publicar los mensajes.

>[!ENDSHADEBOX]

El módulo Adobe Campaign Content Manager es un [paquete integrado](../architecture/built-in-packages.md) específico que puede instalar para crear boletines informativos o sitios web recurrentes. Puede ayudar a crear, validar y publicar los mensajes.

>[!NOTE]
>
>Esta sección hace referencia al módulo de Administración de contenido. Para obtener más información sobre cómo diseñar el contenido de envíos por correo electrónico, consulte la [documentación de la versión 8 de Campaign](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=es){target="_blank"}.

El módulo de Administración de contenido incorpora el grupo de trabajo, el flujo de trabajo y la funcionalidad de adición de contenido. Esto permite dar formato automáticamente a un mensaje: correo electrónico, correo, SMS, web, etc.

El uso del gestor de contenido en una entrega permite ofrecer campos de entrada o selección a los operadores de creación de contenido. La presentación y visualización de este contenido, así como los cambios realizados, se administran automáticamente mediante la hoja de estilo.

![](assets/s_ncs_content_create_content_sample.png)

>[!CAUTION]
>
>Todos los cambios realizados en la hoja de estilo se implementan al nivel de la entrega según las plantillas de contenido utilizadas.

La administración de contenido ofrece las siguientes ventajas:

* Edición de mensajes estructurada mediante interfaces de entrada.
* Separación del contenido de datos y cómo se presenta (generado en formato XML).
* Generación de documentos en varios formatos (HTML, txt, XML, etc.) basada en hojas de estilo para garantizar el cumplimiento de las cartas gráficas,
* Recuperación y agregación automática de flujos de contenido externos.
* Colaboración con flujo de trabajo de validación y verificación de datos.

Sin embargo, este modo de creación de contenido implica varias restricciones, incluidas especialmente:

* Libertad limitada sobre el diseño final del documento.
* El análisis de los requisitos debe ser riguroso para que los usuarios finales no se vean limitados por en caso de que falte una función.
