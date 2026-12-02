---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromgamecenteridsrequest)

PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest {  
    const char* const* gameCenterIDs;  
    uint32_t gameCenterIDsCount;  
} PFAccountManagementGetPlayFabIDsFromGameCenterIDsRequest;  
```
  
### Members  
  
**`gameCenterIDs`** &nbsp; const char* const*  
  
Array of unique Game Center identifiers (the Player Identifier) for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`gameCenterIDsCount`** &nbsp; uint32_t  
  
Count of gameCenterIDs
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
