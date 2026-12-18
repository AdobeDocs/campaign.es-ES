---
title: Nuevas API de Campaign v8
description: Nuevas API de Campaign v8
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 3%
---
# API de campaña de FDAC específicas{#gs-new-api}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar las API xtk.session.ingest y xtk.session.ingestExt en un flujo de trabajo o llamada de SOAP para insertar, actualizar o eliminar datos, de modo que pueda administrar los datos entre la base de datos local de Campaign y la base de datos en la nube en una implementación empresarial (FDAC).

>[!ENDSHADEBOX]

En el contexto de una implementación [Enterprise (FDAC) Deployment](enterprise-deployment.md) , Campaign v8 incluye dos API específicas para administrar los datos entre la base de datos local de Campaign y la base de datos en la nube. Los requisitos previos para utilizarlos son habilitar el mecanismo de ensayo en el esquema. [Más información](staging.md)

* API de ingesta: **xtk.session.ingest**

  Esta API está dedicada únicamente a la inserción de datos. [Más información](#data-insert-api)

* API de actualización/eliminación de datos: **xtk.session.ingestExt**

  Esta API se utiliza para actualizar o eliminar datos. [Más información](#data-update-api)

Un flujo de trabajo integrado dedicado sincronizará los datos en la base de datos en la nube.

## Inserción de datos{#data-insert-api}

La API **xtk.session.ingest** está dedicada únicamente a la inserción de datos. Sin actualización ni eliminación.

### Insertar sin reconciliación{#insert-no-reconciliation}

**En un flujo de trabajo**

Utilice el siguiente código en una actividad **Javascript code** para insertar datos en la base de datos en la nube sin reconciliación:

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Una vez ejecutado el flujo de trabajo, la tabla de ensayo se alimenta según lo esperado.

**Desde una llamada de SOAP**

1. Obtenga el token de autenticación.
1. Almacene en déclencheur la API. La carga útil es:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. El UUID se devuelve en la respuesta de SOAP:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, la tabla de ensayo se alimenta según lo esperado.

![Contenido de tabla de muestra (ensayo) de esquema de ensayo que enumera cuatro registros con valores de Col de prueba 1 y Col de prueba 2](assets/no-reconciliation.png)

### Insertar con reconciliación

**En un flujo de trabajo**

Utilice el siguiente código en una actividad **Javascript code** para insertar datos en la base de datos en la nube con reconciliación:

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Una vez ejecutado el flujo de trabajo, la tabla de ensayo se alimenta según lo esperado.

El contenido de ![Tabla de muestra de esquema de ensayo (ensayo) ahora enumera seis registros, incluidos ABC12345 y ABDCD321](assets/with-reconciliation.png)


**Desde una llamada de SOAP**

1. Obtenga el token de autenticación.
1. Almacene en déclencheur la API. La carga útil es:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. En este caso, el UUID no se devuelve a la respuesta porque se ha proporcionado en la carga útil. La respuesta es:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, la tabla de ensayo se alimenta según lo esperado.

## Actualización o eliminación de datos{#data-update-api}

La API **xtk.session.IngestExt** está optimizada para actualizar o eliminar datos. Solo para insertar, prefiere **xtk.session.ingest**. La opción Insertar funciona cuando la tecla de registro no está en la tabla provisional.

### Insertar/actualizar

**En un flujo de trabajo**

Utilice el siguiente código en una actividad **Javascript code** para actualizar los datos en la base de datos en la nube:

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Una vez ejecutado el flujo de trabajo, la tabla de ensayo se actualiza según lo esperado.

![Contenido de tabla de ensayo donde el registro ABC12345 ahora muestra testValue A (actualizado) y testValue B (actualizado)](assets/updated-data.png)

**Desde una llamada de SOAP**

1. Obtenga el token de autenticación.
1. Almacene en déclencheur la API. La carga útil es:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. La respuesta de SOAP es:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, la tabla de ensayo se actualiza según lo esperado.

## Administración de suscripciones {#sub-apis}

La administración de suscripciones en Campaign se describe en [Administrar suscripciones y bajas de suscripción en Campaign](../start/subscriptions.md).

La inserción de los datos de suscripción y baja se basa en el [Mecanismo de ensayo](staging.md) de la base de datos local de Campaign. La información del suscriptor se almacena temporalmente en tablas de ensayo de la base de datos local y el flujo de trabajo de sincronización envía estos datos desde la base de datos local a la base de datos en la nube. Como consecuencia, los procesos de suscripción y baja son **asíncronos**. Las solicitudes de inclusión y exclusión se procesan cada hora a través de un flujo de trabajo técnico específico. [Más información](replication.md#workflows)


**Temas relacionados**

* [Campaign JSAPI](https://experienceleague.adobe.com/es/tools/campaign-api){target="_blank"}
