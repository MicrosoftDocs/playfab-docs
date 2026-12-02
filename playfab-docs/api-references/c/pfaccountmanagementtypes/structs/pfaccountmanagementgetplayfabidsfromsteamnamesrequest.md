---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromSteamNamesRequest"
description: "PFAccountManagementGetPlayFabIDsFromSteamNamesRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromSteamNamesRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromsteamnamesrequest)

PFAccountManagementGetPlayFabIDsFromSteamNamesRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromSteamNamesRequest {  
    const char* const* steamNames;  
    uint32_t steamNamesCount;  
} PFAccountManagementGetPlayFabIDsFromSteamNamesRequest;  
```
  
### Members  
  
**`steamNames`** &nbsp; const char* const*  
  
Array of unique Steam identifiers for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`steamNamesCount`** &nbsp; uint32_t  
  
Count of steamNames
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
