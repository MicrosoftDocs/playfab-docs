---
author: jasonsandlin
title: "PFAccountManagementBanRequest"
description: "PFAccountManagementBanRequest data model. Represents a single ban request."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementBanRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementbanrequest)

PFAccountManagementBanRequest data model. Represents a single ban request.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementBanRequest {  
    uint32_t const* durationInHours;  
    const char* IPAddress;  
    const char* playFabId;  
    const char* reason;  
    PFAccountManagementUserFamilyType const* userFamilyType;  
} PFAccountManagementBanRequest;  
```
  
### Members  
  
**`durationInHours`** &nbsp; uint32_t const*  
*may be nullptr*  
  
(Optional) The duration in hours for the ban. Leave this blank for a permanent ban.
  
**`IPAddress`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) IP address to be banned. May affect multiple players.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
**`reason`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The reason for this ban. Maximum 140 characters.
  
**`userFamilyType`** &nbsp; [PFAccountManagementUserFamilyType](../enums/pfaccountmanagementuserfamilytype.md) const*  
*may be nullptr*  
  
(Optional) The family type of the user that should be included in the ban if applicable. May affect multiple players.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
