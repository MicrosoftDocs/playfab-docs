---
author: jasonsandlin
title: "PFCatalogGetEntityDraftItemsResponse"
description: "PFCatalogGetEntityDraftItemsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetEntityDraftItemsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetentitydraftitemsresponse)

PFCatalogGetEntityDraftItemsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetEntityDraftItemsResponse {  
    const char* continuationToken;  
    PFCatalogCatalogItem const* items;  
    uint32_t itemsCount;  
} PFCatalogGetEntityDraftItemsResponse;  
```
  
### Members  
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of items, if any are available.
  
**`items`** &nbsp; [PFCatalogCatalogItem](pfcatalogcatalogitem.md) const*  
*may be nullptr*  
  
(Optional) A set of items created by the entity.
  
**`itemsCount`** &nbsp; uint32_t  
  
Count of items
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
