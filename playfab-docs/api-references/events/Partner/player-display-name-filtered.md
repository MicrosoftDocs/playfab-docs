---
title: player_display_name_filtered
author: joannaleecy
description: player_display_name_filtered event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_display_name_filtered

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Partner/player-display-name-filtered)

This event is triggered when a display name is filtered by community sift only if there is an associated player EntityId for the event.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|DisplayName|String|Value of the display name that was filtered|
|TitleId|String|The ID of the title to which this player event applies.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
