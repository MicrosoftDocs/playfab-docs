---
title: title_scheduled_function_executed
author: joannaleecy
description: title_scheduled_function_executed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_scheduled_function_executed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Functions/title-scheduled-function-executed)

This event is triggered when a scheduled CloudScript function is executed for a title.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|FunctionExecutionResult|[ExecuteFunctionResult](../data-types/executefunctionresult.md)|The result returned from executing the scheduled function.|
|FunctionName|String|The name of the scheduled function that was executed.|
|ScheduledTask|[NameId](../data-types/nameid.md)|The scheduled task that triggered this function execution.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
