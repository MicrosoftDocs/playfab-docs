---
author: jasonsandlin
title: "PFAccountManagementSteamNamePlayFabIdPair"
description: "PFAccountManagementSteamNamePlayFabIdPair data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementSteamNamePlayFabIdPair  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementsteamnameplayfabidpair)

PFAccountManagementSteamNamePlayFabIdPair data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementSteamNamePlayFabIdPair {  
    const char* playFabId;  
    const char* steamName;  
} PFAccountManagementSteamNamePlayFabIdPair;  
```
  
### Members  
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab identifier for a user, or null if no PlayFab account is linked to the Steam identifier.
  
**`steamName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique Steam identifier for a user, also known as Steam persona name.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
