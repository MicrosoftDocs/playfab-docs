---
title: BuildRegionUtilizationEventPayload
author: valexao
description: BuildRegionUtilizationEventPayload data type.
ms.author: vorelien
ms.date: 11/13/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# BuildRegionUtilizationEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/buildregionutilizationeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the multiplayer server build that regions were updated on.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|Active|Int|The number of active servers.|
|StandingBy|Int|The number of standingby servers.|
|Propping|Int|The number of servers still downloading game resources.|
|Total|Int|The total number of servers.|
|VmCount|Int|The total number of running virtual machines.|
