---
product: campaign
title: Presentación de ofertas a perfiles anónimos (interacción entrante)
description: Obtenga información sobre cómo presentar ofertas a perfiles anónimos
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: b7a04360-f8c6-4c69-9594-2b44d3f819b7
TQID: 'https://experienceleague.adobe.com/rl7SIcS-OkMmLnxvPiEfjs51xouGSSyLJV4in-vsoCE'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 57%
---
# Interacciones anónimas {#anonymous-interactions}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un entorno anónimo, identificar visitantes a partir del historial de su explorador y almacenar datos de visitantes no identificados para que pueda sugerir ofertas destinadas específicamente a este tipo de visitante.

>[!ENDSHADEBOX]

## Entorno para interacciones anónimas {#environment-for-anonymous-interactions}

De manera predeterminada, el módulo **Interaction** de Campaign viene con un entorno preconfigurado para dirigirse a la tabla de destinatarios integrada (ofertas identificadas). Si necesita dirigirse a otra tabla, a una tabla de visitante para ofertas anónimas o a una tabla de destinatarios personalizada, por ejemplo, debe utilizar el asistente de asignación de destino para crear el entorno. [Más información sobre los entornos](interaction-env.md).

Cuando se crea un entorno anónimo a través del asistente para la creación de asignaciones, la casilla **[!UICONTROL Environment dedicated to incoming anonymous interactions]** se marca automáticamente en la pestaña **[!UICONTROL General]** del entorno.

El **[!UICONTROL Targeting dimension]** se completa automáticamente. De manera predeterminada, se vincula a la tabla del visitante.

Aparece el campo **[!UICONTROL Visitor folder]**. Se completa automáticamente para vincular la carpeta **[!UICONTROL Visitors]**. Este campo permite elegir dónde almacenar los perfiles de visitantes.

![Entorno de oferta con entorno dedicado a interacciones anónimas entrantes seleccionadas y campos de carpeta de visitantes](assets/anonymous_environment_option.png)

>[!NOTE]
>
>Si se desea filtrar varios tipos de visitantes, por ejemplo, en el caso de ofertas anónimas presentadas para una o más marcas, se debe crear un entorno para cada marca y una carpeta de tipo **[!UICONTROL Visitors]** cada entorno.

## Catálogo de ofertas para interacciones anónimas {#offer-catalog-for-anonymous-interactions}

Al igual que las interacciones de salida, las interacciones entrantes se organizan en un catálogo de ofertas que consta de categorías y ofertas.

Para crear categorías y espacios, aplique el mismo proceso que para los visitantes identificados. Consulte [Crear una categoría de oferta](interaction-offer-catalog.md#creating-offer-categories) y [Crear un entorno de oferta](interaction-env.md#create-an-offer-environment).

## Visitantes anónimos {#anonymous-visitors}

Los visitantes anónimos pueden enviarse a un proceso de identificación de cookie cuando se conectan. Este reconocimiento implícito se basa en el historial del explorador del visitante.

Durante este paso, se realiza una comparación entre los datos que recuperan las cookies y los de la base de datos. En algunos casos, los visitantes se reconocen (y luego se identifican implícitamente); en otros casos, no se reconocen (y por lo tanto permanecen anónimos).

Para ejecutar este análisis para el espacio de ofertas, marque la opción **[!UICONTROL Implicitly identify the individual based on their browser history]**.

![Espacio de ofertas con la opción Identificar implícitamente al individuo según el historial del explorador seleccionado](assets/identification_anonymous_visitors.png)

## Procesamiento de visitantes anónimos sin identificar {#processing-unidentified-anonymous-visitors}

Tras el análisis, si un visitante anónimo no se identifica, se puede almacenar sus datos en un espacio determinado. Esto permite sugerir ofertas especialmente destinadas a este tipo de visitante, que coincide con las reglas especificadas de tipología.

Si no hay ningún elemento que permita identificar un contacto o si no se desea sugerir una oferta identificada a un contacto que pueda identificarse implícitamente, se puede optar por realizar una reserva en un entorno anónimo.

Para ello, marque la casilla de verificación **[!UICONTROL Fall back on an anonymous environment if no individuals were identified]** y, a continuación, especifique el entorno dedicado a estos visitantes no identificados en el **[!UICONTROL Linked anonymous space]** al especificar un espacio de ofertas.

![Espacio de ofertas con la opción Visita en el orden previsto en un entorno anónimo seleccionado y un campo Espacio anónimo vinculado](assets/anonymous_to_anonymous_environment.png)
