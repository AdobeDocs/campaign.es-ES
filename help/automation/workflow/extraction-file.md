---
product: campaign
title: Extracción de datos (archivo)
description: Descubra más información sobre la actividad del flujo de trabajo Extracción de datos (archivo).
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '450'
ht-degree: 70%
---
# Extracción de datos (archivo){#extraction-file}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo asignar un nombre al archivo de salida, seleccionar los datos y agregar columnas con funciones de agregado, y agregar un proceso posterior para comprimir o cifrar archivos de modo que pueda extraer datos de una tabla de flujo de trabajo en un archivo externo.

>[!ENDSHADEBOX]

Puede extraer datos de una tabla de flujo de trabajo en un archivo externo mediante la actividad **[!UICONTROL Data extraction (file)]**.

>[!CAUTION]
>
>Esta actividad siempre debe tener una transición entrante que contenga los datos que se extraerán.

Para configurar la extracción de datos, siga estos pasos:

1. Especifique el nombre del archivo de salida: este nombre puede contener variables insertadas mediante el botón de personalización a la derecha del campo.
1. Haga clic en **[!UICONTROL Edit the file format...]** para seleccionar los datos que desea extraer.

   ![Actividad de extracción de datos (archivo) con la ventana de formato del archivo de extracción abierta desde el vínculo Editar formato de archivo.](assets/s_advuser_extract_file_param.png)

   La opción **[!UICONTROL Handle groupings (GROUP BY + HAVING)]** añade un paso adicional para filtrar el resultado final del acumulado, por ejemplo, en un tipo de pedido determinado, clientes que hayan hecho un pedido más de 10 veces, etc.

1. Si es necesario, puede añadir nuevas columnas al archivo de salida, como, por ejemplo, calcular o procesar resultados. Para hacer esto, haga clic en el icono **[!UICONTROL Add]**.

   ![Ventana de formato de archivo de extracción con el icono Agregar resaltado a la derecha de la lista Columnas de salida.](assets/s_advuser_extract_file_add_col.png)

   En la línea adicional, haga clic en el icono **[!UICONTROL Edit expression]** para definir el contenido de la nueva columna.

   ![Lista de columnas de salida con el icono Editar expresión en la columna Fecha de creación.](assets/s_advuser_extract_file_add_exp.png)

   A continuación, tendrá acceso a la ventana de selección. Haga clic **[!UICONTROL Advanced selection]** para elegir el proceso que se aplicará a los datos.

   ![Campo para seleccionar ventana que enumera campos de destinatario, con el botón de selección avanzada resaltado.](assets/s_advuser_extract_file_advanced_selection.png)

   Elija la fórmula deseada de la lista.

   ![Ventana de tipo de fórmula con Process en una función de agregado seleccionada y la opción Maximum value elegida.](assets/s_advuser_extract_file_agregate_values.png)

Puede definir un proceso posterior que se va a ejecutar durante la extracción de datos, permitiéndole comprimir o cifrar los archivos. Para ello, se debe agregar el comando deseado en la pestaña **[!UICONTROL Script]** de la actividad.

![Actividad de extracción de datos (archivo) con la ficha Script resaltada para agregar un comando posterior al proceso.](assets/postprocessing_dataextraction.png)

## Lista de funciones acumuladas {#list-of-aggregate-functions}

A continuación, se muestra una lista de funciones acumuladas disponibles:

* **[!UICONTROL Count]** para contar todos los valores no nulos del campo que se van a acumular, incluidos los valores duplicados (del campo acumulado).

  **[!UICONTROL Distinct]** para contar el número total de valores diferentes y no nulos del campo acumulado (los valores duplicados se excluyen antes del cálculo).

* **[!UICONTROL Sum]** para calcular la suma de los valores de un campo numérico.
* **[!UICONTROL Minimum value]** para calcular los valores mínimos de un campo (numérico o de otro tipo),
* **[!UICONTROL Maximum value]** para calcular los valores máximos de un campo (numérico o de otro tipo),
* **[!UICONTROL Average]** para calcular el promedio de los valores de un campo numérico,
