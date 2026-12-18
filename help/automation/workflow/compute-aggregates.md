---
product: campaign
title: Realizar cálculo agregado
description: Aprenda a realizar computación agregada en consultas.
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '317'
ht-degree: 70%
---
# Realizar cálculo agregado {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir un recuento y una agrupación en los datos que desea extraer, filtrar los datos según una condición y previsualizar los resultados para poder contar los destinatarios según un campo como el sexo.

>[!ENDSHADEBOX]

En este ejemplo, se desea contar el número de destinatarios que residen en Londres, según el género.

* ¿Qué tabla se debe seleccionar?

  La tabla de destinatario (**nms:recipient**)

* ¿Qué campos se deben seleccionar en la columna de salida?

  Clave principal (con recuento) y Género.

* ¿En qué condiciones se basa la información?

  Se basa en los destinatarios que residen en Londres.

Para crear este ejemplo, aplique los pasos siguientes:

1. En **[!UICONTROL Data to extract]**, defina un recuento para la clave principal (como se muestra en el ejemplo anterior). Añada el campo **[!UICONTROL Gender]** en la columna de salida. Marque la opción **[!UICONTROL Group]** en la columna **[!UICONTROL Gender]**. De este modo, los destinatarios se agrupan por género.

   ![Datos que se extraerán con las columnas count(primary key) y Gender y Grupo establecido en Yes para Gender.](assets/query_editor_nveau_27.png)

1. En la ventana **[!UICONTROL Sorting]**, haga clic en **[!UICONTROL Next]**: no es necesario realizar una ordenación aquí.
1. Configure el filtrado de datos. En este caso, se desea restringir la selección a contactos que residen en Londres.

   ![Filtro de elemento de destino: Ciudad (ubicación/@city) igual a Londres, con el resumen de la consulta resaltado.](assets/query_editor_22.png)

   >[!NOTE]
   >
   >Los valores distinguen entre mayúsculas y minúsculas. Si el valor “Londres” se introduce en la condición sin inicial mayúscula y la lista de destinatarios contiene la palabra “Londres” con una inicial mayúscula, la consulta falla.

1. En la ventana **[!UICONTROL Data formatting]**, haga clic en **[!UICONTROL Next]**: no se requiere formato para este ejemplo.
1. En la ventana de vista previa, haga clic en **[!UICONTROL Launch data preview]**.

   Existen tres valores distintos para cada clasificación por género: **2** para las mujeres, **1** para los hombres y **0** cuando se desconoce el género. En este ejemplo, la lista contiene 10 mujeres, 16 hombres y 2 personas cuyo género no se conoce.

   ![Vista previa de datos que muestra los recuentos 10, 16 y 2 para los valores de género 2, 1 y 0.](assets/query_editor_agregat_04.png)
