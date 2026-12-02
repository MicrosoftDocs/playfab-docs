---
title: MonitoringOutputSavedEventPayload
author: valexao
description: MonitoringOutputSavedEventPayload data type.
ms.author: vorelien
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# MonitoringOutputSavedEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/monitoringoutputsavedeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the build.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|ServerId|String|The multiplayer server ID.|
|SessionId|String|The GUID string ID of the session.|
|VmId|String|The virtual machine ID the multiplayer server is located on.|
|IsVmLevel|bool|True if the monitoring output was not associated with a running server.|
