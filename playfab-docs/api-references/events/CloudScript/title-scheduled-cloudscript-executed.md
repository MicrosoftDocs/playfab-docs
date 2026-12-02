---
title: title_scheduled_cloudscript_executed
author: joannaleecy
description: title_scheduled_cloudscript_executed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_scheduled_cloudscript_executed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CloudScript/title-scheduled-cloudscript-executed)

This event is triggered when a CloudScript function is run by a scheduled task.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|CloudScriptExecutionResult|[ExecuteCloudScriptResult](../data-types/executecloudscriptresult.md)|Result of the CloudScript function, including an error information. Useful for debugging.|
|FunctionName|String|Name of the CloudScript function that was called.|
|ScheduledTask|[NameId](../data-types/nameid.md)|Scheduled task that called the CloudScript|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
