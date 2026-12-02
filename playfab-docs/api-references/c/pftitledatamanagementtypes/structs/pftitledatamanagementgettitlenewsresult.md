---
author: jasonsandlin
title: "PFTitleDataManagementGetTitleNewsResult"
description: "PFTitleDataManagementGetTitleNewsResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementGetTitleNewsResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagementtypes/structs/pftitledatamanagementgettitlenewsresult)

PFTitleDataManagementGetTitleNewsResult data model.  

## Syntax  
  
```cpp
typedef struct PFTitleDataManagementGetTitleNewsResult {  
    PFTitleDataManagementTitleNewsItem const* news;  
    uint32_t newsCount;  
} PFTitleDataManagementGetTitleNewsResult;  
```
  
### Members  
  
**`news`** &nbsp; [PFTitleDataManagementTitleNewsItem](pftitledatamanagementtitlenewsitem.md) const*  
*may be nullptr*  
  
(Optional) Array of news items.
  
**`newsCount`** &nbsp; uint32_t  
  
Count of news
  
  
## Requirements  
  
**Header:** PFTitleDataManagementTypes.h
  
## See also  
[PFTitleDataManagementTypes members](../pftitledatamanagementtypes_members.md)  

  
  
