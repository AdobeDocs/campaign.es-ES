---
title: Ampliación de esquemas de Campaign
description: Obtenga información sobre cómo ampliar los esquemas de Campaign
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---
# Ampliación de un esquema{#extend-schemas}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un esquema de extensión, actualizar la estructura de la base de datos y adaptar el formulario de entrada para que pueda personalizar el modelo de datos de Campaign y satisfacer las necesidades de su implementación.

>[!ENDSHADEBOX]

Como usuario técnico, puede personalizar el modelo de datos de Campaign para satisfacer las necesidades de la implementación: añadir elementos a un esquema existente, modificar un elemento de un esquema o eliminar elementos.

Los pasos clave para personalizar el modelo de datos de Campaign son:

1. Creación de un esquema de extensión
1. Actualizar base de datos de Campaign
1. Adaptación del formulario de entrada

>[!CAUTION]
>El esquema integrado no debe modificarse directamente. Si necesita adaptar un esquema integrado, debe ampliarlo.

Para comprender mejor las tablas integradas de Campaign y su interacción, consulte [Introducción al modelo de datos de Campaign](datamodel.md). Vea también recomendaciones al crear un nuevo esquema en [Crear un nuevo esquema en Campaign](create-schema.md).

Para ampliar un esquema, siga los pasos a continuación:

1. Vaya a la carpeta **[!UICONTROL Administration > Configuration > Data schemas]** en el Explorador.
1. Haga clic en el botón **Nuevo** y seleccione **[!UICONTROL Extend the data in a table using an extension schema]**.

   ![Paso de tipo de esquema con Ampliar los datos de la tabla utilizando un esquema de extensión seleccionado](assets/extend-schema-option.png)

1. Identifique el esquema integrado para ampliarlo y seleccionarlo.

   ![Cuadro de diálogo de selección de esquema de Source filtrado en el destinatario, con Destinatarios (nms) seleccionados](assets/extend-schema-select.png)

   De forma predeterminada, asigne al esquema de extensión el mismo nombre que al esquema integrado y utilice un área de nombres personalizada.  Tenga en cuenta que algunas áreas de nombres solo son internas. [Más información](schemas.md#reserved-namespaces)

   ![Paso de parámetros de esquema para el esquema de extensión con código de área de nombres, nombre de destinatario y etiqueta de Destinatarios](assets/extend-schema-validate.png)

1. Una vez en el editor de esquemas, añada los elementos que necesite mediante el menú contextual y guarde.

   ![Editor de esquemas con el menú Insertar abierto en Atributo, que muestra Cadena, Booleano, Entero, Fecha y otros tipos](assets/extend-schema-edit.png)

   En el ejemplo siguiente, agregamos el atributo **MembershipYear**, establecemos un límite de longitud para el apellido (este límite sobrescribirá el predeterminado) y eliminamos la fecha de nacimiento del esquema integrado.

   ![XML de esquema de extensión agregando MembershipYear, una longitud de 50 caracteres lastName y eliminando birthDate](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. Desconecte y vuelva a conectarse a Campaign para comprobar la actualización de la estructura de esquemas en la pestaña **[!UICONTROL Structure]**.

   ![Pestaña Estructura del esquema cus:recipient que enumera campos, incluido el nuevo campo Miembro desde](assets/extend-schema-structure.png)

1. Actualice la estructura de la base de datos para aplicar los cambios. [Más información](update-database-structure.md)

1. Una vez implementados los cambios en la base de datos, se puede adaptar el formulario de entrada de destinatario para que los cambios sean visibles. [Más información](forms.md)
