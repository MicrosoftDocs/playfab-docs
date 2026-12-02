---
author: jasonsandlin
title: "PFDataSetObjectsResponse"
description: "PFDataSetObjectsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataSetObjectsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatasetobjectsresponse)

PFDataSetObjectsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFDataSetObjectsResponse {  
    int32_t profileVersion;  
    PFDataSetObjectInfo const* setResults;  
    uint32_t setResultsCount;  
} PFDataSetObjectsResponse;  
```
  
### Members  
  
**`profileVersion`** &nbsp; int32_t  
  
New version of the entity profile.
  
**`setResults`** &nbsp; [PFDataSetObjectInfo](pfdatasetobjectinfo.md) const*  
*may be nullptr*  
  
(Optional) New version of the entity profile.
  
**`setResultsCount`** &nbsp; uint32_t  
  
Count of setResults
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
