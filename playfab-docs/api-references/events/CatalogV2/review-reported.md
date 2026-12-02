---
title: review_reported
author: ernestoc
description: ReviewReported event.
ms.author: ernestoc
ms.date: 02/18/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# review_reported

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CatalogV2/review-reported)

This event is triggered when a review is reported.

## Properties

| Name | Type | Description |
| :--- | :--- | :--- |
| ItemId | String | The string ID of the item associated with the review. |
| ReviewId | String | The string ID of the review being reported. |
| ConcernCategory | String | The category for which this review was reported. |
| Reason | String | The string reason for this report. |
| CreatorEntityKey | [EntityKey](../data-types/entitykey.md) | The EntityKey of the creator of the review that was reported. |

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]
