---
title: Configuración de mensajería transaccional de Campaign
description: Configuración de mensajería transaccional de Campaign
feature: Transactional Messaging
role: Admin, Developer
level: Experienced
exl-id: 2899f627-696d-422c-ae49-c1e293b283af
version: Campaign v8, Campaign Classic v7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 28%
---
# Configuración de mensajería transaccional {#mc-settings}

La mensajería transaccional (Centro de mensajes) es un módulo de Campaign diseñado para gestionar mensajes activados. Obtenga más información acerca de la mensajería transaccional en [Mensajería transaccional de Campaign](../send/transactional.md).

Comprender la arquitectura de mensajería transaccional en [arquitectura del Centro de mensajes](../architecture/architecture.md#transac-msg-archi).


>[!NOTE]
>
>Como usuario de Managed Cloud Services, [póngase en contacto con Adobe](../start/campaign-faq-comprehensive.md#support) para instalar y configurar la mensajería transaccional de Campaign en su entorno.

## Definición de permisos {#mc-permissions}

Para crear nuevos usuarios para las instancias de ejecución del Centro de mensajes alojadas en Adobe Cloud, póngase en contacto con el administrador de transición de Adobe. Los usuarios del Centro de mensajes son operadores específicos que requieren permisos especiales para acceder a las carpetas “Eventos en tiempo real” (nmsRtEvent).

## Extensiones de esquema  {#mc-schema-ext}

Todas las extensiones de esquema realizadas en los esquemas utilizados por [flujos de trabajo técnicos del centro de mensajes](#technical-workflows) en cualquiera de las instancias de control o de ejecución deben duplicarse en las demás instancias que utiliza el módulo de mensajería transaccional de Adobe Campaign.

## Envío de notificaciones push transaccionales {#mc-transactional-push}

Cuando se combina con el [módulo del canal de aplicaciones móviles](../send/push.md), los mensajes transaccionales le permiten insertar mensajes transaccionales mediante notificaciones en dispositivos móviles.

Para enviar notificaciones push transaccionales, debe realizar las siguientes configuraciones:

1. Instale el paquete del **Mobile App Channel** en las instancias de control y ejecución.

   >[!CAUTION]
   >
   >Compruebe el acuerdo de licencia antes de instalar un nuevo paquete integrado de Campaign.

1. Repita el servicio **Mobile application** y las aplicaciones móviles asociadas en las instancias de ejecución.

Además, el evento debe contener los siguientes elementos:

* La ID del dispositivo móvil: **registrationId** para Android y **deviceToken** para iOS. Este ID representa la &quot;dirección&quot; a la que se envía la notificación.
* El vínculo a la aplicación móvil o clave de integración (**uuid**) que le permite recuperar la información de conexión específica de la aplicación.
* El canal al que se enviará la notificación (**wishedChannel**): 41 para iOS y 42 para Android.
* Cualquier otro dato de personalización.

A continuación se muestra un ejemplo de configuración de evento para enviar notificaciones push transaccionales:

```xml
<SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
     <urn:PushEvent>
         <urn:sessiontoken>mc/</urn:sessiontoken>
         <urn:domEvent>

              <rtEvent wishedChannel="41" type="DELIVERY" registrationToken="2cefnefzef758398493srefzefkzq483974">
                <mobileApp _operation="none" uuid="com.adobe.NeoMiles"/>
                <ctx>
                    <deliveryTime>1:30 PM</deliveryTime>
                    <url>http://www.adobe.com/es</url>
                </ctx>
              </rtEvent>

         </urn:domEvent>
     </urn:PushEvent>           
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

## Purga de eventos {#purge-events}

Puede adaptar la configuración del asistente de implementación para configurar cuánto tiempo se guardan los datos en la base de datos.

El flujo de trabajo técnico **Database cleanup** lleva a cabo la depuración de eventos automáticamente. Este flujo de trabajo depura los eventos recibidos y almacenados en las instancias de ejecución y los eventos archivados en una instancia de control.

Utilice las flechas según corresponda para cambiar la configuración de depuración de **Events** (en una instancia de ejecución) y **Archived events** (en una instancia de control).


## Flujos de trabajo técnicos {#technical-workflows}

Debe asegurarse de que los flujos de trabajo técnicos de las instancias de control y ejecución se hayan iniciado antes de implementar cualquier plantilla de mensaje transaccional.

A continuación, se puede acceder a estos flujos de trabajo de archivado desde la carpeta **Administration > Production > Message Center**.

### Flujos de trabajo de instancias de control {#control-instance-workflows}

En la instancia de control, debe crear un flujo de trabajo de archivado para cada cuenta externa de **[!UICONTROL Message Center execution instance]**. Haga clic en el botón **[!UICONTROL Create the archiving workflow]** para crear e iniciar el flujo de trabajo.

### Flujos de trabajo de instancias de ejecución {#execution-instance-workflows}

En las instancias de ejecución, debe iniciar los siguientes flujos de trabajo técnicos:

* **[!UICONTROL Processing batch events]** (internal name: **[!UICONTROL batchEventsProcessing]**): este flujo de trabajo permite desglosar eventos por lote en cola antes de relacionarlos con una plantilla de mensaje.
* **[!UICONTROL Processing real time events]** (internal name: **[!UICONTROL rtEventsProcessing]**): este flujo de trabajo permite desglosar eventos en tiempo real en cola antes de relacionarlos con una plantilla de mensaje.
* **[!UICONTROL Update event status]** (internal name: **[!UICONTROL updateEventStatus]**): este flujo de trabajo le permite atribuir un estado al evento.

  Los estados de eventos posibles son:

  * **[!UICONTROL Pending]**: el evento está en cola. Aún no se le ha asignado ninguna plantilla de mensaje.
  * **[!UICONTROL Pending delivery]**: el evento está en cola, se le ha asignado una plantilla de mensaje y la entrega lo está procesando.
  * **[!UICONTROL Sent]**: este estado se copia desde los registros de envío. Significa que la entrega se realizó.
  * **[!UICONTROL Ignored by the delivery]**: este estado se copia desde los registros de envío. Significa que la entrega se ha omitido.
  * **[!UICONTROL Delivery failed]**: este estado se copia desde los registros de envío. Significa que la entrega ha fallado.
  * **[!UICONTROL Event not taken into account]**: el evento no se pudo vincular a una plantilla de mensaje. El evento no se va a procesar.
