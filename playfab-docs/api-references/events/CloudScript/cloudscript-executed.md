---
title: cloudscript_executed
author: ronnyparedes
description: cloudscript_executed event.
ms.author: ronnyparedes
ms.date: 02/06/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# cloudscript_executed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CloudScript/cloudscript-executed)

This event is triggered when a CloudScript function is executed.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|CloudScriptExecutionResult|[ExecuteCloudScriptResult](../data-types/executecloudscriptresult.md)|The details of the execution result.|
|FunctionName|String|Name of the CloudScript function that was executed.|
|Source|String|The source that caused the function to be executed; PlayStreamV2, Task.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]