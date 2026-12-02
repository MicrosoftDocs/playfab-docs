---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromxboxliveidsrequest)

PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest {  
    const char* sandbox;  
    const char* const* xboxLiveAccountIDs;  
    uint32_t xboxLiveAccountIDsCount;  
} PFAccountManagementGetPlayFabIDsFromXboxLiveIDsRequest;  
```
  
### Members  
  
**`sandbox`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of Xbox Live sandbox.
  
**`xboxLiveAccountIDs`** &nbsp; const char* const*  
  
Array of unique XBOX Live account identifiers for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`xboxLiveAccountIDsCount`** &nbsp; uint32_t  
  
Count of xboxLiveAccountIDs
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
