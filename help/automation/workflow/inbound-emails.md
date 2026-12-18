---
product: campaign
title: Correos electrónicos entrantes
description: Descubra más información sobre la actividad del flujo de trabajo Correos electrónicos entrantes
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 81%
---
# Correos electrónicos entrantes{#inbound-emails}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo escribir los parámetros del servidor POP3, crear secuencias de comandos del procesamiento de cada mensaje y establecer una programación y caducidad para que pueda descargar y procesar mensajes de correo electrónico de un servidor de correo POP3.

>[!ENDSHADEBOX]

La actividad **Inbound emails** permite descargar y procesar correos electrónicos desde un servidor de correo POP3.

![Cuadro de diálogo de actividad de correos electrónicos entrantes con el servidor POP3, los campos Cuenta externa y Script](assets/email_rec_edit_1.png)

La primera pestaña de la actividad **Inbound Emails** permite introducir los parámetros del servidor POP3 e introducir la secuencia de comandos que se ejecutará al recibir cada mensaje. La segunda pestaña permite asignar una programación a la actividad y la tercera define las condiciones de caducidad de la actividad.

1. **[!UICONTROL Inbound Emails]**

   * **[!UICONTROL Use an external account]**

     Cuando esta opción está activada, se puede seleccionar una cuenta POP3 externa en lugar de introducir los parámetros de conexión. El campo **[!UICONTROL External account]** especifica la cuenta POP3 externa que se utilizará para conectar con el servicio de correo electrónico. Este campo solo está visible si está habilitada la opción “Usar una cuenta externa”.

     Si no se selecciona esta opción, se deberán especificar los siguientes parámetros:

     ![Sección de servidor POP3 con los campos Servidor POP3, Cuenta POP3, Contraseña y Puerto](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3 server]**

       Nombre del servidor POP3.

     * **[!UICONTROL POP3 account]**

       Nombre del usuario.

     * **[!UICONTROL Password]**

       Contraseña de la cuenta de usuario.

     * **[!UICONTROL Port]**

       Número de puerto de conexión POP3. El puerto predeterminado es 110.

   * **[!UICONTROL Stop as soon as email is processed]**

     Esta opción le permite procesar los correos electrónicos uno por uno. La actividad activa su transición una sola vez y luego finaliza el procesamiento, dejando los mensajes sin procesar en el servidor.

1. **[!UICONTROL Script]**

   La secuencia de comandos permite procesar el mensaje y realizar varias operaciones que dependen del contenido del mensaje. La secuencia de comandos se ejecuta para cada mensaje y se puede determinar la operación a realizar (dejar o eliminar el mensaje) y la activación de la transición saliente.

   El código de retorno debe tener uno de los valores siguientes:

   * 1 - Elimina el mensaje del servidor y activa la transición saliente.
   * 2 - Deja el mensaje en el servidor y activa la transición saliente.
   * 3 - Elimina el mensaje del servidor.
   * 4 - Deja el mensaje en el servidor.

   Se puede acceder al contenido del mensaje desde la variable global **[!UICONTROL mailMessage]**.

1. **[!UICONTROL Schedule]**

   Para definir una programación para la actividad, haga clic en la pestaña **[!UICONTROL Scheduling]** y verifique **[!UICONTROL Plan execution]**. Haga clic en el botón **[!UICONTROL Change]** para configurar la programación.

   La configuración de programación es la misma que para la actividad de programación. Consulte [Programador](scheduler.md).

1. **[!UICONTROL Expiration]**

   Puede definir los retrasos de caducidad a través de la pestaña **[!UICONTROL Expiration]**

   ![Pestaña Caducidad de correos electrónicos entrantes con la lista de tipo Caducidad que muestra las opciones de retraso y caducidad](assets/email_rec_edit_3.png)

   La configuración es la misma que para la actividad de programación. Consulte [Caducidad](define-approvals.md).
