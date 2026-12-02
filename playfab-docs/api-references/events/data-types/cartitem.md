---
title: CartItem
author: joannaleecy
description: CartItem data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# CartItem

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/cartitem)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Description|String|Description of the catalog item.|
|DisplayName|String|Display name for the catalog item.|
|ItemClass|String|Class name to which catalog item belongs.|
|ItemId|String|Unique identifier for the catalog item.|
|ItemInstanceId|String|Unique instance identifier for this catalog item.|
|RealCurrencyPrices|Object|Cost of the catalog item for each applicable real world currency.|
|VCAmount|Object|Amount of each applicable virtual currency which will be received as a result of purchasing this catalog item.|
|VirtualCurrencyPrices|Object|Cost of the catalog item for each applicable virtual currency.|
