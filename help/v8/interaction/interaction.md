---
title: 'Interacción de campaña: administración de ofertas'
description: Introducción a la Administración de ofertas
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4da3e69a-6230-4c94-a6f1-4e8c01e854ba
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VpyoAhpD-da4BUAXLJyUyaJBPMqoQ-PHNcZToe3QBlc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '1636'
ht-degree: 47%
---
# Administración de interacciones en tiempo real

Campaign viene con un módulo **Interaction** que te permite responder en tiempo real durante una interacción con un contacto determinado proponiendo una o varias ofertas específicas. Estas ofertas pueden ser mensajes de comunicación sencillos, ofertas especiales sobre uno o varios productos o un servicio.

Puede crear un catálogo de ofertas que interactúe con sus canales salientes (correo electrónico, correo directo, SMS) para seleccionar la mejor oferta y enviarla a un contacto en un contexto determinado. La selección de la mejor oferta para un destinatario se basa en **reglas de elegibilidad**. La selección de una oferta de entre un conjunto de ofertas relevantes se determina mediante reglas de prioridad. Las reglas de presentación de ofertas tienen en cuenta el historial del contacto y ayudan a evitar que reciban la misma oferta varias veces.

La interacción permite crear y gestionar un catálogo de ofertas y configurar las reglas de elegibilidad y los temas de la aplicación vinculados a ellas. Según el canal elegido, el contenido de la oferta puede personalizarse gracias a las diversas funciones de renderización. Finalmente, puede utilizar el módulo de simulación para calcular el impacto de la presentación de una oferta.

![Ciclo del motor de ofertas: acceso al motor, llamada al catálogo, selección y personalización, historial, presentación de ofertas](assets/interaction-cycle.png)

