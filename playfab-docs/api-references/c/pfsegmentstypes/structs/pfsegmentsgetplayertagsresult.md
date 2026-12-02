---
author: jasonsandlin
title: "PFSegmentsGetPlayerTagsResult"
description: "PFSegmentsGetPlayerTagsResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFSegmentsGetPlayerTagsResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegmentstypes/structs/pfsegmentsgetplayertagsresult)

PFSegmentsGetPlayerTagsResult data model.  

## Syntax  
  
```cpp
typedef struct PFSegmentsGetPlayerTagsResult {  
    const char* playFabId;  
    const char* const* tags;  
    uint32_t tagsCount;  
} PFSegmentsGetPlayerTagsResult;  
```
  
### Members  
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
**`tags`** &nbsp; const char* const*  
  
Canonical tags (including namespace and tag's name) for the requested user.
  
**`tagsCount`** &nbsp; uint32_t  
  
Count of tags
  
  
## Requirements  
  
**Header:** PFSegmentsTypes.h
  
## See also  
[PFSegmentsTypes members](../pfsegmentstypes_members.md)  

  
  
