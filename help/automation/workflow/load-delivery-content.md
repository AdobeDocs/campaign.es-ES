---
product: campaign
title: Carga de contenido de entrega
description: Carga de contenido de entrega
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '414'
ht-degree: 73%
---
# Carga de contenido de entrega{#loading-delivery-content}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a definir una cuenta externa, descargar un archivo HTML desde un servidor S3, FTP o SFTP y cargarlo con un script de actividad de envío para que pueda cargar fácilmente este contenido en los envíos de Adobe Campaign.

>[!ENDSHADEBOX]

Si el contenido de la entrega está disponible en un archivo HTML ubicado en los servidores Amazon S3, FTP o SFTP, se puede cargar fácilmente este contenido en las entregas de Adobe Campaign.

Para ello:

1. Si aún no se ha definido una conexión entre Adobe Campaign y el servidor (S)FTP que aloje los archivos de contenido, cree una nueva cuenta externa de S3, FTP o SFTP en **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**. Especifique en esta cuenta externa la dirección y las credenciales utilizadas para establecer la conexión con el servidor S3 o (S)FTP.

   A continuación, se muestra un ejemplo de una cuenta externa S3:

   ![Formulario de creación de cuenta externa con tipo AWS S3, servidor, ID de clave de acceso AWS y campos de clave de acceso secreta rellenados](assets/delivery_loadcontent_filetransfertexamples3.png)

1. Cree un nuevo flujo de trabajo, por ejemplo, desde **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**.
1. Añada una actividad **[!UICONTROL File transfer]** al flujo de trabajo y configúrela especificando:

   * La cuenta externa que se utiliza para conectar con el servidor S3 o (S)FTP.
   * La ruta del archivo en el servidor S3 o (S)FTP.

   ![La actividad de transferencia de archivos se ha establecido en Descarga de archivos mediante una cuenta externa y una ruta de acceso de carpeta de servidor a un archivo HTML](assets/delivery_loadcontent_filetransfertexample.png)

1. Añada una actividad **[!UICONTROL Delivery]** y conéctela a la transición saliente de la actividad **[!UICONTROL File transfer]**. Configúrela como se indica a continuación:

   * Delivery: Según las necesidades, puede ser una entrega específica que ya se ha creado en el sistema o uno nuevo en función de una plantilla existente.
   * Recipients: En este ejemplo, se considera que el objetivo está especificado en el propio envío.
   * Content: Incluso si el contenido se importa en la actividad anterior, seleccione **[!UICONTROL Specified in the delivery]**. Ya que el contenido se importa directamente desde un archivo ubicado en un servidor remoto, no tiene identificador cuando el flujo de trabajo lo procesa y no se puede identificar como procedente del evento entrante.
   * Acción a realizar: seleccione **[!UICONTROL Save]** para guardar la entrega y poder acceder a ella desde **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]** cuando se ejecute el flujo de trabajo.

   ![Actividad de envío con un nuevo envío de una plantilla, contenido especificado en el envío y acción Guardar](assets/delivery_loadcontent_activityexample.png)

1. En la pestaña **[!UICONTROL Script]** de la actividad **[!UICONTROL Delivery]**, añada el siguiente comando para cargar el contenido del archivo importado en la entrega:

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   ![Pestaña Script de la actividad Delivery con el comando delivery.content.html.source=loadFile(vars.filename)](assets/delivery_loadcontent_script.png)

1. Guarde y ejecute el flujo de trabajo. Se crea un nuevo envío con el contenido cargado en **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**.

