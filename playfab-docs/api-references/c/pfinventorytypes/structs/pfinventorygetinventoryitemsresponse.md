---
author: jasonsandlin
title: "PFInventoryGetInventoryItemsResponse"
description: "PFInventoryGetInventoryItemsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# PFInventoryGetInventoryItemsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorygetinventoryitemsresponse)

PFInventoryGetInventoryItemsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryGetInventoryItemsResponse {  
    const char* continuationToken;  
    const char* eTag;  
    PFInventoryInventoryItem const* const* items;  
    uint32_t itemsCount;  
} PFInventoryGetInventoryItemsResponse;  
```
  
### Members  
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of items, if any are available.
  
**`eTag`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) ETags are used for concurrency checking when updating resources. More information about using ETags can be found here: https://learn.microsoft.com/gaming/playfab/features/economy-v2/catalog/etags.
  
**`items`** &nbsp; [PFInventoryInventoryItem](pfinventoryinventoryitem.md) const* const*  
*may be nullptr*  
  
(Optional) The requested inventory items. An array of `itemsCount` pointers.
  
**`itemsCount`** &nbsp; uint32_t  
  
Count of items
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
