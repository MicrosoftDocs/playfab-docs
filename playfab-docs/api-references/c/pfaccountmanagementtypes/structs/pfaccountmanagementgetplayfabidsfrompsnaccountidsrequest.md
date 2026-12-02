---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfrompsnaccountidsrequest)

PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest {  
    int32_t const* issuerId;  
    const char* const* PSNAccountIDs;  
    uint32_t PSNAccountIDsCount;  
    const char* sandboxId;  
} PFAccountManagementGetPlayFabIDsFromPSNAccountIDsRequest;  
```
  
### Members  
  
**`issuerId`** &nbsp; int32_t const*  
*may be nullptr*  
  
(Optional) Id of the PlayStation :tm: Network issuer environment. If null, defaults to production environment.
  
**`PSNAccountIDs`** &nbsp; const char* const*  
  
Array of unique PlayStation :tm: Network identifiers for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`PSNAccountIDsCount`** &nbsp; uint32_t  
  
Count of PSNAccountIDs
  
**`sandboxId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Optional sandbox id. When provided, resolves players that logged in from that PlayStation :tm: Network sandbox.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
