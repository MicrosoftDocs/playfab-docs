---
title: player_authenticated
author: ronnyparedes
description: player_authenticated event.
ms.author: ronnyparedes
ms.date: 02/12/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_authenticated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerIdentity/player-authenticated)

This event is triggered when a player account (master_player_account entity) is authenticated using a player identity from a player identity provider.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|EntityTokenId|String|Unique identifier for the generated master_player_account entity token for authenticating subsequent API calls.|
|IdentityProvider|String|Name of the player identity provider used to authenticate the player identity.|
|IdentityProviderIssuedId|String|Unique ID of the player identity within the player identity provider.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
