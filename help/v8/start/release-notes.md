---
title: Notas de la versión de Campaign v8
description: Última versión de Campaign v8
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 756c44a41a1e0020f33ea6690189d5b91140e861
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# Últimas versiones {#latest-release}

En esta página se indican las nuevas funciones, mejoras y correcciones que se incluyen con las **últimas versiones** de la versión 8 de Campaign (consola). Obtenga más información sobre las versiones y actualizaciones de Campaign en [esta página](upgrades.md). Otras versiones se indican en la sección Versiones anteriores de esta documentación.

## Versión 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>La versión 8.10.1 es una versión de disponibilidad limitada (LA).

_26 de noviembre de 2026_

### Funciones {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Filtrado de lectura de esquema vinculado**: Las restricciones de lectura de nivel de esquema ahora también se aplican a los datos a los que se accede a través de esquemas vinculados, incluidas las consultas de flujo de trabajo y los enriquecimientos. Anteriormente, estos filtros se aplicaban únicamente cuando el esquema protegido era la dimensión de consulta principal. Esta capacidad está deshabilitada de forma predeterminada. Para habilitarlo en una instancia, cree la opción **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** con el valor 1. (NEO-86385)

### Mejoras {#improvements-8-10-1}

* Se ha reducido el uso de memoria para las cargas de Amazon S3. Ahora, los datos de carga de varias partes se transmiten directamente desde el disco en lugar de almacenarse en la memoria intermedia, lo que impide que el uso de la memoria aumente con el tamaño del archivo exportado. (NEO-96666)
* Se ha mejorado la ejecución de la campaña. Los envíos continuos que ya se han iniciado, se están reintentando, se han pausado o se están cancelando ya no se cuentan como trabajos en ejecución, lo que evita retrasos innecesarios en la ejecución de la campaña. (NEO-98699)

### Correcciones {#fixes-8-10-1}

* Se ha corregido un problema por el que faltaban superposiciones en el informe de clics activos en los vínculos que contenían referencias de caracteres decimales de HTML. El rastreo de clics y el recuento reales no se vieron afectados. (NEO-95898)
