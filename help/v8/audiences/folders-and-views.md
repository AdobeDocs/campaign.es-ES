---
title: Carpetas y vistas
description: Obtenga información sobre cómo administrar carpetas y vistas en el explorador de Campaign
feature: Audiences, Profiles, Application Settings
role: User
level: Beginner, Intermediate
exl-id: 762dcacc-4aeb-4990-af01-7f793bd69170
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/JeoAcZo-o2JlrbFAHdwYfOS4Ij-HjZW3x9171G9g5fc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 4%
---
# Administrar carpetas y vistas {#folders-and-views}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a aplicar las prácticas recomendadas para carpetas, crear una carpeta y convertir una carpeta en una vista para que pueda mostrar datos almacenados físicamente en otras carpetas del mismo tipo.

>[!ENDSHADEBOX]

Las carpetas de Campaign son nodos del árbol del explorador. Según su tipo, contienen ciertos tipos de datos.

Una vista es una carpeta específica que no contiene datos, pero muestra datos almacenados físicamente en otras carpetas del mismo tipo. Por ejemplo, si convierte una carpeta de envíos en una vista, esta carpeta mostrará todas las entregas. Estos datos se pueden filtrar.


>[!NOTE]
>
>Para distinguir vistas de carpetas estándar, su nombre se muestra en azul claro en lugar de negro.

Tenga en cuenta que puede asignar permisos a las carpetas para restringir el acceso a determinados datos. [Más información](#restrict-access-to-a-folder)

## Prácticas recomendadas al trabajar con carpetas{#best-practices-folders}

* **Use carpetas integradas** para que sea más fácil para todas las personas involucradas en el proyecto usar, mantener y solucionar problemas de la aplicación. Evite crear estructuras de carpetas personalizadas para destinatarios, listas, envíos, etc., pero use las carpetas estándar como **Administración**, **Perfiles y objetivos**, **Administración de campañas**.

* **Cree subcarpetas**; por ejemplo, guarde los flujos de trabajo técnicos en la carpeta integrada: **[!UICONTROL Administration > Production > Technical Workflows]** y cree subcarpetas por tipo de flujo de trabajo.

* **Defina y aplique una convención de nombres**; por ejemplo, puede asignar un nombre a los flujos de trabajo en orden alfabético, de modo que aparezcan ordenados en orden de ejecución, como:

  A1 - importar destinatarios, comienza a las 10:00;
  A2 - importar tickets, comienza a las 11:00.

## Crear una carpeta{#create-a-folder}

Para crear una carpeta, haga clic con el botón derecho en una carpeta existente y utilice el menú contextual.

Para crear el mismo tipo de carpeta que la seleccionada, elija la primera opción en el menú contextual. Por ejemplo, en una carpeta Destinatarios, seleccione **[!UICONTROL Create a new 'Recipients' folder]**.

![Menú contextual de la carpeta Destinatarios con la opción Crear una nueva carpeta &quot;Destinatarios&quot; resaltada](assets/create-recipient-folder.png)

Puede arrastrar y soltar la nueva carpeta para organizar el árbol del explorador de Campaign según sea necesario.

Para crear otro tipo de carpeta, haga clic con el botón derecho en una carpeta existente y seleccione **[!UICONTROL Add new folder]**. Puede crear todos los tipos de carpetas, según los datos que desee almacenar.

![Agregar nuevo menú de carpeta que muestra el submenú Base de datos con el tipo de carpeta Listas seleccionado](assets/add-new-folder.png)

>[!CAUTION]
>
>Estos cambios se aplican a todos los usuarios de Campaign.

## Convertir una carpeta en una vista{#turn-a-folder-to-a-view}

Una vista es una carpeta específica que no contiene datos, pero muestra datos almacenados físicamente en otras carpetas del mismo tipo.

Puede convertir cualquier carpeta en una vista, pero la carpeta debe estar vacía. Cualquier dato almacenado en la carpeta se eliminará al convertir la carpeta en una vista.

>[!IMPORTANT]
>
>Las carpetas predeterminadas no deben convertirse en una vista.


>[!CAUTION]
>
>Una vista muestra datos y proporciona acceso a ellos, incluso si los datos no están almacenados físicamente en la carpeta de vista. Para tener acceso al contenido, el operador debe tener los permisos adecuados en las carpetas de origen, al menos acceso de lectura.
>
>Para conceder acceso a una vista sin conceder acceso a su carpeta de origen, no conceda acceso de lectura al nodo principal de la carpeta de origen.

En el siguiente ejemplo, crearemos una nueva carpeta para mostrar solo los envíos de EE. UU., según su nombre interno.

1. Cree una carpeta **[!UICONTROL Deliveries]** y asígnele el nombre **Envíos de EE. UU.**.
1. Haga clic con el botón derecho en esta carpeta y seleccione **[!UICONTROL Properties...]**.
1. En la pestaña **[!UICONTROL Restriction]**, seleccione **[!UICONTROL This folder is a view]**. Eso hace que se muestren todos los envíos de la base de datos.

   ![Propiedades de carpeta de envíos de EE. UU. con la opción This folder is a view seleccionada en la ficha Restriction](assets/this-folder-is-a-view.png)

1. Defina los criterios de filtro desde el editor de consultas en la sección central de la ventana: en la carpeta solo se muestran las entregas correspondientes al filtro.

   ![Restricción de condiciones de filtro de ficha que definen la vista como nombre interno que comienza con US](assets/filter-view.png)

   >[!NOTE]
   >
   >Aprenda a diseñar consultas en [Filtros avanzados](create-filters.md#advanced-filters)


>[!CAUTION]
>
>Al administrar [eventos de mensajería transaccional](../send/transactional.md), las carpetas **[!UICONTROL Real time events]** o **[!UICONTROL Batch events]** no deben establecerse como vistas en las instancias de ejecución, ya que esto podría provocar problemas de permisos.

## Organizar las carpetas{#organize-your-folders}

De forma predeterminada, se agrega una carpeta nueva en la parte superior de la jerarquía.

Examine la pestaña **Subcarpetas** de las propiedades de la carpeta para organizar sus subcarpetas.

Puede mover las carpetas con las flechas a la derecha o seleccionar la opción **[!UICONTROL Sort the sub-folders in alphabetical order]** para ordenarlas automáticamente.

![Ficha Subcarpetas de las propiedades de la carpeta con la flecha Bajar y la opción Ordenar alfabéticamente](assets/sort-folders.png)


## Filtrado de datos en una carpeta{#filter-data-in-a-folder}

Para filtrar los datos almacenados en una carpeta, acceda a las propiedades de la carpeta y seleccione la pestaña Restriction.

Por ejemplo, la carpeta a continuación solo contendrá contactos con una dirección de correo electrónico y cuyo origen no esté marcado como &quot;Externo&quot; o esté vacío.

![Pestaña Restriction de las propiedades de la carpeta US Deliveries, filtrada según el nombre interno que comience por US](assets/add-a-filter-to-a-folder.png)


## Restringir el acceso a una carpeta{#restrict-access-to-a-folder}

Utilice permisos en las carpetas para organizar y controlar el acceso a los datos de Campaign. Obtenga más información acerca de los permisos en las carpetas de [Conceder y restringir permisos en las carpetas de Campaign](../start/folder-permissions.md).
