---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromgoogleplaygamesplayeridsrequest)

PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest {  
    const char* const* googlePlayGamesPlayerIDs;  
    uint32_t googlePlayGamesPlayerIDsCount;  
} PFAccountManagementGetPlayFabIDsFromGooglePlayGamesPlayerIDsRequest;  
```
  
### Members  
  
**`googlePlayGamesPlayerIDs`** &nbsp; const char* const*  
  
Array of unique Google Play Games identifiers (Google+ user IDs) for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`googlePlayGamesPlayerIDsCount`** &nbsp; uint32_t  
  
Count of googlePlayGamesPlayerIDs
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
