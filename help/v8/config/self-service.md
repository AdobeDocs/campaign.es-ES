---
title: Panel de control de Campaign
description: Introducción al Panel de control de Campaign
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Panel de control de Campaign {#ac-control-panel}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo acceder al Panel de control de Campaign de Campaign y utilizarlo para administrar SFTP, supervisar subdominios y certificados y administrar la configuración de instancias para que pueda cambiar la configuración sin ponerse en contacto con Adobe.

>[!ENDSHADEBOX]

El Panel de control de Campaign le ayuda a aumentar la eficacia de su trabajo como administrador de productos de Adobe Campaign, lo que le permite administrar la configuración y rastrear los usos de cada una de sus instancias. Su intuitiva interfaz le permite supervisar fácilmente el uso de recursos clave, así como realizar tareas administrativas como adición direcciones IP a listas de permitidos, supervisión de almacenamiento SFTP, administración de claves, etc.

Ventajas principales:

* Realice cambios rápidamente en la configuración por su cuenta, sin ponerse en contacto con Adobe
* Configure las opciones en función de las diferentes necesidades comerciales en distintos momentos.
* Mejore la seguridad controlando la configuración de acceso según sus necesidades.

También puede utilizar el Panel de control de Campaign de Campaign para ajustar la configuración de las instancias, como las listas de IP permitidas, los permisos de URL y recuperar información sobre su instancia.

Obtenga más información en [Panel de control de Campaign de Campaign](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=es){target="_blank"}.

## ¿Cómo acceder al Panel de control? {#ac-control-panel-access}

El Panel de control de Campaign está disponible directamente desde [!DNL Adobe CX Enterprise]. Solo pueden acceder a él los usuarios administradores.

>[!IMPORTANT]
>
>De forma predeterminada, el Panel de control de Campaign es accesible para los usuarios administradores que pertenecen al Perfil de producto “Administradores”. Dependiendo de la configuración de la organización, el Perfil de producto puede tener distintos nombres (“administrador”, “administradores”, “administrador de aprobación”, etc.). **Cualquier Perfil de producto que contenga la palabra “Administrador” en su nombre concederá acceso automáticamente al Panel de control de Campaign.**
>
>Revise cuidadosamente el nombre de su Perfil de producto para asegurarse de que solo los usuarios autorizados tengan acceso al Panel de control de Campaign.

[Haga clic aquí](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=es){target="_blank"} para obtener más información.

## Preguntas frecuentes sobre el Panel de control {#ac-control-faq}

[Haga clic aquí &#x200B;](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=es#control-panel){target="_blank"} para acceder a las preguntas frecuentes sobre el Panel de control de Campaign.

## Administración de SFTP {#ac-control-sftp}

En el Panel de control, puede interactuar con todos los servidores SFTP conectados a instancias de Campaign a las que tiene acceso. Puede monitorizar su capacidad de almacenamiento, y administrar las direcciones IP en la lista de permitidos y las claves SSH públicas. [Haga clic aquí](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=es#sftp-management){target="_blank"} para obtener más información.

## Subdominios y certificados {#ac-control-subdomain}

Obtenga información sobre cómo monitorizar los subdominios y sus certificados.

* [Supervisión de subdominios](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=es){target="_blank"}
* [Configuración de un nuevo subdominio](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=es){target="_blank"}
* [Supervisión de los certificados SSL de los subdominios](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=es){target="_blank"}

## Monitorización del rendimiento

El Panel de control proporciona varias funcionalidades que le ayudan a monitorizar las instancias y garantizar un rendimiento óptimo. [Haga clic aquí](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=es){target="_blank"}

Para la versión 8 de Managed Cloud Services de Campaign, Adobe también supervisa los procesos de infraestructura, plataforma y software en su nombre. Más información sobre la [supervisión administrada por Adobe](../start/monitor.md#adobe-cloud-monitoring).


## Configuración de instancias

Obtenga información sobre cómo administrar la configuración de la instancia de Campaign en el Panel de control de Campaign.
* [IP en la lista de permitidos](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=es){target="_blank"}
* [Permisos de URL](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=es){target="_blank"}
* [Detalles de instancias](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=es){target="_blank"}
* [Administración de claves GPG](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=es){target="_blank"}
