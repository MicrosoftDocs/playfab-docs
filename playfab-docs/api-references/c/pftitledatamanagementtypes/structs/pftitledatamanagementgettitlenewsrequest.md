---
author: jasonsandlin
title: "PFTitleDataManagementGetTitleNewsRequest"
description: "PFTitleDataManagementGetTitleNewsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementGetTitleNewsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagementtypes/structs/pftitledatamanagementgettitlenewsrequest)

PFTitleDataManagementGetTitleNewsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFTitleDataManagementGetTitleNewsRequest {  
    int32_t const* count;  
} PFTitleDataManagementGetTitleNewsRequest;  
```
  
### Members  
  
**`count`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) Limits the results to the last n entries. Defaults to 10 if not set.
  
  
## Requirements  
  
**Header:** PFTitleDataManagementTypes.h
  
## See also  
[PFTitleDataManagementTypes members](../pftitledatamanagementtypes_members.md)  

  
  
