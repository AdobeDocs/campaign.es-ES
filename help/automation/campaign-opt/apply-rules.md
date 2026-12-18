---
product: campaign
title: Aplicación de reglas de tipología
description: Aprenda a aplicar reglas de tipología
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 4ec3bbe1-fc4c-4b1e-989c-f4dcf8ee8d5e
TQID: 'https://experienceleague.adobe.com/CqL2-BL-DuUY2-tMG4WD-ih3YJw0u3BuIkcL4HavFlg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: e3de776affbaac06f235dce8e03e6bdabbcfcd8a
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 74%
---
# Aplicación de reglas de tipología{#applying-rules}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo aplicar una tipología a una entrega, restringir el campo de aplicación de una regla y ajustar la frecuencia de cálculo para evitar cálculos diarios innecesarios que sobrecargan la base de datos.

>[!ENDSHADEBOX]

## Aplicación de una tipología a una entrega {#apply-a-typology-to-a-delivery}

Para aplicar las reglas de tipología creadas, asócielas a una tipología y, a continuación, haga referencia a esta tipología en su envío.

Para realizar esto, siga los pasos a continuación:

1. Cree una tipología de campaña.

   Se accede a las tipologías a través de la carpeta **[!UICONTROL Administration > Campaign Management > Typology management]** > **[!UICONTROL Typologies]** del explorador de Campaign.

1. Vaya a la pestaña **[!UICONTROL Rules]**, haga clic en el botón **[!UICONTROL Add]** y seleccione las reglas que desea aplicar con esta tipología.

   ![Ficha Reglas de tipología con el botón Agregar y el cuadro de diálogo Agregar reglas que enumera las reglas de tipología que se van a seleccionar](assets/campaign_opt_pressure_sample_1_6.png)

1. Guarde la tipología: se añade a la lista de tipologías existentes.
1. Abra la entrega al que desee aplicar las reglas.
1. Vaya a las propiedades de entrega y abra la pestaña **[!UICONTROL Typology]**.
1. Seleccione la tipología en la lista desplegable.

   ![Propiedades de entrega, ficha Tipología, con la lista desplegable Tipología que enumera la presión de clientes/clientes potenciales](assets/campaign_opt_pressure_sample_1_7.png)

   >[!NOTE]
   >
   >La tipología se puede definir en la plantilla de envíos para que se aplique automáticamente a todas las entregas creadas con esta plantilla.

## Definición de condiciones de aplicación {#define-application-conditions}

Puede restringir el campo de aplicación de una regla según sus necesidades (excepto para reglas de control).

Puede configurar las reglas de tipología para que influyan solo sobre algunos envíos a los que están vinculados o ciertos destinatarios a los que va dirigidos una entrega.

Para definir las condiciones de aplicación de una regla, en la pestaña **[!UICONTROL Edit the rule application conditions...]**, haga clic en la pestaña **[!UICONTROL General]**.

A continuación, use [editor de consultas](../../v8/start/query-editor.md) para definir las condiciones de filtrado. En el siguiente ejemplo, la regla de capacidad respeta solo los envíos con la palabra “oferta” en su etiqueta o los envíos creados antes del 1 de abril de 2013.

![La pestaña General de regla de capacidad con la consulta de condiciones de aplicación en la etiqueta contiene la fecha de oferta y creación](assets/campaign_opt_create_capacity_criterion.png)

