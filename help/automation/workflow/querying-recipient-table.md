---
product: campaign
title: Consulta de la tabla de destinatarios
description: Obtenga información sobre cómo consultar la tabla de destinatarios.
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 7f859ce9-7ab8-46e1-8bd6-43aaffe30da2
TQID: 'https://experienceleague.adobe.com/puAVnnwm21KiCWWCR5ZaexXnqysPINAkWAlcnR-gr1g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 69%
---
# Consulta de la tabla de destinatarios {#querying-recipient-table}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a elegir columnas de salida, ordenar los resultados, combinar condiciones de filtrado y obtener una vista previa del resultado de la consulta en el Editor de consultas genérico para poder recuperar los destinatarios que cumplan varias condiciones.

>[!ENDSHADEBOX]

En este ejemplo, se desea recuperar los nombres y correos electrónicos de los destinatarios cuyo dominio de correo electrónico es “orange.co.uk” y que no viven en Londres.

* ¿Qué tabla se debe seleccionar?

  La tabla del destinatario (nms:recipient)

* Campos que se desea seleccionar como columnas de salida

  Correo electrónico, nombre, ciudad y número de cuenta

* ¿Cuáles son las condiciones de filtrado de los destinatarios?

  ciudad y dominio de correo electrónico

* ¿Se ha configurado una clasificación?

  Sí, en función de **[!UICONTROL Account number]** y **[!UICONTROL Last name]**.

Para crear este ejemplo, aplique los pasos siguientes:

1. Haga clic en **[!UICONTROL Tools > Generic query editor...]** y elija la tabla **Destinatarios** (**nms:recipient**). A continuación, haga clic en **[!UICONTROL Next]**.
1. Elija **[!UICONTROL Last name]**, **[!UICONTROL First name]**, **[!UICONTROL Email]**, **[!UICONTROL City]** y **[!UICONTROL Account number]**. Estos campos se añaden a **[!UICONTROL Output columns]**. A continuación, haga clic en **[!UICONTROL Next]**.

   ![Datos para extraer el paso con los campos Correo electrónico, Apellido, Nombre, Ciudad y Número de cuenta en las columnas de salida](assets/query_editor_03.png)

1. Ordene las columnas para mostrarlas en el orden correcto. Aquí se busca ordenar los números de cuenta en orden descendente y los nombres en orden alfabético. A continuación, haga clic en **[!UICONTROL Next]**.

   ![Paso de ordenación con el número de cuenta ordenado en orden descendente y el apellido ordenado en orden ascendente](assets/query_editor_04.png)

1. En la ventana **[!UICONTROL Data filtering]**, refina la búsqueda: elija **[!UICONTROL Filtering conditions]** y haga clic en **[!UICONTROL Next]**.
1. La ventana **[!UICONTROL Target element]** permite introducir la configuración del filtro.

   Defina la siguiente condición de filtro: destinatarios con un dominio de correo electrónico igual a “orange.co.uk”. Para ello, elija **Email domain (@email)** en la columna **[!UICONTROL Expression]**, elija **equal to** en la columna **[!UICONTROL Operator]** y escriba “orange.co.uk” en la columna **[!UICONTROL Value]**.

   ![Paso del elemento de destino con el dominio de correo electrónico (@domain) del filtro igual a orange.co.uk y el resumen de la consulta](assets/query_editor_05.png)

1. Si es necesario, haga clic en el botón **[!UICONTROL Distribution of values]** para ver una distribución en función del dominio de correo electrónico de los clientes potenciales. Hay un porcentaje disponible para cada dominio de correo electrónico de la base de datos. Los dominios que no sean “orange.co.uk” se muestran hasta que se aplique el filtro.

   En la parte inferior de la ventana se muestra un resumen de la consulta: **Email domain equal to “orange.co.uk”**.

1. Haga clic en **[!UICONTROL Preview]** para obtener una idea del resultado de la consulta: solo se muestran los dominios de correo electrónico “orange.co.uk”.

   ![La pestaña Vista previa del elemento de destino enumera solamente los destinatarios con una dirección de correo electrónico orange.co.uk](assets/query_editor_nveau_17.png)

1. Ahora, se cambia la consulta para encontrar contactos que no residen en Londres.

   Seleccione **[!UICONTROL City (location/@city)]** en la columna **[!UICONTROL Expression]**, **[!UICONTROL different from]** como operador y escriba **[!UICONTROL London]** en la columna **[!UICONTROL Value]**.

   ![Paso del elemento de destino con la condición Ciudad (ubicación/@city) distinta a Londres agregada al filtro](assets/query_editor_08.png)

1. Esto lo lleva a la ventana **[!UICONTROL Data formatting]**. Compruebe el orden de las columnas. Desplace la columna “Ciudad” hacia arriba, debajo de la columna “Número de cuenta”.

   Anule la selección de la columna “Nombre” para quitarla de la lista.

   ![Paso de formato de datos con el orden de columna y la columna Nombre desmarcada](assets/query_editor_nveau_15.png)

1. En la ventana **[!UICONTROL Data preview]**, haga clic en **[!UICONTROL Start the preview of the data]**. Esta función calcula el resultado de la consulta.

   La pestaña **[!UICONTROL Column results]** muestra el resultado de la consulta en columnas.

   El resultado muestra todos los destinatarios con un dominio de correo electrónico “orange.co.uk” que no residen en Londres. La columna “Nombre” no se muestra porque no se ha seleccionado durante la etapa anterior. Los números de cuenta se ordenan en orden descendente.

   ![Vista previa de datos con la ficha de resultados de columna que muestra el número de cuenta, la ciudad, el correo electrónico y los apellidos del resultado de la consulta](assets/query_editor_nveau_12.png)

   La pestaña **[!UICONTROL XML result]** muestra el resultado en formato XML.

   ![Vista previa de datos con la ficha de resultados XML que muestra el resultado de la consulta como elementos XML de destinatario](assets/query_editor_nveau_13.png)

   La pestaña **[!UICONTROL Generated SQL queries]** muestra el resultado de la consulta en formato SQL.

   ![Vista previa de datos con la ficha Generated SQL queries que muestra la instrucción SELECT de la consulta](assets/query_editor_nveau_14.png)
