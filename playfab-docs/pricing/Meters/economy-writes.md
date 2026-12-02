---
title: Inventory Writes Meter API Description
author: cybtachyon
description: This article details the APIs that cause economy writes meter to increment.
ms.author: fprotti
ms.date: "11/19/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, pricing
ms.localizationpriority: medium
---

# Economy v2 Inventory Writes

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/pricing/meters/economy-writes)

Inventory writes are more expensive operations as they update all of the indexes and searchable metadata.
The following APIs cause the Economy v2 writes meter to increment.

* [AddInventoryItems](/rest/api/playfab/economy/inventory/add-inventory-items)
* [DeleteInventoryCollection](/rest/api/playfab/economy/inventory/delete-inventory-collection)
* [DeleteInventoryItems](/rest/api/playfab/economy/inventory/delete-inventory-items)
* [ExecuteInventoryOperations](/rest/api/playfab/economy/inventory/execute-inventory-operations)
* [PurchaseInventoryItems](/rest/api/playfab/economy/inventory/purchase-inventory-items)
* [SubtractInventoryItems](/rest/api/playfab/economy/inventory/subtract-inventory-items)
* [TransferInventoryItems](/rest/api/playfab/economy/inventory/transfer-inventory-items)
* [UpdateInventoryItems](/rest/api/playfab/economy/inventory/update-inventory-items)

## Resources

* For the most up-to-date view of prices per meter, see [PlayFab pricing](https://developer.microsoft.com/games/products/playfab/pricing/)
* See [Consumption Best Practices](../consumption-best-practices.md) to learn how to maintain the lowest rate of meter usage and cost for your game