---
author: jasonsandlin
title: "PFAccountManagementFacebookInstantGamesPlayFabIdPair"
description: "PFAccountManagementFacebookInstantGamesPlayFabIdPair data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementFacebookInstantGamesPlayFabIdPair  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementfacebookinstantgamesplayfabidpair)

PFAccountManagementFacebookInstantGamesPlayFabIdPair data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementFacebookInstantGamesPlayFabIdPair {  
    const char* facebookInstantGamesId;  
    const char* playFabId;  
} PFAccountManagementFacebookInstantGamesPlayFabIdPair;  
```
  
### Members  
  
**`facebookInstantGamesId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique Facebook Instant Games identifier for a user.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab identifier for a user, or null if no PlayFab account is linked to the Facebook Instant Games identifier.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
