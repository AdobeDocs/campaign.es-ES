---
title: Cuentas externas de Campaign
description: Configure cuentas externas para conectar Campaign a sistemas externos como POP3, bases de datos FDA, CRM, almacenamiento y soluciones de Adobe.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2333'
ht-degree: 7%
---
# Configuración de las cuentas externas {#config-external-accounts}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar cuentas externas específicas de Campaign, cuentas para bases de datos externas y cuentas que transfieren datos para que pueda configurar conexiones con sistemas externos.

>[!ENDSHADEBOX]

Adobe Campaign incluye un conjunto de cuentas externas predefinidas. Para configurar conexiones con sistemas externos, puede crear nuevas cuentas externas.

Los procesos técnicos utilizan las cuentas externas como flujos de trabajo técnicos o flujos de trabajo de campaña. Por ejemplo, al configurar una transferencia de archivos en un flujo de trabajo o un intercambio de datos con cualquier otra aplicación (Adobe Target, Experience Manager, etc.), debe seleccionar una cuenta externa.

Puede acceder a cuentas externas desde Adobe Campaign **[!UICONTROL Explorer]**: vaya a **[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL External accounts]**.

![Lista de cuentas externas en Administración > Plataforma, con la cuenta de enrutamiento de Android abierta en la ficha General](assets/external-accounts.png)


>[!CAUTION]
>
>* Como usuario de Managed Cloud Services, Adobe configura las cuentas externas para su instancia y no deben modificarse.
>
>* En el contexto de una implementación [Enterprise (FDAC) deployment](../architecture/enterprise-deployment.md), una cuenta externa específica de **[!UICONTROL Full FDA]** (FDAC) administra la conexión entre la base de datos local de Campaign y la base de datos en la nube ([!DNL Snowflake]).
>

## Cuentas externas específicas de la campaña {#ac-external-accounts}

Adobe Campaign utiliza las siguientes cuentas técnicas para habilitar y ejecutar procesos específicos.

### Correos rechazados {#bounce-mails-external-account}

>[!NOTE]
>
>La autenticación OAuth 2.0 de Microsoft Exchange Online para la capacidad POP3 está disponible a partir de la versión 8.3 de Campaign. Para comprobar su versión, consulte [Matriz de compatibilidad de Campaign v8](../start/compatibility-matrix.md).
>

La cuenta externa **Rebote de correos electrónicos** especifica la cuenta POP3 externa que se utilizará para conectar con el servicio de correo electrónico. Todos los servidores configurados para el acceso POP3 pueden utilizarse para recibir el correo electrónico devuelto.

Obtenga más información acerca de los correos electrónicos entrantes en [esta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=es){target="_blank"}.

![Cuenta externa de correos rechazados (POP3) con los campos Servidor, Puerto, Cuenta, Contraseña, Cifrado y Función](assets/bounce_external_1.png)

Para configurar la cuenta externa **[!UICONTROL Bounce mails (defaultPopAccount)]**:

* **[!UICONTROL Server]**: URL del servidor POP3.

* **[!UICONTROL Port]** - número de puerto de conexión POP3. El puerto predeterminado es 110.

* **[!UICONTROL Account]** - Nombre del usuario.

* **[!UICONTROL Password]** - Contraseña de cuenta de usuario.

* **[!UICONTROL Encryption]** - Tipo de cifrado elegido entre **[!UICONTROL By default]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** o **[!UICONTROL POP3S]**.

* **[!UICONTROL Function]**: correo electrónico entrante o enrutador de SOAP.

![Se ha comprobado el rechazo de la cuenta externa de correos electrónicos con Microsoft OAuth 2.0, que muestra los campos inquilino de Azure, id de cliente, secreto y URL](assets/bounce_external_2.png)

>[!CAUTION]
>
>Antes de configurar la cuenta externa POP3 con Microsoft OAuth 2.0, primero debe registrar la aplicación en el portal de Azure. Para obtener más información, consulte [esta página](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app){target="_blank"}.
>

Para configurar una cuenta externa POP3 con Microsoft OAuth 2.0, marque la opción **[!UICONTROL Microsoft OAuth 2.0]** y rellene los campos siguientes:

* **[!UICONTROL Azure tenant]** - Azure ID (o Directory (tenant) ID) se encuentra en la lista desplegable de **Essentials** de la descripción general de la aplicación en el portal de Azure.

* **[!UICONTROL Azure Client ID]** - ID de cliente (o ID de aplicación (cliente)) se encuentra en la lista desplegable **Essentials** de la descripción general de la aplicación en el portal de Azure.

* **[!UICONTROL Azure Client secret]** - El ID de secreto de cliente se encuentra en la columna **Secretos de cliente** del menú **Certificados y secretos** de su aplicación en el portal de Azure.

