---
author: jasonsandlin
title: "PFSegmentsGetPlayerSegmentsResult"
description: "PFSegmentsGetPlayerSegmentsResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFSegmentsGetPlayerSegmentsResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegmentstypes/structs/pfsegmentsgetplayersegmentsresult)

PFSegmentsGetPlayerSegmentsResult data model.  

## Syntax  
  
```cpp
typedef struct PFSegmentsGetPlayerSegmentsResult {  
    PFSegmentsGetSegmentResult const* segments;  
    uint32_t segmentsCount;  
} PFSegmentsGetPlayerSegmentsResult;  
```
  
### Members  
  
**`segments`** &nbsp; [PFSegmentsGetSegmentResult](pfsegmentsgetsegmentresult.md) const*  
*may be nullptr*  
  
(Optional) Array of segments the requested player currently belongs to.
  
**`segmentsCount`** &nbsp; uint32_t  
  
Count of segments
  
  
## Requirements  
  
**Header:** PFSegmentsTypes.h
  
## See also  
[PFSegmentsTypes members](../pfsegmentstypes_members.md)  

  
  
