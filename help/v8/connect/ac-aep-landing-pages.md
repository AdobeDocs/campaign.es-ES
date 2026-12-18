---
title: Actualización de perfiles de Adobe Experience Platform desde páginas de aterrizaje de Adobe Campaign
description: Obtenga información sobre cómo sincronizar páginas de aterrizaje de Adobe Campaign y atributos de perfil de Adobe Experience Platform
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 565a1c8b-1930-4b43-bc11-ae517df077d6
TQID: 'https://experienceleague.adobe.com/LWOsfmxhIhhcbbXp6SXq2MLpejPdfipyOllm0SBmVAo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1201'
ht-degree: 1%
---
# Actualización de perfiles de Adobe Experience Platform desde páginas de aterrizaje de Adobe Campaign {#ac-aep-lp}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar una conexión OAuth, una conexión HTTP API Source, opciones de autenticación, códigos JavaScript y el flujo de trabajo de la página de aterrizaje para poder sincronizar sin problemas los datos de perfil entre las páginas de aterrizaje y Adobe Experience Platform.

>[!ENDSHADEBOX]

La integración entre Adobe Campaign y Adobe Experience Platform le permite sincronizar fácilmente los datos de perfil entre sus páginas de aterrizaje de Adobe Campaign y Adobe Experience Platform. Con esta integración, puede:

* Recupere atributos de perfil de Adobe Experience Platform para mostrar información actualizada en páginas de aterrizaje de Adobe Campaign.
* Envíe atributos de perfil actualizados a Adobe Experience Platform para actualizar los atributos correspondientes en función de lo que se haya rellenado y enviado en las páginas de aterrizaje.

Los pasos principales para configurar esta integración son los siguientes:

<table>
<tr>
<td><img src="../assets/do-not-localize/icon-connection.svg" width="60px"><p><a href="#oauth">Configuración de una conexión OAuth</a></p></td>
<td><img src="../assets/do-not-localize/icon-source.svg" width="60px"><p><a href="#source">Creación de una conexión HTTP API Source</a></p></td>
<td><img src="../assets/do-not-localize/icon-options.svg" width="60px"><p><a href="#xtk">Añadir opciones de autenticación en Campaign</a></p></td>
<td><img src="../assets/do-not-localize/icon-javascript.svg" width="60px"><p><a href="#javascript">Añadir códigos JavaScript en Campaign</a></p></td>
<td><img src="../assets/do-not-localize/icon-workflow.svg" width="60px"><p><a href="#script">Configuración del flujo de trabajo de página de aterrizaje</a></p></td>
</table>

## Configuración de una conexión OAuth {#oauth}

Las API de Adobe Cloud Platform utilizan el protocolo OAuth 2.0 para la autenticación y autorización. Para conectar Adobe Experience Platform a Adobe Campaign mediante llamadas a la API, debe generar un token de acceso mediante la integración de OAuth creada en Adobe Developer Console.

Para ello, siga estos pasos:

1. Acceda a Adobe Developer Console.
1. Cree una nueva conexión API con el producto API de Adobe Experience Platform. Encontrará los pasos detallados para obtener un token de acceso OAuth 2.0 en la [documentación de Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/authentication/Tools/OAuthPlayground/).
1. Una vez creada la conexión, vaya al menú **[!UICONTROL OAuth Server-to-Server]** y copie los detalles siguientes, que son necesarios en Campaign para la autenticación:

   * `CLIENT ID`
   * `CLIENT SECRET`
   * `ORGANIZATION ID`

   ![Proyecto de Adobe Developer Console con API de Experience Platform y credenciales de servidor a servidor OAuth](assets/ac-lp-oauth.png){width="70%"}

Ahora que su conexión de OAuth está configurada, cree y configure una nueva conexión de Source **[!UICONTROL HTTP API]** para vincular Adobe Campaign con Adobe Experience Platform.

## Creación de una conexión HTTP API Source {#source}

