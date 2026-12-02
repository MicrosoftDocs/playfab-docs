---
title: VmAssignedEventPayload
author: joannaleecy
description: VmAssignedEventPayload data type.
ms.author: jenelleb
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# VmAssignedEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/vmassignedeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|AssignmentEventTimestamp|DateTime|The time (UTC) the virtual machine was assigned.|
|BillingAssignmentCorrelationId|String|The GUID string ID of the billing assignment.|
|BuildId|String|The GUID string ID of the build.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|SessionId|String|The GUID string ID of the session.|
|VmId|String|The ID of the virtual machine that was assigned.|
