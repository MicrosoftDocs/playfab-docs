---
author: jasonsandlin
title: "PFCatalogCatalogPriceOptionsOverride"
description: "PFCatalogCatalogPriceOptionsOverride data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPriceOptionsOverride  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogpriceoptionsoverride)

PFCatalogCatalogPriceOptionsOverride data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPriceOptionsOverride {  
    PFCatalogCatalogPriceOverride const* prices;  
    uint32_t pricesCount;  
} PFCatalogCatalogPriceOptionsOverride;  
```
  
### Members  
  
**`prices`** &nbsp; [PFCatalogCatalogPriceOverride](pfcatalogcatalogpriceoverride.md) const*  
*may be nullptr*  
  
(Optional) The prices utilized in the override.
  
**`pricesCount`** &nbsp; uint32_t  
  
Count of prices
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
