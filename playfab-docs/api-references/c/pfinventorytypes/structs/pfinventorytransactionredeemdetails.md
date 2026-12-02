---
author: jasonsandlin
title: "PFInventoryTransactionRedeemDetails"
description: "PFInventoryTransactionRedeemDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryTransactionRedeemDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorytransactionredeemdetails)

PFInventoryTransactionRedeemDetails data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryTransactionRedeemDetails {  
    const char* marketplace;  
    const char* marketplaceTransactionId;  
    const char* offerId;  
} PFInventoryTransactionRedeemDetails;  
```
  
### Members  
  
**`marketplace`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The marketplace that the offer is being redeemed from.
  
**`marketplaceTransactionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The transaction Id returned from the marketplace.
  
**`offerId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The offer Id of the item being redeemed.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
