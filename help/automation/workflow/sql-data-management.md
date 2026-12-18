---
product: campaign
title: Gestión de datos SQL
description: Descubra más información sobre la actividad del flujo de trabajo Gestión de datos SQL
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: a1e08d57-0387-4802-b447-f6d9ad87072a
TQID: 'https://experienceleague.adobe.com/aQKYDkFnBDT-N-fFTRg8ggvxfjKOKBgE9dcuuh7L28k'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 73%
---
# Administración de datos SQL{#sql-data-management}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo comprobar los requisitos previos, configurar la actividad de administración de datos SQL y usar los ejemplos de script para que pueda escribir sus propios scripts SQL con el fin de crear y rellenar tablas de trabajo.

>[!ENDSHADEBOX]

La actividad de **SQL Data Management** permite escribir sus propios scripts SQL para crear y rellenar tablas de trabajo.

## Requisitos previos {#prerequisites}

Antes de configurar la actividad, asegúrese de que se cumplan los siguientes requisitos previos:

* La actividad solo está disponible para fuentes de datos remotos.
* El esquema de salida debe existir en la base de datos y estar vinculado a una base de datos de FDA.

## Notas importantes {#important-notes}

A partir de la versión 8.9.1, las actividades de flujo de trabajo **[!UICONTROL SQL code]** y **[!UICONTROL SQL Data Management]** se han mejorado para proteger mejor las bases de datos PostgreSQL y mantener los flujos de trabajo funcionando sin problemas cuando se ejecuta SQL personalizado desde Campaign.

En caso de errores, hay dos soluciones disponibles:

* Solución 1 — `XtkSecurity_FeatureFlag_SqlSensitive`
* Solución 2 — `XtkSecurity_SqlSensitive_Methods`

Consulte [Código SQL](sql-code-and-javascript-code.md#important-notes) para obtener más información y prácticas recomendadas.

## Configuración de la actividad de gestión de datos SQL {#configuring-the-sql-data-management-activity}

1. Especifique la actividad **[!UICONTROL Label]**.
1. Seleccione usar la **[!UICONTROL External account]**, luego seleccione el vínculo **[!UICONTROL Outbound schema]** vinculado a esta cuenta externa.

   >[!CAUTION]
   >
   >El esquema saliente es fijo y no se puede editar.

1. Agregue el script SQL.

   >[!CAUTION]
   >
   >Es responsabilidad del escritor del script de SQL asegurarse de que el script SQL funcione y que sus referencias (nombres de campos, etc.) están de acuerdo con el esquema de salida.

   Si desea cargar un código SQL existente, seleccione la opción **[!UICONTROL The SQL script is contained in an entity stored in the database]**. Los scripts SQL se deben crear y almacenar en el menú **[!UICONTROL Administration]** / **[!UICONTROL Configuration]** / **[!UICONTROL SQL scripts]**.

   De lo contrario, escriba o copie y pegue el script SQL en el área dedicada.

   ![Actividad de administración de datos SQL con destinatarios de esquema de salida y un script SQL con los nombres de tabla de transición de entrada](assets/sql_datamanagement.png)

   La actividad permite utilizar las siguientes variables en el script:

   * **activity.tableName**: Nombre SQL de la tabla de trabajo saliente.
   * **task.incomingTransitionByName(&#39;name&#39;).tableName**: nombre SQL de la tabla de trabajo realizada por la transición entrante que se va a utilizar (la transición se identifica con su nombre).

     >[!NOTE]
     >
     >El valor (“”) corresponde al campo **[!UICONTROL Name]** Name de las propiedades de transición.

1. Si la secuencia de comandos SQL ya contiene comandos para crear una tabla de trabajo saliente, anule la selección de la opción **[!UICONTROL Automatically create work table]**. De lo contrario, se crea una tabla de trabajo una vez que se ejecute el flujo de trabajo.
1. Haga clic en **[!UICONTROL Ok]** para confirmar esta configuración.

La actividad está configurada. Está listo para ejecutarse en el flujo de trabajo.

>[!CAUTION]
>
>Una vez que se ejecuta la actividad, la transición de salida registra solo el recuento. Puede variar según el nivel de complejidad de la secuencia de comandos SQL.
>  
>Si se reinicia la actividad, se ejecuta todo el script desde el principio, independientemente del estado de ejecución.

## Ejemplos de script SQL: {#sql-script-samples}

>[!NOTE]
>
>Los ejemplos de script de esta sección están pensados para ejecutarse en PostgreSQL.

El siguiente script permite crear una tabla de trabajo e insertar datos en esta misma tabla de trabajo:

```
CREATE UNLOGGED TABLE <%= activity.tableName %> (
  iRecipientId INTEGER DEFAULT 0,
  sFirstName VARCHAR(100),
  sMiddleName VARCHAR(100),
  sLastName VARCHAR(100),
  sEmail VARCHAR(100)
);

INSERT INTO <%= activity.tableName %>
SELECT iRecipientId, sFirstName, sMiddleName, sLastName, sEmail
FROM nmsRecipient
GROUP BY iRecipientId, sFirstName, sMiddleName, sLastName, sEmail;
```

El siguiente script permite realizar una operación CTAS (CREATE TABLE AS SELECT) y crear un índice de tabla de trabajo:

```
CREATE TABLE <%= activity.tableName %>
AS SELECT iRecipientId, sEmail, sFirstName, sLastName, sMiddleName
FROM nmsRecipient
WHERE sEmail IS NOT NULL
GROUP BY iRecipientId, sEmail, sFirstName, sLastName, sMiddleName;

CREATE INDEX ON <%= activity.tableName %> (sEmail);

ANALYZE <%= activity.tableName %> (sEmail);
```

El siguiente script permite combinar dos tablas de trabajo:

```
CREATE TABLE <%= activity.tableName %>
AS SELECT i1.sFirstName, i1.sLastName, i2.sEmail
FROM <%= task.incomingTransitionByName('input1').tableName %> i1
JOIN <%= task.incomingTransitionByName('input2').tableName %> i2 ON (i1.id = i2.id)
```
