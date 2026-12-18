---
product: campaign
title: Procesamiento de la bandeja de entrada en Campaign
description: Obtenga información sobre cómo capturar las representaciones de correo electrónico y ponerlas a disposición en un informe dedicado
feature: Inbox Rendering, Monitoring, Email Rendering
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a3294e70-ac96-4e51-865f-b969624528ce
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: 2317b1ea-6db4-58c7-851f-717a69c0f5c0
    internal-label: Inbox Rendering
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: aef0b685-fc31-54d4-b831-a87fdb9d69de
    internal-label: Email Rendering
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 79%
---
# Representación de la bandeja de entrada{#inbox-rendering}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar la renderización de la Bandeja de entrada, comprenda los tokens de Litmus y lea el informe de renderización de la Bandeja de entrada para que pueda comprobar que el mensaje se muestra de forma óptima en una gran variedad de clientes, correos web y dispositivos.

>[!ENDSHADEBOX]

## Acerca del procesamiento de la bandeja de entrada {#about-inbox-rendering}

Antes de pulsar el botón **Send**, asegúrese de que su mensaje se mostrará a los destinatarios de una forma óptima en una gran variedad de clientes, correos Web y dispositivos web.

Para permitir esto, Adobe Campaign aprovecha la solución de prueba de correo electrónico basada en Web [Litmus](https://litmus.com/email-testing){target="_blank"} para detectar las irregularidades y señalarlas en un informe dedicado. Esto le permite obtener una previsualización del mensaje enviado en los diferentes contextos en los que se puede recibir y comprobar la compatibilidad en las aplicaciones y los escritorios principales.

>[!CAUTION]
>La renderización de la bandeja de entrada no es compatible con [envíos recurrentes](../../automation/workflow/recurring-delivery.md).

Litmus es una aplicación de validación y previsualización de correo electrónico con numerosas funciones. Permite a los creadores de contenido de correo electrónico obtener una previsualización del contenido de sus mensajes en más de 70 procesadores de correo electrónico, como la bandeja de entrada de Gmail o el cliente de correo de Apple.

Los clientes móviles, de mensajería y de correo web disponibles para **Renderización de la bandeja de entrada** en Adobe Campaign se enumeran en el [sitio web de Litmus](https://litmus.com/email-testing){target="_blank"} (haga clic en **Ver todos los clientes de correo electrónico**).

>[!NOTE]
>
>No es necesario renderizar la bandeja de entrada para probar la personalización en los envíos. La personalización puede comprobarse con las herramientas de Adobe Campaign como **[!UICONTROL Preview]** y [Pruebas](preview-and-proof.md#send-proofs).

## Acerca de los tokens de Litmus {#about-litmus-tokens}

Ya que Litmus es un servicio de terceros, funciona con un modelo de crédito. Cada vez que un usuario usa las funciones de Litmus, se reduce su crédito.

En Adobe Campaign, el crédito corresponde al número de representaciones disponibles (conocidas como tokens).

>[!NOTE]
>
>El número de tokens de Litmus disponibles depende de la licencia adquirida en Campaign. Compruebe el acuerdo de licencia.

Cada vez que se utiliza la función **[!UICONTROL Inbox rendering]** en un envío, cada renderización generada reduce en uno los tokens disponibles.

>[!IMPORTANT]
>
>Los tokens corresponden a cada renderización individual y no al informe completo de renderización de la Bandeja de entrada, lo que significa que:
>
>* Cada vez que se genera el informe de renderización de la Bandeja de entrada, se resta un token por cada cliente de mensajería: uno para la renderización de Outlook 2000, uno para la renderización de Outlook 2010, uno para la renderización de Apple Mail 9, etc.
>* Para el mismo envío, si vuelve a generar la renderización de la bandeja de entrada, el número de tokens disponibles se reduce de nuevo según la cantidad de renderizaciones generadas.
>

El número de tokens restantes disponibles se muestra en el [Informe de renderizado de la bandeja de entrada](#inbox-rendering-report).

![Informe de resultados de procesamiento de la bandeja de entrada con el número de tokens utilizados del paquete mensual resaltado](assets/s_tn_inbox_rendering_tokens.png)

Normalmente, la función de renderización de la bandeja de entrada se utiliza para probar el marco HTML de un correo electrónico recién diseñado. Cada renderización requiere aproximadamente 70 tokens (dependiendo de la cantidad de entornos en los que se pruebe). Sin embargo, en algunos casos puede necesitar varios informes de renderización de la bandeja de entrada para probar al completo su envío. Por lo tanto, puede requerir más tokens para realizar varias comprobaciones.

## Acceso al informe de procesamiento de la bandeja de entrada {#accessing-the-inbox-rendering-report}

Una vez que haya creado su envío de correo electrónico y definido su contenido, así como la población de destino, siga los pasos a continuación.

Para obtener más información sobre cómo crear, diseñar y segmentar una entrega, consulte esta [página](defining-the-email-content.md).


1. En la barra superior del envío, haga clic en el botón **[!UICONTROL Inbox rendering]**.

1. Seleccione **[!UICONTROL Analyze]** para iniciar el proceso de captura.

   ![Botón de renderización de la Bandeja de entrada en la barra de herramientas de envío y el botón Analizar del cuadro de diálogo de renderización de la Bandeja de entrada](assets/s_tn_inbox_rendering_button.png)

   Se envía una prueba. Se puede acceder a las miniaturas de renderización de esa prueba unos minutos después de enviar los mensajes de correo electrónico. Para obtener más información sobre cómo enviar pruebas, consulte [Enviar pruebas](preview-and-proof.md#send-proofs).

1. Una vez enviada, la prueba aparece en la lista de envío. Haga doble clic en ella.

   ![Lista de envíos con la prueba del envío de correo electrónico seleccionado después de enviarlo](assets/s_tn_inbox_rendering_delivery_list.png)

1. Vaya a la pestaña **Inbox Rendering** de la prueba.

   ![Pestaña Inbox Rendering de la prueba, resaltada, con el resumen del informe y la sección móvil](assets/s_tn_inbox_rendering_tab.png)

   Se muestra el informe de renderización de la bandeja de entrada.

## Informe de procesamiento de la bandeja de entrada {#inbox-rendering-report}

Este informe muestra las renderizaciones de la bandeja de entrada tal y como aparecen al destinatario. Las renderizaciones pueden variar en función del modo en que el destinatario abra el envío de correo electrónico: en un navegador, en un dispositivo móvil o a través de una aplicación de correo electrónico.

La sección superior presenta la repartición del número de mensajes recibidos, no deseados (spam), no recibidos o pendientes de recepción a través de una representación gráfica codificada mediante colores.

![Gráfico circular de la bandeja de entrada, correo no deseado, no recibido y en espera de recepción, con No recibido y En espera oculto](assets/s_tn_inbox_rendering_summary.png){width="40%"}

Pase el puntero por encima del gráfico para ver los detalles de cada color. Haga clic en un elemento de la lista para ocultar o mostrar la categoría correspondiente en el gráfico.

El cuerpo del informe se divide en tres partes: **[!UICONTROL Mobile]**, **[!UICONTROL Desktop]** y **[!UICONTROL Webmails]**. Desplácese hacia abajo por el informe para mostrar todas las representaciones agrupadas en estas tres categorías.

![Sección de correos electrónicos del informe de procesamiento de la Bandeja de entrada con una tarjeta para cada combinación de correo web y explorador](assets/s_tn_inbox_rendering_report.png)

Para obtener los detalles de cada informe, haga clic en la tarjeta correspondiente. Se muestra la renderización del método de recepción seleccionado.

![Procesamiento detallado del correo electrónico en Gmail en Chrome, abierto desde su tarjeta en el informe](assets/s_tn_inbox_rendering_example.png)
