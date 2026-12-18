---
title: Recopilación y procesamiento de eventos
description: Descubra cómo la mensajería transaccional de Campaign recopila y procesa eventos
feature: Transactional Messaging
role: User
level: Intermediate
exl-id: c1deb0a1-aeba-4813-b674-a6a164b98b02
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Vg4aM-iHsB0c8MagdCuYkyseUBaN-T252-Lk9P5klB8'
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 47%
---
# Procesamiento de eventos {#event-processing}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a recopilar eventos de mensajería transaccional, transferirlos a una plantilla, comprobar el estado del evento y reciclar eventos para que pueda enviar un mensaje personalizado a cada destinatario de destino.

>[!ENDSHADEBOX]

En el contexto de los mensajes transaccionales, un sistema de información genera un evento y este se envía a Adobe Campaign mediante los métodos **[!UICONTROL PushEvent]** y **[!UICONTROL PushEvents]**. Estos métodos se describen en [Comprender la descripción del evento](event-description.md).

Este evento contiene datos vinculados al evento, como:

* su [tipo](transactional.md#create-event-types): confirmación de pedido, creación de cuenta en un sitio web, etc.,
* la dirección de correo electrónico o el número de teléfono,
* cualquier otra información para enriquecer y personalizar el mensaje transaccional antes de la entrega: información de contacto del cliente, idioma del mensaje, formato de correo electrónico, etc.

Ejemplo de datos de eventos:

![Ejemplo de XML de evento: atributos de datos de evento (tipo, correo electrónico, origen) y datos de evento personalizados en el elemento ctx](assets/mc-event-request.png)

Para procesar los eventos de mensajería transaccional, se aplican los siguientes pasos a las instancias de ejecución:

1. [Recopilación de eventos](#event-collection)
1. [Transferencia de eventos a una plantilla de mensajes](#routing-towards-a-template)
1. Enriquecimiento de eventos con datos de personalización
1. [Ejecución de envíos](delivery-execution.md)
1. [Reciclaje de eventos](#event-recycling) cuya entrega vinculada ha dado error (a través de un flujo de trabajo de Adobe Campaign)

Una vez completados todos los pasos, cada destinatario objetivo recibe un mensaje personalizado.

## Recopilar eventos {#event-collection}

Los eventos que genera el sistema de información se pueden recopilar de dos modos:

* Las llamadas a métodos SOAP permiten insertar eventos en Adobe Campaign: el método PushEvent permite enviar un evento a la vez, mientras que el método PushEvents permite enviar varios a la vez. [Más información](event-description.md).

* La creación de un flujo de trabajo permite recuperar eventos mediante la importación de archivos o mediante una puerta de enlace SQL, con el módulo [Acceso de datos federado](../connect/fda.md).

Una vez recopilados, los eventos se desglosan, por flujos de trabajo técnicos, entre colas en tiempo real y por lotes de las instancias de ejecución, mientras esperan vincularse a una [plantilla de mensaje](transactional-template.md).

![Carpetas del centro de mensajes en la instancia de ejecución: eventos en tiempo real y eventos por lotes en la carpeta predeterminada](assets/mc-event-queues.png)

>[!NOTE]
>
>En las instancias de ejecución, las carpetas **[!UICONTROL Real time events]** o **[!UICONTROL Batch events]** no deben configurarse como vistas, ya que esto podría provocar problemas con el derecho de acceso. Para obtener más información sobre cómo configurar una carpeta como vista, consulte [Convertir una carpeta en una vista](../audiences/folders-and-views.md#turn-a-folder-to-a-view).

## Transferencia de un evento a una plantilla {#event-to-template}

Una vez que la plantilla de mensaje se publica en las instancias de ejecución, se generan dos plantillas automáticamente: una que se vinculará a un evento en tiempo real y otra que se vinculará a un evento por lotes.

El paso de enrutamiento consiste en vincular un evento a la plantilla de mensaje correspondiente, basándose en:

* El tipo de evento especificado en las propiedades del propio evento:

  ![XML de evento por lotes con el atributo de tipo de evento establecido en purchase_order](assets/event-type-sample.png)

* El tipo de evento especificado en las propiedades de la plantilla de mensaje:

  ![Asistente para plantillas de mensajes con la lista de tipos de eventos que muestra purchase y purchase_def](assets/event-type-select.png)

De forma predeterminada, el enrutamiento se basa en la siguiente información:

* El tipo de evento
* El canal que se va a utilizar (predeterminado: correo electrónico)
* La plantilla de envío más reciente, en función de la fecha de publicación

## Comprobar estado del evento {#event-statuses}

Todos los eventos procesados se agrupan en una sola vista, en la carpeta **Event history** o en el explorador. Pueden clasificarse por tipo de evento o por **estado**.

Los estados posibles son:

* **Pendiente**

  * Un evento pendiente puede ser un evento que acaba de ser recopilado y que aún no se ha procesado. La columna **[!UICONTROL Number of errors]** muestra el valor 0. La plantilla de correo electrónico aún no se ha vinculado.
  * Un evento pendiente también puede ser un evento procesado, pero cuya confirmación es errónea. La columna **[!UICONTROL Number of errors]** muestra un valor que no es 0. Para saber cuándo se volverá a procesar este evento, consulte la columna **[!UICONTROL Process requested on]**.

* **Envío pendiente**
El evento se procesó y la plantilla de envíos está vinculada. El correo electrónico está pendiente de envío y se aplica el proceso de entrega clásico. Abra la entrega para obtener más información.
* **Se envió**, **Se ignoró** y **Error de envío**
Estos estados de envío se recuperan mediante el flujo de trabajo **updateEventsStatus**. Para obtener más información, se puede abrir la entrega correspondiente.
* **Evento no cubierto**
Error en la fase de enrutamiento de la mensajería transaccional. Por ejemplo, Adobe Campaign no encontró el correo electrónico que actúa como plantilla para el evento.
* **Evento caducado**
Se ha alcanzado el número máximo de intentos de envío. El evento se considera nulo.

## Reciclar eventos {#event-recycling}

Si falla el envío de un mensaje en un canal específico, Adobe Campaign puede reenviar el mensaje con un canal diferente. Por ejemplo, si un envío del canal SMS falla, el mensaje se reenvía mediante el canal de correo electrónico.

Para ello, es necesario configurar un flujo de trabajo que vuelva a crear todos los eventos con el estado **Error de entrega** y les asigne un canal diferente.

>[!CAUTION]
>
>Este paso solo se puede llevar a cabo con un flujo de trabajo y, por lo tanto, se reserva para usuarios expertos. Para obtener más información, póngase en contacto con su administrador de cuentas de Adobe.
