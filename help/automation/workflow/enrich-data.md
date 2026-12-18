---
product: campaign
title: Enriquecimiento de datos
description: Descubra más información acerca de la actividad del flujo de trabajo Enriquecimiento
feature: Workflows, Enrichment Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3b3fa15f-b16e-42c8-a2e6-03350aee1903
TQID: 'https://experienceleague.adobe.com/QsJGsTwSeUjWCeXl8rWzlxFHdVl2HN29HA28matqZbs'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1101'
ht-degree: 55%
---
# Enriquecimiento de datos{#enriching-data}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a segmentar destinatarios, agregue su puntuación de competencia más alta con la actividad de enriquecimiento y divida los destinatarios por puntuación para que pueda realizar envíos personalizados según sus puntuaciones más altas.

>[!ENDSHADEBOX]

## Acerca del enriquecimiento de datos {#about-enriching-data}

Este caso de uso detalla posibles usos de la actividad **[!UICONTROL Enrichment]** en un flujo de trabajo de objetivo. Para obtener más información sobre el uso de la actividad **[!UICONTROL Enrichment]**, consulte: [Enriquecimiento](enrichment.md).

Un caso de uso sobre cómo enriquecer un envío de correo electrónico con fechas personalizadas también está disponible en [Enriquecimiento de correo electrónico con campos de fecha personalizados](email-enrichment-with-custom-date-fields.md).

Se envía una invitación a los contactos de la base de datos de marketing para que participen en una competición a través de una aplicación web. Los resultados de la competición se recuperan en la tabla **[!UICONTROL Competition results]**. Esta tabla está vinculada a la tabla de contacto (**[!UICONTROL Recipients]**). La tabla **[!UICONTROL Competition results]** contiene los siguientes campos:

* Nombre de la competición (@game)
* Número de prueba (@trial)
* Puntuación (@score)

La tabla ![Destinatarios vinculó 1-n a la tabla Resultados de la competición con los campos Nombre de la competición, Número de prueba y Puntuación.](assets/uc1_enrich_1.png)

Se puede vincular un contacto de la tabla **[!UICONTROL Recipients]** a varias líneas de la tabla **[!UICONTROL Competition results]**. La relación entre estas dos tablas es de tipo 1-n. A continuación, se muestra un ejemplo de los registros de resultados de un destinatario:

![Pestaña Competencias de un destinatario que enumera tres líneas de resultados de competición con nombre de competición, número de prueba y puntuación.](assets/uc1_enrich_2.png)

El objetivo de este caso de uso es realizar envíos personalizados a las personas que forman parte de la competición más reciente según sus puntuaciones más altas. El destinatario con la máxima puntuación obtiene el primer premio, el destinatario con la segunda puntuación más alta obtiene un premio de consolación y todos los demás obtienen un mensaje que les desea mejor suerte para la próxima.

Para configurar este caso de uso, se ha creado el siguiente flujo de trabajo de objetivo:

![Flujo de trabajo de segmentación: dos consultas alimentan una intersección y, a continuación, Enrichment y Split, lo que da lugar a tres actividades de entrega.](assets/uc1_enrich_3.png)

Para crear el flujo de trabajo, siga los siguientes pasos:

1. Se agregan dos actividades **[!UICONTROL Query]** y una actividad **[!UICONTROL Intersection]** para dirigirse a los nuevos suscriptores que acaban de ingresar en la competición.
1. La actividad **[!UICONTROL Enrichment]** se usa para agregar datos almacenados en la tabla **[!UICONTROL Competition results]**. El campo **[!UICONTROL Score]** en el que se desea realizar la personalización de la entrega se agrega a la tabla de trabajo del flujo de trabajo.
1. La actividad de tipo **[!UICONTROL Split]** se usa para crear subconjuntos de destinatarios basados en puntuaciones.
1. Para cada subconjunto, se agrega una actividad **[!UICONTROL Delivery]**.

## Paso 1: Direccionamiento {#step-1--targeting}

La primera consulta se utiliza para dirigirse a los destinatarios que se agregaron a la base de datos en los últimos seis meses.

![Actividad de consulta Suscriptores recientes con el filtro Fecha de creación (@created) el o después de MonthsAgo(-6).](assets/uc1_enrich_4.png)

La segunda consulta se utiliza para dirigirse a los destinatarios que participaron en la última competición.

Hay ![filtrado de actividad de consulta en los resultados de la competencia, como Nombre de la competencia igual al vínculo más débil.](assets/uc1_enrich_5.png)

A continuación, se agrega una actividad **[!UICONTROL Intersection]** para dirigirse a los destinatarios agregados a la base de datos en los últimos seis meses y que ingresaron en la última competición.

## Paso 2: Enriquecimiento {#step-2--enrichment}

En este ejemplo, aprenderá a personalizar las entregas según el campo **[!UICONTROL Score]** almacenado en la tabla **[!UICONTROL Competition results]**. Esta tabla tiene una relación de tipo 1-n con la tabla de destinatarios. La actividad **[!UICONTROL Enrichment]** se utiliza para agregar datos de una tabla vinculada al entorno de filtrado con la tabla de trabajo del flujo de trabajo.

1. En la pantalla de edición de la actividad de enriquecimiento, seleccione **[!UICONTROL Add data]**, luego **[!UICONTROL Data linked to the filtering dimension]**, y haga clic en **[!UICONTROL Next]**.

   ![Cuadro de diálogo de datos adicionales con la opción Datos vinculados a la dimensión de filtrado seleccionada y Siguiente resaltada.](assets/uc1_enrich_6.png)

