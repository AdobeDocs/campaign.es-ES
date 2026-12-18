---
product: campaign
title: Creación de una encuesta “recomendar a un amigo”
description: Obtenga información sobre los pasos para crear un formulario “recomendar a un amigo”
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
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
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 67%
---
# Caso de uso: Creación de un formulario de referencia{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear un formulario web con un bloque de recomendación, a vincular al referente al destinatario secundario en un script y a enviar un mensaje al destinatario secundario para que pueda permitir que los destinatarios indiquen a un amigo por correo electrónico.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Las encuestas no están disponibles para [implementaciones de FDAC de Campaign](../../architecture/enterprise-deployment.md).



En este ejemplo queremos ofrecer una competencia a los destinatarios de la base de datos. El formulario web incluye una sección para introducir respuestas y otra para recomendar a un amigo introduciendo su dirección de correo electrónico.

![Formulario de competencia con área de identificación, área de prueba con preguntas aleatorias y área de invitación para recomendar a un amigo](assets/s_ncs_admin_survey_viral_sample_0.png)

Los bloques de identificación y competencia se crean siguiendo los procesos descritos anteriormente.

Para configurar y crear el bloque de recomendación, siga estos pasos:

1. Cree un formulario web de competencia con preguntas y un campo para introducir la información de contacto de un amigo, como se muestra a continuación:

   ![Estructura de formulario de la competencia con una sección de identificación, un juego y una referencia con campos de contacto de amigos](assets/s_ncs_admin_survey_viral_sample_2.png)

   El campo **Su mensaje** le permite introducir un mensaje para el destinatario del reenvío. El remitente de la entrega debe también introducir su **Apellido**, **Nombre** y **Correo electrónico**.

   La información introducida en los campos se almacena en una tabla específica conocida como tabla de visitante.

   >[!NOTE]
   >
   >Si el destinatario no ha dado su consentimiento, no puede almacenarlas con los destinatarios de la base de datos. Se almacenarán temporalmente en la tabla **visitor** (**nms:visitor**) diseñada para campañas de marketing viral. Esta tabla se purga periódicamente gracias a las operaciones de **limpieza**.
   >
   >En este ejemplo, queremos dirigirnos a los destinatarios para sugerirles que participen en la competición recomendada por el remitente del reenvío. Sin embargo, en este mensaje también deseamos ofrecerles una suscripción a uno de nuestros servicios de información. Si se suscriben, se los puede almacenar en la base de datos.

   ![Estructura del formulario con el campo Su apellido en la sección Referir a un amigo seleccionada](assets/s_ncs_admin_survey_viral_sample_5.png)

   El contenido de los campos relativos al destinatario del reenvío se utilizan en la secuencia de comandos de creación de perfiles y en el mensaje enviado a ellos.

1. Comience creando una secuencia de comandos para vincular al remitente del reenvío con el destinatario del mismo.

   Contiene las siguientes instrucciones:

   ![Diagrama de formulario con el cuadro de secuencia de comandos de información de destinatario del reenvío abierto, que establece los campos id de visitante, URL de reenvío y referente](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   El apellido, el nombre y la dirección de correo electrónico introducidos en el bloque de identificación de página se identifican como el apellido, el nombre y la dirección de correo electrónico del remitente del reenvío. Estos campos se vuelven a introducir en el cuerpo del mensaje enviado al destinatario del reenvío.

   El valor APP5 coincide con el nombre interno del formulario web: esta información le permite conocer el origen del destinatario del reenvío, es decir, vincular al visitante al formulario web en función del que se crearon.

1. El cuadro de almacenamiento le permite recopilar información y almacenarla en la base de datos.

   ![Cuadro de diálogo de almacenamiento con el elemento de visitante seleccionado en las opciones de reconciliación para almacenar al destinatario secundario](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. A continuación, cree la plantilla de envío relacionada con el servicio de información creado durante el paso 1. Se selecciona en el campo **[!UICONTROL Choose scenario]** del servicio de información.

   La plantilla de envío utilizada para crear el mensaje de oferta de reenvío contiene la siguiente información:

   ![Invitar a un amigo a enviar una plantilla con un asunto y contenido de HTML que utilice campos de personalización](assets/s_ncs_admin_survey_viral_sample_7.png)

   Esta plantilla tiene las siguientes características:

   * Seleccione la tabla de visitantes como asignación de destino.

     ![Cuadro de diálogo de Select Target con Visitantes (nms:visitor) seleccionados como asignación de destino de la entrega](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * La información de contacto del destinatario del reenvío, así como la información sobre el remitente del reenvío, se toma de la tabla del visitante. Se inserta mediante el botón de personalización.

     ![Menú Personalization en el contenido de la entrega, submenú Visitante con los campos Apellido, Nombre, Correo electrónico y Referente](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * Esta plantilla contiene un vínculo al formulario de competencia y el vínculo de suscripción para que el destinatario del reenvío se suscriba al boletín informativo.

     El vínculo de suscripción se inserta mediante un bloque de personalización. De forma predeterminada, permite suscribir los perfiles al servicio del **boletín informativo.** Este bloque de personalización se puede cambiar para adaptarse a sus necesidades, por ejemplo para suscribirse a un servicio diferente.

   * El nombre interno (remitente del reenvío) se utiliza en la secuencia de comandos de envío de mensajes como se muestra a continuación.

   >[!NOTE]
   >
   >Consulte la [documentación de Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=es){target="_blank"} para obtener más información sobre las plantillas de envío.

1. Cree la segunda secuencia de comandos para enviar los mensajes de suscripción.

   ![Caja de scripts para el almacenamiento del referente y el envío de mensajes, con código que pone en cola la notificación por correo electrónico de referencia al destinatario del reenvío](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. Publique el formulario de competencia y envíe una invitación a los destinatarios del objetivo inicial. Cuando uno de ellos invita a un amigo, se crea una entrega basado en la plantilla de **oferta de reenvío**.

   ![Se ha completado una página de prueba con una sección de Invitar a un amigo y la lista de entregas muestra esa entrega en curso](assets/s_ncs_admin_survey_viral_sample_8.png)

   El destinatario del reenvío se añade a la carpeta del visitante en el **[!UICONTROL Administration > Visitors node]**:

   ![Carpeta de visitantes que enumera el destinatario secundario, con la ficha General del visitante que muestra el nombre, el correo electrónico y el destinatario secundario](assets/s_ncs_admin_survey_viral_sample_9.png)

   Su perfil contiene la información introducida por el remitente del reenvío. Se almacena en función de las configuraciones introducidas en la secuencia de comandos del formulario. Si decide suscribirse al boletín informativo, se guardan en la tabla de destinatarios.
