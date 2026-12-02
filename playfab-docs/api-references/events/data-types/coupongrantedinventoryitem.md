---
title: CouponGrantedInventoryItem
author: joannaleecy
description: CouponGrantedInventoryItem data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# CouponGrantedInventoryItem

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/coupongrantedinventoryitem)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|CouponCode|String|Coupon code the player redeemed.|
|GrantedInventoryItems|CouponGrantedInventoryItem|Items added to the player's inventory by redeeming the coupon.|
|TitleId|String|The ID of the title to which this player event applies.|