Con la conexión OAuth establecida, el siguiente paso es crear una conexión de Source **[!UICONTROL HTTP API]** en Adobe Experience Platform. Esta conexión le permite transmitir datos a Adobe Experience Platform mediante API. Siga estos pasos:

1. Vaya a Adobe Experience Platform **[!UICONTROL Sources]**, busque el origen **[!UICONTROL HTTP API]** y haga clic en **[!UICONTROL Add data]**.

   ![Catálogo de fuentes de Experience Platform buscó http, con el botón Añadir datos de fuente de API HTTP](assets/ac-lp-source.png){width="70%"}

1. Configure la conexión según sus necesidades. Encontrará información detallada sobre cómo configurar una conexión HTTP API en [documentación de fuentes de Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/streaming/http.html?lang=es){target="_blank"}.

   En el paso **[!UICONTROL Authentication]**, active la opción **[!UICONTROL Enable authentication]** para autenticarse con el token de acceso generado anteriormente mediante la integración de OAuth.

   ![Conecte el paso de cuenta de la API HTTP con la opción Habilitar autenticación activada](assets/ac-lp-source-authentication.png){width="70%"}

1. Una vez configurada la conexión de origen, se muestra el extremo de flujo continuo. Este punto de conexión es necesario para introducir datos en Adobe Experience Platform.

   ![Página de detalles de origen de la API HTTP con el campo de extremo de transmisión resaltado](assets/ac-lp-endpoint.png){width="70%"}

   También puede acceder a una muestra del formato de datos introducido en Adobe Experience Platform abriendo el flujo de datos recién creado desde la pestaña **[!UICONTROL Dataflows]**.

   ![Página de flujo de datos de la API HTTP con la opción de carga útil Copiar esquema resaltada](assets/ac-lp-schema.png){width="70%"}

Ahora que la conexión HTTP API Source está configurada, debe agregar opciones específicas a Adobe Campaign para habilitar la conexión a Adobe Experience Platform.

## Agregar opciones de autenticación en Adobe Campaign {#xtk}

Una vez configurada la conexión HTTP API Source, debe agregar opciones específicas a Adobe Campaign para habilitar la conexión con Adobe Experience Platform. Esto se puede hacer en el menú Campaign Administration o al ejecutar el flujo de trabajo de la página de aterrizaje agregando una actividad **[!UICONTROL JavaScript code]** específica.

Examine las pestañas siguientes para descubrir los dos métodos:

>[!BEGINTABS]

>[!TAB Agregar opciones desde el menú Administración]

1. Vaya al menú **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**.
1. Añada las siguientes opciones con los valores correspondientes de Adobe Developer Console:

   * IMS_CLIENT_ID = cryptString(ID DE CLIENTE)
   * IMS_CLIENT_SECRET = cryptString(CLIENT SECRET)
   * IMS_ORG_ID = ID DE ORGANIZACIÓN
   * IMS_CLIENT_API_KEY = cryptString(ID DE CLIENTE)

   ![Lista de opciones de campaña con IMS_CLIENT_API_KEY, IMS_CLIENT_ID, IMS_CLIENT_SECRET e IMS_ORG_ID seleccionados](assets/ac-lp-xtk.png){width="70%"}

   >[!NOTE]
   >
   >La función cryptString() se utiliza para cifrar los datos de autenticación.

>[!TAB Agregar opciones mediante una actividad de código JavaScript]

