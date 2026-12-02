---
title: access_policy_updated
author: ronnyparedes
description: access_policy_updated event.
ms.author: ronnyparedes
ms.date: 02/12/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# access_policy_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerProfile/access-policy-updated)

This event is triggered when a profile access policy has been updated.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|AccessPolicy|String[]|The new access policy statements.|
|Operation|[OperationTypes](../data-types/operationtypes.md)|The type of operation that was performed on the access policy.|
|PreviousAccessPolicy|String[]|The previous access policy statements.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
