---
author: jasonsandlin
title: "PFAccountManagementNintendoServiceAccountPlayFabIdPair"
description: "PFAccountManagementNintendoServiceAccountPlayFabIdPair data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementNintendoServiceAccountPlayFabIdPair  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementnintendoserviceaccountplayfabidpair)

PFAccountManagementNintendoServiceAccountPlayFabIdPair data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementNintendoServiceAccountPlayFabIdPair {  
    const char* nintendoServiceAccountId;  
    const char* playFabId;  
} PFAccountManagementNintendoServiceAccountPlayFabIdPair;  
```
  
### Members  
  
**`nintendoServiceAccountId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique Nintendo Switch Service Account identifier for a user.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab identifier for a user, or null if no PlayFab account is linked to the Nintendo Switch Service Account identifier.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
