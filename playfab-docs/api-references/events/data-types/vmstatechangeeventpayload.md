---
title: VmStateChangeEventPayload
author: valexao
description: VmStateChangeEventPayload data type.
ms.author: vorelien
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# VmStateChangeEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/vmstatechangeeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the multiplayer server build that regions were updated on.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|VmId|String|The virtual machine ID of the multiplayer vm.|
|State|String|The multiplayer virtual machine's state to report on.|
|DurationSeconds|ulong|The amount of time spent getting to this state.|
