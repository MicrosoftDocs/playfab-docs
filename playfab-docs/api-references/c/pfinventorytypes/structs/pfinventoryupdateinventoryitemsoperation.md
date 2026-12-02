---
author: jasonsandlin
title: "PFInventoryUpdateInventoryItemsOperation"
description: "PFInventoryUpdateInventoryItemsOperation data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryUpdateInventoryItemsOperation  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryupdateinventoryitemsoperation)

PFInventoryUpdateInventoryItemsOperation data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryUpdateInventoryItemsOperation {  
    PFInventoryInventoryItem const* item;  
} PFInventoryUpdateInventoryItemsOperation;  
```
  
### Members  
  
**`item`** &nbsp; [PFInventoryInventoryItem](pfinventoryinventoryitem.md) const*  
*may be nullptr*  
  
(Optional) The inventory item to update with the specified values.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
