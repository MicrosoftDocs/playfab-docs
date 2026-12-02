---
author: jasonsandlin
title: "PFInventoryDeleteInventoryItemsOperation"
description: "PFInventoryDeleteInventoryItemsOperation data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryDeleteInventoryItemsOperation  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorydeleteinventoryitemsoperation)

PFInventoryDeleteInventoryItemsOperation data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryDeleteInventoryItemsOperation {  
    PFInventoryInventoryItemReference const* item;  
} PFInventoryDeleteInventoryItemsOperation;  
```
  
### Members  
  
**`item`** &nbsp; [PFInventoryInventoryItemReference](pfinventoryinventoryitemreference.md) const*  
*may be nullptr*  
  
(Optional) The inventory item the operation applies to.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
