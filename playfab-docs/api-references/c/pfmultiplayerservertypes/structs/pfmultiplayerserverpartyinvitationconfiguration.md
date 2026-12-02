---
author: jasonsandlin
title: "PFMultiplayerServerPartyInvitationConfiguration"
description: "PFMultiplayerServerPartyInvitationConfiguration data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerPartyInvitationConfiguration  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverpartyinvitationconfiguration)

PFMultiplayerServerPartyInvitationConfiguration data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerPartyInvitationConfiguration {  
    PFEntityKey const* const* entityKeys;  
    uint32_t entityKeysCount;  
    const char* identifier;  
    const char* revocability;  
} PFMultiplayerServerPartyInvitationConfiguration;  
```
  
### Members  
  
**`entityKeys`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const* const*  
*may be nullptr*  
  
(Optional) The list of PlayFab EntityKeys that the invitation allows to authenticate into the network. If this list is empty, all users are allowed to authenticate using the invitation's identifier. This list may contain no more than 1024 items.
  
**`entityKeysCount`** &nbsp; uint32_t  
  
Count of entityKeys
  
**`identifier`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The invite identifier for this party. If this value is specified, it must be no longer than 127 characters.
  
**`revocability`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Controls which participants can revoke this invite.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
