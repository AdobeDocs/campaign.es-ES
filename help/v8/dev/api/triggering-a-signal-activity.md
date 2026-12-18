---
title: Activación de una actividad de señal
description: Obtenga información sobre cómo almacenar en déclencheur una actividad de señal con API.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 9f94e98f-fe04-4369-8946-1380e02cdece
TQID: 'https://experienceleague.adobe.com/dBlJVUgC7x6qy7aztj9BLEL9aHnPsLlODzIwI0Ao8QE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 2%
---
# Activación de una actividad de señal {#triggering-a-signal-activity}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a realizar una petición GET para recuperar la URL de déclencheur y una petición POST con los atributos de origen y parámetros para que pueda integrar fácilmente las automatizaciones de Campaign con su sistema externo.

>[!ENDSHADEBOX]

En un flujo de trabajo de Adobe Campaign Standard, puede haber una o más actividades **External signal**. Estas actividades son &quot;oyentes&quot; que esperan a activarse.

Las API de Campaign Standard le permiten almacenar en déclencheur una actividad **Señal externa** para llamar a un flujo de trabajo. La llamada de API puede incluir parámetros que se incorporarán a las variables de evento del flujo de trabajo (un nombre de audiencia para el destinatario, un nombre de archivo para importar, una parte del contenido del mensaje, etc.). De este modo, puede integrar fácilmente las automatizaciones de Campaign con su sistema externo.

>[!NOTE]
>
>Las actividades de señal externa no se pueden activar con más frecuencia que cada 10 minutos y el flujo de trabajo de destino debe estar ya en ejecución.

Para almacenar en déclencheur un flujo de trabajo, siga los pasos a continuación:

1. Realice una solicitud **GET** en el flujo de trabajo para recuperar la URL del déclencheur de actividad de señal externa.

   `GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID>`

1. Realice una solicitud **POST** en la dirección URL devuelta para almacenar en déclencheur la actividad de señal con el parámetro **&quot;source&quot;** en la carga. Este atributo es obligatorio, permite indicar el origen de la solicitud que lo activa.

Si desea llamar al flujo de trabajo con parámetros, agréguelos a la carga útil con el atributo **&quot;parameters&quot;**. La sintaxis consiste en el nombre del parámetro seguido de su valor (se admiten los siguientes tipos: **string**, **number**, **boolean** y **date/time**).

```bash
  -X POST <TRIGGER_URL>
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Cache-Control: no-cache' \
  -H 'X-Api-Key: <API_KEY>' \
  -H 'Content-Type: application/json;charset=utf-8' \
  -H 'Content-Length:79' \
  -i
  -d {
  -d    "source":"<SOURCE>",
  -d    "parameters":{
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",  
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>"
  -d    }
  -d }
```

>[!NOTE]
>
>Al agregar un parámetro a la carga útil, asegúrese de que sus valores **name** y **type** sean coherentes con la información declarada en la actividad Señal externa. Además, el tamaño de la carga útil no debe superar los 64 Ko.

<br/>

***Solicitud de muestra***

Realice una petición GET en el flujo de trabajo.

```bash
-X GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID> \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>'
```

Devuelve la actividad de señal de flujo de trabajo y la URL de déclencheur asociada.

```json
{
"PKey": "<PKEY>",
"activities": {
  "activity": {
    "signal1": {
      ...
      "trigger": {
        "href": "https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger/"
        },
        ...
      }
    }
  }
}
```

Para almacenar en déclencheur una actividad de señal, realice una petición POST en la dirección URL de déclencheur con el &quot;origen&quot;. Agregue los atributos &quot;parameters&quot; si desea llamar al flujo de trabajo con parámetros.

```bash
-X POST https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-i
-d '{
-d "source":"API",
-d "parameters":{
-d    "audience":"audience",
-d    "email":"anna.varney@mail.com",
-d    "template":"05",
-d    "contentURL":"http://www.adobe.com/es",
-d    "test":"true",
-d    "segmentCode":"my segment",
-d    "attribute":"2019-04-03 08:17:19.100Z"}
-d  }'
```

<!-- + réponse -->

Si uno de los parámetros no se declara en la actividad Señal externa, la solicitud POST devuelve el error siguiente, que indica qué parámetro falta.

```text
RST-360011 An error has occurred - please contact your administrator.
'contentURL' parameter isn't defined in signal activity.
XTK-170006 Unable to parse expression 'HandleTrigger(@name, $(source), $({parameters}))'.
RST-360000 Error while assessing 'HandleTrigger(@name, $(source), $({parameters}))' expression ('xtk:workflow:execution/activities/signal/trigger' resource)
```
