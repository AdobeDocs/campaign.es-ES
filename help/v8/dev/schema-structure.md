---
title: Estructura del esquema de campaña
description: Estructura del esquema de Campaign
feature: Schema Extension, Configuration, Data Model
version: Campaign v8, Campaign Classic v7
role: Developer
level: Intermediate, Experienced
exl-id: 9c4a9e71-3fc8-4b4e-8782-0742bbeaf426
TQID: 'https://experienceleague.adobe.com/RFayUnFrNC-V7ZsbldmoRTFt-hfNN5oPTvcxhXKt7e0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 10%
---
# Estructura del esquema{#schema-structure}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo describir elementos y atributos, establecer tipos de datos, etiquetas y valores predeterminados, y usar enumeraciones para que pueda proporcionar listas desplegables para facilitar la entrada y obtener datos coherentes.

>[!ENDSHADEBOX]

La estructura básica de `<srcschema>` es la siguiente:

```xml
<srcSchema>
    <enumeration>
        ...          //definition of enumerations
    </enumeration>
   
    <element>         //definition of the root <element>    (mandatory)

        <compute-string/>  //definition of a compute-string
        <key>
            ...        //definition of keys
        </key>
        <sysFilter>
            ...           //definition of filters
        </sysFilter>
        <attribute>
            ...             //definition of fields
        </attribute>
    
            <element>           //definition of sub-<element> 
                  <attribute>           //(collection, links or XML)
                  ...                         //and additional fields
                  </attribute>
                ...
            </element>
      
    </element> 

        <methods>                 //definition of SOAP methods
            <method>
                ...
            </method>
            ...
    </methods>  
          
</srcSchema>
```

El documento XML de un esquema de datos debe contener **`<srcschema>`** el elemento raíz con los atributos **name** y **namespace** para rellenar el nombre del esquema y su espacio de nombres.

```xml
<srcSchema name="schema_name" namespace="namespace">
...
</srcSchema>
```

Utilice el siguiente contenido XML para ilustrar la estructura de un esquema de datos:

```xml
<recipient email="John.doe@aol.com" created="AAAA/DD/MM" gender="1"> 
  <location city="London"/>
</recipient>
```

Con su esquema de datos correspondiente:

```xml
<srcSchema name="recipient" namespace="cus">
  <element name="recipient">
    <attribute name="email"/>
    <attribute name="created"/>
    <attribute name="gender"/>
    <element name="location">
      <attribute name="city"/>
   </element>
  </element>
</srcSchema>
```

## Descripción {#description}

El punto de entrada del esquema es el elemento principal. Es fácil de identificar porque tiene el mismo nombre que el esquema y debe ser el elemento secundario del elemento raíz. La descripción del contenido comienza con este elemento.

En nuestro ejemplo, el elemento principal se representa mediante la siguiente línea:

```xml
<element name="recipient">
```

Los elementos **`<attribute>`** y **`<element>`** que siguen al elemento principal permiten definir las ubicaciones y los nombres de los elementos de datos en la estructura XML.

En nuestro esquema de ejemplo, estos son:

```xml
<attribute name="email"/>
<attribute name="created"/>
<attribute name="gender"/>
<element name="location">
  <attribute name="city"/>
</element>
```

Se deben cumplir las siguientes reglas:

* Cada **`<element>`** y **`<attribute>`** debe identificarse por su nombre mediante el atributo **name**.

  >[!CAUTION]
  >
  >El nombre del elemento debe ser conciso, preferiblemente en inglés, e incluir solo caracteres autorizados de acuerdo con las reglas de nomenclatura XML.

* Solo los elementos **`<element>`** pueden contener **`<attribute>`** elementos y **`<element>`** elementos en la estructura XML.
* Un elemento **`<attribute>`** debe tener un nombre único dentro de un elemento **`<element>`**.
* Se recomienda el uso de **`<elements>`** en cadenas de datos de varias líneas.

## Tipos de datos {#data-types}

El tipo de datos se ingresa mediante el atributo **type** en los elementos **`<attribute>`** y **`<element>`**.

