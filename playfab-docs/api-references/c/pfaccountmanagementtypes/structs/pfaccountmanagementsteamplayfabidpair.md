---
author: jasonsandlin
title: "PFAccountManagementSteamPlayFabIdPair"
description: "PFAccountManagementSteamPlayFabIdPair data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementSteamPlayFabIdPair  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementsteamplayfabidpair)

PFAccountManagementSteamPlayFabIdPair data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementSteamPlayFabIdPair {  
    const char* playFabId;  
    const char* steamStringId;  
} PFAccountManagementSteamPlayFabIdPair;  
```
  
### Members  
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab identifier for a user, or null if no PlayFab account is linked to the Steam identifier.
  
**`steamStringId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique Steam identifier for a user.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
