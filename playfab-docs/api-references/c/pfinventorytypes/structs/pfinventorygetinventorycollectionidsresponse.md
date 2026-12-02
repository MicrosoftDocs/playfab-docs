---
author: jasonsandlin
title: "PFInventoryGetInventoryCollectionIdsResponse"
description: "PFInventoryGetInventoryCollectionIdsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryGetInventoryCollectionIdsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorygetinventorycollectionidsresponse)

PFInventoryGetInventoryCollectionIdsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryGetInventoryCollectionIdsResponse {  
    const char* const* collectionIds;  
    uint32_t collectionIdsCount;  
    const char* continuationToken;  
} PFInventoryGetInventoryCollectionIdsResponse;  
```
  
### Members  
  
**`collectionIds`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The requested inventory collection ids.
  
**`collectionIdsCount`** &nbsp; uint32_t  
  
Count of collectionIds
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of collection ids, if any are available.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
