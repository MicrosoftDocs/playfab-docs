---
author: jasonsandlin
title: "PFInventoryTransactionClawbackDetails"
description: "PFInventoryTransactionClawbackDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryTransactionClawbackDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorytransactionclawbackdetails)

PFInventoryTransactionClawbackDetails data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryTransactionClawbackDetails {  
    const char* transactionIdClawedback;  
} PFInventoryTransactionClawbackDetails;  
```
  
### Members  
  
**`transactionIdClawedback`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the clawed back operation.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
