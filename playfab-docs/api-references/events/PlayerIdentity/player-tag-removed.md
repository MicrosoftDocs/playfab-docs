---
title: player_tag_removed
author: joannaleecy
description: player_tag_removed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_tag_removed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerIdentity/player-tag-removed)

This event is triggered when a tag is removed from a player profile.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Namespace|String|Namespace for this tag|
|TagName|String|Name of the tag that is removed.|
|TitleId|String|The ID of the title to which this player event applies.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
