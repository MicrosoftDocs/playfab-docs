---
author: jasonsandlin
title: "PFAccountManagementGetPlayerProfileResult"
description: "PFAccountManagementGetPlayerProfileResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementGetPlayerProfileResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayerprofileresult)

PFAccountManagementGetPlayerProfileResult data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayerProfileResult {  
    PFPlayerProfileModel const* playerProfile;  
} PFAccountManagementGetPlayerProfileResult;  
```
  
### Members  
  
**`playerProfile`** &nbsp; [PFPlayerProfileModel](../../pftypes/structs/pfplayerprofilemodel.md) const*  
*may be nullptr*  
  
(Optional) The profile of the player. This profile is not guaranteed to be up-to-date. For a new player, this profile will not exist.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