1. A continuación, seleccione la opción **[!UICONTROL Data linked to the filtering dimension]**, seleccione la tabla **[!UICONTROL Competition results]**, y haga clic en **[!UICONTROL Next]**.

   ![Campos de Select para agregar pantalla con el vínculo Competition results seleccionado en Datos vinculados a la dimensión de filtrado.](assets/uc1_enrich_7.png)

1. Introduzca una ID y una etiqueta y, en el campo **[!UICONTROL Limit the line count]**, seleccione la opción **[!UICONTROL Data collected]**. En el campo **[!UICONTROL Lines to retrieve]**, seleccione “1” como valor. Para cada destinatario, la actividad de enriquecimiento añade una sola línea desde la tabla **[!UICONTROL Competition results]** a la tabla de trabajo del flujo de trabajo. Haga clic **[!UICONTROL Next]**.

   ![Pantalla de parámetros generales con datos recopilados establecida en Limitar el recuento de líneas y líneas que se recuperarán establecidas en 1.](assets/uc1_enrich_8.png)

1. En este ejemplo, se desea recuperar la puntuación más alta del destinatario, pero solo para la última competición. Para ello, agregue un filtro al campo **[!UICONTROL Competition name]** para excluir todas las líneas relacionadas con competiciones anteriores. Haga clic **[!UICONTROL Next]**.

   ![Filtro de pantalla con la condición Competition name (@game) igual a The débil link.](assets/uc1_enrich_9.png)

1. Vaya a la pantalla **[!UICONTROL Sort]** y haga clic en el botón **[!UICONTROL Add]**, seleccione el campo **[!UICONTROL Score]** y marque la casilla de la columna **[!UICONTROL descending]** para ordenar los elementos de los campos **[!UICONTROL Score]** en orden descendente. Para cada destinatario, la actividad de enriquecimiento añade una línea que coincide con la puntuación más alta para el último juego. Haga clic **[!UICONTROL Next]**.

   ![Ordene la pantalla donde se agrega el campo Puntuación con la opción Descendente activada para mantener la puntuación más alta.](assets/uc1_enrich_10.png)

1. En la ventana **[!UICONTROL Data to add]**, haga doble clic en el campo **[!UICONTROL Score]** Para cada destinatario, la actividad de enriquecimiento añade solamente el campo **[!UICONTROL Score]**. Haga clic **[!UICONTROL Finish]**.

   ![Datos para agregar pantalla con solo el campo Puntuación (@score) en las columnas de salida y el texto Fin resaltado.](assets/uc1_enrich_11.png)

Haga clic con el botón derecho del ratón en la transición entrante de la actividad de enriquecimiento y seleccione **[!UICONTROL Display the target]**. La tabla de trabajo contiene los siguientes datos:

![Ventana Ver población abierta con Mostrar el destino, con la clave principal y la dimensión de segmentación, sin puntuación.](assets/uc1_enrich_13.png)

El esquema vinculado es:

![La pestaña Esquema de la población entrante muestra solo la intersección con la clave principal y la dimensión de segmentación.](assets/uc1_enrich_15.png)

Realice nuevamente esta operación en la transición saliente de la actividad de enriquecimiento. Se puede ver que se han agregado los datos vinculados a las puntuaciones del destinatario. Se ha recuperado la mayor puntuación de cada destinatario.

![Ver la ventana de población después de que el enriquecimiento enumere una columna Puntuación con la puntuación más alta para cada destinatario.](assets/uc1_enrich_12.png)

El esquema coincidente también se ha enriquecido.

![Pestaña Esquema de la población enriquecida que muestra los resultados de la competición con el campo Puntuación agregado.](assets/uc1_enrich_14.png)

## Paso 3: División y envío {#step-3--split-and-delivery}

Para ordenar los destinatarios según sus puntuaciones, se agrega una actividad **[!UICONTROL Split]** después del enriquecimiento.

![Divide la actividad con tres transiciones salientes a las actividades de entrega en el primer, segundo y vuelve a intentarlo.](assets/uc1_enrich_18.png)

1. Se ha definido un primer subconjunto (**Winner**) para incluir el destinatario con la máxima puntuación. Para ello, defina una limitación del número de registros, aplique una ordenación descendente a la puntuación y limite el número de registros a 1.

   ![El ganador del subconjunto dividido se limita a un registro, ordenado por puntuación (datos adicionales/resultados de la competición) en orden descendente.](assets/uc1_enrich_16.png)

1. El segundo subconjunto (**Second place**) incluye el destinatario con la segunda puntuación más alta. La configuración es la misma que para el primer subconjunto.

   ![Dividir subconjunto Segundo lugar configurado como Ganador: ordenado por puntuación descendente, limitado a 1.](assets/uc1_enrich_17.png)

1. El tercer subconjunto (**losers**) contiene todos los demás destinatarios. Vaya a la pestaña **[!UICONTROL General]** y marque la casilla **[!UICONTROL Generate complement]** para dirigirse a todos los destinatarios que no alcancen las dos puntuaciones más altas.

   ![Dividir ficha General con Generar complemento activado y el complemento etiquetado como Perdedores.](assets/uc1_enrich_19.png)

1. Agregue una actividad **[!UICONTROL Delivery]** para cada subconjunto mediante una plantilla de envío diferente para cada uno.

   ![Primer lugar de actividad de envío creado a partir de la primera entrega de la plantilla (DM41).](assets/uc1_enrich_20.png)