Para configurar estas opciones automáticamente al ejecutar el flujo de trabajo de páginas de aterrizaje, agregue una actividad **[!UICONTROL JavaScript code]** al flujo de trabajo con el código siguiente. [Aprenda a configurar una actividad de código JavaScript](https://experienceleague.adobe.com/es/docs/campaign/automation/workflows/wf-activities/action-activities/sql-code-and-javascript-code#JavaScript-code){target="_blank"}.

En la ejecución del flujo de trabajo, las opciones se crean automáticamente en la consola de Campaign con los valores proporcionados.

```javascript
loadLibrary("xtk:shared/nl.js");
loadLibrary("xtk:shared/xtk.js");
loadLibrary("xtk:shared/json2.js");
loadLibrary("xtk:common.js");

function setAuthCredentials()
{
setOption("IMS_CLIENT_ID", cryptString('CLIENT ID'));
setOption("IMS_CLIENT_SECRET", cryptString('CLIENT SECRET'));
setOption("IMS_ORG_ID", cryptString('ORGANIZATION ID'));
setOption("IMS_CLIENT_API_KEY", cryptString('CLIENT ID'));
}
```

>[!ENDTABS]

Ahora que las opciones de autenticación están configuradas en Campaign, debe crear códigos JavaScript personalizados para permitir la sincronización de datos entre Campaign y Adobe Experience Platform desde la página de aterrizaje.

## Añadir opciones en la ejecución del flujo de trabajo {#javascript}

Para permitir la sincronización de datos entre páginas de aterrizaje y Adobe Experience Platform, se deben agregar códigos JavaScript personalizados a Adobe Campaign. Siga estos pasos:

1. Vaya al menú **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL JavaScript codes]**.
1. Cree nuevos códigos JavaScript y copie y pegue los siguientes fragmentos de código.

   >[!NOTE]
   >
   >El token de acceso y los datos de autenticación se recuperan automáticamente de las opciones configuradas anteriormente.

   ![Lista de códigos JavaScript de Campaign con el código personalizado aepAPI que actualiza un perfil en AEP](assets/ac-lp-script.png){width="70%"}

   +++  Script 1: Carga de atributos de perfil de Experience Platform

   Este código comprueba si el perfil existe en Adobe Experience Platform antes de cargar la página de aterrizaje. Recupera los atributos de perfil y los muestra en los campos correspondientes de la página de aterrizaje.

   ```javascript
   // API implementation to read profile from AEP
   function getProfileInfo(email)
   {
   var accessToken = getAccessToken();
   var request = new HttpClientRequest(('https://platform-stage.adobe.io/data/core/ups/access/entities?schema.name=_xdm.context.profile&entityId=' + email + '&entityIdNS=email&fields=identities,consents.marketing'));
   request.method = 'GET';
   request.header["Content-Type"] = "application/json";
   request.header["sandbox-name"] = "prod";
   request.header["x-gw-ims-org-id"] = getOption('IMS_ORG_ID');
   request.header["x-api-key"] = getOption('IMS_CLIENT_API_KEY');
   request.header["Authorization"] = "Bearer " + accessToken;
   request.execute();
   return request.response;
   }
   ```

   +++

   +++ Script 2: Actualización de atributos de perfil de Experience Platform

   Este código actualiza los atributos de perfil en Adobe Experience Platform con los valores enviados en la página de aterrizaje.

   ```javascript
   // API implementation to update profile in AEP
   loadLibrary("xtk:shared/nl.js");
   loadLibrary("xtk:shared/xtk.js");
   loadLibrary("xtk:shared/json2.js");
   loadLibrary("xtk:common.js");
   
   function updateProfileInAEP(profileUpdatePayload)
   {
   var accessToken = getAccessToken();
   var request = new HttpClientRequest('https://dcs-stg.adobedc.net/collection/64a300b84d61c0bcea4f0cd4ecaaa224a19477026d14f7e08b5408ffaf5e6162?syncValidation=false');
   request.method = 'POST';
   request.header["Content-Type"] = "application/json";
   request.header["sandbox-name"] = "prod";
   request.header["Authorization"] = "Bearer " + accessToken;
   var body = '{"header":{"schemaRef":{"id":"https://ns.adobe.com/campdev/schemas/35d8e567772e1a1093ed6cf9e41d2c1fec22eeb3a89583e1","contentType":"application/vnd.adobe.xed-full+json;version=1.0"},"imsOrgId":"A1F66F0D5C47D1950A494133@AdobeOrg","datasetId":"63c7fa2a20cce11b98cccb41","source":{"name":"testHTTPSourcesVinay - 03/06/2023 5:43 PM"}},"body":{"xdmMeta":{"schemaRef":{"id":"https://ns.adobe.com/campdev/schemas/35d8e567772e1a1093ed6cf9e41d2c1fec22eeb3a89583e1","contentType":"application/vnd.adobe.xed-full+json;version=1.0"}},"xdmEntity":' + profileUpdatePayload +'}}';
   request.body = body;
   request.execute();
   return request.response;
   }
   
   
   // Get Access token from OAuth-Server-to-server API call
   function getAccessToken() {
   var clientId = decryptString(getOption('IMS_CLIENT_ID'));
   var clientSecret = decryptString(getOption('IMS_CLIENT_SECRET'));
   var request = new HttpClientRequest(('https://ims-na1-stg1.adobelogin.com/ims/token/v2?grant_type=client_credentials' + '&client_id=' + clientId + '&client_secret=' + clientSecret + '&scope=openid,session,AdobeID,read_organizations,additional_info.projectedProductContext'));
   request.method = 'POST';
   request.execute();
   var response = request.response;
   if(response.code != 200){
   logError('GetAccessToken failed,', response.code, response.body);
   return;
   }
   var body = ''+response.body;
   var parsedResponse = JSON.parse(body);
   var accessToken = parsedResponse.access_token;
   logInfo("Access token generated successfully");
   return accessToken;
   }
   ```

   +++

