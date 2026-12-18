---
product: campaign
title: Entregas de campañas de marketing
description: Más información sobre las entregas de campañas de marketing
feature: Campaigns, Resource Management, Cross Channel Orchestration
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d9638cb-0fc9-4d04-a9c5-bcab8f4ebe95
TQID: 'https://experienceleague.adobe.com/2qo8UUeTbMxMJse13-8HOB0dJXoSk0AKpNJamGTaqxs'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '894'
ht-degree: 36%
---
# Entregas de campañas de marketing {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar envíos a una campaña, a iniciar envíos de correo electrónico o móviles y a iniciar envíos de correo directo para que pueda enviarlos una vez que se hayan concedido las aprobaciones.

>[!ENDSHADEBOX]

Orqueste sus envíos en canales múltiples en sus campañas: optimice sus comunicaciones con Adobe Campaign mediante correos electrónicos personalizados, SMS, notificaciones push y mensajes en la aplicación. Puede utilizar medios enriquecidos como vídeos, emojis o GIF, e integrarlos directamente.

Las entregas se pueden crear a través del tablero de la campaña, un flujo de trabajo de la campaña o directamente a través de la descripción general de las entregas. Cuando se crean a partir de una campaña, las entregas se vincularán a esta campaña y se consolidarán en el nivel de la campaña.

## Creación de entregas {#create-deliveries}

Tiene dos formas de añadir envíos a sus campañas de marketing:

* Desde el vínculo **[!UICONTROL Add a delivery]** en el panel de campañas.

  ![Panel de campañas con el vínculo Add a delivery y la nueva ventana de entrega para seleccionar una plantilla y una etiqueta.](assets/campaign_op_add_delivery.png)

  Una vez guardada, la entrega se agrega al panel de campañas.

* Desde un flujo de trabajo de campaña, en la pestaña **[!UICONTROL Targeting and workflows]**, agregando la entrega.

  ![Ficha Targeting and workflows con la paleta Deliveries y un flujo de trabajo que termina en una actividad de entrega.](assets/campaign-wf-delivery.png)

  Una vez iniciado el flujo de trabajo, la entrega se agrega al panel de campañas.

Aprenda a configurar y ejecutar el flujo de aprobación de envíos [en esta página](marketing-campaign-approval.md).

## Inicio de una entrega {#start-a-delivery}

Se puede realizar una entrega una vez que se hayan concedido todas las aprobaciones. El proceso de ejecución de la entrega depende del canal.

