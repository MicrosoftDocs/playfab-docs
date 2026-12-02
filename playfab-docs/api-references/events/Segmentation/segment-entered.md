---
title: segment_entered
author: joelku
description: segment_entered event.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# segment_entered

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Segmentation/segment-entered)

This event is triggered when a profile enters a segment.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|SegmentId|String|The ID of the segment that had a status change.|
|SegmentName|String|The friendly name of the segment.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