En primer lugar, se produce un contacto entre un cliente y una empresa a través de un canal de comunicación: puede ser un sitio web (interacción entrante), un correo electrónico, un SMS, una notificación push (interacciones salientes). [Más información](#interaction-types)

Este contacto llama al motor de oferta. (1)

Cuando se activa el motor de oferta, se seleccionan una o varias ofertas del catálogo de ofertas en función de la configuración del número de ofertas de la propuesta. (2)

A continuación, se aplican las reglas de idoneidad: las mejores ofertas se seleccionan en función de las reglas de idoneidad, las fechas de inicio y finalización de las ofertas, los datos de perfil y el comportamiento en tiempo real del cliente. (3)

El historial de propuestas de perfil se actualiza una vez realizada la selección, para evitar la duplicación de las ofertas presentadas. (4)

Finalmente, se propone la mejor oferta al objetivo. (5)

## Introducción a las ofertas

A continuación se enumeran los pasos clave para el inicio.

### Configurar su plataforma

Antes de empezar, como **Administrador** de Campaign, asegúrese de realizar las siguientes tareas en entornos de diseño:

1. Crear perfiles de usuario. [Más información](interaction-operators.md)
1. (Opcional) Cree un entorno de oferta para cada dimensión de segmentación. [Más información](interaction-env.md)
1. Cree reglas de tipología para cada entorno. [Más información](interaction-offer.md#offer-presentation)
1. Cree espacios de oferta para cada entorno y configure las funciones de renderización. [Más información](interaction-offer-spaces.md)
Si el espacio se define mediante un canal unitario en modo identificado, se deben especificar los parámetros avanzados para este espacio.

   >[!NOTE]
   >
   >Si el espacio está definido mediante un canal unitario en modo identificado, se deben especificar los parámetros avanzados para este espacio.

1. Configure el Motor de oferta para que las interacciones entrantes presenten y actualicen una o varias ofertas.

   Los distintos modos de integración se detallan en [Presentar una oferta (interacción entrante)](interaction-present-offers.md).

   >[!NOTE]
   >
   >Cuando se crea un espacio de oferta en el canal web entrante, se debe configurar el sitio web para que muestre esta oferta.
   >

### Creación y publicación del catálogo de ofertas {#managing-the-offer-catalog-}

Como **gestor de ofertas**, debe:

1. Cree categorías de oferta en entornos de diseño. [Más información](interaction-offer-catalog.md#creating-offer-categories)
1. Cree ofertas en entornos de diseño. [Más información](interaction-offer.md)
1. Apruebe y publique ofertas en uno o varios espacios para que estén disponibles en entornos interactivos para el administrador de envíos. [Más información](interaction-offer.md#approve-offers)

### Uso del catálogo de ofertas {#using-the-offer-catalog-}

Como **administrador de entregas**, debe:

1. Cree una campaña.
1. Hacer referencia a una oferta en la campaña o en la entrega. [Más información](interaction-send-offers.md).

## Glosario

Descubra los términos específicos de la oferta y las directrices relacionadas antes de empezar.

* **Environment**: define lo que incluye un catálogo de ofertas y los enlaces (espacios de oferta). Cree un entorno mediante la dimensión de segmentación. Hay dos tipos de entornos:

  * **Design environment**: entorno en el que se crean y/o se definen las reglas tipológicas (reglas que determinan las ofertas para presentarlas, o no, a una persona destinataria). En esta sección también se definen la lista de personas que reciben las ofertas y la lista de almacenamiento de todas ellas. El nodo **[!UICONTROL Design environment]** contiene subcarpetas del espacio de ofertas, filtros predefinidos y categorías de las ofertas. A cada **[!UICONTROL Design environment]**, le corresponde un **[!UICONTROL Live environment]** de solo lectura, generado a partir de este mismo **[!UICONTROL Design environment]**.
  * **Live environment**: entorno vinculado a **[!UICONTROL Design environment]**. Contiene ofertas de solo lectura cuyo contenido e idoneidad se han aprobado a través de la **[!UICONTROL Design environment]**. Están disponibles para mostrarse en un sitio web o insertarse en un mensaje.

* **Offer space**: carpeta que determina la ubicación donde se expone la oferta. Al definir un espacio, puede:
  * seleccione el canal
  * elija si se puede utilizar en modo unitario (de forma predeterminada: solo en modo por lotes)
  * crear el contenido de la oferta mediante funciones de renderización
  * especifique las ofertas que desea presentar

  Un espacio es una interfaz entre el canal y el motor de oferta.

  >[!CAUTION]
  >
  >Un espacio de oferta no es un canal de comunicación; coincide con una ubicación de exposición específica del canal. Por ejemplo, las ofertas expuestas en un sitio web pueden ocupar dos espacios en la misma página. En este caso, tiene dos espacios para el mismo canal.
  >
  >Los espacios deben definirse en las especificaciones y no deben modificarse durante el proyecto.

* **Offer catalog**: conjunto de ofertas definidas en Adobe Campaign que se puede seleccionar durante una interacción. El catálogo se organiza de forma jerárquica con cada nodo correspondiente a una categoría.
* **Category**: una carpeta relacionada con el catálogo de ofertas en un entorno, que organiza las ofertas según la naturaleza, la fecha de idoneidad y el tema de la aplicación. Una categoría puede contener subcategorías que heredan todas las características de la categoría principal. Las reglas de elegibilidad se pueden definir para una categoría a fin de compartirlas en varias ofertas.
* **Application themes**: las palabras clave definidas en la categoría permiten filtrar ofertas cuando se presentan en un canal entrante o saliente y restringen la selección de ofertas a una o dos categorías.

  >[!NOTE]
  >
  >Las categorías secundarias heredan los temas identificados en la categoría principal.

* **Reglas de elegibilidad**: restricciones aplicadas a un entorno, categoría u oferta relacionadas con el período de validez, el objetivo y el peso. Permiten garantizar que una oferta está en línea con el contacto de destino.

  En los entornos, las reglas de elegibilidad incluyen reglas de presentación aplicadas a las ofertas y a las personas objetivo.

  En las categorías, las reglas de idoneidad permiten: limitar la validez de la categoría en el tiempo, definir los temas de la aplicación y determinar las personas objetivo. También pueden recibir un peso multiplicador durante un tiempo determinado. Esto le permite compartir las reglas para las ofertas en otras categorías y simplificar así la administración.

  En las ofertas, las reglas de elegibilidad permiten limitar la validez de las ofertas en el tiempo y determinar las personas objetivo.

* **Arbitrage**: seleccionar ofertas para mostrar en un entorno (ofertas elegibles). El principio de arbitraje clasifica las ofertas por prioridad según los criterios definidos en las categorías, ofertas y ofertas de contexto.
* **Contact**: un contacto de una interacción entrante. Durante el procesamiento de visualización del motor, el contacto se asocia a una dimensión de segmentación. Hay dos tipos de contactos:

  * **[!UICONTROL Identified contact]**: un contacto que se ha identificado voluntariamente en el canal. En las interacciones de salida, el contacto se identifica automáticamente.
  * **[!UICONTROL Anonymous contact]**: contacto que no se ha suscrito voluntariamente a través del canal, pero que puede identificarse implícitamente mediante una cookie. Esta terminología solo se utiliza para interacciones entrantes.

    >[!NOTE]
    >
    >Los contactos no identificados y anónimos se atribuyen a la dimensión de segmentación del visitante.

* **Interacción saliente**: llame al motor de oferta desde una lista de contactos (utilizada para enviar correos electrónicos, correo directo, etc.). Se aplican las mismas reglas y procesos a cada contacto. Este tipo de interacción se procesa generalmente en modo por lotes.
* **Inbound interaction**: interacción después de una llamada entrante generada por la acción de un contacto en el canal. Este tipo de interacción se procesa generalmente en modo unitario.
* **Batch mode**: el modo por lotes permite seleccionar la mejor oferta para un conjunto de contactos. Las reglas de idoneidad/priorización se aplican a todos los contactos del conjunto. Este modo se aplica generalmente a las interacciones salientes.
* **Unitary mode**: se procesa un solo contacto cada vez. Este modo se aplica generalmente a interacciones entrantes y mensajes transaccionales.
* **Modo de identificación**: hace referencia al estado de un contacto:

  * **[!UICONTROL explicit]**: los contactos se identifican por su inicio de sesión en la interfaz del canal.
  * **[!UICONTROL implicit]**: los contactos se identifican mediante una cookie (permanente o por sesión). Puede procesarse como contacto anónimo o identificado.
  * **[!UICONTROL anonymous]**: no se pueden identificar los contactos.

* **Oferta elegible**: ofrece a las reuniones las restricciones definidas por adelantado que pueden ofrecerse de forma coherente a un objetivo.
* **Presentation rules**: reglas de tipología a las que se hace referencia en el entorno de la oferta, que le permiten excluir algunas ofertas tomando en cuenta el historial de propuestas.
* **Weight**: fórmulas que permiten calcular con precisión la relevancia de una oferta, para seleccionar la oferta más relevante. Los pesos se definen en las ofertas. Las ofertas elegibles se tienen en cuenta en orden de peso descendiente.
* **Rendering function**: función definida en el espacio de oferta para construir su representación de oferta basada en los atributos definidos en la oferta. Existen tres modos de función de renderización diferentes: HTML, XML y texto.
* **Offer proposition**: resultado de la acción que consiste en presentar una o varias ofertas a un contacto en un espacio determinado (titular de un sitio web, correo electrónico o SMS, por ejemplo). Este resultado se almacena en la tabla de ofertas propuestas. No obstante, no es obligatorio guardar las propuestas.
* **Simulation**: módulo que permite probar la presentación de las ofertas en los destinatarios objetivo antes de enviar las ofertas.
* **Preview**: previsualización de la oferta tal y como se muestra en su carpeta. Es accesible desde la ventana de configuración de la oferta o el perfil de contacto.
* **filtros predefinidos**: las reglas de filtrado predefinidas pueden tener en cuenta los parámetros de oferta (por ejemplo, un código de oferta). Se pueden reutilizar una vez creadas las ofertas.
* **Offer representation**: información utilizada por el canal para mostrar la oferta. La representación de la oferta puede crearse a partir de la función de procesamiento del espacio en el que la oferta se representa o se introduce directamente en la interfaz (por ejemplo, en el bloque HTML). Una oferta puede representarse por el espacio.
* **Changeover process**: un proceso activado en un entorno identificado, responsable de dirigir la llamada a un entorno anónimo si el contacto no se ha identificado explícitamente o está identificado de forma implícita.
