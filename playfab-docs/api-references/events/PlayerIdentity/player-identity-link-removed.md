---
title: player_identity_link_removed
author: ronnyparedes
description: player_identity_link_removed event.
ms.author: ronnyparedes
ms.date: 02/12/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_identity_link_removed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerIdentity/player-identity-link-removed)

This event is triggered when a player identity from a player identity provider is unlinked from a master_player_account entity. After unlinking, the player identity may no longer be used to authenticate the master_player_account.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|IdentityLinkId|String|Unique identifier of the removed link between the player identity and master_player_account.|
|IdentityProvider|String|Name of the player identity provider in which the unlinked identity exists.|
|IdentityProviderIssuedId|String|Unique identifier of the unlinked player identity, as assigned by the player identity provider.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
