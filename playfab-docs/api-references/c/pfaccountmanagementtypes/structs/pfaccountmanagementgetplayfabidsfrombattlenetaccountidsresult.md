---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult"
description: "PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult data model. For Battle.net account identifiers which have not been linked to PlayFab accounts, null will be returned."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfrombattlenetaccountidsresult)

PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult data model. For Battle.net account identifiers which have not been linked to PlayFab accounts, null will be returned.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult {  
    PFAccountManagementBattleNetAccountPlayFabIdPair const* data;  
    uint32_t dataCount;  
} PFAccountManagementGetPlayFabIDsFromBattleNetAccountIdsResult;  
```
  
### Members  
  
**`data`** &nbsp; [PFAccountManagementBattleNetAccountPlayFabIdPair](pfaccountmanagementbattlenetaccountplayfabidpair.md) const*  
*may be nullptr*  
  
(Optional) Mapping of Battle.net account identifiers to PlayFab identifiers.
  
**`dataCount`** &nbsp; uint32_t  
  
Count of data
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
