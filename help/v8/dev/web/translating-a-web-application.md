---
product: campaign
title: Traducción de una aplicación web
description: Traducción de una aplicación web
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: 82c5c610-8161-4686-aa79-1b690e763765
TQID: 'https://experienceleague.adobe.com/AVV-TybR3s6d68N7DS0TSKBN46-etor1Ezhlaah-MJs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 72%
---
# Traducción de una aplicación web{#translating-a-web-application}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a marcar bloques de HTML en DCE, recopilar las cadenas para traducir, y traducirlas y aprobarlas para que pueda previsualizar las traducciones seleccionando el idioma deseado.

>[!ENDSHADEBOX]

Puede traducir páginas de aplicaciones web creadas con el editor de contenido digital (DCE) de Adobe Campaign.

Si, en la opción **[!UICONTROL Localization]** de una aplicación web, selecciona al menos un idioma adicional en la pestaña **[!UICONTROL Properties]**, se muestra una nueva opción al añadir un bloque de contenido HTML en una página editada con DCE.

Esta opción le permite indicar si el contenido del bloque debe traducirse o no.

Las cadenas que desea traducir se recopilan del mismo modo que las otras cadenas de la aplicación web, a través de la pestaña **[!UICONTROL Translations]** de la aplicación. Para obtener más información, consulte [Traducir un formulario web](translating-a-web-form.md).

Para marcar las cadenas que se deben traducir:

1. Abra una página de contenido editada con DCE en una aplicación web.

   ![Editor de aplicaciones web con la actividad de página resaltada en los flujos Preloading, Page, Storage y End](assets/dce_translation_3.png)

1. Seleccione un bloque HTML.
1. En el bloque de parámetros de la derecha, la opción **[!UICONTROL Localization]** le permite marcar el contenido del bloque seleccionado. De forma predeterminada, solo se debe traducir el título de la página.

   ![Bloquear opciones con la sección de localización y su opción de traducción Sí/No resaltada](assets/dce_translation_1.png)

   >[!NOTE]
   >
   >Las cadenas no deben superar los 1023 caracteres.

   Hay tres casos específicos:

   * Cuando el bloque seleccionado contiene varias cadenas o bloques, se marca como una sola cadena que se debe traducir. A continuación, la cadena contiene el código HTML de los elementos de este bloque.
   * Cuando se desea marcar un bloque que contiene varias cadenas y al menos una de ellas está marcada, se muestra un mensaje de advertencia. A continuación, se puede eliminar la marca de la cadena aislada y añadir el bloque completo.

     ![Advertencia del cuadro de diálogo de confirmación de agrupación de que el bloque ya contiene 2 elementos por traducir](assets/dce_translation_4.png)

   * Si desea eliminar la marca de una cadena contenida en un bloque que ya está marcado, no se puede modificar directamente la opción de traducción de la cadena. Sin embargo, puede acceder al bloque que contiene la cadena para cambiarla.

     ![Advertencia de sección de localización de que el elemento ya está en un bloque para traducir, con un botón de bloque de Select](assets/dce_translation_2.png)

1. Cuando haya terminado de marcar las cadenas, vuelva a la aplicación web y seleccione la pestaña **[!UICONTROL Translations]**.
1. Seleccione **[!UICONTROL Collect the strings to translate]**. Las cadenas marcadas en el DCE se añaden a las cadenas de la aplicación web.

   >[!NOTE]
   >
   >Una vez que estén recopiladas las cadenas, estas no se quitan de la lista si se elimina la marca de traducción en el DCE. Esto le permite mantenerlos en la memoria de traducción.

1. Traducción y aprobación de las cadenas.

   Se pueden previsualizar las traducciones seleccionando el idioma deseado en la pestaña **[!UICONTROL Preview]** de la aplicación Web.