* **[!UICONTROL Azure Redirect URL]** - URL de redireccionamiento se encuentra en el menú **Autenticación** de su aplicación en el portal de Azure. Debe finalizar con la siguiente sintaxis `nl/jsp/oauth.jsp`, p. ej. `https://redirect.adobe.net/nl/jsp/oauth.jsp`.

Después de ingresar sus credenciales, haga clic en **[!UICONTROL Setup the connection]** para finalizar la configuración de la cuenta externa.

### Enrutamiento {#routing}

La cuenta externa **[!UICONTROL Routing]** permite configurar cada canal disponible en Adobe Campaign según los paquetes instalados.

Obtenga más información acerca de la administración de cuentas externas y la ejecución de entregas en [Ejecución de entregas divididas](../architecture/architecture.md#split).

### Instancia de ejecución {#execution-instance}

En el contexto de los mensajes transaccionales, la instancia de ejecución está vinculada a la instancia de control y las conecta. Las plantillas de mensajes transaccionales se implementan en la instancia de ejecución. Obtenga más información acerca de la arquitectura del Centro de mensajes en [Arquitectura del Centro de mensajes](../architecture/architecture.md#transac-msg-archi).

## Acceso a cuentas externas de sistemas externos {#external-syst-external-accounts}

### Acceso de datos federado (FDA) {#fda-external-accounts}

La cuenta externa de tipo **Base de datos externa** se usa para conectarse a una base de datos externa a través del acceso de datos federado (FDA). Obtenga más información acerca de la opción de acceso de datos federado (FDA) en [Trabajar con bases de datos de Campaign y externas (FDA)](../connect/fda.md).

>[!NOTE]
>
>Las bases de datos externas compatibles con Adobe Campaign v8 se enumeran en la [Matriz de compatibilidad](../start/compatibility-matrix.md). Las conexiones FDA utilizan controladores ODBC; con Adobe Campaign Managed Cloud Services, Adobe configura el controlador ODBC y la configuración de cuentas externas.

Las opciones de configuración de cuenta externa dependen del motor de la base de datos. Con Adobe Campaign Managed Cloud Services, la configuración de cuentas externas la realiza Adobe.

Para la interfaz de usuario web de Campaign (v8), consulte:

* [Creación de una cuenta externa](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [Cuentas de base de datos externas](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

La página de la interfaz de usuario web de Campaign proporciona una lista más completa de **tipos de proveedores de base de datos externa**, que incluye:

* **[Amazon Redshift](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift (heredado)](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - Conecte Campaign a los entornos del almacén de datos de la nube AWS Redshift.
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Conecte Campaign a los grupos de SQL dedicados de Microsoft Azure Synapse.
* **[Databricks](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}**: conecte Campaign a las cargas de trabajo de Databricks SQL y lakehouse.
* **[Google BigQuery](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Conecte Campaign a los conjuntos de datos de análisis de Google Cloud BigQuery.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}**: conecte Campaign a bases de datos de SQL Server locales o alojadas.
* **[MySQL](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}**: conecte Campaign a las bases de datos MySQL para consultas federadas y flujos de trabajo.
* **[Netezza](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - Conecte Campaign a los sistemas de IBM Netezza / Performance Server.
* **[ODBC (Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}**: conecte Campaign a través de ODBC a los motores de base de datos de Sybase.
* **[Retransmisión HTTP a la base de datos remota](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - Conexión a través de un extremo de retransmisión HTTP a una base de datos remota.
* **[Oracle](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}**: conecte Campaign a las bases de datos de Oracle para los casos de uso de acceso federado.
* **[PostgreSQL](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - Conecte Campaign a las bases de datos PostgreSQL mediante cuentas externas de FDA.
* **[SAP HANA](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}**: conecte Campaign a los entornos de base de datos en memoria de SAP HANA.
* **[Snowflake](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Conecte Campaign a los entornos de la plataforma de datos de Snowflake Cloud.
* **[Teradata](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}**: conecte Campaign a los sistemas de almacén de datos empresariales de Teradata.
* **[Vertica Analytics](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}**: conecte Campaign a las bases de datos de análisis OpenText de Vertica.
* **[Microsoft Fabric](https://experienceleague.adobe.com/es/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Conecte Campaign a Microsoft Fabric SQL y a los servicios de almacenamiento.

Para obtener detalles de la consola de cliente heredada y referencias adicionales, consulte [Documentación de Adobe Campaign Classic v7](https://experienceleague.adobe.com/es/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}.

#### Cuenta externa de Databricks {#databricks-external-accounts}

La conexión FDA de Databricks utiliza el controlador ODBC Databricks. A partir de la versión 8.9.1 de Campaign, las cuentas externas de Databricks admiten la autenticación OAuth2 a través de la entidad de seguridad de servicio (flujo de credenciales de cliente no interactivas), lo que proporciona autenticación segura para el acceso de datos federados.

Obtenga más información acerca de las entidades de seguridad en [Documentación de Microsoft](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}.

Para configurar la autenticación OAuth2 a través de la entidad de seguridad de servicio en Campaign:

1. El administrador del espacio de trabajo de Databricks habilita las principales de servicio en el espacio de trabajo de Databricks y genera credenciales. Para autorizar el acceso a los recursos de Databricks de Azure con OAuth, cree un secreto de OAuth (utilizado para generar tokens de acceso de OAuth para la autenticación).
2. En Adobe Campaign, cree o edite una cuenta externa de Databricks y abra la pestaña **OAuth**.
3. Pegue las credenciales en los campos de la pestaña OAuth de la cuenta externa Databricks.
4. Use **[!UICONTROL Test the connection]** para validar la configuración.

#### Cuenta externa de Snowflake {#snowflake-external-accounts}

La conexión de FDA de Snowflake utiliza el controlador ODBC de Snowflake. A partir de la versión 8.9.1 de Campaign, las cuentas externas de Snowflake admiten la autenticación OAuth2, lo que proporciona autenticación segura para el acceso a datos federados.

Obtenga más información acerca de OAuth en Snowflake en la [documentación de Snowflake](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}.

En primer lugar, debe realizar los siguientes pasos en Snowflake:

1. Antes de configurar la cuenta externa de Snowflake con OAuth 2.0, primero debe crear una integración de seguridad de OAuth en Snowflake. Se requiere el rol **ACCOUNTADMIN** para crear la integración de seguridad.

   Obtenga más información acerca de la creación de la integración de seguridad de OAuth en la [documentación de Snowflake](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}.

1. A continuación, puede consultar el ID de cliente y el secreto de cliente mediante:

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

Para configurar la autenticación OAuth2 en Campaign, siga estos pasos:

1. En Adobe Campaign, cree o edite una cuenta externa de Snowflake y marque la opción **[!UICONTROL Use OAuth 2.0]**.

1. Establezca el servidor, la base de datos y el esquema y abra la ficha **[!UICONTROL OAuth]**.

1. Establezca los parámetros de integración de seguridad **[!UICONTROL Client ID]**, **[!UICONTROL Client Secret]** y **[!UICONTROL Redirect URL]**. Estos parámetros se obtienen de la integración de seguridad de OAuth de Snowflake. Consulte la [documentación de Snowflake](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}.

1. Haga clic en **[!UICONTROL Proceed to Sign in]** para realizar el inicio de sesión manual. Se abrirá una nueva ventana del explorador donde se le pedirá que introduzca sus credenciales de usuario de Snowflake.

1. Después de completar el proceso de autenticación, la cuenta se autentica durante el número de días definido en la integración de seguridad de OAuth de Snowflake (con el parámetro `OAUTH_REFRESH_TOKEN_VALIDITY`). El token de actualización se almacena en la cuenta externa.

>[!CAUTION]
>
>Tenga en cuenta que la URL de redireccionamiento siempre debe dirigirse a `oauth.jsp` en el equipo del servidor de aplicaciones de Campaign a través de HTTPS (puerto 443). Además, los dominios de servidor con guiones bajos no son compatibles al utilizar OAuth. Utilice dominios de servidor sin guiones bajos si desea utilizar OAuth.

### X (anteriormente conocido como Twitter) {#twitter-external-account}

La cuenta externa de tipo **Twitter** se usa para conectar Campaign a su cuenta X y publicar mensajes en su nombre. Obtenga más información sobre la integración X en [Trabajar con Campaign y X (Twitter)](../connect/ac-tw.md).

## cuentas externas de integración de soluciones de Adobe {#adobe-integration-external-accounts}

* **Adobe Experience Cloud**: La cuenta externa **[!UICONTROL Adobe Experience Cloud]** se usa para implementar el servicio Adobe Identity Management (IMS) y conectarse a Adobe Campaign. Obtenga más información acerca del servicio Adobe Identity Management (IMS) en [Iniciar sesión en Adobe Campaign](../start/connect.md#logon-to-ac).

* **Web Analytics**: la cuenta externa **[!UICONTROL Web Analytics (Adobe Analytics)]** se usa para configurar la transferencia de datos de Adobe Analytics a Adobe Campaign. Obtenga más información acerca de la integración de Adobe Campaign con Adobe Analytics en [Trabajar con Campaign y Adobe Analytics](../connect/ac-aa.md).

* **Adobe Experience Manager**: la cuenta externa **[!UICONTROL AEM]** le permite administrar el contenido de las entregas de los correos electrónicos y los formularios directamente en Adobe Experience Manager. Obtenga más información acerca de la integración de Adobe Campaign con Adobe Experience Manager en [Trabajar con Campaign y Adobe Experience Manager](../connect/ac-aem.md).


## Cuentas externas del conector CRM {#crm-external-accounts}

* **Microsoft Dynamics CRM**: la cuenta externa **[!UICONTROL Microsoft Dynamics CRM]** le permite importar y exportar datos de Microsoft Dynamics en Adobe Campaign. Obtenga más información acerca de la integración de Adobe Campaign con Microsoft Dynamics CRM en [Trabajar con Campaign y Microsoft Dynamics](../connect/ac-ms-dyn.md).

* **Salesforce.com**: la cuenta externa **[!UICONTROL Salesforce CRM]** le permite importar y exportar datos de Salesforce en Adobe Campaign. Obtenga más información acerca de la integración de Adobe Campaign con Salesforce.com CRM en [Trabaje con Campaign y SFDC](../connect/ac-sfdc.md).

## Transferir datos a cuentas externas {#transfer-data-external-accounts}

Estas cuentas externas se pueden usar para importar o exportar datos a Adobe Campaign mediante una actividad de flujo de trabajo **[!UICONTROL Transfer file]**. Obtenga más información acerca de **Transferencia de archivos** en los flujos de trabajo de [esta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=es){target="_blank"}.

* **FTP y SFTP**: la cuenta externa **FTP** permite configurar y probar el acceso a un servidor fuera de Adobe Campaign. Para configurar conexiones con sistemas externos como servidores SFTP o FTP utilizados para transferencias de archivos, puede crear cuentas externas propias.

  Para ello, especifique en esta cuenta externa la dirección y las credenciales utilizadas para establecer la conexión con el servidor SFTP o FTP.

  >[!NOTE]
  >
  >A partir de la versión 8.5, ahora puede autenticarse de forma segura con una clave privada al configurar su cuenta externa SFTP. [Más información sobre la administración de claves](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=es){target="_blank"}.

* **Amazon Simple Storage Service (S3)**: el conector **AWS S3** se puede usar para importar o exportar datos a Adobe Campaign mediante una actividad de flujo de trabajo **[!UICONTROL Transfer file]**. Al configurar esta cuenta externa, debe proporcionar los siguientes detalles:

  * **[!UICONTROL AWS S3 Account Server]**: dirección URL del servidor, con el formato `<S3bucket name>.s3.amazonaws.com/<s3object path>`.

  * **[!UICONTROL AWS access key ID]**: Aprenda a encontrar su ID de clave de acceso de AWS en [Documentación de Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

  * **[!UICONTROL Secret access key to AWS]**: aprenda a encontrar su clave de acceso secreta a AWS en [Documentación de Amazon](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}.

  * **[!UICONTROL AWS Region]**: Obtenga más información sobre las regiones de AWS en [Documentación de Amazon](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}.

  * La casilla de verificación **[!UICONTROL Use server-side encryption]** permite almacenar el archivo en modo cifrado S3. Aprenda a encontrar el ID de clave de acceso y la clave de acceso secreta en [Documentación de Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

* **Almacenamiento de Azure Blob**: la cuenta externa **Azure** se puede usar para importar o exportar datos a Adobe Campaign mediante una actividad de flujo de trabajo **[!UICONTROL Transfer file]**. Para configurar la cuenta externa de **Azure** para que funcione con Adobe Campaign, debe proporcionar los siguientes detalles:

  * **[!UICONTROL Server]**: URL del servidor de almacenamiento del blob de Azure.

  * **[!UICONTROL Encryption]**: tipo de cifrado: **[!UICONTROL None]** o **[!UICONTROL SSL]**.

  * **[!UICONTROL Access key]**: Aprenda a encontrar su **[!UICONTROL Access key]** en [documentación de Microsoft](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}.

  >[!NOTE]
  >
  >Azure Blob Storage filtra los archivos por prefijo de nombre, no por patrón. Se quitó un asterisco final (`*`) en una máscara de archivo, por lo que `TEST_EXPORT_AZURE_*` coincide con todos los archivos que comienzan con `TEST_EXPORT_AZURE_`. No se admiten los caracteres que aparecen después del asterisco, como en `TEST_EXPORT_AZURE_*.csv`. [Obtenga más información en la documentación de Microsoft](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft Fabric**: la cuenta externa **Microsoft Fabric** le permite importar y exportar datos entre Microsoft Fabric y Adobe Campaign mediante la actividad de flujo de trabajo **[!UICONTROL Transfer file]**. Para configurar esta integración, proporcione los siguientes detalles:

  * **[!UICONTROL Server]**: URL del servidor de almacenamiento de Microsoft Fabric.

  * **[!UICONTROL Application ID]**: identificador único de la aplicación utilizada para autenticar y acceder a los recursos de Microsoft Fabric.

  * **[!UICONTROL Client secret]**: la clave de autenticación o contraseña asociada con la aplicación, necesaria para conectarse de forma segura a Microsoft Fabric.
