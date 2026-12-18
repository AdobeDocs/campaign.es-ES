---
title: Configuración del envío de SMS
description: Obtenga información sobre cómo configurar un envío de SMS
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: c4d500ef-2339-491f-9ae2-9bfaf72088a9
TQID: 'https://experienceleague.adobe.com/SUOihPjlej-JYbpNBWLCIhWhM2NrUpz0pMuO3NAaCWM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '825'
ht-degree: 17%
---
# Configuración del envío de SMS {#sms-settings}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar los campos de la ficha SMS, como la dirección del remitente, el modo de transmisión y el número máximo de SMS por mensaje, en una plantilla de envío para evitar repetir la configuración de cada envío de SMS.

>[!ENDSHADEBOX]

La configuración técnica necesaria para un envío SMS es:

* La cuenta externa SMPP para el enrutamiento de mensajes. [Más información](smpp-external-account.md#smpp-connection-settings)
* Configure la pestaña SMS. [Descubra cómo](#sms-tab)

Puede configurar todos estos elementos en una plantilla de envíos para evitar realizar la configuración para cada creación de envíos SMS.

## Configuración de la pestaña SMS {#sms-tab}

![Pestaña SMS de las propiedades de envío con parámetros generales y la tabla de parámetros SMPP opcionales (TLV)](assets/send_settings.png){zoomable="yes"}

Esta es la información que necesita para rellenar este formulario. Cada campo se explica a continuación:

* **[!UICONTROL Sender address]**

  Este campo es opcional. Permite anular la dirección del remitente (oADC). El contenido de este campo se coloca en el campo *source_addr* de la PDU SUBMIT_SM.

  El campo está limitado a 21 caracteres por la especificación del SMPP, pero algunos proveedores pueden permitir valores más largos. Tenga en cuenta también que en algunos países se pueden aplicar restricciones muy estrictas (longitud, contenido, caracteres permitidos, etc.), por lo que es posible que tenga que volver a comprobar que el contenido que coloca aquí es legal. Tenga especial cuidado al utilizar campos personalizados.

  Si este campo se deja vacío, se utilizará el valor del campo Source number definido en la cuenta externa. Si ambos valores están vacíos, el campo *source_addr* se dejará vacío.

* **[!UICONTROL Service or program ID]**

  >[!NOTE]
  >
  >No se recomienda utilizar esta función. Los parámetros opcionales del SMPP proporcionan una implementación mucho más flexible.
  >
  >Ambas funciones no se pueden utilizar al mismo tiempo.

  En combinación con la configuración de cuenta externa correspondiente, permite enviar un parámetro opcional con cada MT. Este campo define la parte de valor del TLV.

* **[!UICONTROL Transmission mode]**

  Este campo indica el tipo de SMS que desea transferir: mensajes normales o flash, almacenados en el móvil o en la tarjeta SIM. Esta configuración se transmite en el campo opcional dest_addr_subunit de la PDU SUBMIT_SM.

  * **Flash** establece el valor en 1. Envía un mensaje flash que aparece en el dispositivo móvil y no se almacena en la memoria.
  * **Normal** establece el valor en 0. Envía un mensaje normal.
  * **Guardar en un móvil** establece el valor en 2. Le dice al teléfono que almacene el SMS en la memoria interna.
  * **Guardar en un terminal** establece el valor en 3. Le dice al teléfono que almacene el SMS en la tarjeta SIM.

* **[!UICONTROL Priority, Communication type]**

  El conector SMPP extendido ignora estos campos.

* **[!UICONTROL Maximum number of SMS per message]**

  Esta configuración solo funciona si la configuración Carga útil del mensaje está deshabilitada (consulte en la configuración de la cuenta externa para obtener más información). Si el mensaje requiere más SMS que este valor, se activará un error.

  El protocolo SMS limita los SMS a 255 partes, pero algunos teléfonos móviles tienen problemas para reunir mensajes largos con más de 10 partes, aproximadamente (el límite depende del modelo exacto). Si quieres estar a salvo, no pases de 5 partes por mensaje.

  Debido a cómo funcionan los mensajes personalizados en Adobe Campaign, el tamaño de los mensajes puede variar, por lo que tener muchos mensajes muy largos podría aumentar considerablemente el coste de envío: establecer un valor razonable ayuda a controlar estos costes.

  Si se especifica 0, se desactiva el límite.

* **[!UICONTROL Optional SMPP parameters (TLV)]**
Puede especificar campos adicionales para enviarlos como parámetros SMPP opcionales (TLV). Estos campos adicionales se envían con cada MT y los campos personalizados permiten tener valores diferentes para cada MT.
En la tabla se enumeran los parámetros opcionales que se envían con cada mensaje. Las columnas contienen la siguiente información:
  * **Etiqueta**: se trata de una etiqueta opcional de forma libre. No se transmite al proveedor. Puede proporcionar una descripción textual del parámetro.
  * **Tag**: el valor de la etiqueta, ya sea en formato decimal (p. ej., 12345) o hexadecimal con prefijo 0x (p. ej., 0x12ab). Las etiquetas pueden ir entre 0 y 65535. Solicite al proveedor de servicios SMPP las etiquetas compatibles.
  * **Value**: valor que se enviará en el parámetro opcional. Este es un campo personalizado.
  * **Formato**: codificación utilizada para el parámetro. Puede seleccionar cualquier codificación de texto compatible o los formatos binarios más comunes. Solicite al proveedor de servicios SMPP el formato requerido.
  * **Longitud máxima**: Número máximo de bytes para este parámetro. Esto se ignora para los campos binarios, ya que estos tienen un tamaño fijo.

* **[!UICONTROL Using binary formats for TLV]**

  Campaign admite el envío de TLV en formato binario. El binario se limita a enviar números.

  Dado que los campos personalizados siempre muestran texto, el campo personalizado debe contener una representación decimal del número (cualquier cadena es correcta, siempre que solo contenga dígitos). Los valores pueden estar firmados o no, el motor de personalización solo los convierte en la representación binaria correcta.

  Cuando se utilizan formatos binarios, los valores especiales &#39;&#39; (cadena vacía), &#39;null&#39; y &#39;undefined&#39; desactivan el campo completamente sin generar un error. En estos 3 casos especiales, la etiqueta no se pasa en absoluto. Esto permite pasar un TLV específico solo para algunos mensajes cuando se utiliza JavaScript cuidadosamente diseñado en el campo de personalización.

  >[!NOTE]
  >
  >Los formatos binarios siempre se codifican en forma de big endian.

