---
author: jasonsandlin
title: "PFCharacterInventory"
description: "PFCharacterInventory data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFCharacterInventory  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfcharacterinventory)

PFCharacterInventory data model.  

## Syntax  
  
```cpp
typedef struct PFCharacterInventory {  
    const char* characterId;  
    PFItemInstance const* const* inventory;  
    uint32_t inventoryCount;  
} PFCharacterInventory;  
```
  
### Members  
  
**`characterId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of this character.
  
**`inventory`** &nbsp; [PFItemInstance](pfiteminstance.md) const* const*  
*may be nullptr*  
  
(Optional) The inventory of this character. An array of `inventoryCount` pointers.
  
**`inventoryCount`** &nbsp; uint32_t  
  
Count of inventory
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
