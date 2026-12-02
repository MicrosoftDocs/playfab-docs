---
author: jasonsandlin
title: "PFCatalogCatalogPriceAmount"
description: "PFCatalogCatalogPriceAmount data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogPriceAmount  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogpriceamount)

PFCatalogCatalogPriceAmount data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogPriceAmount {  
    int32_t amount;  
    const char* itemId;  
} PFCatalogCatalogPriceAmount;  
```
  
### Members  
  
**`amount`** &nbsp; int32_t  
  
The amount of the price.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Item Id of the price.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
