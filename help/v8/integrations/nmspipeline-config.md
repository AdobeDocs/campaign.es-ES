---
product: campaign
title: Opción de canalización NmsPipeline_Config
description: Opción de canalización NmsPipeline_Config
feature: Triggers
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 90%
---

# Opción de canalización NmsPipeline_Config {#nmspipeline_config}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar la opción NmsPipeline_Config con nombres de déclencheur o un comodín y asigne un parámetro de consumidor único a cada entorno para que pueda enviar una copia del mensaje a cada instancia.

>[!ENDSHADEBOX]

Una vez que la autenticación funcione, [!DNL pipelined] puede recuperar los eventos y procesarlos. Solo procesa activadores configurados en Adobe Campaign e ignora al resto. El activador debe haberse generado desde Analytics y haber sido transferido a la canalización de antemano.
La opción también se puede configurar con un comodín para capturar todos los activadores independientemente del nombre.

La configuración de los activadores se realiza en una opción, en **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**. El nombre de la opción es **[!UICONTROL NmsPipeline_Config]**. El tipo de datos es &quot;texto largo&quot; en formato JSON.

Este ejemplo especifica dos activadores.

Pegue el código JSON de esta plantilla en el valor de la opción. Asegúrese de quitar los comentarios.

```
{
    "topics": [ // list of "topics" that the pipelined is listening to.
        {
            "name": "triggers", // Name of the first topic: triggers.
            "consumer": "customer_dev", // Name of the instance that listens. 
            "triggers": [ // Array of triggers. 
                {
                    "name": "3e8a2ba7-fccc-49bb-bdac-33ee33cf02bf", // TriggerType ID from Analytics 
                    "jsConnector": "cus:triggers.js" // Javascript library holding the processing function.
                }, {
                    "name": "2da3fdff-13af-4c51-8ed0-05802a572e94", // Second TriggerType ID 
                    "jsConnector": "cus:triggers.js" // Can use the same JS for all.
                },
            ]
        }
    ]
}
```

Este segundo ejemplo detecta todos los activadores.

```
{
 "topics": [
    {
      "name": "triggers",
      "consumer":  "customer_dev",
      "triggers": [
        {
          "name": "*",
          "jsConnector": "cus:pipeline.js"
        }
      ]
    }
 ]
 }
```

>[!NOTE]
>
>El valor UID [!DNL Trigger] de un nombre de desencadenador específico en la interfaz de Analytics se encuentra como parte de los parámetros de cadena de consulta de URL en la interfaz Activadores. El UID triggerType se pasa al flujo de datos de la canalización y el código se puede escribir en pipeline.JS para asignar el UID de activador a una etiqueta fácil de usar que se pueda almacenar en la columna Nombre del activador en el esquema pipelineEvents.

## El parámetro de consumidor {#consumer-parameter}

La canalización funciona con un modelo de &quot;proveedor y consumidor&quot;. Puede haber muchos consumidores en la misma cola. Los mensajes se &quot;consumen&quot; únicamente para un consumidor individual. Cada consumidor obtiene su propia &quot;copia&quot; de los mensajes.

El parámetro &quot;Consumidor&quot; identifica la instancia como uno de estos consumidores. Es la identidad de la instancia que llama a la canalización. Puede rellenarla con el nombre de la instancia. El servicio de canalización realiza un seguimiento de los mensajes recuperados por cada consumidor. El uso de diferentes consumidores para diferentes instancias garantiza que todos los mensajes se envíen a cada instancia.

## Cómo configurar la opción Canalización {#configure-pipeline-option}

Añada o edite los activadores de Experience Cloud en la matriz “activadores”; no edite el resto.
Asegúrese de que JSON sea válido con la ayuda de este [sitio web](https://jsonlint.com/).

* &quot;nombre&quot; es el ID del activador. Un comodín &quot;*&quot; captura todos los activadores.
* &quot;Consumidor&quot; es cualquier cadena única que identifica de forma exclusiva la instancia de nlserver. Normalmente puede ser el nombre de la instancia. Para varios entornos (dev/stage/prod), asegúrese de que sea único para cada uno de ellos para que cada instancia obtenga una copia del mensaje.
* [!DNL Pipelined] también admite el tema &quot;alias&quot;.

Reinicie [!DNL pipelined] después de realizar los cambios.