Hay disponible una lista detallada en [Documentación de Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/schema-reference/elements-attributes/schema-introduction.html?lang=es#configuring-campaign-classic){target="_blank"}.

Cuando este atributo no se rellena, **string** es el tipo de datos predeterminado a menos que el elemento contenga elementos secundarios. Si es así, solo se usa para estructurar los elementos jerárquicamente (**`<location>`** elemento en nuestro ejemplo).

Los siguientes tipos de datos son compatibles con los esquemas:

* **cadena**: cadena de caracteres. Ejemplos: un nombre, una ciudad, etc.

  El tamaño se puede especificar mediante el atributo **length** (opcional, valor predeterminado &quot;255&quot;).

* **booleano**: campo booleano. Ejemplo de valores posibles: true/false, 0/1, sí/no, etc.
* **byte**, **corto**, **largo**: enteros (1 byte, 2 bytes, 4 bytes). Ejemplos: una edad, un número de cuenta, una cantidad de puntos, etc.
* **double**: número de punto flotante de precisión doble. Ejemplos: un precio, una tasa, etc.
* **fecha**, **fecha y hora**: fechas y fechas + horas. Ejemplos: una fecha de nacimiento, una fecha de compra, etc.
* **datetimenotz**: fecha y hora sin datos de zona horaria.
* **timespan**: duraciones. Ejemplo: antigüedad.
* **memo**: campos de texto largos (varias líneas). Ejemplos: una descripción, un comentario, etc.
* **uuid**: campos &quot;uniqueidentifier&quot;

  >[!NOTE]
  >
  >Para contener un campo **uuid**, se debe agregar la función &quot;newuuid()&quot; y completarla con su valor predeterminado.

Este es un ejemplo de esquema con los tipos introducidos:

```xml
<srcSchema name="recipient" namespace="cus">
  <element name="recipient">
    <attribute name="email" type="string" length="80"/>
    <attribute name="created" type="datetime"/>
    <attribute name="gender" type="byte"/>
    <element name="location">
      <attribute name="city" type="string" length="50"/>
   </element>
  </element>
</srcSchema>
```

## Propiedades {#properties}

Los elementos **`<elements>`** y **`<attributes>`** del esquema de datos se pueden enriquecer con varias propiedades. Puede rellenar una etiqueta para describir el elemento actual.

### Etiquetas y descripciones {#labels-and-descriptions}

* La propiedad **label** le permite escribir una breve descripción.

  >[!NOTE]
  >
  >La etiqueta está asociada al idioma actual de la instancia.

  **Ejemplo**:

  ```xml
  <attribute name="email" type="string" length="80" label="Email"/>
  ```

  La etiqueta se puede ver desde el formulario de entrada de la consola del cliente de Adobe Campaign:

  ![Campo de entrada de correo electrónico en la consola, etiquetado como Correo electrónico con una dirección de correo electrónico ingresada.](assets/schema_label.png)

* La propiedad **desc** permite escribir una descripción larga.

  La descripción se puede ver desde el formulario de entrada en la barra de estado de la ventana principal de la consola del cliente de Adobe Campaign.

  >[!NOTE]
  >
  >La descripción está asociada al idioma actual de la instancia.

  **Ejemplo**:

  ```xml
  <attribute name="email" type="string" length="80" label="Email" desc="Email of recipient"/>
  ```

### Valores predeterminados {#default-values}

La propiedad **default** permite definir una expresión que devuelva un valor predeterminado al crear contenido.

El valor debe ser una expresión compatible con el lenguaje XPath. Para obtener más información, consulte [Referencia con XPath](#reference-with-xpath).

**Ejemplo**:

* Fecha actual: **default=&quot;GetDate()&quot;**
* Contador: **default=&quot;&#39;FRM&#39;+CounterValue(&#39;myCounter&#39;)&quot;**

  En este ejemplo, el valor predeterminado se construye usando la concatenación de una cadena y llamando a la función **CounterValue** con un nombre de contador gratuito. El número devuelto se incrementa en uno en cada inserción.

  >[!NOTE]
  >
  >En la consola del cliente de Adobe Campaign, el nodo **[!UICONTROL Administration>Counters]** se usa para administrar contadores.

Para vincular un valor predeterminado a un campo, puede usar `<default>  or  <sqldefault>   field.  </sqldefault> </default>`

`<default>`: permite rellenar previamente el campo con un valor predeterminado al crear entidades. El valor no será un valor SQL predeterminado.

`<sqldefault>`: permite tener un valor agregado al crear un campo. Este valor aparece como un resultado SQL. Durante una actualización de esquema, este valor solo afecta a los registros nuevos.

### Enumeraciones {#enumerations}

Use [enumeraciones](../config/enumerations.md) gratuitas, fijas o basadas en bases de datos para controlar los valores de los campos. Proporcionan listas desplegables para una entrada más sencilla, datos coherentes y un diseño de esquema flexible.

#### Lista desglosada libre {#free-enumeration}

La propiedad **userEnum** le permite definir una enumeración gratuita para memorizar y mostrar los valores introducidos mediante este campo. La sintaxis es la siguiente:

**userEnum=&quot;nombre de la enumeración&quot;**

El nombre dado a la enumeración puede elegirse libremente y compartirse con otros campos.

Estos valores se muestran en una lista desplegable del formulario de entrada:

![Campo de ciudad en el formulario de entrada que muestra una lista desplegable de valores de una enumeración de usuarios.](assets/schema_user_enum.png)

>[!NOTE]
>
>En la consola del cliente de Adobe Campaign, el nodo **[!UICONTROL Administration > Enumerations]** se usa para administrar enumeraciones.

#### Establecer enumeración {#set-enumeration}

La propiedad **enum** le permite definir una enumeración fija utilizada cuando se conoce de antemano la lista de valores posibles.

El atributo **enum** hace referencia a la definición de una clase de enumeración rellenada en el esquema fuera del elemento principal.

Las enumeraciones permiten al usuario seleccionar un valor de una lista desplegable en lugar de introducir el valor en un campo de entrada normal:

![Lista desplegable de sexo que muestra los valores Ninguno especificado, Hombre y Mujer.](assets/schema_enum.png)

Ejemplo de una declaración de enumeración en el esquema de datos:

```xml
<enumeration name="gender" basetype="byte" default="0">    
  <value name="unknown" label="Not specified" value="0"/>    
  <value name="male" label="male" value="1"/>   
  <value name="female" label="female" value="2"/>   
</enumeration>
```

Se declara una enumeración fuera del elemento principal mediante el elemento **`<enumeration>`**.

Las propiedades de la enumeración son las siguientes:

* **baseType**: tipo de datos asociados con los valores,
* **label**: descripción de la enumeración,
* **nombre**: nombre de la enumeración,
* **default**: valor predeterminado de la enumeración.

Los valores de enumeración se declaran en el elemento **`<value>`** con los atributos siguientes:

* **name**: nombre del valor almacenado internamente,
* **label**: etiqueta mostrada a través de la interfaz gráfica.

#### enumeración dbenum {#dbenum-enumeration}

* La propiedad **dbenum** le permite definir una enumeración cuyas propiedades son similares a las de la propiedad **enum**.

  Sin embargo, el atributo **name** no almacena el valor internamente, sino que almacena un código que permite ampliar las tablas correspondientes sin modificar su esquema.

  Los valores se definen mediante el nodo **[!UICONTROL Administration>Enumerations]**.

  Esta enumeración se utiliza para especificar la naturaleza de las campañas, por ejemplo.

  ![Nuevo cuadro de diálogo de campaña de marketing con la lista desplegable Naturaleza abierta, que muestra Ninguno especificado y Remarketing.](assets/schema_dbenum.png)

### Ejemplo {#example}

A continuación, se muestra un ejemplo de esquema con las propiedades rellenadas:

```xml
<srcSchema name="recipient" namespace="cus">
  <enumeration name="gender" basetype="byte">    
    <value name="unknown" label="Not specified" value="0"/>    
    <value name="male" label="male" value="1"/>   
    <value name="female" label="female" value="2"/>   
  </enumeration>

  <element name="recipient">
    <attribute name="email" type="string" length="80" label="Email" desc="Email of recipient"/>
    <attribute name="created" type="datetime" label="Date of creation" default="GetDate()"/>
    <attribute name="gender" type="byte" label="gender" enum="gender"/>
    <element name="location" label="Location">
      <attribute name="city" type="string" length="50" label="City" userEnum="city"/>
   </element>
  </element>
</srcSchema>
```

## Colecciones {#collections}

Una colección es una lista de elementos con el mismo nombre y el mismo nivel jerárquico.

El atributo **unbound** con el valor &quot;true&quot; permite rellenar un elemento de colección.

**Ejemplo**: definición del elemento de colección **`<group>`** en el esquema.

```xml
<element name="group" unbound="true" label="List of groups">
  <attribute name="label" type="string" label="Label"/>
</element>
```

Con proyección del contenido XML:

```xml
<group label="Group1"/>
<group label="Group2"/>
```

## Referencia con XPath {#reference-with-xpath}

El lenguaje XPath se utiliza en Adobe Campaign para hacer referencia a un elemento o atributo perteneciente a un esquema de datos.

XPath es una sintaxis que permite localizar un nodo en el árbol de un documento XML.

Los elementos se designan por su nombre y los atributos se designan por el nombre precedido del carácter “@”.

**Ejemplo**:

* **@email**: selecciona el correo electrónico,
* **location/@city**: selecciona el atributo &quot;city&quot; en el elemento **`<location>`**
* **../@email**: selecciona la dirección de correo electrónico del elemento principal del elemento actual
* **group`[1]/@label`**: selecciona el atributo &quot;label&quot; que es el elemento secundario del primer elemento de colección **`<group>`**
* **group`[@label='test1']`**: selecciona el atributo &quot;label&quot; que es el elemento secundario de **`<group>`** y contiene el valor &quot;test1&quot;

>[!NOTE]
>
>Se añade una restricción adicional cuando la ruta cruza un subelemento. En este caso, la siguiente expresión debe colocarse entre corchetes:
>
>* **ubicación/@city** no es válida; use **`[location/@city]`**
>* **`[@email]`** y **@email** son equivalentes
>

También es posible definir expresiones complejas, como las siguientes operaciones aritméticas:

* **@gender+1**: agrega 1 al contenido del atributo **gender**,
* **@email + &#39;(&#39;+@created+&#39;)&#39;**: construye una cadena tomando el valor de la dirección de correo electrónico agregada a la fecha de creación entre paréntesis (para el tipo de cadena, ponga la constante entre comillas).

Se han añadido funciones de alto nivel a las expresiones para enriquecer el potencial de este lenguaje.

Puede acceder a la lista de funciones disponibles a través de cualquier editor de expresiones en la consola del cliente de Adobe Campaign:

![Árbol de funciones del editor de expresiones con grupos agregados, de cadena, de fecha y numéricos, como Abs, Ceil y Round.](assets/schema_function.png)

**Ejemplo**:

* **GetDate()**: devuelve la fecha actual
* **Year(@created)**: devuelve el año de la fecha contenida en el atributo &quot;created&quot;.
* **GetEmailDomain(@email)**: devuelve el dominio de la dirección de correo electrónico.

## Creación de una cadena a través de la cadena de cálculo {#building-a-string-via-the-compute-string}

Una **Compute string** es una expresión XPath que se usa para construir una cadena que representa un registro en una tabla asociada con el esquema. **Compute string** se utiliza principalmente en la interfaz gráfica para mostrar la etiqueta de un registro seleccionado.

**Compute string** se define a través del elemento **`<compute-string>`** en el elemento principal del esquema de datos. Un atributo **expr** contiene una expresión XPath para calcular la presentación.

**Ejemplo**: calcule la cadena de la tabla de destinatarios.

```xml
<srcSchema name="recipient" namespace="nms">  
  <element name="recipient">
    <compute-string expr="@lastName + ' ' + @firstName +' (' + @email + ')' "/>
    ...
  </element>
</srcSchema>
```

Resultado de la cadena calculada para un destinatario: **Doe John (john.doe@aol.com)**

>[!NOTE]
>
>Si el esquema no contiene una Compute string, se rellena una Compute string de forma predeterminada con los valores de la clave principal del esquema.
