---
author: jasonsandlin
title: "PFInventoryGetTransactionHistoryResponse"
description: "PFInventoryGetTransactionHistoryResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# PFInventoryGetTransactionHistoryResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorygettransactionhistoryresponse)

PFInventoryGetTransactionHistoryResponse data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryGetTransactionHistoryResponse {  
    const char* continuationToken;  
    PFInventoryTransaction const* const* transactions;  
    uint32_t transactionsCount;  
} PFInventoryGetTransactionHistoryResponse;  
```
  
### Members  
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of items, if any are available. Should be null on initial request.
  
**`transactions`** &nbsp; [PFInventoryTransaction](pfinventorytransaction.md) const* const*  
*may be nullptr*  
  
(Optional) The requested inventory transactions. An array of `transactionsCount` pointers.
  
**`transactionsCount`** &nbsp; uint32_t  
  
Count of transactions
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