* Para las entregas por correo electrónico o por canal móvil, consulte [Iniciar una entrega por correo electrónico o móvil](#start-an-online-delivery)

* Para las entregas de correo postal, consulte [Iniciar una entrega de correo postal](#start-an-offline-delivery)

### Iniciar un envío de correo electrónico o móvil {#start-an-online-delivery}

Una vez concedidas todas las solicitudes de aprobación, el estado de entrega cambia a **[!UICONTROL Pending confirmation]** y se puede iniciar. Los revisores que pueden iniciar la entrega reciben una notificación avisando de que una entrega está listo para iniciarse.

![Resumen de envío con el botón Confirmar envío, que se muestra una vez que se han concedido todas las aprobaciones y el estado es Pendiente.](assets/confirm-delivery.png)

La información también aparece en el panel de control de campañas. El enlace **[!UICONTROL Confirm delivery]** le permite iniciar la entrega.

![Panel de campañas con el vínculo Confirm delivery en una entrega con confirmación pendiente.](assets/confirm-delivery-from-dashboard.png)

La confirmación de la entrega está restringida a administradores y al operador o grupo de operadores mencionados explícitamente en la entrega o en las propiedades de la campaña. Si no se diseña ningún operador, los administradores y el propietario de la campaña pueden aprobarla.

![Pestaña Aprobaciones de propiedades de entrega que muestra los revisores de cada aprobación y de inicio de entrega.](assets/select-delivery-reviewers.png)

Sin embargo, también puede permitir que el propietario de la campaña confirme el envío, incluso si se han definido revisores específicos en las propiedades de entrega o de campaña. Para ello, como administrador, cree la opción **NmsCampaign_Activate_OwnerConfirmation** y configúrela en **1**. Las opciones se administran desde la carpeta **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]** del explorador de Campaign.


### Inicio de una entrega de correo directo {#start-an-offline-delivery}

Una vez concedidas todas las aprobaciones, el estado de entrega cambia a **[!UICONTROL Pending extraction]**. Los archivos de extracción se crean mediante un [flujo de trabajo técnico](../workflow/technical-workflows.md) dedicado que, en una configuración predeterminada, se inicia automáticamente cuando una entrega de correo directo está pendiente de extracción. Cuando un proceso está en curso, se muestra en el panel de control y se puede editar a través de su enlace.

Una vez ejecutado correctamente el flujo de trabajo de extracción, debe aprobar el archivo de extracción (siempre que se haya seleccionado la aprobación del archivo de extracción en la configuración de envío). [Más información](marketing-campaign-approval.md#approve-an-extraction-file).

Siga los pasos a continuación para validar el contenido y enviar el archivo al proveedor:

1. Una vez aprobado el archivo de extracción, puede generar la prueba del correo electrónico de notificación del enrutador. Este mensaje de correo electrónico se crea en función de una plantilla de envíos. Debe ser aprobado.

   Este paso solo está disponible si la opción **[!UICONTROL Enable the sending and validation of proofs (Direct mail)]** se habilitó en la pestaña **[!UICONTROL Approvals]** de los parámetros de campaña avanzados.

   ![Ventana de validación de pruebas con Habilitar el envío y la validación de pruebas (correo postal) seleccionado y un grupo de prueba.](assets/enable-proof-validation.png)

1. Haga clic en el botón **[!UICONTROL Send a proof]** para crear las pruebas.

   El objetivo de la prueba debe haberse definido previamente.

   Puede crear tantas pruebas como sea necesario. Se accede a ellas a través del enlace **[!UICONTROL Direct mail...]** en los detalles del envío.

1. El estado de entrega cambia a **[!UICONTROL To submit]**. Haga clic en el botón **[!UICONTROL Submit proofs]** para ejecutar el proceso de aprobación.

1. El estado de entrega cambia a **[!UICONTROL Proof to validate]** y un botón permite aceptar o rechazar la aprobación.

   Puede aceptar o rechazar esta aprobación o volver al paso de extracción.

1. Una vez aprobada la prueba, el archivo de extracción se envía al enrutador y finaliza la entrega.

### Cálculo de presupuesto y costes {#compute-costs-and-stocks}

La extracción de archivos inicia dos procesos: cálculo de presupuesto y cálculo de existencias. Las entradas del presupuesto se actualizan.

* La pestaña **[!UICONTROL Budget]** le permite administrar los presupuestos de la campaña. El total de las entradas de costes se muestra en el campo **[!UICONTROL Calculated cost]** de la pestaña principal de la campaña y del programa al que pertenece. Las cantidades también se reflejan en el presupuesto de la campaña.

  ![Pestaña Presupuesto de campaña que muestra el presupuesto relacionado, el costo calculado y la lista de líneas de costo por entrega.](assets/campaign-budget-tab.png)

  El coste real se calcula a partir de la información proporcionada por el enrutador. Solo se facturan los mensajes que se han enviado realmente.

* Las existencias se definen en el nodo **[!UICONTROL Administration > Campaign management > Stocks]** del árbol.

  ![Nodo de existencias en el explorador de Campaign con el panel de existencias de los folletos de ventas y sus líneas de existencias.](assets/campaign-stocks.png)

  Estructuras de coste en el nodo **[!UICONTROL Administration > Campaign management > Service providers]**.

  ![Nodo de proveedores de servicios en el explorador de Campaign con el proveedor de impresión azul y su lista de servicios.](assets/campaign-service-providers.png)

  Las líneas de existencias se pueden ver en la sección existencias. Para definir las existencias iniciales, abra una línea de existencias. Las existencias se reducen cada vez que se produce una entrega. Puede definir un nivel de alerta y notificaciones.


  >[!NOTE]
  >
  >Obtenga más información acerca de los presupuestos [en esta sección](providers-stocks-and-budgets.md).
