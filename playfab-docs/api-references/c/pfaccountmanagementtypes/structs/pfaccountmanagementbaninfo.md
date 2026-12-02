---
author: jasonsandlin
title: "PFAccountManagementBanInfo"
description: "PFAccountManagementBanInfo data model. Contains information for a ban."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementBanInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementbaninfo)

PFAccountManagementBanInfo data model. Contains information for a ban.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementBanInfo {  
    bool active;  
    const char* banId;  
    time_t const* created;  
    time_t const* expires;  
    const char* IPAddress;  
    const char* playFabId;  
    const char* reason;  
    const char* userFamilyType;  
} PFAccountManagementBanInfo;  
```
  
### Members  
  
**`active`** &nbsp; bool  
  
The active state of this ban. Expired bans may still have this value set to true but they will have no effect.
  
**`banId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The unique Ban Id associated with this ban.
  
**`created`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) The time when this ban was applied.
  
**`expires`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) The time when this ban expires. Permanent bans do not have expiration date.
  
**`IPAddress`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The IP address on which the ban was applied. May affect multiple players.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
**`reason`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The reason why this ban was applied.
  
**`userFamilyType`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The family type of the user that is included in the ban.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
