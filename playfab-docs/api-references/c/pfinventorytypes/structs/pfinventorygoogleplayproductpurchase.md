---
author: jasonsandlin
title: "PFInventoryGooglePlayProductPurchase"
description: "PFInventoryGooglePlayProductPurchase data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryGooglePlayProductPurchase  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorygoogleplayproductpurchase)

PFInventoryGooglePlayProductPurchase data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryGooglePlayProductPurchase {  
    const char* productId;  
    const char* token;  
} PFInventoryGooglePlayProductPurchase;  
```
  
### Members  
  
**`productId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Product ID (SKU) of the InApp product purchased from the Google Play store.
  
**`token`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The token provided to the player's device when the product was purchased.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
