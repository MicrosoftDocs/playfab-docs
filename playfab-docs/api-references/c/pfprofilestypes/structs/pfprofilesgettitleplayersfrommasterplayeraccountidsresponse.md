---
author: jasonsandlin
title: "PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse"
description: "PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfprofilesgettitleplayersfrommasterplayeraccountidsresponse)

PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse {  
    const char* titleId;  
    PFEntityKeyDictionaryEntry const* titlePlayerAccounts;  
    uint32_t titlePlayerAccountsCount;  
} PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsResponse;  
```
  
### Members  
  
**`titleId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Optional id of title to get players from, required if calling using a master_player_account.
  
**`titlePlayerAccounts`** &nbsp; [PFEntityKeyDictionaryEntry](../../pftypes/structs/pfentitykeydictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) Dictionary of master player ids mapped to title player entity keys and id pairs.
  
**`titlePlayerAccountsCount`** &nbsp; uint32_t  
  
Count of titlePlayerAccounts
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
