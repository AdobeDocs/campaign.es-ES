---
product: campaign
title: Personalización de la lista de emoticonos
description: Obtenga información sobre cómo personalizar la lista de emoticonos al utilizar Adobe Campaign
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '568'
ht-degree: 73%
---
# Personalización de la lista de emoticonos {#customize-emoticons}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo agregar un nuevo emoticono a la enumeración de la lista de emoticonos y elegir su orden de visualización para que pueda disponer de emoticonos adicionales en la ventana Insertar emoticono de los envíos.

>[!ENDSHADEBOX]

La lista de emoticonos que se muestra en la ventana emergente se rige por una enumeración que permite mostrar valores en una lista para restringir las opciones que el usuario tiene para un campo determinado.
El orden de lista de emoticonos se puede personalizar y también se pueden añadir otros emoticonos a la lista.

Tenga en cuenta que los emoticonos solo están disponibles para correo electrónico y notificaciones push. Consulte esta [sección](defining-the-email-content.md#inserting-emoticons) para obtener más información.


## Adición de un nuevo emoticono {#add-new-emoticon}

>[!CAUTION]
>
>La lista de emoticonos no puede mostrar más de 81 entradas.

1. Elija el nuevo emoticono que desee añadir desde esta [página](https://unicode.org/emoji/charts/full-emoji-list.html). Recuerde que debe ser compatible con las distintas plataformas, como el explorador y el sistema operativo.

1. En el **[!UICONTROL Explorer]**, seleccione **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Enumerations]** y haga clic en la enumeración predeterminada **[!UICONTROL Emoticon list]**.

   >[!NOTE]
   >
   >Solo un administrador de la consola de Adobe Campaign Classic puede administrar las enumeraciones predeterminadas.

   ![Explorador con administración, plataforma y enumeraciones seleccionadas y lista de emoticonos resaltada](assets/emoticon_1.png)

1. Haga clic en **[!UICONTROL Add]**.

1. Rellene los campos:

   * **[!UICONTROL U+]**: Código del nuevo emoticono. Puede encontrar la lista de los códigos de emoticonos en esta [página](https://unicode.org/emoji/charts/full-emoji-list.html).
     Para evitar problemas de compatibilidad, le recomendamos que elija emoticonos compatibles con los navegadores y con todos los sistemas operativos.

   * **[!UICONTROL Label]**: Etiqueta del nuevo emoticono.

   ![Cuadro de diálogo de valor de enumeración con los campos Código U+ y Etiqueta para un nuevo emoticono](assets/emoticon_5.png)

1. Haga clic en **[!UICONTROL Ok]** y luego en **[!UICONTROL Save]** cuando finalice la configuración.
El nuevo emoticono se coloca automáticamente en la tienda.

1. Para mostrarlo en la ventana **[!UICONTROL Insert emoticon]** de los envíos, seleccione el emoticono recién creado haciendo doble clic en él.

1. Elija en la lista desplegable **[!UICONTROL Display order]** el orden en que se va a mostrar el nuevo emoticono. Recuerde que al seleccionar un orden de visualización ya asignado, el emoticono existente se moverá automáticamente a la tienda.

   <br>En este ejemplo, elegimos el número de orden de visualización 61, lo que significa que si una entrada ya tenía este orden, automáticamente se mueve a la tienda y la nueva entrada ocupará su lugar en la enumeración.

   ![Cuadro de diálogo de valor de enumeración con código U+, etiqueta y campo de orden de visualización establecido en 61](assets/emoticon_2.png)

1. El nuevo emoticono se ha añadido a la enumeración predeterminada **[!UICONTROL Insert emoticon list]**. Puede cambiar su **[!UICONTROL Display order]** en cualquier momento o moverlo a la tienda si ya no lo necesita.

1. Para que los cambios se tengan en cuenta, desconéctese y vuelva a conectarse desde Adobe Campaign Classic. Si el nuevo emoticono aún no aparece en la ventana emergente **[!UICONTROL Insert emoticon]**, es posible que tenga que borrar la caché. Para ello, utilice el menú **[!UICONTROL File > Clear the local cache]**.

1. El nuevo emoticono ahora se encuentra en los envíos de la ventana emergente **[!UICONTROL Insert emoticon]** en la posición 61, que se configuró en los pasos anteriores. Para obtener más información sobre cómo usar emoticonos en los envíos, consulte esta [sección](defining-the-email-content.md#inserting-emoticons).

   ![Insertar ventana emergente de emoticono con el nuevo emoticono agregado en la última posición](assets/emoticon_4.png)

1. Si los siguientes emoticonos aparecen en la ventana emergente **[!UICONTROL Insert emoticon]**, significa que no se han configurado correctamente. Compruebe si el código **[!UICONTROL U+]** o **[!UICONTROL Display order]** es correcto en la **[!UICONTROL Emoticon list]**.

   ![Insertar ventana emergente de emoticonos con dos iconos rojos que marcan emoticonos configurados incorrectamente](assets/emoticon_6.png)
