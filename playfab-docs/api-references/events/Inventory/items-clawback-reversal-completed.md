---
title: items_clawback_reversal_completed
author: ernestoc
description: items_clawback_reversal_completed event.
ms.author: ernestoc
ms.date: 02/18/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# items_clawback_reversal_completed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Inventory/items-clawback-reversal-completed)

This event is triggered when an items clawback reversal operation is completed.

## Properties

| Name | Type | Description |
| :--- | :--- | :--- |
| EntityLineage | [EntityLineage](../data-types/entitylineage.md) | Entities that this entity is a child of. |
| OriginalEventId | String | The original unique identifier associated with this event before it was posted to PlayFab. The value might differ from the EventId value, which is assigned when the event is received by the server. |
| OriginalTimestamp | DateTime | The original time (in UTC) associated with this event before it was posted to PlayFab. The value might differ from the Timestamp value, which is set at the time the event is received by the server. |
| Payload | [ItemsClawbackReversalCompletedPayload](../data-types/itemsclawbackreversalcompletedpayload.md) | The items clawback reversal completed event payload. |
| WriterEntity | [EntityKey](../data-types/entitykey.md) | Entity that wrote this event, included only if different than the event's entity. |

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
