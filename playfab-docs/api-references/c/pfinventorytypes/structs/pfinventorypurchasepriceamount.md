---
author: jasonsandlin
title: "PFInventoryPurchasePriceAmount"
description: "PFInventoryPurchasePriceAmount data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryPurchasePriceAmount  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorypurchasepriceamount)

PFInventoryPurchasePriceAmount data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryPurchasePriceAmount {  
    int32_t amount;  
    const char* itemId;  
    const char* stackId;  
} PFInventoryPurchasePriceAmount;  
```
  
### Members  
  
**`amount`** &nbsp; int32_t  
  
The amount of the inventory item to use in the purchase .
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The inventory item id to use in the purchase .
  
**`stackId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The inventory stack id the to use in the purchase. Set to "default" by default.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
