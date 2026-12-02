---
title: title_exceeded_limit
author: joannaleecy
description: title_exceeded_limit event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_exceeded_limit

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Extension/title-exceeded-limit)

This event is triggered when a title exceeds a service limit and receives an error.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Details|Object|Additional details about the exceeded limit|
|LimitDisplayName|String|The display name of the limit that was exceeded.|
|LimitId|String|The unique identifier of the limit that was exceeded.|
|LimitValue|double|The limit value that was exceeded.|
|Unit|[MetricUnit](../data-types/metricunit.md)|The unit of the limit that was exceeded.|
|Value|double|The value that exceeded the limit.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
