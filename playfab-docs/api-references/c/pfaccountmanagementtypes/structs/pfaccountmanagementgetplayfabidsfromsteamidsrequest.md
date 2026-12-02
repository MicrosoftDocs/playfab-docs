---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromSteamIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromSteamIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromSteamIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromsteamidsrequest)

PFAccountManagementGetPlayFabIDsFromSteamIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromSteamIDsRequest {  
    const char* const* steamStringIDs;  
    uint32_t steamStringIDsCount;  
} PFAccountManagementGetPlayFabIDsFromSteamIDsRequest;  
```
  
### Members  
  
**`steamStringIDs`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) Array of unique Steam identifiers (Steam profile IDs) for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`steamStringIDsCount`** &nbsp; uint32_t  
  
Count of steamStringIDs
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
