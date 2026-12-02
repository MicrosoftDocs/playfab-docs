---
author: jasonsandlin
title: "PFCatalogReview"
description: "PFCatalogReview data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogReview  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogreview)

PFCatalogReview data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogReview {  
    PFInt32DictionaryEntry const* categoryRatings;  
    uint32_t categoryRatingsCount;  
    int32_t helpfulNegative;  
    int32_t helpfulPositive;  
    bool isInstalled;  
    const char* itemId;  
    const char* itemVersion;  
    const char* locale;  
    int32_t rating;  
    PFEntityKey const* reviewerEntity;  
    const char* reviewId;  
    const char* reviewText;  
    time_t submitted;  
    const char* title;  
} PFCatalogReview;  
```
  
### Members  
  
**`categoryRatings`** &nbsp; [PFInt32DictionaryEntry](../../pftypes/structs/pfint32dictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The star rating associated with each selected category in this review.
  
**`categoryRatingsCount`** &nbsp; uint32_t  
  
Count of categoryRatings
  
**`helpfulNegative`** &nbsp; int32_t  
  
The number of negative helpfulness votes for this review.
  
**`helpfulPositive`** &nbsp; int32_t  
  
The number of positive helpfulness votes for this review.
  
**`isInstalled`** &nbsp; bool  
  
Indicates whether the review author has the item installed.
  
**`itemId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of the item being reviewed.
  
**`itemVersion`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The version of the item being reviewed.
  
**`locale`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The locale for which this review was submitted in.
  
**`rating`** &nbsp; int32_t  
  
Star rating associated with this review.
  
**`reviewerEntity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The ID of the author of the review.
  
**`reviewId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of the review.
  
**`reviewText`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The full text of this review.
  
**`submitted`** &nbsp; time_t  
  
The date and time this review was last submitted.
  
**`title`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The title of this review.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
