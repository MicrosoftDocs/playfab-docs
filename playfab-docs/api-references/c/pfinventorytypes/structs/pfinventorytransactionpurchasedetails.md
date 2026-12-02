---
author: jasonsandlin
title: "PFInventoryTransactionPurchaseDetails"
description: "PFInventoryTransactionPurchaseDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryTransactionPurchaseDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorytransactionpurchasedetails)

PFInventoryTransactionPurchaseDetails data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryTransactionPurchaseDetails {  
    const char* itemFriendlyId;  
    const char* itemId;  
    const char* storeFriendlyId;  
    const char* storeId;  
} PFInventoryTransactionPurchaseDetails;  
```
  
### Members  
  
**`itemFriendlyId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The friendly id of the item that was purchased.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the item that was purchased.
  
**`storeFriendlyId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The friendly id of the Store the item was purchased from or null.
  
**`storeId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the Store the item was purchased from or null.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
