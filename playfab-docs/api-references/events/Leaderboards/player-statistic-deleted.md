---
title: player_statistic_deleted
author: joannaleecy
description: player_statistic_deleted event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_statistic_deleted

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Leaderboards/player-statistic-deleted)

This event is triggered when a player statistic is deleted.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|StatisticId|uint32|Unique ID of the statistic that was deleted.|
|StatisticName|String|Name of the statistic that was deleted.|
|StatisticPreviousValue|int32|Old value of the statistic, before being deleted.|
|TitleId|String|The ID of the title to which this player event applies.|
|Version|uint32|Version of the statistic. This is relevant for statistics that reset, since each time the statistic resets the version increments.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