Ahora que los códigos JavaScript personalizados se crean en Adobe Campaign, puede configurar el flujo de trabajo que contiene la página de aterrizaje para utilizar estos códigos JavaScript para la sincronización de datos.

## Configuración del flujo de trabajo de página de aterrizaje {#script}

Con los códigos JavaScript agregados a Adobe Campaign, puede aprovecharlos en el flujo de trabajo de la página de aterrizaje mediante **[!UICONTROL JavaScript code]** actividades:

* Para cargar datos de Experience Platform antes de cargar la página de aterrizaje, agregue una actividad **[!UICONTROL JavaScript code]** antes de la actividad de página de aterrizaje y copie y pegue el script 1.

  +++ Script 1: Carga de atributos de perfil de Experience Platform

  ```javascript
  // Script code to read profile from AEP.
  
  logInfo("Loading profile from AEP");
  loadLibrary("cus:aepAPI");
  var recipient=ctx.recipient;
  var email = recipient.@email;
  var response = getProfileInfo(email);
  ctx.isAEPProfileExists = 1;
  
  if(response.code == 404){
  ctx.isAEPProfileExists = 0
  logInfo("Profile with email" + email + " not found in AEP, ignoring the update activity");
  }
  else if(response.code == 200){
  var body = ''+response.body;
  var parsedResponse = JSON.parse(body);
  for (var key in parsedResponse) {
      var value =  parsedResponse[key];
      var marketing = value.entity.consents.marketing;
      logInfo("User Consent Details: " + JSON.stringify(marketing));   
      if(marketing.hasOwnProperty('email')&&marketing.email.hasOwnProperty('val')&&marketing.email.val=='n'){
      ctx.recipient.@blackListEmail = 1;
      }
      if(marketing.hasOwnProperty('sms')&&marketing.sms.hasOwnProperty('val')&&marketing.sms.val=='n'){
      ctx.recipient.@blackListMobile = 1;
      }
      if(marketing.hasOwnProperty('push')&&marketing.push.hasOwnProperty('val')&&marketing.push.val=='n'){
      ctx.recipient.@blackListPostalMail = 1;
      }
  } 
  }
  ```

  +++

