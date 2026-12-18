---
product: campaign
title: 'Ejemplo de uso: Visualización del informe de las respuestas a una encuesta online'
description: 'Ejemplo de uso: Visualización del informe de las respuestas a una encuesta online'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 62%
---
# Caso de uso: visualización del informe con las respuestas a una encuesta en línea{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un flujo de trabajo que recopile respuestas de encuestas en una lista, a crear un cubo a partir de la lista y a crear un informe con una tabla dinámica para poder ver el desglose de las respuestas.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Las encuestas no están disponibles para [implementaciones de FDAC de Campaign](../../architecture/enterprise-deployment.md).



Las respuestas a las encuestas de Adobe Campaign se pueden recopilar y analizar mediante informes dedicados.

En el siguiente ejemplo, deseamos recopilar respuestas a una encuesta en línea y mostrarlas en una tabla dinámica.

Siga estos pasos:

1. Creación de un flujo de trabajo para recuperar respuestas a la encuesta y almacenarlas en una lista.
1. Creación de un cubo con los datos de la lista.
1. Creación de un informe con la tabla dinámica y visualización del desglose de las respuestas.

Antes de comenzar este ejemplo de uso, debe tener acceso a una encuesta y a un conjunto de respuestas que pueda analizar.

>[!NOTE]
>
>Este ejemplo de uso solo puede implementarse si se ha adquirido la opción **Survey Manager.** Compruebe el acuerdo de licencia.

## Paso 1: Creación de la recopilación de datos y el flujo de trabajo de almacenamiento {#step-1---creating-the-data-collection-and-storage-workflow}

Para recopilar las respuestas a la encuesta, realice los pasos siguientes:

1. Cree un flujo de trabajo y añada una actividad **[!UICONTROL Answers to a survey]**. Para obtener más información sobre esta actividad, consulte [Uso de los datos recopilados](publish-track-and-use-collected-data.md#using-the-collected-data).
1. Edite la actividad y seleccione la encuesta cuyas respuestas desee analizar.
1. Habilite la opción **[!UICONTROL Select all the answer data]** para recopilar toda la información.

   ![Actividad de respuestas de encuesta en el flujo de trabajo de Encuesta en línea con una encuesta seleccionada y todos los datos de respuestas de Select habilitados.](assets/reporting_usecase_1_01.png)

1. Select muestra las columnas que desea extraer (en este caso, seleccione todos los campos archivados). Son los campos que contienen las respuestas.

   ![Cuadro de diálogo de columnas adicionales de Select para elegir los campos archivados que se agregarán a las columnas de salida.](assets/reporting_usecase_1_02.png)

1. Una vez configurado el cuadro de recopilación de respuestas, añada una actividad de tipo **[!UICONTROL List update]** para guardar los datos.

   ![Flujo de trabajo con una actividad Survey responses vinculada por una transición Result a una actividad List update.](assets/reporting_usecase_1_04.png)

   En esta actividad, especifique la lista que desea actualizar y desmarque la opción **[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]**: las respuestas se añaden a la tabla existente. Esta opción permite hacer referencia a la lista en un cubo. El esquema vinculado a la lista no se regenera para cada actualización, lo que garantiza la integridad del cubo que utiliza esta lista.

   ![Cuadro de diálogo de actualización de lista con la opción Purgar y reutilizar la lista si existe desactivada para que se agreguen las respuestas a la lista.](assets/reporting_usecase_1_03.png)

1. Inicie el flujo de trabajo para confirmar su configuración.

   ![Diagrama del flujo de trabajo de encuestas en línea con respuestas de encuestas conectadas a la actualización de lista, listo para iniciarse.](assets/reporting_usecase_1_05.png)

   La lista especificada se crea e incluye el esquema de las respuestas a la encuesta.

1. Añada un planificador para automatizar la recopilación diaria de respuestas y la actualización de la lista.

   Las actividades **[!UICONTROL List update]** y **[!UICONTROL Scheduler]** se detallan en .

## Paso 2: Creación del cubo, sus medidas y sus indicadores {#step-2---creating-the-cube--its-measures-and-its-indicators}

Después, puede crear el cubo y configurar sus medidas: se utilizan para crear los indicadores que se van a mostrar en el informe. Para obtener más información sobre la creación y configuración de los cubos, consulte [Introducción a los cubos](../../reporting/gs-cubes.md).

En este ejemplo, el cubo se basa en los datos de la lista suministrados por el flujo de trabajo creado anteriormente.

![Cubo de diálogo Responde Encuesta en línea con Utilizar una lista seleccionada y la lista de REPRESENTANTES WEB como lista de hechos.](assets/reporting_usecase_2_01.png)

Defina las dimensiones y las medidas que desea mostrar en el informe. Aquí queremos mostrar la fecha del contrato y el país del encuestado.

![Pestaña Dimensiones de cubo con país y departamento y Pestaña Medidas con respuesta, contrato de 2016 y contrato de 2017.](assets/reporting_usecase_2_02.png)

La pestaña **[!UICONTROL Preview]** permite controlar la renderización del informe.

## Paso 3: Creación del informe y configuración del diseño de datos dentro de la tabla {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

Después, se puede crear un informe basado en este cubo y procesar los datos y la información.

![Creando una nueva página de informe con la plantilla de cubo Encuesta en línea de respuestas seleccionada y el botón Crear.](assets/reporting_usecase_3_01.png)

Adapte la información para que se muestre según sus necesidades.

![Tabla de informes de encuestas en línea de los recuentos de contratos de 2016 y 2017 por país, con la dimensión País en las filas.](assets/reporting_usecase_3_02.png)
