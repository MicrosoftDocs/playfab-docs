---
author: jasonsandlin
title: "PFCatalogReviewTakedown"
description: "PFCatalogReviewTakedown data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogReviewTakedown  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogreviewtakedown)

PFCatalogReviewTakedown data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogReviewTakedown {  
    PFCatalogCatalogAlternateId const* alternateId;  
    const char* itemId;  
    const char* reviewId;  
} PFCatalogReviewTakedown;  
```
  
### Members  
  
**`alternateId`** &nbsp; [PFCatalogCatalogAlternateId](pfcatalogcatalogalternateid.md) const*  
*may be nullptr*  
  
(Optional) An alternate ID associated with this item.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of the item associated with the review to take down.
  
**`reviewId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of the review to take down.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
