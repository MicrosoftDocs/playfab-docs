---
author: jasonsandlin
title: "PFCatalogCatalogPriceOverride"
description: "PFCatalogCatalogPriceOverride data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPriceOverride  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogpriceoverride)

PFCatalogCatalogPriceOverride data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPriceOverride {  
    PFCatalogCatalogPriceAmountOverride const* amounts;  
    uint32_t amountsCount;  
} PFCatalogCatalogPriceOverride;  
```
  
### Members  
  
**`amounts`** &nbsp; [PFCatalogCatalogPriceAmountOverride](pfcatalogcatalogpriceamountoverride.md) const*  
*may be nullptr*  
  
(Optional) The currency amounts utilized in the override for a singular price.
  
**`amountsCount`** &nbsp; uint32_t  
  
Count of amounts
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
