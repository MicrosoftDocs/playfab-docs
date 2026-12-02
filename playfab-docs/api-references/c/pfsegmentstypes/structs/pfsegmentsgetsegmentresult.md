---
author: jasonsandlin
title: "PFSegmentsGetSegmentResult"
description: "PFSegmentsGetSegmentResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFSegmentsGetSegmentResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegmentstypes/structs/pfsegmentsgetsegmentresult)

PFSegmentsGetSegmentResult data model.  

## Syntax  
  
```cpp
typedef struct PFSegmentsGetSegmentResult {  
    const char* aBTestParent;  
    const char* id;  
    const char* name;  
} PFSegmentsGetSegmentResult;  
```
  
### Members  
  
**`aBTestParent`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Identifier of the segments AB Test, if it is attached to one.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
Unique identifier for this segment.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Segment name.
  
  
## Requirements  
  
**Header:** PFSegmentsTypes.h
  
## See also  
[PFSegmentsTypes members](../pfsegmentstypes_members.md)  

  
  
