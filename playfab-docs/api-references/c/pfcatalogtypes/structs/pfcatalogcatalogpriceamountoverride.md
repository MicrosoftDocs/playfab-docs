---
author: jasonsandlin
title: "PFCatalogCatalogPriceAmountOverride"
description: "PFCatalogCatalogPriceAmountOverride data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPriceAmountOverride  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogpriceamountoverride)

PFCatalogCatalogPriceAmountOverride data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPriceAmountOverride {  
    int32_t const* fixedValue;  
    const char* itemId;  
    double const* multiplier;  
} PFCatalogCatalogPriceAmountOverride;  
```
  
### Members  
  
**`fixedValue`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) The exact value that should be utilized in the override.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the item this override should utilize.
  
**`multiplier`** &nbsp; double const*  
*may be nullptr*  
  
(Optional) The multiplier that will be applied to the base Catalog value to determine what value should be utilized in the override.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
