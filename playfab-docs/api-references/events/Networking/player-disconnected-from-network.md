---
title: player_disconnected_from_network
author: raulalbertog
description: player_disconnected_from_network event.
ms.author: raulalbertog
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_disconnected_from_network

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Networking/player-disconnected-from-network)

This event is triggered when a player disconnects from a network.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|LoginIdentityProvider|String|The identity provider used for login.|
|RegionName|String|The region name associated with the relay.|
|ChatDurationInMs|uint64|The total duration of chat time in milliseconds.|
|ConnectedDurationInMs|uint64|The total duration the player was connected to the network in milliseconds.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
