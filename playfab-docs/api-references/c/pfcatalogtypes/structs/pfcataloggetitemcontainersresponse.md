---
author: jasonsandlin
title: "PFCatalogGetItemContainersResponse"
description: "PFCatalogGetItemContainersResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetItemContainersResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetitemcontainersresponse)

PFCatalogGetItemContainersResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetItemContainersResponse {  
    PFCatalogCatalogItem const* containers;  
    uint32_t containersCount;  
    const char* continuationToken;  
} PFCatalogGetItemContainersResponse;  
```
  
### Members  
  
**`containers`** &nbsp; [PFCatalogCatalogItem](pfcatalogcatalogitem.md) const*  
*may be nullptr*  
  
(Optional) List of Bundles and Stores containing the requested items.
  
**`containersCount`** &nbsp; uint32_t  
  
Count of containers
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of items, if any are available.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
