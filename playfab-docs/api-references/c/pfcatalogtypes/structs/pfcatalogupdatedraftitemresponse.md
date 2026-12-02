---
author: jasonsandlin
title: "PFCatalogUpdateDraftItemResponse"
description: "PFCatalogUpdateDraftItemResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogUpdateDraftItemResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogupdatedraftitemresponse)

PFCatalogUpdateDraftItemResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogUpdateDraftItemResponse {  
    PFCatalogCatalogItem const* item;  
} PFCatalogUpdateDraftItemResponse;  
```
  
### Members  
  
**`item`** &nbsp; [PFCatalogCatalogItem](pfcatalogcatalogitem.md) const*  
*may be nullptr*  
  
(Optional) Updated metadata describing the catalog item just updated.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
