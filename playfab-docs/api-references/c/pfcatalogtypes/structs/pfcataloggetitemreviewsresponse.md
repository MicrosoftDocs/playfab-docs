---
author: jasonsandlin
title: "PFCatalogGetItemReviewsResponse"
description: "PFCatalogGetItemReviewsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetItemReviewsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetitemreviewsresponse)

PFCatalogGetItemReviewsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetItemReviewsResponse {  
    const char* continuationToken;  
    PFCatalogReview const* reviews;  
    uint32_t reviewsCount;  
} PFCatalogGetItemReviewsResponse;  
```
  
### Members  
  
**`continuationToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) An opaque token used to retrieve the next page of items, if any are available.
  
**`reviews`** &nbsp; [PFCatalogReview](pfcatalogreview.md) const*  
*may be nullptr*  
  
(Optional) The paginated set of results.
  
**`reviewsCount`** &nbsp; uint32_t  
  
Count of reviews
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
