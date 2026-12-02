---
author: ScottMunroMS
title: "PFLobbyArrangedJoinConfiguration"
description: "The initial configuration data used when joining an arranged lobby."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/24/2026
---

# PFLobbyArrangedJoinConfiguration  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/structs/pflobbyarrangedjoinconfiguration)

The initial configuration data used when joining an arranged lobby.  

## Syntax  
  
```cpp
struct PFLobbyArrangedJoinConfiguration {  
    uint32_t maxMemberCount;  
    PFLobbyOwnerMigrationPolicy ownerMigrationPolicy;  
    PFLobbyAccessPolicy accessPolicy;  
    uint32_t memberPropertyCount;  
    const char* const* memberPropertyKeys;  
    const char* const* memberPropertyValues;  
    bool restrictInvitesToLobbyOwner;  
}  
```
  
### Members  
  
**`maxMemberCount`** &nbsp; uint32_t  
  
The maximum number of members allowed in the lobby, if joiner is the first member in the lobby.
  
This value must be at least ```PFLobbyMaxMemberCountLowerLimit``` and no more than ```PFLobbyMaxMemberCountUpperLimit```. <br /><br /> If a client would violate this limit by calling [PFMultiplayerJoinLobby()](../functions/pfmultiplayerjoinlobby.md) or [PFLobbyAddMember](../functions/pflobbyaddmember.md), the operation will fail asynchronously.
  
**`ownerMigrationPolicy`** &nbsp; [PFLobbyOwnerMigrationPolicy](../enums/pflobbyownermigrationpolicy.md)  
  
The owner migration policy for the lobby, if the joiner is the first member in the lobby.
  
This value cannot be set to ```PFLobbyOwnerMigrationPolicy::Server```.
  
**`accessPolicy`** &nbsp; [PFLobbyAccessPolicy](../enums/pflobbyaccesspolicy.md)  
  
The access policy for the lobby, if the joiner is the first member in the lobby.
  
**`memberPropertyCount`** &nbsp; uint32_t  
  
The number of initial member properties for the joiner of the lobby.
  
**`memberPropertyKeys`** &nbsp; const char* const*  
*array of size `memberPropertyCount`*  
  
The keys of the initial member properties for the joiner of the lobby.
  
Per-member properties are only visible to members of the lobby.
  
**`memberPropertyValues`** &nbsp; const char* const*  
*array of size `memberPropertyCount`*  
  
The values of the initial member properties for the joiner of the lobby.
  
Per-member properties are only visible to members of the lobby.
  
**`restrictInvitesToLobbyOwner`** &nbsp; bool  
  
The policy for whether only the lobby owner can send invites to join the lobby.
  
When true, only the lobby owner can send invites. When false, any member can send invites. Can only be true for client-owned lobbies.
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
