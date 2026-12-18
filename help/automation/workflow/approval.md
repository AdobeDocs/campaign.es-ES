---
product: campaign
title: Aprobación
description: Aprobación
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9e57d21c-ce16-448d-97f1-8c6844acb37b
TQID: 'https://experienceleague.adobe.com/wmqV-ZCTwYaGQHTxIZ3iZpv9cTR4TrGDtXuV-YfF1Io'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '646'
ht-degree: 82%
---
# Aprobación{#approval}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a asignar una tarea de aprobación a los operadores, personalizar el mensaje que reciben y definir las posibles respuestas para que pueda permitir que el flujo de trabajo realice otras tareas mientras espera una respuesta.

>[!ENDSHADEBOX]

Una tarea de **Approval** implica la participación de un operador. Al operador se le asigna una tarea y puede responder por correo electrónico, utilizando la página web vinculada en el mensaje del correo electrónico o a través de la consola.

## Asignación de tareas {#task-assignment}

De forma predeterminada, la aprobación se le asigna a un grupo de operadores. Este grupo representa una función, por ejemplo, un “grupo de contenido del boletín informativo” o “grupo de objetivos del boletín informativo”. Cada operador del grupo puede responder, pero solo se tiene en cuenta la primera respuesta (excepto en caso de varias aprobaciones).

Si es necesario, puede asignar la tarea de aprobación a un solo operador o a un conjunto de operadores definidos por un filtro.

* Para seleccionar un solo operador, seleccione el valor **[!UICONTROL Operator]** en el campo **[!UICONTROL Assignment type]** y seleccione el operador correspondiente en la lista desplegable del campo **[!UICONTROL Assignee]**.

  ![Actividad de aprobación con la lista de tipo de asignación abierta y el operador resaltado](assets/s_advuser_validation_box_assign.png)

  >[!CAUTION]
  >
  >Sólo el operador elegido estará autorizado a aprobar la tarea.

* Puede definir una consulta para filtrar los operadores de aprobación. Para ello, en el campo **[!UICONTROL Assignment type]** seleccione el valor **[!UICONTROL Filter]** y haga clic en el vínculo **[!UICONTROL Advanced parameters...]** para definir las condiciones de filtrado, como se muestra en el siguiente ejemplo:

  ![Actividad de aprobación establecida en Filtro, con parámetros avanzados y condiciones de filtrado donde Departamento es igual a un valor](assets/s_advuser_validation_box_filter.png)

En caso de una sola aprobación, la transición correspondiente a la opción de operador se activa y la tarea finaliza: los demás operadores no pueden responder.

En caso de varias aprobaciones, se habilitan las transiciones correspondientes a la opción de cada operador. La tarea finaliza cuando han respondido todos los operadores del grupo o si ha caducado la tarea.

Esta actividad no bloquea el procesamiento y el flujo de trabajo puede realizar otras tareas mientras espera una respuesta.

Un operador puede aprobar las tareas asignadas a ese operador desde la consola del cliente. Un operador con derechos de administrador puede ver y eliminar las tareas asignadas a cualquier operador, pero no puede responder a ellas.

Modificar el título o el cuerpo del mensaje de la actividad no afecta a las tareas actuales, sino que modifica las posibles elecciones que directamente afectan a las tareas actuales, que heredan automáticamente la nueva lista de opciones.

Se puede acceder a las tareas de tipo de **Approval** desde el nodo **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]**: los operadores pueden acceder al formulario de aprobación directamente a través de esta vista.

![Lista de aprobaciones pendientes con la ventana de aprobación de tarea que muestra el mensaje, botón Opción Sí o No y botón Aprobar](assets/s_advuser_validation_from_console.png)

## Propiedades {#properties}

Las variables personalizadas se pueden utilizar en el mensaje enviado a los revisores. Pueden insertarse en el título o en el cuerpo del mensaje.

![Actividad de aprobación con un menú de personalización usado para insertar variables de actividad y evento en el campo Título](assets/edit_validation.png)

Este campo **[!UICONTROL Title]** contiene el título del mensaje: Este es el asunto del mensaje de correo electrónico enviado. El título, así como el cuerpo del mensaje, son plantillas JavaScript y, por tanto, contienen valores calculados según el contexto del flujo de trabajo.

La sección inferior del editor permite definir la lista de posibles respuestas. Hay una transición correspondiente a cada respuesta. El nombre es el identificador interno y la etiqueta es el texto que se mostrará en la lista de opciones.

Haga clic en el enlace **[!UICONTROL Advanced parameters...]** para seleccionar la plantilla de envío que desea utilizar para notificar a los operadores. La plantilla predeterminada (nombre interno &#39;notifyAssignee&#39;) toma el título y el mensaje y añade un vínculo a la página web que se utiliza para responder.

Esta plantilla se puede modificar para personalizar el diseño del mensaje, pero es preferible realizar una copia. El mecanismo de objetivo (archivo externo, asignación de destino) no debe modificarse porque es necesario para que las notificaciones funcionen correctamente.

Se muestra un ejemplo de aprobación en [Definición de aprobaciones](define-approvals.md).

## Parámetros de salida {#output-parameters}

* **[!UICONTROL response]**

  Comentario relacionado con la respuesta

* **[!UICONTROL responseOperator]**

  Identificador del operador que ha respondido. Este campo es un valor numérico, pero un campo **[!UICONTROL String]**.
