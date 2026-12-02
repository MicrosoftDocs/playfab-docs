---
author: jasonsandlin
title: "PFInventoryInventoryItemReference"
description: "PFInventoryInventoryItemReference data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryInventoryItemReference  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryinventoryitemreference)

PFInventoryInventoryItemReference data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryInventoryItemReference {  
    PFInventoryAlternateId const* alternateId;  
    const char* id;  
    const char* stackId;  
} PFInventoryInventoryItemReference;  
```
  
### Members  
  
**`alternateId`** &nbsp; [PFInventoryAlternateId](pfinventoryalternateid.md) const*  
*may be nullptr*  
  
(Optional) The inventory item alternate id the request applies to.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The inventory item id the request applies to.
  
**`stackId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The inventory stack id the request should redeem to. (Default="default").
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
