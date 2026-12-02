---
title: title_data_updated
author: ronnyparedes
description: title_data_updated event.
ms.author: ronnyparedes
ms.date: 02/12/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_data_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/TitleData/title-data-updated)

This event is triggered when title data is updated.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Keys|String[]|The keys that were updated.|
|OverrideLabel|String|The override label. Empty if primary title data.|
|TitleDataType|[TitleDataType](../data-types/titledatatype.md)|The type of title data.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
