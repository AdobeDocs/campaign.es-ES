---
title: Análisis de envíos
description: Aprenda a preparar y comprobar su envío
feature: Personalization
role: User
level: Beginner
exl-id: 1526048d-9f02-4853-948f-8fb618670dbd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/A1EyDmVc2Y7okJFeFT7lsckZm8-IFDD-XFIqpb-Q7v8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 46%
---
# Análisis de envíos {#analyze-delivery}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a iniciar el análisis de envío, leer sus resultados y configurar la configuración del análisis y los modos de aprobación para que pueda iniciar o cancelar el análisis sin riesgos.

>[!ENDSHADEBOX]

El análisis es el paso de preparación del envío. Se puede iniciar una vez que la audiencia de destino esté definida y el contenido del mensaje esté listo y probado. Durante el análisis de la entrega, la población objetivo se calcula y se prepara el contenido de la entrega. Una vez finalizada, la entrega está listo para realizarse.

## Inicio del análisis {#start-the-analysis}

Para preparar la entrega, asegúrese de que se han definido el contenido y el objetivo de la entrega y siga los pasos a continuación:

1. En las ventanas de envío, haga clic en el botón **[!UICONTROL Send]**.
1. Select **[!UICONTROL Deliver as soon as possible]** para realizar el cálculo de audiencia y la preparación de contenido para un envío inmediato. También puede posponer la entrega a una fecha posterior u obtener una estimación de la población sin preparar el contenido.

   ![Enviar al cuadro de diálogo de destino de envío principal con la opción Enviar lo antes posible seleccionada, además del botón Analizar](assets/delivery-analysis-start.png)

1. Haga clic en **[!UICONTROL Analyze]** para iniciar el análisis manualmente. La barra de progreso muestra el progreso del análisis.

   Se aplica un conjunto de reglas de comprobación durante el análisis de envío. Estas reglas se definen en una **tipología**, que se selecciona en la pestaña **[!UICONTROL Typology]** de las propiedades de entrega. Obtenga más información acerca de las tipologías en [Introducción a las tipologías de campaña](../../automation/campaign-opt/campaign-typologies.md).

   De forma predeterminada, en el caso de los correos electrónicos, el análisis cubre los siguientes puntos:

   * Aprobación del objeto
   * Aprobación de las URL e imágenes
   * Aprobación de las etiquetas de URL
   * Aprobación del vínculo de baja
   * Comprobación del tamaño de las pruebas
   * Comprobación del periodo de validez
   * Comprobación de la programación de las olas


1. Puede detener el análisis en cualquier momento haciendo clic en el botón **[!UICONTROL Stop]**.

   No se envían mensajes durante la fase de preparación. Por lo tanto, puede iniciar o cancelar el análisis sin riesgos.

   >[!IMPORTANT]
   >
   >Al ejecutarse, el análisis detiene el envío (o prueba). Cualquier modificación al envío (o la prueba) debe ir seguida de otro análisis antes de ser válida.

   Cuando termina el análisis, la sección superior de la ventana indica si la preparación del envío ha finalizado o si se ha producido algún error. Se muestran todos los pasos, advertencias y errores de validación. Los iconos de color muestran el tipo de mensaje:

   * Un icono azul indica un mensaje informativo.
   * El icono amarillo indica un error de procesamiento no crítico.
   * Un icono rojo indica un error crítico que impide realizar el envío.

   ![Resultados del análisis: preparación completa, 22 mensajes para enviar, registro con una advertencia y el botón Confirmar envío](assets/delivery-analysis-results.png){width="800"}

1. Haga clic en **[!UICONTROL Close]** para corregir los errores. Después de realizar los cambios, reinicie el análisis haciendo clic en **[!UICONTROL Analyze]**.

   >[!NOTE]
   >
   >Haga clic en el vínculo **[!UICONTROL Change the main delivery target]** si el número de mensajes que va a enviar no coincide con sus expectativas. Esta opción permite cambiar la definición de la población objetivo y reiniciar el análisis.
   >

1. Después de comprobar el resultado del análisis, haga clic en **[!UICONTROL Confirm delivery]** para enviar el mensaje al destinatario principal.


## Configuración del análisis {#analysis-settings}

Vaya a la pestaña **[!UICONTROL Analysis]** de las propiedades de entrega para definir la configuración de la preparación del mensaje durante la fase de análisis.

![Pestaña Análisis de propiedades de entrega con opciones de código y etiqueta, modo de aprobación establecido en Manual y configuración de FDAC](assets/delivery-properties-analysis-tab.png){width="800"}

Esta pestaña proporciona acceso a las siguientes opciones:

* **[!UICONTROL Label and code of the delivery]**: las opciones de esta sección se utilizan para calcular los valores de estos campos durante la fase de análisis de envío. El campo **[!UICONTROL Compute the execution folder during the delivery analysis]** calcula el nombre de la carpeta que debe contener esta acción de entrega durante la fase de análisis.

* **[!UICONTROL Approval mode]**: este campo permite definir el envío manual o automático una vez finalizado el análisis.

  Si se generan advertencias durante el análisis (por ejemplo, si se acentúan ciertos caracteres en el asunto de la entrega, etc.), puede configurar la entrega para definir si se debe ejecutar o no. De forma predeterminada, el usuario debe confirmar la entrega de los mensajes al final de la fase de análisis: esta es la validación **manual**.

  Seleccione otro modo de aprobación en la lista desplegable del campo apropiado.

  Están disponibles los siguientes modos de aprobación:

  * **[!UICONTROL Manual]**: al final de la fase de análisis, el usuario debe confirmar la entrega para iniciarlo. Para ello, haga clic en el botón **[!UICONTROL Start]** para iniciar la entrega.
  * **[!UICONTROL Semi-automatic]**: la entrega comienza automáticamente si la fase de análisis no genera mensajes de advertencia.
  * **[!UICONTROL Automatic]**: la entrega comienza automáticamente al final de la fase de análisis, independientemente de su resultado.

* **[!UICONTROL Start job in a detached process]**: esta opción le permite iniciar el análisis de envío en un proceso independiente. La función de análisis utiliza el proceso del servidor de aplicaciones de Adobe Campaign (web nlserver) de forma predeterminada. Al seleccionar esta opción, se asegura de que el análisis se complete incluso en caso de que falle el servidor de aplicaciones.
* **[!UICONTROL Log SQL queries generated during the analysis in the journal]**: esta opción agrega los registros de consulta SQL al diario de envío durante la fase de análisis.
* **[!UICONTROL Ignore personalization scripts during sending]**: esta opción le permite evitar la interpretación de las directivas de JavaScript que se encuentran en el contenido de HTML. Se visualizan tal y como están en los contenidos enviados. Estas directivas se introducen con la etiqueta `<%=`.
