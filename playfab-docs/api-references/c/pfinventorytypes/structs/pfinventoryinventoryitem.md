---
author: jasonsandlin
title: "PFInventoryInventoryItem"
description: "PFInventoryInventoryItem data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryInventoryItem  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryinventoryitem)

PFInventoryInventoryItem data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryInventoryItem {  
    int32_t const* amount;  
    PFJsonObject displayProperties;  
    time_t const* expirationDate;  
    const char* id;  
    const char* stackId;  
    time_t const* startDate;  
    const char* type;  
} PFInventoryInventoryItem;  
```
  
### Members  
  
**`amount`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) The amount of the item.
  
**`displayProperties`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) Game specific properties for display purposes. This is an arbitrary JSON blob. The Display Properties field has a 1000 byte limit.
  
**`expirationDate`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) Only used for subscriptions. The date of when the item will expire in UTC.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the item. This should correspond to the item id in the catalog.
  
**`stackId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The stack id of the item.
  
**`startDate`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) Only used for subscriptions. The date of when the item started in UTC.
  
**`type`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type of the item. This should correspond to the item type in the catalog.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
