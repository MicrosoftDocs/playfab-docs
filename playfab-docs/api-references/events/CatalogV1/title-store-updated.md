---
title: title_store_updated
author: ernestoc
description: title_store_updated event.
ms.author: ernestoc
ms.date: 02/18/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_store_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/CatalogV1/title-store-updated)

This event is triggered when a store is changed.

## Properties

| Name | Type | Description |
| :--- | :--- | :--- |
| CatalogVersion | String | Catalog version that the updated store belongs to. |
| Deleted | Boolean | Was the store deleted. |
| DeveloperId | String |  |
| StoreId | String | ID of the updated store. |
| UserId | String |  |

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
