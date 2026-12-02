---
title: player_ad_started
author: joannaleecy
description: player_ad_started event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_ad_started

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/AdPlacement/player-ad-started)

This event is triggered when a player starts an ad.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|AdPlacementId|String|Id of the placement|
|AdPlacementName|String|Name of the placement|
|AdUnit|String|Ad unit type|
|RewardId|String|Id of the reward|
|RewardName|String|Name of the reward|
|TitleId|String|The ID of the title to which this player event applies.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
