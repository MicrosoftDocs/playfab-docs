---
author: jasonsandlin
title: "PFAccountManagementGetUserBansRequest"
description: "PFAccountManagementGetUserBansRequest data model. Get all bans for a user, including inactive and expired bans. ."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementGetUserBansRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetuserbansrequest)

PFAccountManagementGetUserBansRequest data model. Get all bans for a user, including inactive and expired bans. .  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetUserBansRequest {  
    const char* playFabId;  
} PFAccountManagementGetUserBansRequest;  
```
  
### Members  
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
