---
author: jasonsandlin
title: "PFInventoryTransactionOperation"
description: "PFInventoryTransactionOperation data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryTransactionOperation  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorytransactionoperation)

PFInventoryTransactionOperation data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryTransactionOperation {  
    int32_t const* amount;  
    double const* durationInSeconds;  
    const char* itemFriendlyId;  
    const char* itemId;  
    const char* itemType;  
    const char* stackId;  
    const char* type;  
} PFInventoryTransactionOperation;  
```
  
### Members  
  
**`amount`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) The amount of items in this transaction.
  
**`durationInSeconds`** &nbsp; double const*  
*may be nullptr*  
  
(Optional) The duration modified in this transaction.
  
**`itemFriendlyId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The friendly id of the items in this transaction.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The item id of the items in this transaction.
  
**`itemType`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type of item that the operation occurred on.
  
**`stackId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The stack id of the items in this transaction.
  
**`type`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type of the operation that occurred.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
