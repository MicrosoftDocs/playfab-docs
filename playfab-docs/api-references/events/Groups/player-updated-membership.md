---
title: player_updated_membership
author: joannaleecy
description: player_updated_membership event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_updated_membership

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Groups/player-updated-membership)

This event is triggered when a player's membership is updated.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|MembershipId|String|The unique identifier for the membership.|
|MembershipName|String|The name of the membership.|
|MembershipValue|[PlayerMemberships](../data-types/playermemberships.md)|The current membership value after the update.|
|PreviousMembershipValue|[PlayerMemberships](../data-types/playermemberships.md)|The previous membership value before the update.|
|SetViaOverride|Boolean|Whether the membership was set via an override.|
|TitleId|String|The ID of the title to which this player event applies.|
|UpdatedSubscription|[Subscriptions](../data-types/subscriptions.md)|The subscription that was updated.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
