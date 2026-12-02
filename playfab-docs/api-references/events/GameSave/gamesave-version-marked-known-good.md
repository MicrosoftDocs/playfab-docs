---
title: gamesave_version_marked_known_good
author: alzakrze
description: gamesave_version_marked_known_good event.
ms.author: alzakrze
ms.date: 01/22/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events, gamesave
ms.localizationpriority: medium
---

# gamesave_version_marked_known_good

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/GameSave/gamesave-version-marked-known-good)

This event is triggered when a game save version is marked as known good.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|MarkedAt|DateTime|The time at which the game save version was marked as known good.|
|Version|Int64|The version of the game save that was marked as known good.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]