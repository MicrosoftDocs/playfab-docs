---
title: title_statistic_version_changed
author: joannaleecy
description: title_statistic_version_changed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_statistic_version_changed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Leaderboards/title-statistic-version-changed)

This event is triggered when the version of a statistic changes, causing its leaderboard to reset.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|ScheduledResetInterval|[StatisticResetIntervalOption](../data-types/statisticresetintervaloption.md)|The interval on which the statistic leaderboard was configured to reset, if any.|
|ScheduledResetTime|DateTime|The time at which the statistic leaderboard was configured to reset, if any.|
|StatisticName|String|Unique name of the statistic.|
|StatisticVersion|uint32|Version of the statistic, following the update.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]