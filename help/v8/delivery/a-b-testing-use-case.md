---
product: campaign
title: Caso de uso de pruebas AB
description: Obtenga información sobre cómo realizar pruebas A/B mediante un caso de uso dedicado
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4eb139a0-5342-4084-9f6d-d736e05bf1c6
TQID: 'https://experienceleague.adobe.com/rYG71DezWYLaFpxjPKrnCEQJgyDVjFfopNsr6aWtQ1w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '300'
ht-degree: 86%
---
# Pruebas AB: pruebas A/B en este caso de uso {#ab-testing-use-case}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a comparar dos contenidos de envíos de correo electrónico con un flujo de trabajo de objetivos y una espera de 5 días para que pueda enviar el contenido con la puntuación más alta a la población no utilizada como grupo de prueba.

>[!ENDSHADEBOX]

En este caso de uso, se desea comparar dos contenidos de entrega por correo electrónico a través de un flujo de trabajo de objetivo. El mensaje y el texto son idénticos en ambos envíos: solo cambia el diseño.

La población objetivo se divide en tres: dos grupos de prueba y la población restante. Se envía una versión diferente a cada grupo de prueba.

Después del envío, se configura un periodo de espera de 5 días antes de recoger los resultados de las mejores tasas de apertura. El contenido del envío con la puntuación más alta se recupera mediante una secuencia de comandos y se envía a la población no utilizada como grupo de prueba.

Tenga en cuenta que los criterios que determinan cuál entrega es el mejor se pueden alterar para satisfacer las necesidades. Puede ser la tasa de apertura, la tasa de clics, la tasa de suscripción, la reactividad, etc.

Además, la prueba detallada en este caso de uso implica solo dos envíos, pero se pueden probar tantas versiones como sea necesario. Simplemente, agregue actividades al flujo de trabajo.

Los pasos principales para realizar este caso de uso son los siguientes:

* [Paso 1: Creación de un flujo de trabajo de direccionamiento](a-b-testing-uc-targeting-workflow.md)
* [Paso 2: Configuración de muestras de población](a-b-testing-uc-population-samples.md)
* [Paso 3: Creación de dos plantillas de entrega](a-b-testing-uc-delivery-templates.md)
* [Paso 4: Configuración de los envíos en el flujo de trabajo](a-b-testing-uc-configuring-deliveries.md)
* [Paso 5: Creación de la secuencia de comando](a-b-testing-uc-script.md)
* [Paso 6: Definición de la entrega final](a-b-testing-uc-final-delivery.md)
* [Paso 7: Inicio del flujo de trabajo](a-b-testing-uc-start-workflow.md)
* [Paso 8: Análisis del resultado](a-b-testing-uc-analyzing.md)

**Temas relacionados:**

* [Introducción a las pruebas A/B](get-started-a-b-testing.md)
* [Configuración de las pruebas A/B](configuring-a-b-testing.md)
