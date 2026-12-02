---
author: jasonsandlin
title: "PFUserSteamInfo"
description: "PFUserSteamInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserSteamInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfusersteaminfo)

PFUserSteamInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserSteamInfo {  
    PFTitleActivationStatus const* steamActivationStatus;  
    const char* steamCountry;  
    PFCurrency const* steamCurrency;  
    const char* steamId;  
    const char* steamName;  
} PFUserSteamInfo;  
```
  
### Members  
  
**`steamActivationStatus`** &nbsp; [PFTitleActivationStatus](../enums/pftitleactivationstatus.md) const*  
*may be nullptr*  
  
(Optional) What stage of game ownership the user is listed as being in, from Steam.
  
**`steamCountry`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The country in which the player resides, from Steam data.
  
**`steamCurrency`** &nbsp; [PFCurrency](../enums/pfcurrency.md) const*  
*may be nullptr*  
  
(Optional) Currency type set in the user Steam account.
  
**`steamId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Steam identifier.
  
**`steamName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Steam display name.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