>[!NOTE]
>
>En el caso de las reglas de filtrado, puede seleccionar la condición de aplicación de los criterios de filtrado: pueden depender de la entrega o de la descripción de la entrega. [Más información](filtering-rules.md#condition-a-filtering-rule).

## Ajuste de frecuencia de cálculo {#adjust-calculation-frequency}

La mediación se vuelve a ejecutar automáticamente cada noche a través del flujo de trabajo de limpieza de la base de datos. Sin embargo, los valores se pueden guardar más allá de este periodo.

De hecho, algunos cálculos utilizan valores que no cambian diariamente. Por lo tanto, sería irrelevante recalcular los datos todos los días y sobrecargar la base de datos para nada. Por ejemplo, si un proceso enriquece la base de datos de marketing con puntuaciones de tendencia de los clientes y compra información cada semana, no es necesario recalcular los datos basados en estos valores todos los días.

Para hacerlo, el campo **[!UICONTROL Frequency]** en la pestaña **[!UICONTROL General]** permite definir un periodo máximo durante el cual se guarda el objetivo. De forma predeterminada, el valor **0** indica que el cálculo sigue siendo válido hasta la siguiente ejecución de mediación diaria.

Para guardar los resultados más allá de este periodo, introduzca un valor mayor que 12 en el campo **[!UICONTROL Frequency]**: una vez transcurrido este periodo, todas las reglas se vuelven a aplicar.

La opción **[!UICONTROL Re-apply the rule at the start of personalization]** permite aplicar la regla automáticamente durante la fase de personalización, incluso si el periodo indicado en el campo **[!UICONTROL Frequency]** aún es válido.

## Selección de la fase de la aplicación de regla {#selecting-the-rule-application-phase}

Las reglas de tipología se aplican en una secuencia específica durante las fases de objetivo, análisis y personalización de los envíos correspondientes.

### Orden de ejecución {#execution-order}

En el modo de operación estándar, las reglas se aplican en la siguiente secuencia:

1. Reglas de control, si se aplican al principio del objetivo.
1. Reglas de filtrado:

   * Reglas de aplicación nativas para la calificación de direcciones: dirección definida/dirección no verificada/dirección en lista de bloqueados/dirección en cuarentena/calidad de la dirección.
   * Reglas de filtrado definidas por el usuario.
   * Deduplicación sobre la dirección o el identificador (se aplica si es necesario).

1. Reglas de presión.
1. Reglas de capacidad.
1. Reglas de control, si se aplican al final del objetivo.
1. Reglas de control, si se aplican al inicio de la personalización. Si las reglas de usuario (filtrado/presión/capacidad) han caducado y necesitan ser recalculadas, se aplican durante este paso.
1. Reglas de control, si se aplican al final de la personalización.

>[!NOTE]
>
>Si trabaja con el módulo Campaign Interaction, las reglas de elegibilidad se aplican al mismo tiempo que las reglas de filtrado (para ofertas encontradas en las descripciones de entrega) o durante la fase de personalización, durante la llamada al motor de ofertas.

Puede adaptar la secuencia de ejecución de las reglas que tienen el mismo tipo utilizando el campo correspondiente en la pestaña **[!UICONTROL General]** de la regla. Cuando se ejecutan varias reglas durante la misma fase de procesamiento de mensajes, se puede configurar su secuencia de ejecución en el campo **[!UICONTROL Execution sequence]**.

Por ejemplo, una regla de presión con un orden de ejecución de 20 se ejecuta antes que una regla de presión con un orden de ejecución de 30.

### Reglas de control {#control-rules}

Para las reglas **[!UICONTROL Control]**, puede decidir en qué punto del ciclo de vida de la entrega se aplica la regla: antes o después del objetivo, al inicio de la personalización, al final del análisis. En la pestaña **[!UICONTROL Phase]** de la regla de tipología, seleccione el valor que se deba aplicar en la lista desplegable del campo **[!UICONTROL General]**.

![Pestaña General de regla de tipología de control con la lista desplegable Fase que enumera las cuatro fases de la aplicación](assets/campaign_opt_define_control_phase.png)

Los valores posibles son:

* **[!UICONTROL At the start of targeting]**

  Para evitar que el paso de personalización se ejecute en caso de errores, puede aplicar la regla de control aquí.

* **[!UICONTROL After targeting]**

  Si necesita conocer el volumen del destino para aplicar la regla de control, seleccione esta fase.

  Por ejemplo, la regla de control **[!UICONTROL Check proof size]** se aplica después de cada fase de objetivos: esta regla evita la personalización de los mensajes si hay demasiados destinatarios de prueba.

* **[!UICONTROL At the start of personalization]**

  Esta fase debe estar seleccionada si el control afecta a la aprobación de la personalización de mensajes. La personalización del mensaje se lleva a cabo durante la fase de análisis.

* **[!UICONTROL At the end of the analysis]**

  Cuando una comprobación requiera que se complete la personalización de mensajes, seleccione esta fase.

## Configuraciones adicionales {#additional-configurations}

### Control del tráfico SMTP saliente {#control-outgoing-smtp-traffic}

Como opción, puede utilizar el campo **[!UICONTROL Managing affinities with IP addresses]** para relacionar envíos al servidor de entrega (MTA) con esta afinidad. Esto permite limitar el número de correos electrónicos para envíos específicos hacia equipos o direcciones de salida.

![Ficha General de tipología con el campo Afinidad en Administración de afinidades con direcciones IP](assets/campaign_opt_select_ip_affinity.png)

>[!NOTE]
>
>La administración de la afinidad no se aplica a tipologías de **[!UICONTROL Filtering]**.

<!--
>Affinities are defined in the instance configuration file, on the Adobe Campaign server. For more on this, refer to [this section](../../installation/using/about-initial-configuration.md).
-->

### Optimización de la campaña y marketing distribuido {#campaign-optimization-and-distributed-marketing}

La pestaña **[!UICONTROL Distributed Marketing]** permite definir la reasignación de tipologías y las reglas que se aplican cuando una campaña compartida se ha solicitado o está reservada. Las reglas o tipologías definidas para una entidad local (vinculadas a las reglas o tipologías definidas a nivel de la entidad central) sustituyen a las reglas o tipologías vinculadas a la entidad central. La reasignación le permite adaptar las reglas de la entidad central a las entidades locales que encargan la campaña.

![Ficha de marketing distribuido de tipología con la entidad organizativa y los campos de tipología central asociados](assets/simu_campaign_opti_distrib_mkg.png)

>[!NOTE]
>
>En las tipologías y en las reglas de tipologías, se añade la pestaña **[!UICONTROL Distributed Marketing]** si la licencia incluye esta opción: compruebe el contrato de licencia.\
>Para obtener más información sobre marketing distribuido, consulte [Introducción al marketing distribuido](../distributed-marketing/about-distributed-marketing.md).
