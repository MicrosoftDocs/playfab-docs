---
author: jasonsandlin
title: "PFCatalogGetEntityItemReviewResponse"
description: "PFCatalogGetEntityItemReviewResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetEntityItemReviewResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetentityitemreviewresponse)

PFCatalogGetEntityItemReviewResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetEntityItemReviewResponse {  
    PFCatalogReview const* review;  
} PFCatalogGetEntityItemReviewResponse;  
```
  
### Members  
  
**`review`** &nbsp; [PFCatalogReview](pfcatalogreview.md) const*  
*may be nullptr*  
  
(Optional) The review the entity submitted for the requested item.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
