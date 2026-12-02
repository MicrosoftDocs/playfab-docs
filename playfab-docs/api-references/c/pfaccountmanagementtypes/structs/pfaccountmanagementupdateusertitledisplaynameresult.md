---
author: jasonsandlin
title: "PFAccountManagementUpdateUserTitleDisplayNameResult"
description: "PFAccountManagementUpdateUserTitleDisplayNameResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementUpdateUserTitleDisplayNameResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementupdateusertitledisplaynameresult)

PFAccountManagementUpdateUserTitleDisplayNameResult data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementUpdateUserTitleDisplayNameResult {  
    const char* displayName;  
} PFAccountManagementUpdateUserTitleDisplayNameResult;  
```
  
### Members  
  
**`displayName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Current title display name for the user (this will be the original display name if the rename attempt failed).
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
