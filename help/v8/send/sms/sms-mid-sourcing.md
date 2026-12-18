---
title: SMS en una infraestructura intermediaria
description: Aprenda a configurar un envío SMS en una infraestructura intermediaria
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 10%
---
# SMS en una infraestructura intermediaria {#sms-mid}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear el operador de SMS, la cuenta externa de SMS y la cuenta externa de SMPP, y a configurar una plantilla de envío que haga referencia a la cuenta externa para optimizar el proceso de envío en una infraestructura intermediaria.

>[!ENDSHADEBOX]

El envío de envíos SMS con una infraestructura intermediaria requiere lo siguiente:

1. Un operador SMS en el servidor central. [Aprenda a crearlo aquí](#sms-operator-mid)
1. Una cuenta externa SMS en el servidor de marketing que utilizará el operador creado anteriormente. [Aprenda a crearlo aquí](#sms-external-account)
1. Una cuenta externa SMPP en el servidor intermediario, que especifica el modo de envío de canal y intermediario. [Aprenda a crearlo aquí](#smpp-external-account-mid)
1. Una plantilla de envíos que haga referencia a la cuenta externa para optimizar el proceso de envío. [Aprenda a crearlo aquí](#sms-delivery-template)

## Creación del operador SMS en el servidor intermediario {#sms-operator-mid}

En primer lugar, debe crear un operador SMS en el servidor intermediario, que utilizará la cuenta externa SMS en el servidor de marketing.

Para crear su operador SMS, siga los pasos a continuación:

1. En **[!UICONTROL Administration]** > **[!UICONTROL Access management]** > **[!UICONTROL Operators]**, haga clic en **[!UICONTROL New]** y rellene el formulario en la nueva ventana abierta.

   * **[!UICONTROL Name (login)]** y **[!UICONTROL Label]** son obligatorios.
   * La contraseña no es obligatoria, pero es muy recomendable por motivos de seguridad.

   Tenga en cuenta que el nombre (inicio de sesión) se utilizará más adelante para asignar un nombre a la cuenta externa de SMPP en el servidor intermediario.

   ![Nuevo formulario de operador de SMS en el servidor central con Nombre (inicio de sesión), Contraseña y Etiqueta y el botón Agregar para los derechos](assets/smsoperator_mid.png){zoomable="yes"}

1. En la parte **[!UICONTROL Groups and named rights]**, haga clic en el botón **[!UICONTROL Add]**.
En la nueva ventana abierta, elija **[!UICONTROL Named rights]** en la lista **[!UICONTROL Folder]** y seleccione **[!UICONTROL ADMINISTRATION]** en la lista derecha.

1. Haga clic en el botón **[!UICONTROL Ok]**.

   ![Cuadro de diálogo Agregar grupos o derechos asignados con el derecho asignado ADMINISTRACIÓN seleccionado](assets/smsoperator_rights.png){zoomable="yes"}

1. Haga clic en el botón **[!UICONTROL Save]** para finalizar la creación de su operador de SMS.

   ![Formulario de operador de SMS con derechos de ADMINISTRACIÓN agregados y el botón Guardar resaltado](assets/smsoperator_save.png){zoomable="yes"}

Ahora puede verlo en la lista de operadores.

![Lista de operadores que muestra el nuevo operador sms intermediario (smsOperator)](assets/smsoperator_list.png){zoomable="yes"}

## Creación de una cuenta externa SMS en el servidor de marketing {#sms-external-account}

En una infraestructura intermedia, debe crear una cuenta externa SMS en el servidor de marketing como se muestra a continuación

>[!IMPORTANT]
>
>El uso de la misma cuenta y contraseña para varias cuentas externas de SMS puede provocar conflictos y superposición entre las cuentas. Más información en [página de solución de problemas de SMS](smpp-connection.md#sms-troubleshooting).

1. En **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**, haga clic en el icono **[!UICONTROL New]**

   ![Lista de cuentas externas en Administración > Plataforma con el icono Nuevo resaltado](assets/sms_extaccount.png){zoomable="yes"}

1. Configure **[!UICONTROL Label]** y **[!UICONTROL Internal name]** de su cuenta externa. Defina el tipo de cuenta como **[!UICONTROL Routing]**, marque la casilla **[!UICONTROL Enabled]**, seleccione **[!UICONTROL Mobile (SMS)]** para el canal y **[!UICONTROL Mid-sourcing]** para el modo de envío.

   ![Pestaña General de cuenta externa: Tipo de enrutamiento, Habilitado, Canal móvil (SMS) y Modo de envío intermediario](assets/mid_smsextaccount.png){zoomable="yes"}

1. En la pestaña **[!UICONTROL Mid-sourcing]**, rellene el formulario con la URL del servidor intermediario y el operador SMS creado anteriormente en el servidor intermediario.

   Confirme la conexión haciendo clic en el botón **[!UICONTROL Test the connection]**.

   ![Pestaña intermediaria con dirección URL del servidor, cuenta de operador de SMS, contraseña y botón de prueba de conexión](assets/midtab_smsextaccount.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Save]**.

## Creación de una cuenta externa SMPP en el servidor intermediario {#smpp-external-account-mid}

>[!IMPORTANT]
>
>El uso de la misma cuenta y contraseña para varias cuentas externas de SMS puede provocar conflictos y superposición entre las cuentas. Consulte la [Página de solución de problemas de SMS](smpp-connection.md#sms-troubleshooting).

El objetivo ahora es establecer la cuenta externa SMPP en el servidor intermediario.

Para realizar esto, siga los pasos a continuación:

1. En **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]** del servidor intermediario, haga clic en el icono **[!UICONTROL New]**

1. Configure **[!UICONTROL Label]** y **[!UICONTROL Internal name]** de su cuenta externa.

   >[!WARNING]
   >
   >Al asignar un nombre interno, asegúrese de seguir la convención de nombres especificada: `SMS Operator Name_Internal Name of the Marketing SMS external account`.
   >

   Defina el tipo de cuenta como **[!UICONTROL Routing]**, marque la casilla **[!UICONTROL Enabled]**, seleccione **[!UICONTROL Mobile (SMS)]** para el canal y **[!UICONTROL Bulk delivery]** para el modo de envío.
   ![Pestaña General de la cuenta externa del servidor central: Tipo de enrutamiento, Habilitado, Canal móvil (SMS) y Modo de envío masivo](assets/mid_extaccount.png){zoomable="yes"}

1. En la ficha **[!UICONTROL Mobile]**, mantenga a **[!UICONTROL Extended generic SMPP]** en la lista desplegable **[!UICONTROL Connector]**.

   La casilla **[!UICONTROL Send messages through a dedicated process]** está marcada de manera predeterminada.

   ![Se ha marcado la pestaña móvil con el conector SMPP genérico extendido y ha marcado la opción Enviar mensajes mediante un proceso dedicado](assets/sms_extaccount_connector.png){zoomable="yes"}

   Para configurar la conexión, debe rellenar las pestañas de este formulario. Para obtener más información, [obtenga más información sobre la cuenta externa SMPP](smpp-external-account.md#smpp-connection-settings).

## Configuración de la plantilla de envíos {#sms-delivery-template}

Para facilitar la creación de su envío SMS, cree una plantilla de envíos SMS donde se haga referencia a toda la configuración.

En **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** en el servidor de marketing, haga clic con el botón derecho en la plantilla de entrega móvil existente y elija **[!UICONTROL Duplicate]**.

![Lista de plantillas de envío con Duplicate seleccionado en el menú contextual para la plantilla de SMS móvil](assets/sms_template_duplicate.png){zoomable="yes"}

Cambie **[!UICONTROL Label]** y **[!UICONTROL Internal name]** de la plantilla para reconocerlo fácilmente y haga clic en el botón **[!UICONTROL Properties]**.

![Plantilla de envío duplicada con campos Etiqueta y Nombre interno y el botón Propiedades resaltado](assets/sms_template_name.png){zoomable="yes"}

En la ficha **[!UICONTROL General]**, en **[!UICONTROL Routing]**, seleccione su cuenta externa SMPP.

![Pestaña General de propiedades de entrega con el campo Enrutamiento establecido en la cuenta externa SMPP](assets/mid_template.png){zoomable="yes"}

En la ficha **[!UICONTROL SMS]**, puede agregar parámetros opcionales a la plantilla.

![Pestaña SMS de propiedades de entrega con parámetros generales y parámetros SMPP opcionales (TLV)](assets/sms_template_properties.png){zoomable="yes"}

[Más información sobre esta configuración de ficha de SMS](sms-delivery-settings.md).
