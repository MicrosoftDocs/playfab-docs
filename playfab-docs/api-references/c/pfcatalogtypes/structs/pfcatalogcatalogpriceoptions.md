---
author: jasonsandlin
title: "PFCatalogCatalogPriceOptions"
description: "PFCatalogCatalogPriceOptions data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPriceOptions  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogpriceoptions)

PFCatalogCatalogPriceOptions data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPriceOptions {  
    PFCatalogCatalogPrice const* prices;  
    uint32_t pricesCount;  
} PFCatalogCatalogPriceOptions;  
```
  
### Members  
  
**`prices`** &nbsp; [PFCatalogCatalogPrice](pfcatalogcatalogprice.md) const*  
*may be nullptr*  
  
(Optional) Prices of the catalog item. An item can have up to 15 prices.
  
**`pricesCount`** &nbsp; uint32_t  
  
Count of prices
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
