---
title: VmUnassignmentStartedEventPayload
author: joannaleecy
description: VmUnassignmentStartedEventPayload data type.
ms.author: jenelleb
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# VmUnassignmentStartedEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/vmunassignmentstartedeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|AssignmentDurationMs|double|The duration (milliseconds) that the VM has been assigned.|
|BillingAssignmentCorrelationId|String|The GUID string ID of the billing assignment.|
|BuildId|String|The GUID string ID of the build.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|SessionId|String|The GUID string ID of the session.|
|UnassignmentEventTimestamp|DateTime|The time (UTC) the virtual machine unassignment started.|
|VmId|String|The virtual machine ID that is being unassigned.|
|VmOs|String|The virtual machine's operating system.|
