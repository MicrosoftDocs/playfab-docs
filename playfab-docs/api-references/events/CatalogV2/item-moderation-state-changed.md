---
title: item_moderation_state_changed
author: fprotti96
description: ItemModerationStateChanged event.
ms.author: fprotti
ms.date: 09/29/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# item_moderation_state_changed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CatalogV2/item-moderation-state-changed)

This event is triggered when an item moderation state is changed.

## Properties

| Name | Type | Description |
| :--- | :--- | :--- |
| ItemId | String | The string ID of the item whos state was changed. |
| TargetStatus | String | The updated moderation status of the item. |
| Reason | String | The current stated reason for the associated item being moderated. |

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
