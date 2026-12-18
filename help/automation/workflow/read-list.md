---
product: campaign
title: Lista de lectura
description: Descubra más información sobre la actividad del flujo de trabajo Lista de lectura
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 91c87f8f-bdd2-4ca1-94c2-ec9e7affc1a0
TQID: 'https://experienceleague.adobe.com/J-3G1xfCNkBVkmO0WqjHtstOGq5LE8ymd2oa8f-VSSE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 73%
---
# Lista de lectura{#read-list}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar la actividad Leer lista para copiar los datos de una lista en la tabla de trabajo del flujo de trabajo, filtrarlos y excluir las direcciones de correo electrónico de un destino de entrega para que pueda utilizar los datos en todo el flujo de trabajo.

>[!ENDSHADEBOX]

Los datos procesados en un flujo de trabajo pueden proceder de listas en las que se han preparado o estructurado los datos (después de una segmentación previa o carga de archivo).

La actividad **[!UICONTROL Read list]** permite copiar los datos de una lista en la tabla de trabajo del flujo de trabajo, como los datos de una consulta. Entonces es accesible a través del flujo de trabajo.

La lista que se procese puede especificarse explícitamente, computarse mediante un lista de comandos o localizarse dinámicamente, de acuerdo con las opciones seleccionadas y los parámetros definidos en una actividad **[!UICONTROL Read list]**.

![Actividad de lista de lectura con Specified seleccionada explícitamente, una lista elegida y el vínculo Edit query bajo Source filtering](assets/list_edit_select_option_01.png)

Si la lista no se especifica explícitamente, debe proporcionar una lista que se utilizará como plantilla para averiguar su estructura.

![Actividad de lista de lectura con Name calculado por un script seleccionado y la lista desplegable abierta](assets/s_advuser_list_template_select.png)

Una vez que se ha configurado la selección de la lista, puede añadir un filtro utilizando la opción **[!UICONTROL Edit query]** para mantener una parte de la población para el siguiente flujo de trabajo.

![La actividad Leer lista con un filtro Editar consulta en Precio no está vacía aplicada a la lista seleccionada](assets/wf_readlist_1.png)

>[!CAUTION]
>
>Para poder crear un filtro en una actividad de lista de lectura, la lista relevante debe ser un tipo de “archivo”.

Las listas se pueden crear directamente en Adobe Campaign mediante el vínculo **[!UICONTROL Profiles and Targets > Lists]** de la página principal. También pueden crearse en un flujo de trabajo utilizando la actividad **[!UICONTROL List update]**.

**Ejemplo: Excluir una lista de direcciones de envío**

El ejemplo siguiente permite utilizar una lista de direcciones de correo electrónico para excluir del destino de envío de correo electrónico.

![Flujo de trabajo con una lista de lectura y una consulta de archivo de nuevos contactos unidos en una exclusión, después una entrega y una espera de 3 días](assets/s_advuser_list_read_sample_1.png)

Los perfiles contenidos en la carpeta **New contacts** deben ser dirigidos a una acción de envío. Las direcciones de correo electrónico que se excluirán del destino se almacenan en una lista externa. En nuestro ejemplo, solo se necesita la información sobre las direcciones de correo electrónico para la exclusión.

1. La consulta de selección de la carpeta **New Contact** s debe permitirle cargar las direcciones de correo electrónico de los perfiles seleccionados, con el fin de permitir la alineación con la información de la lista.

   ![Nuevos contactos consultan la actividad con el campo de correo electrónico agregado en Información complementaria](assets/s_advuser_list_read_sample_0.png)

1. En este caso, la lista se almacena en la carpeta **Lists** y se calcula su etiqueta.

   ![Actividad de lista de lectura con la carpeta Lists y una etiqueta calculada para el archivo blacklist](assets/s_advuser_list_read_sample_2.png)

1. Para excluir las direcciones de correo electrónico de la lista externa desde el destino principal, debe configurar la actividad de exclusión y especificar que la carpeta **New Contacts** contenga los datos que se van a mantener. Los datos conjuntos entre este conjunto y cualquier otro conjunto entrante de la actividad de exclusión se eliminarán del objetivo.

   ![Actividad de exclusión con el archivo de nuevos contactos establecido como conjunto principal y la tabla de reglas de exclusión](assets/s_advuser_list_read_sample_3.png)

   Las reglas de exclusión se configuran en la sección central de la herramienta de edición. Haga clic en el botón **[!UICONTROL Add]** para definir el tipo de exclusión que se aplicará.

   Puede definir varias exclusiones en función del número de transiciones entrantes de la actividad.

1. En el campo **[!UICONTROL Exclusion set]**, seleccione la actividad **[!UICONTROL Read list]**: los datos de esta actividad se excluirán del conjunto principal.

   En nuestro ejemplo, tenemos una exclusión en las combinaciones: los datos contenidos en la lista se reconciliarán con los datos del conjunto principal a través del campo que contiene la dirección de correo electrónico. Para configurar la unión, seleccione **[!UICONTROL Joins]** en el campo **[!UICONTROL Change dimension]**.

   ![Definición de excepción con la lista de lectura como conjunto de exclusión y la opción Joins en la dimensión Change](assets/s_advuser_list_read_sample_4.png)

1. A continuación, seleccione el campo correspondiente a la dirección de correo electrónico en los dos conjuntos (origen y destino). Las columnas se enlazan y los destinatarios cuya dirección de correo electrónico se encuentre en la lista de direcciones importadas se excluirán del objetivo.
