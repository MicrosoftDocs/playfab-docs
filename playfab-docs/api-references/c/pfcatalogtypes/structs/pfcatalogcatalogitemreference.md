---
author: jasonsandlin
title: "PFCatalogCatalogItemReference"
description: "PFCatalogCatalogItemReference data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogItemReference  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogitemreference)

PFCatalogCatalogItemReference data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogItemReference {  
    int32_t const* amount;  
    const char* id;  
    PFCatalogCatalogPriceOptions const* priceOptions;  
} PFCatalogCatalogItemReference;  
```
  
### Members  
  
**`amount`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) The amount of the catalog item.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The unique ID of the catalog item.
  
**`priceOptions`** &nbsp; [PFCatalogCatalogPriceOptions](pfcatalogcatalogpriceoptions.md) const*  
*may be nullptr*  
  
(Optional) The prices the catalog item can be purchased for.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
