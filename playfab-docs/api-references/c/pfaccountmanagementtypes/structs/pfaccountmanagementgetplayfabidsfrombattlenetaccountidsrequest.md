---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest"
description: "PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfrombattlenetaccountidsrequest)

PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest {  
    const char* const* battleNetAccountIds;  
    uint32_t battleNetAccountIdsCount;  
} PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsRequest;  
```
  
### Members  
  
**`battleNetAccountIds`** &nbsp; const char* const*  
  
Array of unique Battle.net account identifiers for which the title needs to get PlayFab identifiers. The array cannot exceed 10 in length.
  
**`battleNetAccountIdsCount`** &nbsp; uint32_t  
  
Count of battleNetAccountIds
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
