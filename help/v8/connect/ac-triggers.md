---
title: Trabajo con Campaign y Adobe Experience Cloud déclencheur
description: Aprenda a trabajar con Campaign y Adobe Experience Cloud déclencheur
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 34%
---
# Uso de activadores de Campaign y de Experience Cloud

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a revisar la arquitectura de déclencheur y los requisitos previos, a continuación, cree un proyecto de OAuth, agregue sus  en Adobe Campaign y configure la canalización de modo que pueda ejecutar acciones de marketing poco después de una acción del usuario.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Como usuario de Managed Cloud Services, [póngase en contacto con Adobe](../start/campaign-faq-comprehensive.md#support) para implementar Experience Cloud déclencheur con Campaign. Esta capacidad no está disponible de forma predeterminada como parte del producto.

Puede utilizar Déclencheur de Experience Cloud para conectar datos entre Adobe Campaign y Adobe Analytics mediante la canalización. La canalización recupera las acciones o activadores de los usuarios desde el sitio web. El abandono del carro de compras es un ejemplo de déclencheur. Los activadores se procesan en Adobe Campaign para enviar correos electrónicos en tiempo casi real.

Los déclencheur ejecutan acciones de marketing en un corto intervalo de tiempo después de la acción de un usuario. El tiempo de respuesta típico es inferior a una hora. Los déclencheur permiten integraciones más ágiles, ya que la configuración es mínima y no participa un tercero. También admiten grandes volúmenes de tráfico sin afectar al rendimiento de las actividades de marketing: por ejemplo, la integración puede procesar un millón de déclencheur por hora.

Descubra cómo [crear un déclencheur de Experience Cloud](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=es){target="_blank"} e identificar, definir y supervisar comportamientos críticos de consumidores.

## arquitectura de déclencheur {#triggers-architecture}

El proceso de canalización siempre se está ejecutando en el servidor de marketing de Adobe Campaign. Se conecta a la canalización, recupera los eventos y los procesa inmediatamente.

![](assets/triggers_2.png)

El proceso de canalización inicia sesión en Adobe CX Enterprise mediante un servicio de autenticación y envía una clave privada. El servicio de autenticación devuelve un token. El token se utiliza para autenticarse al recuperar los eventos.

## Requisitos previos {#adobe-io-prerequisites}

Antes de iniciar esta implementación, compruebe lo siguiente:

* Un **identificador de organización** válido: el identificador de organización es el identificador único de Adobe CX Enterprise que se usa, por ejemplo, para el servicio de ID de visitante y el inicio de sesión único (SSO) de IMS. [Más información](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=es){target="_blank"}
* Un **acceso de desarrollador** a su organización. El administrador del sistema de la organización debe seguir el procedimiento **Adición de desarrolladores a un único perfil de producto** detallado [en esta página](https://helpx.adobe.com/es/enterprise/using/manage-developers.html){target="_blank"} para proporcionar acceso de desarrollador al perfil `Analytics - {tenantID}` del producto de Adobe Analytics asociado a activadores.

## Pasos de implementación {#implement}

Para implementar Campaign y Experience Cloud Déclencheur, cree un proyecto de OAuth, añada sus  en Adobe Campaign y configure la canalización. Los pasos de configuración se detallan en [Configurar canalización](../integrations/configuring-pipeline.md).
