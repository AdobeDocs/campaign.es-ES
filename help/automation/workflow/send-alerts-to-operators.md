---
product: campaign
title: Envío de alertas personalizadas a operadores
description: Descubra más información sobre cómo enviar alertas personalizadas a operadores
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 68%
---
# Envío de alertas personalizadas a operadores{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a guardar la población de la consulta en una variable de instancia, probar el recuento de población y configurar la actividad Alerta para que pueda incluir campos de la población objetivo en una alerta enviada a un operador.

>[!ENDSHADEBOX]

En este ejemplo, deseamos enviar una alerta a un operador con el nombre de los perfiles que abrieron una newsletter, pero que no hicieron clic en el vínculo que contenía.

Los campos de nombre y apellido de los perfiles se vinculan a la dimensión de segmentación **[!UICONTROL Recipients]**, mientras que la actividad **[!UICONTROL Alert]** está vinculada al **[!UICONTROL Operator]** de la dimensión de segmentación. Como resultado, no hay ningún campo disponible entre los dos dimensiones de segmentación para realizar una reconciliación y recuperar los campos Nombre y Apellido, y mostrarlos en la actividad de Alerta.

El proceso consiste en crear un flujo de trabajo como se muestra a continuación:

1. Utilice una actividad **[!UICONTROL Query]** para segmentar los datos.
1. Agregue una actividad **[!UICONTROL JavaScript code]** al flujo de trabajo para guardar la población de la consulta en la variable de la instancia.
1. Utilice una actividad **[!UICONTROL Test]** para comprobar el recuento de población.
1. Utilice una actividad **[!UICONTROL Alert]** para enviar una alerta a un operador, según el resultado de la actividad **[!UICONTROL Test]**.

![Flujo de trabajo con una actividad query, JavaScript code y Test; la rama True lleva a una actividad Alert, False al End 2.](assets/uc_operator_1.png)

## Guardado de la población en la variable de instancia {#saving-the-population-to-the-instance-variable}

Agregue el código siguiente a la actividad **[!UICONTROL JavaScript code]**.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Asegúrese de que el código Javascript corresponde con la información de su flujo de trabajo:

* La etiqueta **[!UICONTROL queryDef schema]** debe corresponder al nombre de la dimensión de segmentación utilizado en la actividad de consulta.
* La etiqueta **[!UICONTROL node expr]** debe corresponder al nombre de los campos que se desea recuperar.

![Script de código JavaScript con el esquema queryDef temp:query y los nodos firstName y lastName de destino resaltados.](assets/uc_operator_3.png)

Para recuperar dicha información, siga los pasos siguientes:

1. Haga clic con el botón derecho en la transición saliente desde la actividad **[!UICONTROL Query]** y seleccione **[!UICONTROL Display the target]**.

   ![Haga clic con el botón secundario en el menú de la transición saliente de la actividad Consulta con Mostrar el destino seleccionado.](assets/uc_operator_4.png)

1. Haga clic con el botón derecho en la lista y, luego, seleccione **[!UICONTROL Configure list]**.

   ![Registros de la lista de destinos con el menú contextual abierto y la lista Configurar seleccionada.](assets/uc_operator_5.png)

1. Los nombres de las dimensiones y los campos de segmentación de consulta se muestran en la lista.

   ![Configure la pestaña Columnas de lista que muestra el elemento raíz query temp:query resaltado y sus campos de dimensión de segmentación.](assets/uc_operator_6.png)

## Prueba del recuento de población {#testing-the-population-count}

Añada el código siguiente a la actividad **[!UICONTROL Test]** para comprobar si la población segmentada contiene al menos 1 perfil.

```
var.recCount>0
```

![Prueba la actividad con una bifurcación condicional True usando la condición vars.recCount>0 y una bifurcación False predeterminada.](assets/uc_operator_7.png)

## Configuración de la alerta {#setting-up-the-alert}

Ahora que la población ha sido añadida a la variable de la instancia con los campos deseados, puede añadir esta información en la actividad **[!UICONTROL Alert]**.

Para ello, añada a la pestaña **[!UICONTROL Source]** el siguiente código:

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>El comando **[!UICONTROL <%= item.target.recipient.@fieldName %>]** permite agregar uno de los campos que se han guardado en la variable de instancia a través de la actividad **[!UICONTROL JavaScript code]**.\
>Puede agregar tantos campos como desee, siempre que se hayan insertado en el código JavaScript.

![Actividad de alerta asignada a un operador, con un mensaje que recorre en bucle los elementos guardados para mostrar el nombre y los apellidos.](assets/uc_operator_8.png)
