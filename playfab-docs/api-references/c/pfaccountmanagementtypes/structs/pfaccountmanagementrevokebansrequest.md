---
author: jasonsandlin
title: "PFAccountManagementRevokeBansRequest"
description: "PFAccountManagementRevokeBansRequest data model. Setting the active state of all bans requested to Inactive regardless of whether that ban has already expired. BanIds that do not exist will be skipped. Returns information about applied updates only. ."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementRevokeBansRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementrevokebansrequest)

PFAccountManagementRevokeBansRequest data model. Setting the active state of all bans requested to Inactive regardless of whether that ban has already expired. BanIds that do not exist will be skipped. Returns information about applied updates only. .  

## Syntax  
  
```cpp
typedef struct PFAccountManagementRevokeBansRequest {  
    const char* const* banIds;  
    uint32_t banIdsCount;  
} PFAccountManagementRevokeBansRequest;  
```
  
### Members  
  
**`banIds`** &nbsp; const char* const*  
  
Ids of the bans to be revoked. Maximum 100.
  
**`banIdsCount`** &nbsp; uint32_t  
  
Count of banIds
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
