---
title: Configuración de las opciones de seguimiento de URL
description: Obtenga información sobre cómo configurar las opciones de seguimiento de URL en las entregas
feature: Monitoring, Email Design, Personalization
role: User
level: Beginner
exl-id: 3277726a-fd92-4720-8871-3d0422c7db70
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/HCq5m-mT9DkabqiYnTntU96ctR0dtXb9iMwwZs-t-i8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '212'
ht-degree: 71%
---
# Configuración de las opciones de seguimiento de URL {#personalizing-url-tracking}

Es posible acceder a la configuración avanzada de seguimiento de mensajes mediante el icono **[!UICONTROL Tracking & Images]** de la barra de herramientas del asistente de envíos.

>[!NOTE]
>
>La administración de imágenes en correos electrónicos también se configura en esta ventana. Consulte [Adición de imágenes](defining-the-email-content.md#adding-images).

![Envío de correo electrónico con el icono Seguimiento e imágenes resaltado en la barra de herramientas](assets/s_ncs_user_email_del_tracking_ico.png)

Puede configurar las opciones de seguimiento:

* Activación/Desactivación del seguimiento de URL para todos los mensajes.

  >[!CAUTION]
  >
  >Cuando el seguimiento no está activado en una entrega (es decir, la opción **[!UICONTROL Activate tracking]** no está seleccionada), los informes y los datos relacionados con el seguimiento no están disponibles: se abre, los informes de clics activos y URL seguidos no mostrarán ningún dato, y **[!UICONTROL Tracking logs]** no se mostrarán para esta entrega.

* Activación/Desactivación del seguimiento de las aperturas de mensaje.

![Ventana Seguimiento e imágenes, ficha Seguimiento, con las opciones Activar seguimiento y Abrir seguimiento y el árbol de direcciones URL rastreadas](assets/s_ncs_user_email_del_tracking_param.png)

Las direcciones URL rastreadas se enumeran en la ventana central del formulario de árbol.

Puede activar o desactivar el seguimiento individualmente para cada dirección URL del mensaje. Para obtener más información, consulte [Configurar vínculos rastreados](tracked-links.md).

La pestaña **[!UICONTROL Advanced]** permite personalizar las fórmulas de cálculo de las direcciones URL y apertura de la URL.

![Ventana Tracking &amp; Images, ficha Advanced, con las fórmulas de cálculo tracked-URL y Open URL](assets/s_ncs_user_email_del_tracking_param_adv.png)

>[!CAUTION]
>
>Los usuarios expertos pueden modificar la configuración de esta pestaña.

