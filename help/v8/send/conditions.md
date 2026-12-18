---
title: Contenido condicional
description: Aprenda a crear contenido condicional
feature: Personalization
version: Campaign v8, Campaign Classic v7
role: User
level: Beginner
exl-id: bcbf3101-d43c-4ed3-ab02-a9936ec55b71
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 44%
---
# Creación de contenido condicional{#conditional-content}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear contenido condicional con expresiones if, else y else if y a crear un correo electrónico multilingüe para poder crear una personalización avanzada.

>[!ENDSHADEBOX]

Al configurar los campos de contenido condicionados, puede crear una personalización avanzada. Los bloques de texto o las imágenes completas se sustituyen cuando se cumple una condición concreta.


## Uso de condiciones en un correo electrónico {#conditions-in-an-email}

En el siguiente ejemplo, aprenda a crear un mensaje personalizado de forma dinámica según la ciudad y los intereses del destinatario.

* Cambiar el mensaje según la ciudad del destinatario,
* Personalice el contenido de la oferta según los intereses del destinatario.

Para crear contenido condicional según el valor de un campo, aplique los pasos siguientes:

1. Abra una entrega existente o cree un nuevo envío de correo electrónico.
1. En el editor de contenido de correo electrónico, haga clic en el icono de personalización y seleccione **[!UICONTROL Conditional content > If]**.

   ![Insertar una condición](assets/condition-insert.png)

   Los elementos de personalización se insertan en el cuerpo del mensaje. Ahora debe configurarlos.

1. Rellene los parámetros de la expresión **if**.

   * Select el primer elemento de la expresión, **`<FIELD>`**, y haga clic en el icono de personalización para reemplazarlo por el campo de prueba.
   * Reemplace **`<VALUE>`** por el valor del campo para el que se debe cumplir la condición. Este valor debe estar entre comillas.
   * Especifique el contenido que desea que se inserte cuando se cumpla la condición. Puede ser un texto, una imagen, un formulario, un vínculo de hipertexto, etc.

   ![Condición en un correo electrónico](assets/condition-in-email.png)

1. Haga clic en la ficha **[!UICONTROL Preview]** para ver el contenido del mensaje según el destinatario de la entrega. Select es un destinatario para el cual la condición es verdadera para comprobar el contenido. A continuación, seleccione otro destinatario para el cual sea falso y vuelva a comprobarlo.

Se pueden añadir otros casos y definir contenido diferente según los valores de uno o varios campos. Para ello, utilice **[!UICONTROL Conditional content > Else]** y **[!UICONTROL Conditional content > Else if]**. Estas expresiones se configuran del mismo modo que la expresión **if**.

>[!CAUTION]
>
>Los caracteres **%> &lt;%** deben eliminarse después de agregar las condiciones **Else** y **Else if**.


## Caso de uso: Creación de un correo electrónico multilingüe {#creating-multilingual-email}

En el siguiente ejemplo, aprenda a crear un correo electrónico multilingüe. El contenido se muestra en un idioma o en otro según el idioma preferido del destinatario.

1. Cree un correo electrónico y seleccione la población objetivo. En este ejemplo, la condición para mostrar una versión o la otra se basa en el valor **Language** del perfil del destinatario. Estos valores se han establecido en **EN**, **FR**, **ES**.
1. En el contenido HTML del correo electrónico, haga clic en la pestaña **[!UICONTROL Source]** y pegue el código siguiente:

   ```html
   <% if (language == "EN" ) { %>
   <DIV id=en-version>Hello <%= recipient.firstName %>,</DIV>
   <DIV>Discover your new offers!</DIV>
   <DIV><a href="https://www.adobe.com/products/en">www.adobe.com/products/en</A></FONT></DIV><%
    } %>
   <% if (language == "FR" ) { %>
   <DIV id=fr-version>Bonjour <%= recipient.firstName %>,</DIV>
   <DIV>Découvrez nos nouvelles offres !</DIV>
   <DIV><a href="https://www.adobe.com/products/fr">www.adobe.com/products/fr</A></DIV><%
    } %>
    <% if (language == "ES" ) { %>
   <DIV id=es-version><FONT face=Arial>
   <DIV>Olà <%= recipient.firstName %>,</DIV>
   <DIV>Descubra nuestros nuevas ofertas !</DIV>
   <DIV><a href="https://www.adobe.com/products/es">www.adobe.com/products/es</A></DIV>
   <% } %>
   ```

1. Pruebe el contenido de los correos electrónicos en la pestaña **[!UICONTROL Preview]** seleccionando destinatarios con diferentes idiomas preferidos.

   >[!NOTE]
   >
   >Como no se ha definido ninguna versión alternativa en el contenido del correo electrónico, asegúrese de filtrar la población de destinatarios antes de enviar el correo electrónico.

## Tutorial en vídeo {#conditionnal-content-video}

Aprenda a añadir contenido condicional a un envío con el ejemplo de una newsletter multilingüe.

>[!VIDEO](https://video.tv.adobe.com/v/3446714?captions=spa&quality=12)
