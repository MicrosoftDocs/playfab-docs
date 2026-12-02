---
author: jasonsandlin
title: "PFTitleDataManagementGetPublisherDataResult"
description: "PFTitleDataManagementGetPublisherDataResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementGetPublisherDataResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagementtypes/structs/pftitledatamanagementgetpublisherdataresult)

PFTitleDataManagementGetPublisherDataResult data model.  

## Syntax  
  
```cpp
typedef struct PFTitleDataManagementGetPublisherDataResult {  
    PFStringDictionaryEntry const* data;  
    uint32_t dataCount;  
} PFTitleDataManagementGetPublisherDataResult;  
```
  
### Members  
  
**`data`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) A dictionary object of key / value pairs.
  
**`dataCount`** &nbsp; uint32_t  
  
Count of data
  
  
## Requirements  
  
**Header:** PFTitleDataManagementTypes.h
  
## See also  
[PFTitleDataManagementTypes members](../pftitledatamanagementtypes_members.md)  

  
  
