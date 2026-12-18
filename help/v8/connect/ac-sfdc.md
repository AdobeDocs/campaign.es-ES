---
title: Trabajo con Campaign y SFDC
description: Aprenda a trabajar con Campaign y Salesforce.com
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 24%
---
# Trabajo con Campaign y SFDC{#crm-sfdc}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo crear la cuenta externa de Salesforce, seleccionar tablas para sincronizar y sincronizar enumeraciones para poder importar y exportar datos de Salesforce en Adobe Campaign.

>[!ENDSHADEBOX]

Aprenda a configurar el conector CRM de Campaign para conectar la versión 8 de Campaign a **Salesforce.com**.

Una vez completada la configuración, la sincronización de datos entre sistemas se realiza mediante una actividad de flujo de trabajo dedicada. [Más información](crm-data-sync.md).

>[!NOTE]
>
>Las versiones de SFDC compatibles se detallan en Campaign [Compatibility matrix](../start/compatibility-matrix.md).

Siga los pasos a continuación para configurar una cuenta externa dedicada para importar y exportar datos de Salesforce en Adobe Campaign.

## Creación de la conexión{#new-sfdc-external-account}

En primer lugar, debe crear la cuenta externa de Salesforce.

1. Examine el nodo **[!UICONTROL Administration > Platform > External accounts]** del explorador de Campaign y cree una cuenta externa.
1. Cuenta externa de Select **[!UICONTROL Salesforce.com]** en la sección **Type**.
1. Introduzca la configuración para habilitar la conexión.

   ![Cuenta externa de Salesforce CRM con campos de cuenta, contraseña, token de seguridad y versión de API](assets/sfdc-external-account.png)

   Para configurar la cuenta externa de Salesforce CRM para que funcione con Adobe Campaign, proporcione los siguientes detalles:

   * Escriba su inicio de sesión de Salesforce en el campo **[!UICONTROL Account]**.
   * Introduzca su contraseña de Salesforce.
   * Puede ignorar el campo **[!UICONTROL Client identifier]**.
   * Copiar/pegar su Salesforce **[!UICONTROL Security token]**
   * Select su **[!UICONTROL API version]**. Las versiones de API de SFDC compatibles se enumeran en Campaign [Compatibility matrix](../start/compatibility-matrix.md).

1. Select usa la opción **Habilitar** para activar la cuenta en Campaign.

>[!NOTE]
>
>Para aprobar la instalación, debe cerrar la sesión y volver a iniciarla en la consola del cliente de Adobe Campaign.

## Tablas de Select para sincronizar{#sfdc-create-tables}

Ahora puede configurar tablas para sincronizar.

1. Haga clic en **[!UICONTROL Salesforce CRM configuration wizard...]**.
1. Select muestra las tablas para sincronizar e iniciar el proceso.
1. Compruebe el esquema generado en Adobe Campaign en el nodo **[!UICONTROL Administration > Configuration > Data schemas]**.

   Ejemplo de esquema **Salesforce** importado en Campaign:

   ![Lista de esquemas de datos filtrada en Salesforce que muestra el esquema de origen importado de Salesforce CRM](assets/sfdc-schemas.png)

## Sincronice las enumeraciones{#sfdc-enum-sync}

Una vez creado el esquema, puede sincronizar las enumeraciones automáticamente con Adobe Campaign a través de Salesforce.

1. Abra el asistente desde el vínculo **[!UICONTROL Synchronizing enumerations...]**.
1. Select es la enumeración de Adobe Campaign que coincide con la enumeración de Salesforce.
Puede reemplazar todos los valores de una enumeración de Adobe Campaign con los del CRM: para hacerlo, seleccione **[!UICONTROL Yes]** en la columna **[!UICONTROL Replace]**.

   ![Sincronizando enumeraciones en diálogo asignando enumeraciones CRM a enumeraciones de Campaign con la columna Replace](assets/sfdc-enum.png)

1. Haga clic en **[!UICONTROL Next]** y luego en **[!UICONTROL Start]** para comenzar a importar las enumeraciones.

1. Examine el nodo **[!UICONTROL Administration > Platform > Enumerations]** para comprobar los valores importados. Obtenga más información acerca de las enumeraciones en [Configuración de la interfaz de Campaign](../config/ui-settings.md).

Adobe Campaign y Salesforce.com ya están conectados. Puede configurar la sincronización de datos entre los dos sistemas.

Para sincronizar datos entre los datos de Adobe Campaign y SFDC, cree un flujo de trabajo y use la actividad **[!UICONTROL CRM connector]**.

Obtenga más información acerca de la sincronización de datos [en esta página](crm-data-sync.md).

Obtenga más información acerca de la administración de la enumeración en Campaign [en esta página](../config/enumerations.md).
