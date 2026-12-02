---
author: jasonsandlin
title: "PFAccountManagementBattleNetAccountPlayFabIdPair"
description: "PFAccountManagementBattleNetAccountPlayFabIdPair data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementBattleNetAccountPlayFabIdPair  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementbattlenetaccountplayfabidpair)

PFAccountManagementBattleNetAccountPlayFabIdPair data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementBattleNetAccountPlayFabIdPair {  
    const char* battleNetAccountId;  
    const char* playFabId;  
} PFAccountManagementBattleNetAccountPlayFabIdPair;  
```
  
### Members  
  
**`battleNetAccountId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique Battle.net account identifier for a user.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab identifier for a user, or null if no PlayFab account is linked to the Battle.net account identifier.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
