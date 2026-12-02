---
author: jasonsandlin
title: "PFTitleDataManagementTitleNewsItem"
description: "PFTitleDataManagementTitleNewsItem data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementTitleNewsItem  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagementtypes/structs/pftitledatamanagementtitlenewsitem)

PFTitleDataManagementTitleNewsItem data model.  

## Syntax  
  
```cpp
typedef struct PFTitleDataManagementTitleNewsItem {  
    const char* body;  
    const char* newsId;  
    time_t timestamp;  
    const char* title;  
} PFTitleDataManagementTitleNewsItem;  
```
  
### Members  
  
**`body`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) News item text.
  
**`newsId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique identifier of news item.
  
**`timestamp`** &nbsp; time_t  
  
Date and time when the news item was posted.
  
**`title`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Title of the news item.
  
  
## Requirements  
  
**Header:** PFTitleDataManagementTypes.h
  
## See also  
[PFTitleDataManagementTypes members](../pftitledatamanagementtypes_members.md)  

  
  
