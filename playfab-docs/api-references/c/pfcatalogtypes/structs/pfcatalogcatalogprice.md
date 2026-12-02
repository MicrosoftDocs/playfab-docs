---
author: jasonsandlin
title: "PFCatalogCatalogPrice"
description: "PFCatalogCatalogPrice data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPrice  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogprice)

PFCatalogCatalogPrice data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPrice {  
    PFCatalogCatalogPriceAmount const* amounts;  
    uint32_t amountsCount;  
    int32_t const* unitAmount;  
    double const* unitDurationInSeconds;  
} PFCatalogCatalogPrice;  
```
  
### Members  
  
**`amounts`** &nbsp; [PFCatalogCatalogPriceAmount](pfcatalogcatalogpriceamount.md) const*  
*may be nullptr*  
  
(Optional) The amounts of the catalog item price. Each price can have up to 15 item amounts.
  
**`amountsCount`** &nbsp; uint32_t  
  
Count of amounts
  
**`unitAmount`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) The per-unit amount this price can be used to purchase.
  
**`unitDurationInSeconds`** &nbsp; double const*  
*may be nullptr*  
  
(Optional) The per-unit duration this price can be used to purchase. The maximum duration is 100 years.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
