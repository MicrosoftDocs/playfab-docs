---
author: jasonsandlin
title: "PFAccountManagementGetUserAccountInfoResult"
description: "PFAccountManagementGetUserAccountInfoResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementGetUserAccountInfoResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetuseraccountinforesult)

PFAccountManagementGetUserAccountInfoResult data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetUserAccountInfoResult {  
    PFUserAccountInfo const* userInfo;  
} PFAccountManagementGetUserAccountInfoResult;  
```
  
### Members  
  
**`userInfo`** &nbsp; [PFUserAccountInfo](../../pftypes/structs/pfuseraccountinfo.md) const*  
*may be nullptr*  
  
(Optional) Account details for the user whose information was requested.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
