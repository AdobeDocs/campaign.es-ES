---
title: Actualizar la estructura de la base de datos
description: Actualizar la estructura de la base de datos
feature: Configuration
role: Developer
level: Intermediate, Experienced
exl-id: fc64f3ca-67f1-47b7-b154-9c9dd044192c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/1UBvvvkN-05BqOe4aOMpYFtKEMp0Yf-q9ECtbtmHzb0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 0%
---
# Actualizar la estructura de la base de datos {#updating-the-database-structure}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo iniciar el Asistente para la actualización de bases de datos, revisar el script de actualización de SQL e iniciar la actualización para que pueda aplicar las modificaciones realizadas a los esquemas.

>[!ENDSHADEBOX]

Para aplicar las modificaciones realizadas en los esquemas, inicie el asistente de actualización de la base de datos. Se puede acceder a este asistente mediante **[!UICONTROL Tools > Advanced > Update database structure]**. Comprueba si la estructura física de la base de datos coincide con su descripción lógica y ejecuta los scripts de actualización de SQL.

![Asistente para actualizar la base de datos Actualice la página de parámetros con el botón Siguiente para iniciar el proceso de detección automática](assets/schema_update.png)

Los módulos de la base de datos se rellenan y activan automáticamente.

![Asistente de actualización de bases de datos Editar tablas página que enumera tablas, con la tabla CusContracts configurada para sincronizar](assets/schema_update_select2.png)

Siga los pasos y vea el script SQL de actualización de la base de datos:

![Asistente de actualización de bases de datos: página Actualizar script con el script SQL CREATE TABLE para CusContracts](assets/schema_update2.png)

>[!NOTE]
>
>Se encuentra en un campo de edición y se puede modificar para eliminar o agregar código SQL.

A continuación, inicie la actualización de la base de datos:

![Asistente para actualizar la base de datos: página de inicio de la actualización de la base de datos con el registro que muestra la actualización completada al 100%](assets/schema_update3.png)