* Para actualizar los atributos de perfil de Experience Platform con los datos enviados en la página de aterrizaje, agregue una actividad **[!UICONTROL JavaScript code]** después de la actividad de página de aterrizaje y copie y pegue el script 2.

  +++ Script 2: Actualización de atributos de perfil de Experience Platform

  ```javascript
  // Script code to update profile in AEP and ACC.
  
  logInfo("Executing script to update AEP profile.");
  
  // Loading aepAPI library JS code
  loadLibrary("cus:aepAPI");
  
  var recipient=ctx.recipient
  
  // Update profile only if it exists in AEP
  if(ctx.isAEPProfileExists==1){
  
  var email = recipient.@email
  logInfo(email);
  logInfo(recipient.@blackListEmail);
  logInfo(recipient.@blackListMobile);
  logInfo(recipient.@blackListPostalMail);
  
  var optOutPayload = new Array();
  
  if(recipient.@blackListEmail==1){
      optOutPayload.push('"email":{"val":"n"}');
  }
  else
      optOutPayload.push('"email":{"val":"y"}');
  
  if(recipient.@blackListMobile==1){
      optOutPayload.push('"sms":{"val":"n"}');
  }
  else
      optOutPayload.push('"sms":{"val":"y"}');
  
  if(recipient.@blackListPostalMail==1){
      optOutPayload.push('"push":{"val":"n"}');
  }
  else
      optOutPayload.push('"push":{"val":"y"}');
  
  var profileUpdatePayload = '{'+ '"personalEmail":{"address":' + '\"' + email + '\"' + '},' +'"consents":{"marketing":{' + optOutPayload.toString() + '}}}';
  
  var response = updateProfileInAEP(profileUpdatePayload);
  if(response.code == 200){
  var body = '' + response.body;
  logInfo("AEP Profile Updated successfully, Response " + body);
  // Update ACC profile 
  recipient.@xtkschema = "nms:recipient";
  recipient.@_operation = "update";
  recipient.@_key="@id";
  xtk.session.Write(recipient);
  logInfo("ACC Profile Updated successfully");
  }
  else{
      logError('Server Error: ', response.code, response.body);
  } 
  }
  else {
  logInfo("Ignoring AEP profile update as profile doesn't exists.");
  
  // Update ACC profile   
  recipient.@xtkschema = "nms:recipient";
  recipient.@_operation = "update";
  recipient.@_key="@id";  
  xtk.session.Write(recipient);
  logInfo("ACC Profile Updated successfully");
  }
  ```

  +++

>[!CAUTION]
>
>Asegúrese de personalizar la carga útil en cada script según sus necesidades específicas.
>
>Si no agrega ningún script antes de la actividad de la página de aterrizaje, no se realizará ninguna comprobación de la existencia del perfil en Adobe Experience Platform. Cuando se envía la página de aterrizaje y el perfil no existe, se crea en Adobe Experience Platform con los atributos de la página de aterrizaje.

Este es un ejemplo de flujo de trabajo con actividades de código JavaScript antes y después de una página de aterrizaje:

![Flujo de trabajo de página de aterrizaje: precarga, carga de detalles de perfil de AEP, página web de inclusión/exclusión, perfil de actualización, fin](assets/ac-lp-wkf.png){width="70%"}

A continuación, se muestra un ejemplo de una página de aterrizaje y una actividad de JavaScript code configurada para actualizar atributos de perfil en Adobe Experience Platform:

![Vista previa de la página de aterrizaje con las casillas de verificación de Exclusión del correo electrónico, SMS y Push y un botón de envío](assets/ac-lp-example.png){width="70%"}

![Actualizar actividad de script de perfil con código que envía los valores de exclusión de perfil a Experience Platform](assets/ac-lp-code.png){width="70%" zoomable="yes"}

### Más información

* [Configuración de una actividad de JavaScript code](../../automation/workflow/sql-code-and-javascript-code.md#javascript-code)
* [Creación de una página de destino](../dev/web/creating-a-landing-page.md)
* [Administración de suscripciones y bajas](../start/subscriptions.md)
