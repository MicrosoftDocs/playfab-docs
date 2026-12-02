---
title: VmUnhealthyEventPayload
author: joannaleecy
description: VmUnhealthyEventPayload data type.
ms.author: jenelleb
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# VmUnhealthyEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/vmunhealthyeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the build.|
|HealthStatus|String|The health status of the virtual machine.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|VmId|String|The ID of the unhealthy virtual machine.|
